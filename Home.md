# Wiki — Projeto MultiPing

## 1. Introdução

O MultiPing é uma ferramenta de linha de comando desenvolvida em Go, cujo objetivo é realizar operações de ping em múltiplos hosts simultaneamente.

A aplicação utiliza o protocolo ICMP (Internet Control Message Protocol) para verificar a disponibilidade de dispositivos em uma rede, coletando informações sobre as respostas recebidas e apresentando métricas da comunicação.

O projeto busca oferecer uma alternativa prática para o monitoramento de hosts, utilizando programação concorrente para executar diversas operações de rede ao mesmo tempo.

## 2. Objetivos do projeto

- Realizar operações de ping em múltiplos endereços IP.
- Permitir a entrada de endereços IP e nomes de domínio.
- Implementar resolução de DNS.
- Utilizar concorrência para otimizar a execução das consultas.
- Coletar e apresentar métricas das operações.
- Garantir o encerramento seguro da aplicação.
- Aplicar testes unitários para validar os principais módulos.

## 3. Por que a linguagem Go?

A linguagem Go foi escolhida por apresentar características adequadas ao desenvolvimento de ferramentas de rede e aplicações concorrentes.

Entre seus principais benefícios estão:

- **Concorrência:** suporte a goroutines e channels, permitindo executar operações de ping em vários hosts simultaneamente.
- **Eficiência:** bom desempenho e baixo consumo de recursos.
- **Simplicidade:** sintaxe reduzida e código de fácil leitura e manutenção.
- **Bibliotecas:** recursos da biblioteca padrão para trabalhar com redes, endereços IP, sinais do sistema operacional e manipulação de dados.

Essas características tornam Go uma escolha adequada para o desenvolvimento do MultiPing, especialmente pela necessidade de realizar diversas operações de rede simultaneamente.

## 4. Arquitetura e funcionamento do sistema

O sistema é dividido em módulos com responsabilidades específicas, facilitando a organização, manutenção e integração do código.

De maneira geral, o funcionamento ocorre nas seguintes etapas:

1. **Entrada de dados:** o usuário informa os hosts que deseja consultar por meio da interface de linha de comando.
2. **Processamento dos argumentos:** a aplicação interpreta as opções e parâmetros informados.
3. **Resolução de DNS:** quando necessário, os nomes de domínio são convertidos em endereços IP.
4. **Execução dos pings:** as operações ICMP são realizadas concorrentemente.
5. **Coleta de resultados:** as respostas são encaminhadas para um canal centralizador.
6. **Consolidação das métricas:** os resultados são utilizados para gerar informações sobre a execução.
7. **Encerramento:** a aplicação finaliza suas operações de maneira coordenada e apresenta o relatório final.

### 4.1. Paralelismo e concorrência

A concorrência é um dos principais elementos do projeto. Ela permite que diferentes hosts sejam consultados simultaneamente, sem que a aplicação precise aguardar a conclusão de cada operação individualmente.

Para isso, são utilizados:

- **Goroutines:** executam as operações de ping de maneira concorrente.
- **Channels:** permitem transmitir os resultados entre as goroutines e o componente responsável por consolidar as informações.
- **Sync.WaitGroup:** auxilia na sincronização, permitindo aguardar a conclusão das operações.

Essa organização permite aproveitar os recursos de concorrência oferecidos pela linguagem Go.

## 5. Desenvolvimento e implementação por integrante

### 5.1. Integrante 1 — CLI, flags e resolução de DNS

Essa etapa da implementação consiste em desenvolver a interface entre o usuário e o programa. Por meio da chamada pelo terminal, o usuário deve fornecer os IPs ou domínios para os quais a aplicação deverá ser executada.

Além dos alvos, o usuário poderá fornecer as seguintes flags com seus respectivos parâmetros:

- `[-f arquivo.txt]`: Executa o programa com uma lista de IPs ou domínios, informados linha a linha em um arquivo de texto localizado no diretório principal a partir do qual o programa é executado.
- `[-t int]`: Define o tempo de timeout dos pacotes enviados, em milissegundos (padrão de 4000 milissegundos).
- `[-i int]`: Define o intervalo de tempo entre o envio dos pacotes, em milissegundos (padrão de 1000 milissegundos).
- `[-c int]`: Define a quantidade de pacotes que serão enviados para cada IP (padrão de 4 pacotes).

Após a captura das flags, é realizada a validação dos argumentos fornecidos, verificando se os valores numéricos são positivos e respeitam os limites estabelecidos (até 60000 milissegundos para a flag `-i` e até 5000 milissegundos para a flag `-t`). No caso da flag `-f`, também é verificado se o arquivo informado é válido e existe.

Após a validação das flags, os alvos informados como domínios são resolvidos por meio da função `net.LookupIP`, da biblioteca padrão `net` do Go. Essa função realiza a consulta DNS para obter os endereços IP associados ao domínio, contemplando tanto IPv4 quanto IPv6.

Por fim, após a conclusão desse processo, a aplicação utiliza a função da engine responsável pela execução do ping para realizar os testes com todos os alvos determinados pelo usuário.

### 5.2. Integrante 2 — Core do ICMP

*Espaço reservado para descrição da implementação.*

### 5.3. Integrante 3 — Gerenciamento dos sockets

*Espaço reservado para descrição da implementação.*

### 5.4. Integrante 4 — Simulação, testes e encerramento seguro

Esta etapa envolveu a criação de testes unitários para verificar o funcionamento dos módulos de ICMP e resolução de DNS.

No módulo ICMP, foram desenvolvidos testes para verificar a interpretação de mensagens, a validação de pacotes e o tratamento de entradas inválidas. Também foram considerados cenários envolvendo mensagens Echo Request e Echo Reply.

No módulo de DNS, foram implementados testes para verificar a resolução de nomes de domínio e o tratamento de diferentes tipos de endereços IP, incluindo IPv4 e IPv6. Também foram considerados cenários de domínios inválidos e entradas incorretas.

Além disso, foi desenvolvida a funcionalidade de encerramento seguro da aplicação (*Graceful Shutdown*).

Essa funcionalidade utiliza o pacote `os/signal` para capturar o sinal SIGINT, normalmente acionado quando o usuário pressiona Ctrl+C.

Ao receber esse sinal, a aplicação utiliza `context.Context` para solicitar o cancelamento das operações em andamento. O objetivo é permitir que as goroutines sejam encerradas de maneira coordenada, evitando interrupções abruptas.

Após o encerramento das operações, os resultados acumulados são utilizados para apresentar um relatório final de métricas.

## 6. Comunicação ICMP e gerenciamento de sockets

O projeto utiliza o protocolo ICMP para verificar a disponibilidade dos hosts consultados.

A comunicação envolve o envio de mensagens Echo Request e o recebimento de mensagens Echo Reply, permitindo identificar se um host respondeu à solicitação.

Para evitar a necessidade de executar toda a aplicação com privilégios administrativos, foi utilizada a abordagem de sockets ICMP não privilegiados.

No Linux, essa abordagem exige uma configuração prévia de permissões relacionada ao grupo `ping`. Após essa configuração, os usuários autorizados podem utilizar os sockets ICMP sem executar o programa com `sudo`.

A implementação utiliza `ListenPacket` sem fixar uma porta UDP específica, permitindo trabalhar diretamente com o mecanismo de socket ICMP disponibilizado pelo sistema.

## 7. Testes e validação

A validação do projeto envolve testes unitários e testes de execução real.

Os testes unitários verificam o comportamento individual dos módulos, considerando entradas válidas, inválidas e situações de erro.

Também é importante verificar o comportamento da aplicação durante a execução real, observando:

- Envio e recebimento de mensagens ICMP.
- Resolução de nomes de domínio.
- Execução concorrente das consultas.
- Coleta e consolidação dos resultados.
- Encerramento por meio de Ctrl+C.
- Apresentação do relatório final.

A execução real depende das condições de rede e das permissões configuradas no sistema operacional.

## 8. Como executar o projeto

### 8.1. Requisitos

- Go instalado e configurado.
- Sistema operacional compatível com a implementação de sockets utilizada.
- Conexão de rede para realizar consultas a hosts externos.

### 8.2. Preparação no Linux

Para utilizar sockets ICMP sem privilégios administrativos, é necessário configurar a permissão do grupo `ping` no sistema.

*O comando exato utilizado pela equipe deve ser inserido aqui.*

### 8.3. Execução

Na pasta principal do projeto, execute:

```bash
go run .
```

Além dos IPs e domínios alvos, o usuário pode alterar as seguintes flags:

- `[-f arquivo.txt]`: Fornece um arquivo com alvos a serem testados
- `[-t int]`: Define o tempo de timeout dos pacotes enviados, em milissegundos.
- `[-i int]`: Define o intervalo de tempo entre o envio dos pacotes, em milissegundos.
- `[-c int]`: Define a quantidade de pacotes que serão enviados para cada IP.

### 8.4. Execução dos testes

Para executar os testes unitários:

```bash
go test ./...
```

Para executar os testes com o detector de condições de corrida:

```bash
go test -race ./...
```

## 9. Conclusão

O desenvolvimento do MultiPing permite aplicar conceitos importantes de programação concorrente, comunicação em rede, resolução de DNS e gerenciamento de recursos do sistema operacional.

A divisão em módulos possibilita que diferentes funcionalidades sejam desenvolvidas e testadas de maneira independente, facilitando a integração entre os componentes.

Como resultado, o projeto busca oferecer uma ferramenta capaz de consultar múltiplos hosts simultaneamente, consolidar métricas de comunicação e realizar o encerramento seguro da aplicação.