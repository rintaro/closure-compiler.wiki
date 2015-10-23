## tl;dr

ES6 module import/export bindings should be statically resolved and rewritten.

## Details

* [Current Problems](https://github.com/rintaro/closure-compiler/wiki/ES6-module-current-problems)
* [New implementation](https://github.com/rintaro/closure-compiler/wiki/ES6-module-new-implementation)

## Example

Rewrite:

```javascript
// lib.js
class Helper {}
export {Helper as HelpMe}

export default class Foo {
  /**
   * @param {Helper} arg
   */
  someMethod(arg) {}
}

// app.js
import Library, * as lib from "lib";

class Bar extends Library {}

/**
 * @return {lib.HelpMe}
 */
function createHelper() {
  return new lib.HelpMe();
}

const obj = new Bar();
obj.someMethod(createHelper());
```

directly into:

```javascript
// lib.js
class Helper$$module$lib {}
class Foo$$module$lib {
  /**
   * @param {Helper$$module$lib} arg
   */
  someMethod(arg) {}
}

// app.js
class Bar$$module$app extends Foo$$module$lib {}

/**
 * @return {Helper$$module$lib}
 */
function createHelper$$module$app() {
  return new Helper$$module$lib();
}

const obj$$module$app = new Bar$$module$app();
obj$$module$app.someMethod(createHelper$$module$app());
```

