Ultra injects a number of functions for Java object introspection and reflection into `clojure.core`. At the moment, all of these are either from [hara.class](http://docs.caudate.me/hara/#haraclass) or [hara.reflect](http://docs.caudate.me/hara/#harareflect). I encourage you to review their docs, but examples of my personal favorites can be found below:

**Note**: Since these functions are injected into `clojure.core`, they'll collide with any functions declared in a namespace that doesn't attempt to exclude them. I'm aware that, at the least, Eastwood has this problem, and I've made Ultra load the relevant ns in Eastwood quietly in the background. Something to be aware of.

*Boolean fns*
![](https://raw.githubusercontent.com/venantius/ultra/gh-pages/images/wiki/hara-class-checks.png)

*Inheritance*
![](https://raw.githubusercontent.com/venantius/ultra/gh-pages/images/wiki/hara-class-inheritance.png)

*Reflection*
![](https://raw.githubusercontent.com/venantius/ultra/gh-pages/images/wiki/hara-reflect.png)