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

## Observação:
Como mencionado anteriormente, a plataforma DSOA deve suportar a execução de aplicações baseadas em serviço e cientes de qualidade. 