## Creating JavaScript Objects

* ### Strict Mode

    * Causes Js to throw errors in places where otherwise just silently fail, also disallow the use of deprecated parts of JS.

* ### Object literal 

    * `var dog = {name: 'Rocky', color: 'white' }`

* ### what's the `this` keyword

    * `this` refers to an object, that object is whatever object is executing the current bit of code, by default that is the global object.
 
* ES6
  ```
   class Dog {
     constructor(name, color){
       this.name = name;
       this.color = color;
     }
   } 
  ```

## Object Properties

* `Object.getOwnPropertyDescriptor(dog, 'name')`
* `writable`: defines whether property can be change `Object.getOwnPropertyDescriptor(dog, 'name', {writable, false})`. `Object.freeze(dog.name)`, avoid object attributes to be modify even if they are not writable.
* `enumerable`, `writable`, `configurable`

## Prototypes
* A prototype Object that exist in every function in JS

* All the functions have a `prototype` object

* Objects doesn't have a `prototype` they have `__proto__` object

* A `function's prototype`: is the object instance that will become the prototype for the all objects created using this function as a constructor.

* `An object's prototype` : is the object instance from which the object is inherited.

* When we update the prototype attr from the prototype it affects the instanced objects

* When we update an object attr, it doesn't update the rest neither updates the prototype, it adds a new attr.

*  `Dog.prototype = Object.create(Animal.prototype)` inheritance

> From Sources as: PluralSight, etc.