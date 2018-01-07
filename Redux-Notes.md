## The Single Immutable State Tree
***
Represent whole seed as a single JavaScript Object
All mutations 

* First principle of redux:
    + Everything that changes in your application including the data and UI state is contained in a single object called state or state tree. 

## Describing State Changes with Actions

* Second principle of redux:
    + The state is read-only, the only way to change the state tree is by dispatching an action. An action is a plain JS object describing in a minimum way what change in the app, whether it is initiated by a network request or by an user interaction. 

## Pure and Impure Functions
* Pure: Depends only on the values of their arguments; Do not have any observables side effects side effects like network or DB call, it calculates the new value. Do not modify the values passed to them. 

* Impure: They may have side effects, they may override the values it's passed to them. Some functions on Redux have to be pure.

## The Reducer Function

* Third principle of Redux:
    + The states mutations in the app need to be described as a pure function that takes the previous state and the action being dispatch and returns the next state of the app. It has to be a pure function. This function it's called the reducer.

## Writing a Counter Reducer with Tests

* A Reducer takes the state and action as arguments and returns next state.

## Store Methods: getState(), dispatch() and subscribe()
* getState: Retrieves current state of Redux store.
* dispatch: lets dispatch actions to change the state of your app.
* subscribe: lets you register a callback that the redux will call anytime an action has been dispatch, so you can update the UI of your app.

## Implementing Store from Scratch
```
const createStore = (reducer) => {
  let state;
  let listeners = [];
  
  const getState = () => state;
  const dispatch = (action) => {
    state = reducer(state, action);
    listeners.forEach(listener => listener());
  };
  const subscribe = (listener) => {
    listeners.push(listener);
    return () => {
      listeners = listeners.filter(l => l !== listener);
    };
  };
  
  dispatch({});

  return { getState, dispatch, subscribe };
}

```
## React Counter Example
## Avoiding Array Mutations with concat(), slice() and ...spread
## Avoiding Array Mutations with Object.assign() and ...spread
## Writing a Todo List Reducer (Adding a Todo)
## Reducer Composition with Arrays
## Reducer Composition with Objects
## Reducer Composition with combineReducers()
## Implementing combineReducers() from Scratch
## React Todo List Example (Adding a Todo)
## React Todo List Example (Toggling Todo)
## Extracting Presentational Components (Todo, TodoList)
## Extracting Presentational Components (AddTodo, Footer..)
## Extracting Container Components (Filtering Link)
## Extracting Container Components (VisibleTodoList)
## Passing the Store Down Explicitly via Context
## Passing the Sore Down with <Provider> from React Redux
