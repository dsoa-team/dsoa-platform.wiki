[Home](https://github.com/dsoa-team/dsoa-platform/wiki)

Este capítulo tem como objetivo apresentar o conceito de sistemas auto-adaptativos e analisar estes sistemas sob diferentes aspectos com o intuito de oferecer uma base conceitual necessária ao entendimento da presente tese e dos avanços que ela apresenta com relação ao estado da arte. O capítulo se inicia com uma breve história da adaptação.

# Uma breve história da adaptação
  A necessidade de adaptação é inerente à natureza das aplicações, uma vez que estas são desenvolvidas para suportar um conjunto de requisitos, os quais podem ser modificados ao longo do tempo. Além disso, as aplicações executam em ambientes abertos [Baresi 2006], os quais estão sujeitos a constantes modificações. Atualmente, o processo de adaptação de uma aplicação pode ser realizado, utilizando diferentes técnicas e ferramentas, em diferentes fases dentro do ciclo de vida dessa aplicação, incluíndo desde o tempo desenvolvimento até o tempo de execução, passando também pela instalação. Mas, obviamente as coisas não foram sempre assim... Com o intuito de apresentar como as diferentes técnicas de adaptação evoluiram, de forma que possamos entender as técnicas utilizadas atualmente, apresentamos um breve resumo da história da adaptação.

## Ocultação de informação
  Uma contribuição fundamental para tornar os sistemas mais propícios à adaptação foi dada no início da década de 1970 por David Parnas [Parnas 1972]. O autor avaliou os critérios usados à época na decomposição dos sistemas em módulos e concluiu que o critério fundamental de particionamento deveria ser a ocultação de informação. A modularização deveria ser realizada de forma que cada módulo do sistema tivesse conhecimento acerca de uma decisão de projeto, a qual seria escondida dos demais módulos através de sua interface, que deveria revelar o mínimo possível sobre o seu funcionamento interno, ou seja, sua implementação. Assim, se uma decisão de projeto precisasse ser alterada, mas não alterasse a interface do módulo correspondente, não haveria impacto nos demais módulos do sistema. Claro que, à época, a adaptação era tratada através de um novo ciclo de desenvolvimento.

## Programming in the large
  Outra contribuíção importante foi proposta por DeRemer e Kron em 1976. Em seu paper [DeRemer 1976], os autores apresentaram um problema fundamental relacionado ao desevolvimento de sistemas. Embora as técnicas de programação estruturada [Dijkstra 1972] simplificassem o desenvolvimento uma vez que propunham o particionamento dos sistemas em unidades menores e mais coesas, a visão integral do sistema e de sua arquitetura era perdida. Desta forma, o aumento na complexidade dos sistemas limitava severamente a capacidade dos desenvolvedores de conseguir compreender um sistema como um todo. 

  Assim, [DeRemer 1976] propões a ideia pioneira de se definir linguagens de interconexão de módulos (MILs), as quais seriam diferentes (uma vez que tratam de uma preocupação diferente) das linguagens de uso geral, utilizadas para o desenvolvimento de módulos individuais. Neste contexto, o desenvolvimento das aplicações seria realizado em duas etapas. A primeira corresponderia ao desenvolvimento dos módulos individuais, enquanto que a segunda corresponderia à criação da aplicação através da conexão de seus módulos especificada em uma linguagem de interconexão de módulos. Para que esses módulos pudessem ser corretamente conectados, cada módulo deveria declarar os recursos (e.g. tipos de dados, funções, etc.) requeridos e providos por ele. Surgia assim o conceito de _Programming in the Large_. 

## Linguagens de descrição arquitetural
  Essas ideias impulsionaram as pesquisas focadas na arquitetura do software, que correspondia à uma visão abstrata das aplicações focada em seus "componentes" e nas conexões entre eles. A evolução dessa ideia veio através da proposição do conceito das linguagens de descrição arquitetural (ADLs), nas quais os elementos arquiteturalmente relevantes eram expostos e poderiam ser utilizados na montagem das aplicações, ou seja, na programação "in the large". Assim, as ADLs eram linguagens que permitiam a descrição da estrutura de alto nível dos sistemas em termos de seus componentes e das conexões entre eles. As ADLs foram fortemente influenciadas pelas linguagens de interconexão de módulos.

  Uma importante limitação concernente ao uso das ADLs propostas até então era a natureza estática das aplicações construidas a partir dessas linguagens. De fato, uma especificação em ADL quando utilizada na montagem de um sistema dava origem a um sistema estruturado em termos de um conjunto fixo de instâncias de componentes interconectadas [Magee 1996].

## Reconfiguração Dinâmica e Sistemas Adaptativos
  A necessidade inerente de mudanças e os possíveis impactos decorrentes da necessidade de interrupções motivaram as pesquisas acerca dos sistemas adaptativos, os quais são capazes de suportar reconfiguração dinâmica, ou seja, em tempo de execução. Trabalhos pioneiros [Oreizy 1996][Magee 1996] posicionaram a reconfiguração dinâmica como um problema iminentemente arquitetural, e propuseram a adoção de _arquiteturas dinâmicas_. 

  À época, um dos obstáculos para a concepção dos sistemas com arquitetura dinâmica estava nas próprias ADLs, as quais não possuiam elementos que permitissem a expressão de mudanças a serem realizadas em tempo de execução. Em seu estudo acerca das questões envolvidas com a viabilização da adaptação dinâmica, Oreizy [Oreizy 1996] menciona que _para que uma aplicação possa ser reconfigurada dinamicamente, é necessário que a plataforma subjacente suporte operações de modificação de arquitetura incluindo: inclusão, remoção e substituição de componentes; modificação das conexões entre componentes; queries por propriedades de elementos arquiteturais; queries pela configuração atual da aplicação_. Tais operações requerem suporte por parte da plataforma subjacente, a qual deve suportar ainda elementos que permitam o agrupamento dessas operações em conjuntos atômicos. 

  Uma vez que as operações citadas acima não fazem parte das linguagens de descrição arquitetural (ADLs), estas linguagens estão inerentemente limitadas à descrição de arquiteturas estáticas. Assim, Oreizy identificou a necessidade de dois outros tipos de linguagens arquiteturais para viabilizar a concepção das arquiteturas dinâmicas:

  * Linguagem para modificação de arquitetura: Descreve o conjunto de operações que devem ser realizadas para modificar a arquitetura. Em geral, esse tipo de linguagem deve ser operacional.

  * Linguagem de restrição arquitetural: Permite a descrição de restrições que devem ser garantidas, limitando as possibilidades de adaptação. Em geral, esse tipo de linguagem é declarativa.



## Sistemas Auto-Adaptativos
  Em 1997, Laddaga definiu Software Auto-Adaptativo como sendo o software que avalia seu próprio comportamento e modifica este comportamento quando a avaliação indica que ele não está realizando o que o software foi originalmente definido para realizar, ou quando uma melhor funcionalidade ou performance é possível. Pouco depois, Oreizy analisou este problema sob uma ótica arquitetural a partir da qual a avaliação e adaptação do sistema eram focadas numa representação arquitetural explícita. Este foco explícito na arquitetura de software é considerado um dos pilares dos sistemas auto-adaptativos, sendo fundamental para a presente tese de doutorado.

  Embora os métodos tradicionais da Engenharia de Software tenham historicamente sido focados essencialmente no desenvolvimento de sistemas funcionalmente corretos, o aumento no tamanho e complexidade das aplicações e a necessidade de adaptação aos ambientes cada vez mais dinâmicos têm impulsionado as pesquisas acerca do desenvolvimento dos sistemas auto-adaptativos [Roadmaps 2 e 1]. Tais sistemas têm como característica fundamental a capacidade de alterar sua estrutura e/ou comportamento em resposta às eventuais variações no ambiente ou no próprio sistema [Roadmap 2].

# Uma Abordagem Arquitetural
  Various researchers have been positioning self-adaptation as an architectural problem [[Oreizy 1999](http://www.ics.uci.edu/~peymano/papers/ieee-is99.pdf "An Architecture-Based Approach to Self-Adaptive Software")][[Dowling 2001](http://link.springer.com/chapter/10.1007/3-540-45429-2_6 "The K-Component Architecture Meta-Model for Self-Adaptive Software")][[Kramer 2007](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.104.739&rep=rep1&type=pdf "Self-Managed Systems: an Architectural Challenge")] meaning that adapting an executing system implies in changing its components, what is referred to by Mckinley [[Mckinley2004] (http://ieeexplore.ieee.org/document/1310241/)] as _Compositional Adaptation_.

# Adaptação Externa e Laços de Controle

# Suporte Tecnológico
  Segundo [Mckinley 2004], diferentes tecnologias contribuem de forma fundamental para compor o arcabouço de mecanismos comumente utilizados na confecção dos sistemas adaptativos. 
  In his paper, Mckinley considers _separation of concerns_, _computational reflection_, _component-based design_, and _middleware_ as core technologies to support the adaption needs. In our vision, contexts such as pervasive and ubiquious computing and ambience intelligence put even more emphasis on the need for more dynamic and loose coupling between system elements and lead us to include other technologies in that list:
  * _Service-orientation_: to support loose coupling between the system's elements
  * _Event processing_: to notify the system about relevant occurrences
  * _Meta-Modeling_ and _Models@runtime_: to promote reuse and enable _adaptation managers_ to operate in a higher abstraction level
  Together, these technologies compose the technological foundation that is used in DSOA, our innovative platform that supports the execution of _QoS-aware Service-Based Applications_ (QSBAs). In the sequence, each of those technologies are discussed separately.
  * [Component Orientation](http://github.com/dsoa-team/dsoa-platform/wiki/Component-Orientation)
  * [Reflection](http://github.com/dsoa-team/dsoa-platform/wiki/reflection)
  * [Middleware](https://github.com/dsoa-team/dsoa-platform/wiki/Middleware)
  * [Service Orientation](https://github.com/dsoa-team/dsoa-platform/wiki/Service-Orientation)
  * [Service Component Orientation](http://github.com/dsoa-team/dsoa-platform/wiki/Service-Component-Models)
  * [Meta-Modeling](https://github.com/dsoa-team/dsoa-platform/wiki/Meta-Modeling)

# Engenharia dos Sistemas Auto-Adaptativos:
  * [Dimensões e Espaço de Projeto](https://github.com/dsoa-team/dsoa-platform/wiki/Modeling-Dimensions-And-Design-Space)
  * [Modelos de Referência](https://github.com/dsoa-team/dsoa-platform/wiki/Reference-Models)
  * [Estilos Arquiteturais e Padrões de Projeto](https://github.com/dsoa-team/dsoa-platform/wiki/Architectural-Styles)

# Sintese
  Em suma...
  No capítulo seguinte apresentaremos diversas plataformas de suporte aos sistemas auto-adaptativos que foram concebidas com base nos conceitos apresentados ao longo deste capítulo. A intenção é apresentar as principais características e avanços estabelecidos com a proposição destas plataformas e contextualizar as inovações propostas pela plataforma DSOA.

# References
* [DeRemer 1976] Programming-in-the-large versus Programming-in-the-small
* [Dijkstra 1972] Notes on structured programming
* [Magee 1996] Dynamic Structure in Software Architectures
* [Oreizy 1996] Issues in the runtime modifications of software architectures
* [Laddaga 1997] Self Adaptive Software: A Position Paper 