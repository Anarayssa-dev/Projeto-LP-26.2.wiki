# Analisador Estático de Código

O projeto propõe o desenvolvimento de um analisador estático de código com foco em qualidade e segurança. O sistema receberá o código-fonte e realizará sua análise sem executá-lo, utilizando sua estrutura sintática para identificar possíveis problemas relacionados à organização e à qualidade do código, além de situações que possam representar riscos de segurança.

A análise será realizada a partir da estrutura abstrata do código, permitindo verificar aspectos como escopo e utilização de elementos da linguagem. Para isso, serão utilizadas tabelas de símbolos, responsáveis por armazenar e relacionar informações sobre elementos como variáveis e funções e seus respectivos escopos. O analisador também contará com regras destinadas à identificação de padrões relacionados à qualidade e à segurança do código.

Além da identificação de problemas, o projeto pretende utilizar métricas relacionadas à legibilidade (Readability) e à facilidade de escrita e desenvolvimento (Writability), possibilitando gerar informações que auxiliem na avaliação da qualidade do código analisado.

## Por que a linguagem Go?

A linguagem Go foi escolhida para o desenvolvimento do projeto por apresentar características adequadas tanto ao desenvolvimento de ferramentas de análise de código quanto ao domínio de aplicação proposto. Seu usuário característico é o desenvolvedor de software, especialmente em áreas como sistemas, serviços, infraestrutura e ferramentas de desenvolvimento, nas quais são importantes características como simplicidade, eficiência e facilidade de manutenção.

Seu domínio de aplicação também é compatível com a proposta do projeto, uma vez que Go é utilizada no desenvolvimento de sistemas, serviços de rede, aplicações distribuídas, ferramentas de infraestrutura e ferramentas para desenvolvimento de software. Isso torna a própria linguagem um objeto adequado para a construção de um analisador estático.

Além disso, a escolha considera as premissas de projeto da própria linguagem. Go foi projetada buscando uma linguagem relativamente simples, com sintaxe reduzida, foco em legibilidade e manutenção do código, eficiência de execução e suporte à concorrência, evitando complexidades consideradas desnecessárias. Essas características são relevantes para um projeto de análise estática, pois permitem trabalhar com uma estrutura de linguagem bem definida.

Por fim, o projeto considera inicialmente a análise estática de código Go sem sua execução, utilizando sua estrutura sintática para identificar problemas relacionados à organização, escopo, qualidade e segurança do código. Dessa forma, a escolha da linguagem está relacionada tanto às características de projeto de Go quanto à sua adequação ao domínio e aos objetivos do analisador.

