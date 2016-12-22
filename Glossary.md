[Home] (https://github.com/dsoa-team/dsoa-platform/wiki)

This is a pocket size glossary that intends to centralize the definition of some important terms used in the platform description. It is important to mention that those definitions were essentially collected (and eventually, adapted) from some relevant research references [S-CUBE]. <br>
* A **service-based application (SBA)** is composed by a number of possibly independent services, available in a network, which perform the desired functionalities of the architecture. Such services could be 
provided by third parties, not necessarily by the owner of the service-based application. Note that a 
service-based application shows a profound difference with respect to a component-based application: 
while the owner of the component-based application also owns and controls its components, the owner 
of a service-based application does not own, in general, the component services, nor it can control 
their execution. <br> 
* An **adaptable service-based application** is a service-based application augmented with a run time 
control loop that monitors and modifies itself on the basis of adaptation strategies designed by the 
system integrators. Notice that adaptations can be performed either because monitoring has revealed a 
problem or because the application identifies possible optimizations or because its execution context 
has changed. The context here may be defined by the set of services available to compose the service-
based applications, the parameters and protocols being in place, user preferences, environment 
characteristics (location, time).<br>
* The **adaptation requirements** identify the aspects of the SBA model that are subject to change, and 
what the expected outcome of the adaptation process is. In these regards, we can speak about the 
functional SBA layer affected by the adaptation (i.e., service infrastructure issues, composition, or 
business process model); objective of the adaptation (i.e., certain QoS characteristics, behavioral 
model, user interface); whether only a particular application instance is changed or the whole 
application model, etc.<br>
* The **adaptation strategies or policies** identify the ways to achieve given adaptation 
requirements. Depending on the type of requirements, the adaptation strategy may speak about re-
execution and backtracking, (re-)binding, reconfiguration, (re-)negotiation, re-planning, etc.<br>
* **Monitoring Mechanisms** provide the actual realization of the methods for continuous observing
and detecting relevant Monitoring Events; they identify the “How?” dimension of the monitor-
ing process.<br>
* **Monitoring Events** reify data about relevant happenings related to the application evolution and changes in its environment. These events deﬁne the “What?” dimension of the monitoring process: they are
used to indicate whether the SBA is executed and evolves in a normal mode, whether there are
some deviations or even violations of the desired or expected functionality.<br>
* **Quality-Based Service Description** are quality documents published or exchanged by requesters and providers specifying quality requests and quality offers, respectively. In our platform, we also refer to these documents as non-functional requirement specifications.
* **Quality Dimensions** _(aka **quality attributes, quality parameters, or quality characteristics**)_ are used to express "non-functional" capabilities or requirements of SBAs.
* **QoS Negotiation** means to automatically establish contracts on QoS between service requestors and providers.
* **Adaptation Types** [Villegas et al. 2013]:
  * **Preventive Adaptation** occurs when the dynamic monitoring components notify the adaptation components that something relevant has happened, which could eventually lead to some problematic situation. Based on that information the adaptation mechanism can adapt the system in order to prevent the problem.
  * **Corrective Adaptation** occurs when the monitoring mechanism identifies that the goals are no longer satisfied.
  * **Predictive adaptation** takes advantage of both, historical information to anticipate
risks of goal violation, as well as the identification of plausible symptoms
that provide evidence to necessitate adaptation eventually.
* **Modelos de Referência**:  De acordo com [Bass et al. 2003], um modelo de referência é um padrão para a decomposição de problemas conhecidos em partes distintas, com funcionalidades e fluxos de controle e dados bem definidos. 
* Sistemas open-adaptive e closed-adaptive [Oreizy et al. 1999]: Um sistema é open-adaptive se novos comportamentos e planos de adaptação podem ser introduzidos durante a sua execução. De outro lado, um sistema é dito closed-adaptive se ele é auto-contido e não está apto a suportar a adição de novos comportamentos, ou seja, eventuais capacidades adaptativas já estão embutidas e não é possível a adição de novos planos de adaptação, nem a modificação direta dos planos existentes.
# References
* [Bass et al. 2003] (https://books.google.com.br/books/about/Software_Architecture_in_Practice.html?id=mdiIu8Kk1WMC&redir_esc=y "Bass, L., Clements, P., Kazman, R.: Software Architecture in Practice. Second edn. Addison-Wesley, Reading, Mass (2003)")
* [Oreizy et al. 1999](http://www.ics.uci.edu/~peymano/papers/ieee-is99.pdf)
* [Villegas et al. 2013] (https://hal.inria.fr/hal-00713315 "DYNAMICO: A Reference Model for Governing Control Objectives and Context Relevance in Self-Adaptive Software Systems")