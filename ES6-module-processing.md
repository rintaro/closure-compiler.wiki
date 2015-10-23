## tl;dr

ES6 module import/export bindings should be statically resolved and rewritten.

## Details

* [Current Problems](https://github.com/rintaro/closure-compiler/wiki/ES6-module-current-problems)
* [New implementation](https://github.com/rintaro/closure-compiler/wiki/ES6-module-new-implementation)

## Example

Transpiles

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
function generateHelper() {
  return new lib.HelpMe();
}

const obj = new Bar();
obj.someMethod(generateHelper);
```

directly into:

```javascript
// lib.js
class Helper$$module$lib {}
class Foo$$module$lib {}

// app.js
class Bar$$module$app extends Foo$$module$lib {}

/**
 * @return {Helper$$module$lib}
 */
function generateHelper$$module$app() {
  return new Helper$$module$lib();
}

const obj$$module$app = new Bar$$module$app();
obj$$module$app.someMethod(generateHelper$$module$app);
```

