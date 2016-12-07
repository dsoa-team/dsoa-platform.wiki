[Home](https://github.com/dsoa-team/dsoa-platform/wiki) -> [Basic Concepts](https://github.com/dsoa-team/dsoa-platform/wiki/Basic-Concepts)
# Dimensões e Espaço de Projeto
  O projeto de um sistema auto-adaptativo envolve um conjunto de decisões relacionadas à concepção dos mecanismos de monitoração e adaptação a serem utilizados. Neste contexto, cada decisão corresponde a uma _dimensão_ enquanto que o conjunto das decisões (dimensões), juntamente com as opções possíveis para cada uma, compõem o _espaço de projeto_. Assim, o _espaço de projeto_ funciona como um guia de auto nível que pode ser utilizado na identificação das decisões a serem tomadas durante a concepção dos sistemas e das opções disponíveis. Mais ainda, um _espaço de projeto_ pode ser utilizado para definir um vocabulário comum disponível não só para a descrição e entendimento de um sistema, mas também para permitir a comparação entre sistemas distintos.

  Uma forma intuitiva de imaginar o _espaço de projeto_ é como um espaço Cartesiano no qual as dimensões representam as decisões de projeto, enquanto que os valores possíves destas dimensões representam as opções disponíveis. Tipicamente as dimensões não são independentes, de forma que a tomada de uma decisão em uma dimensão pode restringir as opções possíveis em outra. Na literatura, diferentes trabalhos identificaram e analisaram dimensões relevantes. 

## Dimensões de Modelagem
[Andresson et al. 2009] identificou um conjunto de _dimensões de modelagem_ e as organizou em quatro grupos: 
  * Objetivos do sistema: 
    * Evolução: faz referência à possibilidade dos objetivos evoluirem ao longo do tempo.
    * Flexibilidade: dimensão relacionada à rigidez com a qual os objetivos são expressos.
    * Duração: avalia a relação entre os objetivos e o seu período de validade.
    * Multiplicidade: relacionada à quantidade de objetivos especificados.
    * Dependência: indica a existência ou não de relação entre objetivos.
  * Causas da adaptação:
    * Fonte: indica quem é a causa da adaptação.
    * Tipo: classifica a natureza da adaptação como _funcional_, _não-funcional_ ou _tecnológica_.
    * Frequência: classifica a adaptação como _frequente_ ou _rara_.
    * Antecipação: avalia a possibilidade de se detectar previamente a necessidade da adaptação.
  * Mecanismos de adaptação:
    * Tipo: a adaptação pode ser paramétrica, estrutural ou ambos.
    * Autonomia: avalia a necessidade de intervenção humana.
    * Organização: pode ser _centralizada_ ou _distribuída_.
    * Escopo: _local_ ou _global_ de acordo com o impacto na aplicação.
    * Duração: tempo para a realização da adaptação (_curta_, _média_ ou _longa_).
    * Temporalidade: relacionada à capacidade de garantia de um limite de tempo para a adaptação.
    * Gatilho: indica o motivo da adaptação.
  * Efeitos da adaptação:
    * Criticidade: avalia o impacto da adaptação.
    * Predictabilidade: indica se o resultado da adaptação pode ou não ser previsto.
    * _Overhead_: avalia o impacto da adaptação na qualidade de serviço do sistema.
    * Resiliência: avalia se o sistema consegue continuar operacional mesmo em face de uma adaptação.

Embora as dimensões apontadas por [Andersson 2009] sejam mais úteis do ponto de vista de classificação e avaliação dos sistemas adaptativos já desenvolvidos, uma reflexão acerca das características avaliadas por essas dimensões oferece um insumo relevante para a concepção de um sistema adaptativo, uma vez que permite antecipar decisões que podem ser relevantes posteriormente.

## Espaço de Projeto
Em outro trabalho bastante relevante acerca das dimensões e do conceito de espaço de projeto, [Lemos et al. 2013] identificou um conjunto de dimensões que foram classificadas em cinco categorias:
  * Observação: engloba as decisões concernentes ao proceso de monitoração, incluíndo: _que_ informação deve ser monitorada, _como_ e _quando_ essa informação pode ser obtida, e de que forma ela pode ser _processada_ (e.g. filtrada, agrupada, etc.) para determinar o estado atual do sistema e derivar os indicadores utilizados na avaliação do mesmo. Outra dimensão fundamental diz respeito a _quando_ o mecanismo de adaptação deve ser acionado.
  * Representação: compreende as dimensões relacionadas à identificação e representação, em tempo de execução, dos objetivos de adaptação, do sistema e seus componentes, dos indicadores a serem utilizados na avaliação desse sistema, dos recursos disponíveis e utilizados, da configuração atual das plataformas de suporte, do contexto de execução, etc. Outra dimensão importante corresponde à decisão sobre _como_ e _quando_ essas representações devem ser atualizadas. 
  * Controle: compreende as decisões relacionadas aos mecanismos de adaptação em si. Nesse contexto, uma primeira dimensão compreende a identificação dos mecanismos de adaptação disponíveis (e.g. parâmetros de controle, operações de adaptação composicional/arquitetural, alocação dinâmica de recursos) e a verificação de se esses mecanismos são suficientes para atingir os objetivos de adaptação estabelecidos. Outra dimensão diz respeito às circunstâncias nas quais esses mecanismos devem ser utilizados. Em geral, esses mecanismos são acionados durante a execução de laços de controle. Assim, outra dimensão relevante diz respeito à identificação dos laços de controle que compõem o sistema auto-adaptativo e das possíveis interações entre esses laços. Uma descrição mais elaborada acerca dos laços de controle é apresentada em [Brun et al. 2010] e deu origem aos diferentes [_modelos de referência_](https://github.com/dsoa-team/dsoa-platform/wiki/Reference-Models) utilizados na estruturação dos sistemas auto-adaptativos.  
  * Identificação: um sistema adaptativo assume "diferentes formas" em termos de estrutura e comportamento ao longo do tempo, cada forma é referenciada como uma instância. Uma dimensão importante no projeto de um sistema adaptativo é a identificação das possíveis instâncias que o sistema pode assumir, assim como a identificação das possíveis circunstâncias que devem ser consideradas para que um sistema assuma cada uma. Além disso, deve-se identificar os custos associados ao processo de modificação de instância, o qual também pode ser considerado em tempo de execução durante o processo de tomada de decisão.
  * Adaptação: as dimensões compreendidas nesse grupo correspondem às decisões acerca da escolha dos mecanismos de adaptação a serem utilizados e dos gatilhos considerados na ativação desses mecanismos. Dentre os mecanismos possíveis estão a substituição de componentes ou serviços. Nesse contexto, um gatilho comum é o não atendimento aos níveis de serviço previamente estabelecidos. Decisões acerca de como tratar eventuais falhas no processo de adaptação também são consideradas parte deste grupo. 
  
#References
  * [Andersson et al.2009](http://link.springer.com/chapter/10.1007%2F978-3-642-02161-9_2 "Modeling Dimensions of Self-Adaptive Software Systems")
  * [Brun et al. 2010](http://link.springer.com/chapter/10.1007%2F978-3-642-02161-9_3 "Engineering self-adaptive systems through feedback loops")
  * [Lemos et al. 2013](http://link.springer.com/chapter/10.1007/978-3-642-35813-5_1 "Software Engineering for Self-Adaptive Systems: A Second Research Roadmap")

