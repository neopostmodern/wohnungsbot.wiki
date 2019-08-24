This is a rough overview of the events emitted to Redux:
#### 1
Everything is initiated and the pages inside the `webContents` loaded (not explained here)
#### 2 
`app/middleware/electron.js` listens for `'did-finish-load'` (from all registered Electron `webView`s) and an event is emitted. We're only interested in the `puppet` within which the bot operates
```js
{
  type: 'SET_BROWSER_VIEW_READY',
  payload: { name: 'puppet', ready: true }
}
```
#### 3 
This signal is picked up `app/middleware/bot.js` which — after checking the URL — calls `getOverviewData` and dispatches an event with the flat overview data (which is picked up & stored by `app/reducers/data.js`)
```js
{
  type: 'SET_OVERVIEW_DATA',
  payload: '{"data":{"90922418":{"id":"90922418","title":"...
}
```
#### 3.1
Next it calls `refreshVerdicts` 
```js
{ type: 'REFRESH_VERDICTS', payload: null }
```
#### 3.1.1
This gets picked up by `app/middleware/data.js`, calling a series of `setVerdict`
```js
{
  type: 'SET_VERDICT',
  payload: '{"flatId":"90922418","verdict":{"flatId":"90922418","configurationHash":562203261,"scope":"OVERVIEW","result":false,"reasons":[{"reason":"Postleitzahl: ....
}
```
#### 3.1.2
This gets picked up by `app/middleware/bot.js` (different part as above!) and if the verdict received has `verdict.action === FLAT_ACTION.INVESTIGATE` it emits `queueInvestigateFlat`
```js
{ type: 'QUEUE_INVESTIGATE_FLAT', payload: { flatId: '113161785' } }
```
#### 3.1.3
This is processed by `app/reducers/scheduler.js` which will add the request to a queue.
#### 3.2
Then (still in `app/middleware/bot.js`) after waiting 20 seconds it calls `launchNextTask`
```
{ type: 'LAUNCH_NEXT_TASK', payload: null }
```
(*after* it has passed `app/middleware/scheduler.js` this is processed by `app/reducers/scheduler.js` and stores a flag that an operation is currently running)
#### 4
This gets picked up `app/middleware/scheduler.js` which ensures no other action is currently running (if there is, it discards the request, emitting `noop` instead) which will access (without removing yet) an element from the queue (if available) and call the thunk `navigateToFlatPage` (`app/actions/bot.js`) 
#### 4.1 
`navigateToFlatPage` (in `app/actions/bot.js`) starts by calling `setBotIsActing(true)`
```js
{ type: 'SET_BOT_IS_ACTING', payload: { isActing: true } }
```
it then (briefly summarized) scrolls to the flat entry and clicks on the title to open the flat specific page
#### 4.2
The web page loads and (as discussed above) when ready Electron emits and event which will eventually reach `app/middlware/bot.js` which recognizes the changed URL and calls `getFlatData` (another thunk)

#### 4.2.1
`getFlatData` (in `app/actions/data.js`) retreives additional data from the flat page and then emits 
```js
{
  type: 'SET_FLAT_DATA',
  payload: {
    flatData: {
      id: '113161785',
      ...
```
(this is added to the existing data, processed by `app/reducers/data.js`)
#### 4.2.2
And next `app/middlware/bot.js` calls `refreshVerdicts` (just as above)
```js
{ type: 'REFRESH_VERDICTS', payload: null }
```
#### 4.3
As above, this gets picked up by `app/middleware/data.js` which theoretically re-processes *all* verdicts, but due to caching only emits one new verdict (note the scope `COMPLETE`)
```js
{
  type: 'SET_VERDICT',
  payload: '{"flatId":"113161785","verdict":{"flatId":"113161785","configurationHash":562203261,"scope":"COMPLETE","result":true,"reasons":[{"reason":"...
}
```
#### 4.3.1 
This verdict is picked up `app/middleware/bot.js` again and because this time `verdict.action === FLAT_ACTION.APPLY` it calls the thunk `generateApplicationTextAndSubmit`

#### 4.3.2
`generateApplicationTextAndSubmit` in `app/actions/application.js`  
*The application itself, not discussed*  
It eventually calls the thunk `markApplicationComplete`

#### 4.3.3
`markApplicationComplete` in `app/actions/application.js` calls `returnToSearchPage`, `setBotIsActing(false)`, and `taskFinished` 
```js
{ type: TASK_FINISHED, payload: null }
```
Which is processed by `app/reducers/scheduler.js` to be stored, relevant for `app/middlware/scheduler.js` which will check if a task is already running

#### 4.3.3.1
Because we navigate back to the search URL a ready event will be kicked off, re-starting the loop at [step 2](#2)


#### 4.4
After this finished (it was a thunk!) `app/middleware/scheduler.js` removes the element from the queue `popFlatFromQueue`
```js
{ type: 'POP_FLAT_FROM_QUEUE', payload: { flatId: '113161785' } }
```

