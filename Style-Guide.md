# TypeScript

We mostly follow the [AirBnb](https://github.com/airbnb/javascript) JavaScript style guide.  I'll be fully writing up everything eventually for our own.  For now, I'll write down some deviations for our source from AirBnb.

## WhiteSpace
* Braces

    Do not put a space between curly braces when using object destructuring, or inline declarations of objects.

    ```js
    // good
    import {client} from 'camelot-unchained';
    // bad
    import { client } from 'camelot-unchained';
    ```

## Functions
 * Declaration

    Use an expression for member functions.

    ```
    // good
    class foo {
      public sayHello = () => { console.log('Hello'); }
    }

    // bad
    class foo {
      public sayHello() { console.log('Hello'); }
    }
    ```

   Use a named function declaration outside of class scope.

    ```
    // good
    function sayHello() { console.log('Hello'); }

    // bad
    const sayHello = () => console.log('Hello');
    ```
