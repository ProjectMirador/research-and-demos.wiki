# Welcome to the research-and-demos wiki!

We keep notes on plugins and proof of concepts here.

## Plugin Notes
1. [State management and sharing](https://github.com/ProjectMirador/research-and-demos/wiki/Shared-State)

## Proof-of-Concept Notes (in order of importance)
1. [Core redux actions/store POC](https://github.com/ProjectMirador/research-and-demos/wiki/Core-redux-actions-store-POC). This is [done](https://github.com/ProjectMirador/research-and-demos/tree/master/minimal_redux_poc).
1. [Spin up minimal core Redux store](https://github.com/ProjectMirador/research-and-demos/wiki/Minimal-Redux-Store) and write tests and reducers. We can see what falls out and use this as a basis for PoC components.
1. [Test async with Redux](https://github.com/ProjectMirador/research-and-demos/wiki/Ansynchronous-actions-and-their-state)
1. Wrap redux core in exportable package for view demos (umd build with export/import example, npm package, etc.)
1. Simple view example that imports the redux core (react+connect, vue.js on a host web page).
1. Two components updating from the same change to the state
1. How to make OSD/Three.js respond functionally to state changes (obey)
1. Reflect changes in internal state -- across paradigms (OSD, immediate mode, redux, evented-canvas) -- of components in the top-level redux state.gma
1. [How do we add multiple items into the redux state that each have their own deep state trees?](https://github.com/ProjectMirador/research-and-demos/wiki/Deep-State-Trees-and-Normalizr)

