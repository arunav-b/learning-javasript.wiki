## Use === instead of ==

- === checks for the value and data type of the variable being compared whereas == checks for only the value and not the data type
- JavaScript doesn't care if there is ';' at the end of a statement. Whenever there is a line break it quitely assumes to have a ';' at the end of the line. We need to be careful with this especially in multi-line `return` statements.

<br/>

## Hoisting & `Prototype`

- A behavior of JavaScript in which variable declaration and function declaration are moved to the top of their scope.
- Every JavaScript object has an internal property called `Prototype` which is nothing but a reference pointing to another object, which again contains some properties including `Prototype`.

<br/>

## Objects in JS

- Objects in JavaScript is represented with a {}.
- Object has properties and methods.
- We can add properties and methods to JavaScript objects after they are created.
- We can also delete propeties of objects.
- Properties inside an object can be accessed using the dot(.) or the bracket([]) notation.
  ```
  const car = {
      year : 2010,
      make: 'BMW',
      drive : function(){
          console.log('Driving...');
      }
  }
  console.log(car);
  console.log(car.year);
  console.log(car['make']);
  car.color = 'black';
  console.log(car);
  delete car.make;
  console.log(car);
  ```

<br/>

## `Object` methods in JS

- `Object.create()` - used to create a new object and link it to the prototype of an existing object.
- `Object.keys()` - returns an array containing the keys of an object.
- `Object.values()` - returns an array containing the values of an object.
- `Object.entries()` - returns a nested array of the key/value pairs of an object.
- `Object.assign()` - used to copy values from one object to another. Also two objects can be merged with it.
- `Object.freeze()` - prevents modification to properties and values of an object, and prevents properties from being added or removed from an object.
- `Object.seal()` - prevents new properties from being added to an object, but allows the modification of existing properties.
- `Object.getPrototypeOf()` - used to get the internal hidden Prototype of an object.

  [Additional Reference](https://www.digitalocean.com/community/tutorials/how-to-use-object-methods-in-javascript)

<br/>

## `call(), apply()` & `bind()`

- `call()` : Invoke a function with a specified `this` context and optional arguments passed as varargs
- `apply()` : Invoke a function with a specified `this` context and optional arguments passed as array
- `bind()` : In order to use a function (fn()) in the context of another object (obj), bind() method is used. The resultant object can be set to a const and can be used multiple times as a separate object (fn() + obj) throughout the lifetime of the application

  ```
  function CreateCircle(radius, color) {
    (this.radius = radius),
    (this.draw = function () {
        console.log(`Creating circle with radius ${this.radius} and color ${this.color}`);
  });
  }

  CreateCircle.call({}, 7, 'red');  // Passing in an object {} and rest all as parameters as discrete values

  CreateCircle.apply({}, [4, 'black']); // Passing in an object {} and rest all parameters as array

  const bindCreateCircle = CreateCircle.bind({ radius: 45 }); // Binds the function to the object passed inside bind()
  bindCreateCircle();
  ```

  [Additional Reference](https://www.taniarascia.com/this-bind-call-apply-javascript/)

  > **Note:**
  >
  > - For both `call()` & `apply()`, the object passed as an argument becomes the context of `this` inside the called function
  > - Both `call()` & `apply()` are one-time use methods. If we call with `this` context it will have it, but the original function will remain unchanged.

<br/>

## `this` keyword

- There are four main contexts in which the value of `this` can be implicitly inferred:

  1. **the global context**: When referred within a simple function `this` still refers to the global object.
  2. **as an object method**: A method uses `this` to refer to the properties of the object.
  3. **as a function/class constructor**: When used inside a function/class constructor or class, `this` refers to the current instance of the class/Function constructor.
  4. **as a DOM event handler**: In an event handler called by addEventListener, this will refer to event.currentTarget.

  [Additional Reference](https://www.taniarascia.com/this-bind-call-apply-javascript/)

<br/>

## JS & DOM

- [JS, Browser & DOM](https://www.kirupa.com/html5/javascript_the_browser_and_the_dom.htm)
- [Query Selector](https://www.kirupa.com/html5/finding_elements_dom_using_querySelector.htm)
- [Modifying DOM](https://www.kirupa.com/html5/modifying_dom_elements.htm)
- [Traversing DOM](https://www.kirupa.com/html5/traversing_the_dom.htm)
- [Creating, Removing & Cloning DOM elements](https://www.kirupa.com/html5/creating_dom_elements_and_other_stuff.htm)

<br/>

## Event Handling

- [Events in JS](https://www.kirupa.com/html5/javascript_events.htm)
- [Event Capturing and Bubbling](https://www.kirupa.com/html5/event_capturing_bubbling_javascript.htm)
- [Mouse Events](https://www.kirupa.com/html5/mouse_events_in_javascript.htm)
- [Handling Events for Many Elements](https://www.kirupa.com/html5/handling_events_for_many_elements.htm)
- [Keyboard Events](https://www.kirupa.com/html5/keyboard_events_in_javascript.htm)
- [Custom Events](https://www.kirupa.com/html5/custom_events_js.htm)

<br/>
<br/>
