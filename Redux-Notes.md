## The Single Immutable State Tree
***
Represent whole seed as a single JavaScript Object
All mutations 

* First principle of redux:
    + Everything that changes in your application including the data and ui state is contain in a single object called
state or state tree. 

## Describing State Changes with Actions

* Second principle of redux:
    + The state is read only, the only way to change the state tree is by dispatching an action. An action is a plain js object describing in the minimum way what change in the app, wether it is initiate by a network request or by an user interaction. 

 
## Pure and Impure Functions
## The Reducer Function
## Writing a Counter Reducer with Tests
## Store Methods: getState(), dispatch() and subscribe()
## Implementing Store from Scratch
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
