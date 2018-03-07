## Redux Strategies
There are several strategies for dealing with asynchronous processes in Redux, and the best practice seems to depend on the types of async actions needed by the application. The canonical document is: https://redux.js.org/advanced/async-actions, and the general approaches are:
1. Just write async code (promises, await, simple requests, etc.) and in the callbacks, dispatch an action just as you would in any other action creator. It just would so happen that the action creator has some async code in it.
1. [Redux-thunk](https://github.com/gaearon/redux-thunk)
1. [Redux-saga](https://github.com/redux-saga/redux-saga)
1. [Redux-loop](https://github.com/redux-loop/redux-loop)
1. Wrap `dispatch` in promises

https://github.com/reactjs/redux/issues/1171#issuecomment-167585575

## External Requests in Existing Mirador
1. Get Sub-collections
1. Get manifests
1. Get `info.json`s
1. Get logos
1. Get tiles
1. Get annotation lists
1. Auth (?)
1. Write to External Annotation Store
## Timer-based Asynchrony
1. OpenSeadragon requests info.json
1. OpenSeadragon requests tiles
1. Reacting to OSD Movement Events (zoom, pan, "animate")
1. OSD "draw" Events ("tileDrawn", etc.)