To-do: 
1. Create minimal Redux store, generic to all viewers. [Good starting point demo](https://edsilv.github.io/redux-experiments/www/) by @edsilv.
2. Write reducers and tests for minimal store
3. Create simple Mirador-specific store with one or two properties and reducers (for example, selectedSlot or gridLayout)
4. Use `combineReducers()` to create a [composable state management pattern](https://redux.js.org/docs/recipes/reducers/SplittingReducerLogic.html#splitting-up-reducer-logic) that can use a shared generic set (via npm package) alongside a custom app-specific set.