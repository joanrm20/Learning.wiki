## What's React?
* JavaScript library for building User Interfaces
* React is about writing apps split into components, Why is this important?

## Why React?
* UI state becomes difficult to handle with Vanilla JS.
* Focus on business logic, not on preventing your App from exploding.
* Huge ecosystem, Active Community and high performance.

## ReactDOM?
   It contains a `render` method that allows us to render a JS function as a Component to the real DOM.
   `ReactDOM.render(<App />, document.querySelector('#root'));`

## Jsx?
   Syntactical sugar, behind scenes it gets compiled to JS. Babel takes care of the parsing

## Why is React cool?
1. Reconciliation:
    * Process in which React kind of appears to reload data or the whole app on updates, when really it doesn’t. 
    * It’s the API that handles what changes on every update.

    ![](https://cdn-images-1.medium.com/max/1600/0*fFLhD2DrRCW3S2NB.)

2. Diffing algorithm
3. One way vs Two way
      ![databinding](https://i.stack.imgur.com/iz4Hs.png)

## React
1. Regular App example -> [go and fork](https://codesandbox.io/s/2w2r40op3y)
2. Containers and Components
    
   1. **Separation of concerns Containers vs Components**
    * Functional components (also referred to as "presentational", "dumb" or "stateless" components)
         `const cmp = () => { return <div>some JSX</div> } `
    * Class-based components (also referred to as "containers", "smart" or "stateful" components) 
         `class Cmp extends React.Component { render () { return <div>some JSX</div> } } `
   2. **StateFul vs Stateless**
   3. **Keys**
3. Local React state
4. Prop Types
5. React16 (Fragments, Portals and Error Boundaries)
6. HOC
## State Management
1. Mobx
   What it's?
2. Redux
   1. Is it always required?
   2. [go >>](https://github.com/joanrm20/Learning/wiki/Redux-Notes)
## React Router
## GraphQL
[go >>](https://github.com/joanrm20/Learning/wiki/GraphQL)
## 

Want to know more about JS, please check [>> go](https://github.com/joanrm20/Learning/wiki/JavaScript)
