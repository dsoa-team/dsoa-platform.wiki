[Home] (https://github.com/dsoa-team/dsoa-platform/wiki)

Nowadays, there is an increasing demand for software systems that are able to remain operating even when unplanned changes occur during their execution. As mentioned in [[Cheng 2009] (http://link.springer.com/chapter/10.1007%2F978-3-642-02161-9_1 "Software Engineering for Self-Adaptive Systems: A Research Roadmap")][[De Lemos 2013] (http://link.springer.com/chapter/10.1007/978-3-642-35813-5_1 "Software Engineering for Self-Adaptive Systems: A Second Research Roadmap")], systems that are able to adapt their configuration in response to changes in the system itself, the environment, or the requirements are referred to as _self-adaptive_. Various researchers have been positioning self-adaptation as an architectural problem [[Oreizy 1999](http://www.ics.uci.edu/~peymano/papers/ieee-is99.pdf "An Architecture-Based Approach to Self-Adaptive Software")][[Dowling 2001](http://link.springer.com/chapter/10.1007/3-540-45429-2_6 "The K-Component Architecture Meta-Model for Self-Adaptive Software")][[Kramer 2007](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.104.739&rep=rep1&type=pdf "Self-Managed Systems: an Architectural Challenge")] meaning that adapting an executing system implies in changing its components, what is referred by Mckinley [[Mckinley2004] (http://ieeexplore.ieee.org/document/1310241/)] as _Compositional Adaptation_. In his paper, Mckinley considers separation of concerns, computational reflection, component-based design, and middleware as core technologies to support the adaption needs. In our vision, other more recent technologies should also be mentioned here. 

Our list includes:
  * _Service-orientation_: to support loose coupling between the system's elements
  * _Event processing_: to notify relevant occurrences
  * _Model-driven enginnering_ and _Models@runtime_: to promote reuse and enable _adaptation managers_ to operate in a higher level

Together, these technologies compose technological foundation that is used to build DSOA Platform, our innovative platform that supports the execution of _QoS-aware Service-Based Applications_ (QSBAs).

, which enables the modification of the system's components. As these components are the central elements that compose the system architecture, 

There are lots of basic concepts that should be investigated in order to understand the ideas used in this project. The most relevant ones are listed here:
  1. [Reflection] (http://github.com/dsoa-team/dsoa-platform/wiki/reflection)
  2. Meta-Modeling
    * Structural Meta-Models
      * [Eclipse Modeling Framework] (http://www.eclipse.org/modeling/emf/)
    * Action Languages
      * [Kermeta] (https://github.com/dsoa-team/dsoa-platform/wiki/kermeta)
  3. Language Workbenches (environments to support DSL development integrating abstract syntax, concrete syntax and semantics)
      * [Kermeta Workbench] (http://arxiv.org/pdf/1306.0760.pdf)
  4. DSL Integration
    * [Melange] (https://github.com/dsoa-team/dsoa-platform/wiki/melange)
  5. Component Models
    * [Service Component Models] (http://github.com/dsoa-team/dsoa-platform/wiki/Service-Component-Models)