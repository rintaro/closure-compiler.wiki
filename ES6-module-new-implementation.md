### Phase separation

* Parse
  * Collect import/export declarations.
  * Rewrite export declarations into normal declarations. 
* Resolve
  * Ensure all imported modules are resolvable.
  * Ensure all imported bindings are resolvable.
  * Distinguish **script** and **module**.
  * Declare module dependencies.
* Rewrite
  * Transform module tree into *concatenatable* form.
  * Rewrite imported binding into original local binding.
  * Resolve and rewrite module namespace object property query into original local binding.
  * Resolve and rewrite JSDoc type nodes as the same manner.
  * Misc rewriting
    * `const mod = goog.require("mod")`.
    * `@suppress {missingRequire,missingProvide}`.
    * `"use strict"`.

### Same semantics as the specification.

* [Source Text Module Records](http://www.ecma-international.org/ecma-262/6.0/#sec-source-text-module-records)  
  → Es6Module class
* [ImportEntry](http://www.ecma-international.org/ecma-262/6.0/#sec-source-text-module-records)  
  → Es6Module.ImportEntry class
* [ExportEntry](http://www.ecma-international.org/ecma-262/6.0/#sec-source-text-module-records)  
  → Es6Module.ExportEntry class
* [ParseModule ( sourceText )](http://www.ecma-international.org/ecma-262/6.0/#sec-parsemodule)  
  → Es6ParseModule class
* [GetExportedNames( exportStarSet ) Concrete Method](http://www.ecma-international.org/ecma-262/6.0/#sec-getexportednames)  
  → Es6Module.getExportedNames() method
* [ResolveExport( exportName, resolveSet, exportStarSet ) Concrete Method](http://www.ecma-international.org/ecma-262/6.0/#sec-resolveexport)  
  → Es6Module.resolveExport(exportName) method
* [ModuleDeclarationInstantiation( ) Concrete Method](http://www.ecma-international.org/ecma-262/6.0/#sec-moduledeclarationinstantiation)  
  → Es6ModuleRegistry.instantiateAllModules(compiler) method
* [ModuleEvaluation()](http://www.ecma-international.org/ecma-262/6.0/#sec-moduleevaluation)  
  → Es6ModuleRewrite class
* [HostResolveImportedModule (referencingModule, specifier )](http://www.ecma-international.org/ecma-262/6.0/#sec-hostresolveimportedmodule)  
  → Es6ModuleRegistry.resolveImportedModule(module, specifier) method
* [GetModuleNamespace( module )](http://www.ecma-international.org/ecma-262/6.0/#sec-getmodulenamespace)  
  → Es6ModuleRegistry.resolveImportedModule(module) method
* [Module Namespace Objects](http://www.ecma-international.org/ecma-262/6.0/#sec-module-namespace-objects)  
  → Es6Module.Namespace

### Distinction between *module* and *script*

TODO: write