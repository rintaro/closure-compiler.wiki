### Branch

https://github.com/rintaro/closure-compiler/tree/es6-module-rewrite

Status: Works. Tests passing.

TODO:
 - more tests..

### Phase separation

Inside [`Compiler.processEs6Modules()`](https://github.com/rintaro/closure-compiler/blob/es6-module-rewrite/src/com/google/javascript/jscomp/Compiler.java#L1463):

#### Parse

implemented in `Es6ParseModule`.

* Collect import/export declarations.
  * support all syntax in the specification. Including `export * from "moduleSpecifier"`. 
* Rewrite export declarations into normal declarations. 
  * `export class Foo() {}` → `class Foo() {}`

#### Resolve

implemented in  `Es6ModuleRegistry`.

* Ensure all imported modules are resolvable.
  * resolve all `ModuleSpecifier`s.
* Ensure all imported bindings are resolvable.
* Ensure all indirect exports are resolvable.
* Distinguish **script** and **module**.
* Declare module dependencies.
  * `input.addProvide()`, `input.addRequire()`.

#### Rewrite

**moved to "check" compiler phase**

implemented in `Es6RewriteModule`.

* Transform module tree into *concatenatable* form.
  * `var foo` → `var foo$$moduleName`
* Rewrite imported binding into original local binding.
  * `importedName` → `localName$$moduleName`
* Recursively resolve and rewrite module namespace object property query into original local binding.
  * `importedNS.anotherNS.yetAnotherNS.Foo`  
    → `module$anotherModuleName.yetAnotherNS.Foo`  
    → `module$yetAnotherModuleName.Foo`  
    → `RealNameOfFoo$$yetAnotherModuleName`
* Resolve and rewrite JSDoc type nodes as the same manner.
* Misc rewriting and checks.
  * `const {f,g} = goog.require("some.ns")` → `goog.require("some.ns"); const {f:f$$moduleName, g:g$$moduleName} = some.ns`.
  * `@suppress {missingRequire,missingProvide}`.
  * Global `this` → `undefined` see: http://www.ecma-international.org/ecma-262/6.0/#sec-module-environment-records-getthisbinding
* Misc checks
  * Ensure all exporting local names are exist.
  * Prohibit assignment to imported name.
  * Prohibit assignment to module namespace object.
  * `"use strict"` warning.
  * Prohibit non `const` `goog.require()`.

### Modeled after the semantics in the specification.

* [Source Text Module Records](http://www.ecma-international.org/ecma-262/6.0/#sec-source-text-module-records)  
  → `Es6Module`
* [ImportEntry](http://www.ecma-international.org/ecma-262/6.0/#sec-source-text-module-records)  
  → `Es6Module.ImportEntry`
* [ExportEntry](http://www.ecma-international.org/ecma-262/6.0/#sec-source-text-module-records)  
  → `Es6Module.ExportEntry`
* [ParseModule ( sourceText )](http://www.ecma-international.org/ecma-262/6.0/#sec-parsemodule)  
  → `Es6ParseModule`
* [GetExportedNames( exportStarSet ) Concrete Method](http://www.ecma-international.org/ecma-262/6.0/#sec-getexportednames)  
  → `Es6Module#getExportedNames()`
* [ResolveExport( exportName, resolveSet, exportStarSet ) Concrete Method](http://www.ecma-international.org/ecma-262/6.0/#sec-resolveexport)  
  → `Es6Module#resolveExport(String)`
* [ModuleDeclarationInstantiation( ) Concrete Method](http://www.ecma-international.org/ecma-262/6.0/#sec-moduledeclarationinstantiation)  
  → `Es6ModuleRegistry#instantiateAllModules(AbstractCompiler)`
* [ModuleEvaluation()](http://www.ecma-international.org/ecma-262/6.0/#sec-moduleevaluation)  
  → `Es6RewriteModule`
* [HostResolveImportedModule (referencingModule, specifier )](http://www.ecma-international.org/ecma-262/6.0/#sec-hostresolveimportedmodule)  
  → `Es6ModuleRegistry#resolveImportedModule(Es6Module, String)`
* [GetModuleNamespace( module )](http://www.ecma-international.org/ecma-262/6.0/#sec-getmodulenamespace)  
  → `Es6ModuleRegistry#getModuleNamespace(String)`  
  → `Es6ModuleRegistry#getModuleNamespace(Es6Module)`  
  → `Es6Module#getNamespace()` method
* [Module Namespace Objects](http://www.ecma-international.org/ecma-262/6.0/#sec-module-namespace-objects)  
  → `Es6Module.Namespace`

### Distinction between *module* and *script*

According to the specification, this is the "implementation dependent" matter.

> In an implementation dependent manner, obtain the ECMAScript source texts (see clause 10) for zero or more ECMAScript scripts and/or ECMAScript modules. 
> 
> http://www.ecma-international.org/ecma-262/6.0/#sec-ecmascript-initialization

#### Possible strategies

* Has any import declarations or export declarations.
  * This is the current official strategy.
  * Pros
    * Easy to analyze: Can independently determine per `CompilerInput`.
  * Cons
    * Problem: https://github.com/google/closure-compiler/issues/1220
    * `import "module";` syntax is almost useless.
* Has any import declarations or export declarations **or imported from other modules**.
  * **This is what I propose.**
  * Pros
    * Supports truly global declarations
  * Cons
    * Relatively heavy: Requires inter `CompilerInput`s analyzation. 
* All inputs are ES6 modules when `--language_in=ES6`
  * Pros
    * Easy: No analyzation required.
  * Cons
    * May be too aggressive: Sometimes I want truly application wide global constants.

### Limitations

Since we don't create real namespace objects, we can't process namespace object without `getProp`:

```javascript
import * as ns from "mod";

for(var prop in ns) {
  // ...
}
```

Above code cannot be transpiled. even:

```
import * as ns from "mod";
var mod = ns;
```

### Module loader

Not the part of this proposal: Use current implementation as is.

Basically, it's an "implementation defined" matter.

> HostResolveImportedModule is an **implementation defined** abstract operation that provides the concrete Module Record subclass instance that corresponds to the *ModuleSpecifier String, specifier, occurring within the context of the module represented by the Module Record referencingModule*.
> 
> http://www.ecma-international.org/ecma-262/6.0/#sec-hostresolveimportedmodule

Specification by WHATWG is in progress: http://whatwg.github.io/loader/#browser-loader-prototype-%40%40resolve