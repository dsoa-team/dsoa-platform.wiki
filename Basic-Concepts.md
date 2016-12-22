[Home] (https://github.com/dsoa-team/dsoa-platform/wiki)
Embora os métodos tradicionais da Engenharia de Software tenham historicamente sido focados essencialmente no desenvolvimento de sistemas funcionalmente corretos, o aumento no tamanho e complexidade das aplicações e a necessidade de adaptação aos ambientes cada vez mais dinâmicos têm impulsionado as pesquisas acerca do desenvolvimento dos sistemas auto-adaptativos [Roadmaps 2 e 1]. Tais sistemas têm como característica fundamental a capacidade de alterar sua estrutura e/ou comportamento em resposta às eventuais variações no ambiente ou no próprio sistema [Roadmap 2].
Segundo [Mckinley 2004], diferentes tecnologias contribuem de forma fundamental para compor o arcabouço de mecanismos comumente utilizados na confecção dos sistemas adaptativos. 

Various researchers have been positioning self-adaptation as an architectural problem [[Oreizy 1999](http://www.ics.uci.edu/~peymano/papers/ieee-is99.pdf "An Architecture-Based Approach to Self-Adaptive Software")][[Dowling 2001](http://link.springer.com/chapter/10.1007/3-540-45429-2_6 "The K-Component Architecture Meta-Model for Self-Adaptive Software")][[Kramer 2007](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.104.739&rep=rep1&type=pdf "Self-Managed Systems: an Architectural Challenge")] meaning that adapting an executing system implies in changing its components, what is referred to by Mckinley [[Mckinley2004] (http://ieeexplore.ieee.org/document/1310241/)] as _Compositional Adaptation_. In his paper, Mckinley considers _separation of concerns_, _computational reflection_, _component-based design_, and _middleware_ as core technologies to support the adaption needs. In our vision, contexts such as pervasive and ubiquious computing and ambience intelligence put even more emphasis on the need for more dynamic and loose coupling between system elements and lead us to include other technologies in that list:

  * _Service-orientation_: to support loose coupling between the system's elements
  * _Event processing_: to notify the system about relevant occurrences
  * _Meta-Modeling_ and _Models@runtime_: to promote reuse and enable _adaptation managers_ to operate in a higher abstraction level

Together, these technologies compose the technological foundation that is used in DSOA, our innovative platform that supports the execution of _QoS-aware Service-Based Applications_ (QSBAs). In the sequence, each of those technologies are discussed separately.

  1. [Self-Adaptive Systems](https://github.com/dsoa-team/dsoa-platform/wiki/Adaptive-Systems)
  2. Enabling Technologies
    * [Component Orientation] (http://github.com/dsoa-team/dsoa-platform/wiki/Component-Orientation)
    * [Reflection] (http://github.com/dsoa-team/dsoa-platform/wiki/reflection)
    * [Middleware](https://github.com/dsoa-team/dsoa-platform/wiki/Middleware)
    * [Service Orientation](https://github.com/dsoa-team/dsoa-platform/wiki/Service-Orientation)
    * [Service Component Orientation] (http://github.com/dsoa-team/dsoa-platform/wiki/Service-Component-Models)
    * [Meta-Modeling](https://github.com/dsoa-team/dsoa-platform/wiki/Meta-Modeling)

  3. Engineering Self-Adaptive Systems
    * [Dimensões e Espaço de Projeto](https://github.com/dsoa-team/dsoa-platform/wiki/Modeling-Dimensions-And-Design-Space)
    * [Modelos de Referência ] (https://github.com/dsoa-team/dsoa-platform/wiki/Reference-Models)
    * [Estilos Arquiteturais e Padrões de Projeto] (https://github.com/dsoa-team/dsoa-platform/wiki/Architectural-Styles)
  
No capítulo seguinte apresentaremos diversas plataformas de suporte aos sistemas auto-adaptativos que foram concebidas com base nos conceitos apresentados ao longo deste capítulo. A intenção é apresentar as principais características e avanços estabelecidos com a proposição destas plataformas e contextualizar as inovações propostas pela plataforma DSOA.