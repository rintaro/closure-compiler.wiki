## Several issues in current `ProcessEs6Modules` implementation.

### Renaming to wrong name in type annotations

```javascript
// mod.js
class A {}
export {A as B}

// app.js
import {B} from "mod"
/** @type {B} */
var obj = new B()
```
result:
```
$ java -jar build/compiler.jar --jscomp_error "*"  --language_in=ECMASCRIPT6 --language_out=ES5  mod.js app.js
app.js:3: ERROR - Bad type annotation. Unknown type B$$module$mod
/** @type {B} */
           ^

1 error(s), 0 warning(s)
```
[this line](https://github.com/google/closure-compiler/blob/maven-release-v20151015/src/com/google/javascript/jscomp/ProcessEs6Modules.java#L525
) should be:
```diff
             if (pair.originalName.isEmpty()) {
               typeNode.setString(pair.module + rest);
             } else {
-              typeNode.setString(baseName + "$$" + pair.module + rest);
+              typeNode.setString(pair.module + '.' + pair.originalName + rest);
             }
           }
           typeNode.putProp(Node.ORIGINALNAME_PROP, name);
```

### Inheriting default exported class

```javascript
// mod.js
export default class A {}

// app.js
import A from "mod"
class B extends A {}
```

result:

```
$ java -jar build/compiler.jar --jscomp_error "*"  --language_in=ECMASCRIPT6 --language_out=ES5  mod.js app.js
app.js: ERROR - Bad type annotation. Unknown type module$mod.default

1 error(s), 0 warning(s)
```

This is because `mod.js` is transpiled as:

```
goog.provide("module$mod");
class A$$module$mod {}

// without @const annotation.
module$mod.default = A$$module$mod; 
```

quickfix would be:

```diff
@@ -211,6 +211,7 @@ public final class ProcessEs6Modules extends AbstractPostOrderCallback {
         name = NodeUtil.getFunctionName(child);
       } else if (child.isClass()) {
         name = NodeUtil.getClassName(child);
+        classes.add("default");
       }
 
       if (name != null) {
```

### Inheriting specifier exported class

```javascript
// mod.js
class A {}
export {A}

// app.js
import {A} from "mod"
class B extends A {}
```

result:

```
$ java -jar build/compiler.jar --jscomp_error "*"  --language_in=ECMASCRIPT6 --language_out=ES5  mod.js app.js
app.js: ERROR - Bad type annotation. Unknown type module$mod.A

1 error(s), 0 warning(s)
```

The reason is the same as above, but the fix would be more *costy*. We have to look into the scope so that we can determine it's class, typedef or others.

### exporting enums

```javascript
// mod.js
/** @enum {number} */
export var X = { A: 0, B: 1 }

// app.js
import {X} from "mod";
/** @type {X} */
var x = X.A;
```

result:

```
$ java -jar build/compiler.jar --jscomp_error "*" --language_in=ECMASCRIPT6 --language_out=ES5  mod.js  app.js
app.js:2: ERROR - Bad type annotation. Unknown type module$mod.X
/** @type {X} */
           ^

1 error(s), 0 warning(s)
```

Simply, not supported yet?
https://github.com/google/closure-compiler/blob/maven-release-v20151015/src/com/google/javascript/jscomp/ProcessEs6Modules.java#L282

## Type inference difficulty when "re-exporting"

### re-exporting typedefs

Even after ["Renaming to wrong name in type annotations"](#renaming-to-wrong-name-in-type-annotations) has fixed.

```javascript
//mod1.js
/** @typedef {number} */
export var NUM;

// mod2.js
export {NUM} from "mod1";

// app.js
import {NUM} from "mod2";
/** @type {NUM} */
var a = "str";
```

result:

```
$ java -jar build/compiler.jar --jscomp_error "*" --jscomp_off "extraRequire" --language_in=ECMASCRIPT6 --language_out=ES5  mod1.js mod2.js app.js
app.js:2: ERROR - Bad type annotation. Unknown type module$mod2.NUM
/** @type {NUM} */
           ^

1 error(s), 0 warning(s)
```

This is because `typedef` is aliased two times:

```javascript
// mod1.js
goog.provide("module$mod1")
/** @typedef {number} */
var NUM$$module$mod1;
/** @typedef {NUM$$module$mod1} */
module$mod1.NUM

// mod2.js
goog.provide("module$mod2");
goog.require("module$mod1");
module$mod2.NUM = module$mod1.NUM; // typedef doesn't support alias. :(

// app.js
goog.require("module$mod2");
/** @type {module$mod2.NUM} */
var a$$module$app = "str";
```

### re-exporting classes.

```javascript
// mod1.js
export class A {}

// mod2.js
export {A} from "mod1"

// app.js
import {A} from "mod2";
/** @type {A} */
var obj = new A();
```

result:

```
$ java -jar build/compiler.jar --jscomp_error "*" --jscomp_off "extraRequire" --language_in=ECMASCRIPT6 --language_out=ES5  mod1.js mod2.js app.js
app.js:2: ERROR - Bad type annotation. Unknown type module$mod2.A
/** @type {A} */
           ^

1 error(s), 0 warning(s)
```

Since re-exporting names are not declared as `@const`, `InlineAlias` doesn't work for this case:

```javascript
// mod1.js
goog.provide("module$mod1")
class A$$module$mod1 {};
/** @const */
module$mod1.A = A;

// mod2.js
goog.provide("module$mod2");
goog.require("modile$mod1");
module$mod2.A = module$mod1.A; // typedef doesn't support alias!!!

// app.js
goog.require("modile$mod2");
/** @type {module$mod2.A} */
var obj$$module$app = new module$mod2.A();
```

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
  goog.provide("module$mod");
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

```javascript
export * from "mod";
```

> https://github.com/google/closure-compiler/blob/a5c8d3/src/com/google/javascript/jscomp/ProcessEs6Modules.java#L228

Current "file by file" approach cannot assume the names in imported module (ie. `"mod"`). We should have, so to say, exported name registry.
