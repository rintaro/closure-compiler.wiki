## Problems around current `goog.require()`, `goog.provide()` strategy

### Exported variable mutation

* Exported local bindings may be mutable.
  ```javascript
  // mod.js
  export var foo = 12;
  export function incr() {
    // exported local bindings are mutable
    return foo++;
  }

  // app.js
  import {foo, incr} from "mod";
  console.log(foo) // -> 12
  incr()
  console.log(foo) // -> should be 13
  ```
  Current implementation transpiles this into:
  ```javascript
  // mod.js
  module$mod = {};
  var foo$$module$mod = 12
  function incr$$module$mod() {
    return foo$$module$mod++;
  }
  module$mod.foo = foo$$module$mod;
  module$mod.incr = incr$$module$mod;

  // app.js
  console.log(module$mod.foo); // -> 12
  module$mod.incr();
  console.log(module$mod.foo); // -> 12 !!
  ```

  Maybe we can transpile this like ([as I implemented in another branch](https://github.com/rintaro/closure-compiler/commit/242f95)):

  ```javascript
  function incr$$module$mod() {
    var foo$0;
    return (foo$0 = foo$$module$mod++, module$mod.foo = foo$$module$mod, foo$0);
  }
  ```
  But what happen if some module re-exports this value? Eg: `export {foo} from "mod"`.

* But imported bindings are immutable.
  > http://www.ecma-international.org/ecma-262/6.0/#sec-moduledeclarationinstantiation

  ```javascript
  // mod.js
  export var foo = 12;
  
  // app.js
  import {foo} from "mod";
  foo = 42 // -> should be error.
  ```

* Also all properties on *module namespace exotic object* are immutable.
  > http://www.ecma-international.org/ecma-262/6.0/#sec-module-namespace-exotic-objects-set-p-v-receiver

  ```javascript
  // mod.js
  export var foo = 12;

  // app.js
  import * as ns from "mod";
  ns.foo = 42 // -> should be error.
  ```

  In that kind of meaning, current `ProcessEs6ModulesTest` should fail: 
  https://github.com/google/closure-compiler/blob/a5c8d3/test/com/google/javascript/jscomp/ProcessEs6ModulesTest.java#L463

* And also *module namespace exotic object* are not extensible.
  > http://www.ecma-international.org/ecma-262/6.0/#sec-module-namespace-exotic-objects-isextensible

  ```javascript
  // mod.js
  export var foo = 12;
  
  // app.js
  import * as ns from "mod";
  ns.newName = 42 // -> should be error.
  ```

### Hard to support "Wildcard export".

> https://github.com/google/closure-compiler/blob/a5c8d3/src/com/google/javascript/jscomp/ProcessEs6Modules.java#L228

### Type check/inference difficulty

Consider:

```javascript
// mod/const.js

/** @typedef {number} */
var NumberType;

/** @enum {number} */
var MyEnum = {
  FOO: 0,
  BAR: 1,
}

export {NumberType, MyEnum};
```

// mod/index.js
```javascript
import {NumberType, MyEnum} from "./const";

/**
 * @return {NumberType}
 */
export function getNumber {
  return number
}

/**
 * @param {NumberType} arg1
 * @param {MyEnum} args2
 */
export function foo(arg1, arg2) {
  // ...
}

import * as const from "./const";
export {const}
```

// app.js
```javascript
import * as mod from "mod/index";

/**
 * @param {mod.const.MyEnum} arg
 */
function use(arg) {
  mod.foo(arg, mod.getNumber());
}
use(mod.const.MyEnum.FOO);
```
