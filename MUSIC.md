[Related Work](https://github.com/dsoa-team/dsoa-platform/wiki/Related Work)
# MUSIC

MUSIC is the successor of the MADAM project and has its focus on the open world assumption by targeting computing environments that are characterized by openness, heterogeneity, dynamic service discovery and binding. In MUSIC, application components can be replaced by services, which are dynamically discovered and selected based on non-functional properties. MUSIC points the number of supported adaptation mechanisms, including parameter setting, component replacement and service binding, as a distinguishing feature.

In MUSIC, an application is modelled as a component framework, which describes an abstract composition of functionalities expressed as a set of _typed roles_ (which correspond to component types) connected trhough _ports_. _Typed roles_ can be dynamically configured with conforming _role realizations_, which correspond to component implementations. A _role realization_ is in conformance with a _role type_ if the ports that it implements match those defined by the _role type_.
Ports have _properties_ and _predictor functions_ which specify how the correspoding QoS can be computed and which resources are needed.



## References
1. [Hallsteinsen et. al 2012] (http://www.sciencedirect.com/science/article/pii/S0164121212002245 "A development framework and methodology for self-adapting applications in ubiquitous computing environments")
