[Home](https://github.com/dsoa-team/dsoa-platform/wiki) 

# Motivação
No mundo atual, há uma necessidade crescente por aplicações capazes de executar e
interagir com ambientes cada vez mais dinâmicos formados por dispositivos "inteligentes",
compondo um cenário referenciado muitas vezes como Internet das Coisas (IoT). A natureza
inerentemente dinâmica e distribuída destes ambientes enfatiza a demanda por aplicações capazes
de se adaptar em função de diversos fatores, tais como a disponibilidade ou indisponibilidade de
serviços ou as variações em termos dos níveis de qualidade dos serviços consumidos.

Diante deste contexto, a plataforma DSOA foi concebida com o propósito fornecer
suporte ao desenvolvimento e execução de aplicações auto-adaptativas baseadas em serviço
e cientes de qualidade, QSBAs. As QSBAs são composições dinâmicas de serviços capazes
de se adaptar em função da qualidade dos serviços providos ou requeridos. Em geral, o desenvolvimento
de aplicações auto-adaptativas é uma atividade complexa e requer um vasto
conhecimento envolvendo técnicas de modelagem e reflexão, paradigmas de desenvolvimento,
padrões arquiteturais e de projeto.

# Refletindo sobre o Espaço de Projeto
O conceito de espaço de projeto e as várias dimensões correspondentes foram fundamentais na concepção da plataforma DSOA uma vez que auxiliaram a identificação das várias decisões a serem tomadas e a definir o escopo da solução proposta. No restante dessa seção utilizaremos os grupos de dimensões propostos por [] como referência para apresentar as decisões correspondentes adotadas no projeto.

# O Laço de Controle da Plataforma DSOA
A plataforma DSOA possui um conjunto de sensores que são responsáveis por fornecer os dados necessários para a construção de modelos representando a própria plataforma, as aplicações em execução e o ambiente externo.

## Monitoração
  A atividade de monitoração dentro de um laço de controle é realizada a partir da coleta de dados referentes a uma aplicação gerenciada e ao seu ambiente a partir de um conjunto de sensores disponíveis. Neste contexto, uma questão importante é estabelecer como informação de alto nível pode ser obtida a partir dos dados de baixo nível coletados dos sensores. 

Esse é um ponto essencial, uma vez que os requisitos de um sistema devem ser especificados em alto nível, e, para que possam ser monitorados, é necessário que os dados de baixo nível coletados possam ser transformados em um formato compatível. Desta forma, a função da monitoração vai além da coleta dos dados crus disponibilizados pelos sensores. É necessário que os componentes responsáveis pela monitoração sejam capazes de processar esses dados, realizando operações tais como filtragens, agregação, e transformação, de forma a derivar indicadores que sejam mais abstratos e próximos do domínio correspondente. Uma consequência desta abordagem é que a fronteira entre monitoração e análise se torna menos clara.

## Observação:
Como mencionado anteriormente, a plataforma DSOA deve suportar a execução de aplicações baseadas em serviço e cientes de qualidade. 