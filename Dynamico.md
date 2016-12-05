[Related Work](https://github.com/dsoa-team/dsoa-platform/wiki/Related Work)
# Dynamico

Dynamico é um modelo de referência para a engenharia de software adaptativo que ajuda a garantir a coerência entre (i) mecanismos de adaptação com relação a mudanças nos objetivos; e (ii) mecanismos de monitoração com relação a mudanças tanto nos objetivos quanto nos mecanismos de adaptação [Dynamico 2013].

Quando os requisitos de informação de contexto evoluem ao longo do tempo, não somente em função de mudanças no ambiente, mas também como resultado de uma evolução no sistema adaptativo e seus requisitos, a infraestrutura de monitoração também deve ser capaz de evoluir dinamicamente, ou seja, deve ela própria ser auto-adaptativa. Visando estruturar os conhecimentos necessários para elaboração de sistemas com tais características, Villegas et. al propõe DYNAMICO (Dynamic Adaptive, Monitoring and Control Objectives Model), um [modelo de referência](https://github.com/dsoa-team/dsoa-platform/wiki/glossario) organizado através de três laços de controle:
  - Laço de Controle de Objetivos (CO-FL: _Control Objective Feedback Loop_): responsável por gerenciar os objetivos que guiam a adaptação do sistema e os requisitos de monitoração que são necessários para garantir que esses objetivos possam ser atingidos
  - Laço de Controle de Adaptação (A-FL: _Adaptive Feedback Loop_): responsável por gerir o comportamento adaptativo do sistema de acordo com os objetivos de controle e com os resultados da monitoração.
  - Laço de Controle de Monitoração (M-FL: _Monitoring Feedback Loop_): responsável por gerir a informação contextual sendo monitorada de forma a garantir que o laço de controle de adaptação receba as informações necessárias

Esse laços são representados na figura abaixo extraída diretamente do paper. Assim, Dynamico promove a separação de preocupações e destaca a importância de se abordar todas essas dimensões no projeto de um sistema adaptativo.

![Dynamico](https://github.com/dsoa-team/Thesis/blob/master/Dynamico.png)

Além de definir os três laços de controle, DYNAMICO define os elementos e funcionalidades que são necessários para implementar cada um deles. Essa definição é realizada a partir da fusão do laço clássico de controle com o modelo MAPE-K proposto pela IBM. 

## References
1. [Villegas 2013] (http://link.springer.com/chapter/10.1007/978-3-642-35813-5_11 "DYNAMICO: A Reference Model for Governing Control Objectives and Context Relevance in Self-Adaptive Software Systems")
