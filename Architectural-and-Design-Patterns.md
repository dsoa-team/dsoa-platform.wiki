In order to implement an adaptive middleware, it is very usefull to kwown various architectural and desing patterns. In the sequence we present a small list of patterns that are used in Dsoa project.
* Proxy # http://www.oodesign.com/proxy-pattern.html
* Interceptor # http://kircher-schwanninger.de/michael/publications/ieee_internet.pdf
* Type Object # http://www.cs.ox.ac.uk/jeremy.gibbons/dpa/typeobject.pdf
* **Extension Objects (by Gamma):**<br>
This pattern should be used when we anticipate that an object’s interface needs to be extended in the future. Additional interfaces are defined by extension objects. This means that this patterns enable us to extend the behavior of an object. It can be used when the subject can assume different roles (even unantecipated) roles.
![The Extension Object Pattern](http://www.cin.ufpe.br/~fns/dsoa/images/patterns/ExtensionObjectsPatternGamma96.jpg)
 #Additional information: http://www.mif.vu.lt/~plukas/resources/Extension%20Objects/ExtensionObjectsPattern%20Gamma96.pdf