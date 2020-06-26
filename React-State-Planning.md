Mapping React UI states:
1. map out DOMs
2. Layout static React components

```json
App contextProvider(user)
|_Header
| |_Toolbar
| |_LoginButton
|   |_FirebaseLogin (update: user)
|
|_Subheader >> ContextProvider(dateDisplayed, resourceFilter, view)
| |_SideBar
| | |_Interviewers onChange(use: showSideBar)
| |   |_CloseArrow (update: showSideBar)
| |   |_Filters (update: resourceFilter, showsSideBar)
| |
| |_Date onChange(use: dateDisplayed)
| |_YesterdayArrow (update: dateDisplayed)
|   |_SimpleDialog (update: dateDisplayed, showDrawer)
| |_TomorrowArrow (update: dateDisplayed)
| |_ViewToggle (update: view)
|
|_Layout/Container >> onChange + useContext(dateDisplayed, resourceFilter, view)
| |_ErrorMessage (use: error)
| | |_ClearButton (update: error)
| |
| |_Daily (showModal, slotAvailable, user) >> onChange(slotAvailable)
|   |_CloseButton (update: showModal)
|   |_SubmitButton (update: slotAvailable, error)
|   |_CancelButton (updatE: slotAvailable, use: user)
|
|_Optiona + userContext(user)
```

3. Summarize list of states

- user:string | null @Login
- showSideBar:boolean @SideBar
- resourceFilter:string (uid) | null @Filters
- dateDisplayed:Date @Layout
- showDrawer: boolean @Date
- view:string (===DAILY) @Layout
- showModal:boolean @Daily
- slotAvailable:boolean @Daily
- error:boolean @Daily

**`Daily` is memoized by [date, view, filter]**

4. Attach states to component
5. Identify how the flows and use `onChange` for the state it intended for
- local
  - @Daily: showModal, slotAvailable
  - @Layout: error
  - @SideBar: showSideBar
  - @SimpleDialog: showDrawer

- context:
  - @Header(user)
  - @Subheader(dateDisplayed, resourceFilter, view)

6. [x] Check to ensure co-location (closest to usage) to optimise performance and :arrow_down: technical debt

Reference: [Official React](https://reactjs.org/docs/thinking-in-react.html), [Kent Dodds on state](https://kentcdodds.com/blog/state-colocation-will-make-your-react-app-faster) with [decision tree](https://kentcdodds.com/static/d2b50fdb8371e7ec209faacac5363111/9b1e2/where-to-put-state.png), [Medium article](https://medium.com/@konstantin.muenster/how-to-plan-and-organize-a-react-project-by-building-a-weather-app-95175b11bd01) by Konstantin Münster