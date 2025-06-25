**Angular Modules**
* It is done using _@ngModules_
* It describes how app parts fit together
* Every app should have atleast one module like app module through which we can Bootstrap the application
* You can Bootstrap the app only once.--If you create one new module , you can't add Bootstrap there

If you check app module, it has 
* Declarations
* Imports (can import any number of modules like Browser modules,Rousting modules,...) --wgich is imp to run the app like _Browser module_
* Exports(can also export modules here)
* Providers - all services injected inside here--like Auth interceptor


**Module Bundler in angular applications**
* Webpack
* Gulp
* Bavel
* Grunt
**Angular Components**
* Subset of directives - it's a type of directive
* Unlike directives,components always have a template
* Directives can be used inside a component
* We can have multiple nested components --like calling it in HTML
