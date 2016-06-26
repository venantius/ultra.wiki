**WARNING:** This functionality has been removed as of Ultra 0.5.0.


***


Ultra has hooks into the nREPL initialization process to require a number of functions for Java object introspection and reflection. At the moment, all of these are either from [hara.class](http://docs.caudate.me/hara/#haraclass) or [hara.reflect](http://docs.caudate.me/hara/#harareflect). I encourage you to review their docs, but examples of my personal favorites can be found below:

*Boolean fns*
![](https://raw.githubusercontent.com/venantius/ultra/gh-pages/images/wiki/hara-class-checks.png)

*Inheritance*
![](https://raw.githubusercontent.com/venantius/ultra/gh-pages/images/wiki/hara-class-inheritance.png)

*Reflection*
![](https://raw.githubusercontent.com/venantius/ultra/gh-pages/images/wiki/hara-reflect.png)