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

- Concorrência: suporte a goroutines e channels, permitindo executar operações de ping em vários hosts simultaneamente.
- Eficiência: bom desempenho e baixo consumo de recursos.
- Simplicidade: sintaxe reduzida e código de fácil leitura e manutenção.
- Bibliotecas: recursos da biblioteca padrão para trabalhar com redes, endereços IP, sinais do sistema operacional e manipulação de dados.

Essas características tornam Go uma escolha adequada para o desenvolvimento do MultiPing, especialmente pela necessidade de realizar diversas operações de rede simultaneamente.

## 4. Arquitetura e funcionamento do sistema

O sistema é dividido em módulos com responsabilidades específicas, facilitando a organização, manutenção e integração do código.

De maneira geral, o funcionamento ocorre nas seguintes etapas:

- Entrada de dados: o usuário informa os hosts que deseja consultar por meio da interface de linha de comando.
- Processamento dos argumentos: a aplicação interpreta as opções e parâmetros informados.
- Resolução de DNS: quando necessário, os nomes de domínio são convertidos em endereços IP.
- Execução dos pings: as operações ICMP são realizadas concorrentemente.
- Coleta de resultados: as respostas são encaminhadas para um canal centralizador.
- Consolidação das métricas: os resultados são utilizados para gerar informações sobre a execução.
- Encerramento: a aplicação finaliza suas operações de maneira coordenada e apresenta o relatório final.

### 4.1. Paralelismo e concorrência

A concorrência é um dos principais elementos do projeto. Ela permite que diferentes hosts sejam consultados simultaneamente, sem que a aplicação precise aguardar a conclusão de cada operação individualmente.

Para isso, são utilizados:

- Goroutines: executam as operações de ping de maneira concorrente.
- Channels: permitem transmitir os resultados entre as goroutines e o componente responsável por consolidar as informações.
- Sync.WaitGroup: auxilia na sincronização, permitindo aguardar a conclusão das operações.

Essa organização permite aproveitar os recursos de concorrência oferecidos pela linguagem Go.

## 5. Desenvolvimento e implementação por integrante

### 5.1. Integrante 1 — CLI, flags e resolução de DNS

Essa etapa da implementação consiste em desenvolver a interface entre o usuário e o programa. Por meio da chamada pelo terminal, o usuário deve fornecer os IPs ou domínios para os quais a aplicação deverá ser executada.

Além dos alvos, o usuário poderá fornecer as seguintes flags com seus respectivos parâmetros:

[-f arquivo.txt]: Executa o programa com uma lista de IPs ou domínios, informados linha a linha em um arquivo de texto localizado no diretório principal a partir do qual o programa é executado.

[-t int]: Define o tempo de timeout dos pacotes enviados, em milissegundos (padrão de 4000 milissegundos).

[-i int]: Define o intervalo de tempo entre o envio dos pacotes, em milissegundos (padrão de 1000 milissegundos).

[-c int]: Define a quantidade de pacotes que serão enviados para cada IP (padrão de 4 pacotes).

Após a captura das flags, é realizada a validação dos argumentos fornecidos, verificando se os valores numéricos são positivos e respeitam os limites estabelecidos (até 60000 milissegundos para a flag -i e até 5000 milissegundos para a flag -t). No caso da flag -f, também é verificado se o arquivo informado é válido e existe.

Após a validação das flags, os alvos informados como domínios são resolvidos por meio da função net.LookupIP, da biblioteca padrão net do Go. Essa função realiza a consulta DNS para obter os endereços IP associados ao domínio, contemplando tanto IPv4 quanto IPv6.

Por fim, após a conclusão desse processo, a aplicação utiliza a função da engine responsável pela execução do ping para realizar os testes com todos os alvos determinados pelo usuário.

### 5.2. Integrante 2 — Core do ICMP (`pkg/icmp`)

Responsável por toda a camada de rede em baixo nível do projeto, implementando manualmente a construção, serialização, validação e transmissão de datagramas **ICMPv4** (*Internet Control Message Protocol*). Em vez de encapsular o utilitário nativo do sistema operacional por meio de chamadas de processo (`os/exec`), o módulo constrói os pacotes diretamente em memória e utiliza sockets da pilha de rede do kernel, garantindo controle total sobre cabeçalhos, identificadores, números de sequência e tempo de resposta.

A implementação foi dividida em três responsabilidades principais:

#### 1. Modelagem do Protocolo e Cálculo de Checksum (`pkg/icmp/icmp.go`)
* **Estrutura Binária do Cabeçalho:** Define as constantes de controle do protocolo (`EchoRequest = 8` para requisição e `EchoReply = 0` para resposta) e a estrutura do pacote ICMP contendo os campos obrigatórios de 8 bytes: `Type` (1 byte), `Code` (1 byte), `Checksum` (2 bytes), `ID` (2 bytes) e `Sequence` (2 bytes), seguidos pelo campo variável de dados (`Payload`).
* **Algoritmo de Checksum (RFC 1071):** Implementa o cálculo de verificação de integridade de 16 bits em complemento de 1. O algoritmo percorre o pacote somando palavras de 16 bits em ordem de rede (*Big Endian*), trata corretamente payloads com quantidade ímpar de bytes (adicionando preenchimento nulo à direita durante o cálculo), dobra os bits de *carry* excedentes de volta aos 16 bits inferiores e aplica a inversão bit a bit (`^uint16(sum)`), assegurando que qualquer alteração nos dados em trânsito seja detectada.

#### 2. Serialização e Validação de Respostas (`pkg/icmp/echo.go`)
* **Serialização (`Marshal`):** Converte a estrutura em Go para um *slice* de bytes pronto para transmissão na rede utilizando codificação `binary.BigEndian`. Durante o processo, o campo `Checksum` é inicialmente zerado, o pacote completo é montado e o valor calculado é gravado nos bytes de índice `2` e `3` do cabeçalho.
* **Parsing e Verificação (`ParseMessage`):** Interpreta os bytes brutos recebidos pela interface de rede após o envio de um *Echo Request*. A função executa uma cadeia de validações antes de aceitar o pacote como válido:
  1. Verifica se o buffer recebido possui pelo menos o tamanho mínimo de 8 bytes do cabeçalho ICMP;
  2. Confirma se o campo `Type` corresponde a um `EchoReply` (`0`), descartando mensagens de controle de outro tipo (como *Destination Unreachable* ou *Time Exceeded*);
  3. Recalcula o *checksum* sobre a mensagem recebida para garantir que o pacote não sofreu corrupção durante o transporte.

#### 3. Gerenciamento de Socket ICMP Não-Privilegiado (`pkg/icmp/udp4.go`)
* **Sockets `udp4` em Espaço de Usuário:** Encapsula a abertura e a configuração da conexão de rede por meio de `icmp.ListenPacket("udp4", "0.0.0.0")`. No Linux, essa abordagem utiliza sockets datagrama ICMP gerenciados pelo kernel (`net.ipv4.ping_group_range`), permitindo que usuários comuns executem a ferramenta sem necessidade de permissões de `root` ou configuração prévia de *capabilities* (`CAP_NET_RAW`), ao mesmo tempo em que isola o tráfego de cada instância.
* **Resolução de Destino:** Fornece a camada de abstração para conectar os pacotes ICMP aos endereços IPv4 validados pelo motor de execução, retornando erros descritivos caso o destino seja inválido ou inacessível.

#### 4. Cobertura de Testes Unitários (`pkg/icmp/icmp_test.go`, `packet_test.go`, `udp4_test.go`)
* Suíte composta por **10 testes unitários** que validam o ciclo completo de vida do pacote (*round-trip* entre `Marshal` e `ParseMessage`), verificam o cálculo de *checksum* com payloads de comprimento par e ímpar, testam a rejeição de buffers truncados, tipos inválidos e *checksums* adulterados, além de validar a abertura de sockets `udp4` e o tratamento de falhas de endereço.

### 5.3. Integrante 3 — Gerenciamento dos sockets

Nessa parte do projeto, a implementação tem como objetivo desenvolver um ponto de conexão para comunicação entre as redes, concentrando as funções: 
1. Implementar a abertura de socket ICMP não-privilegiado via "udp" para endereços ipv4 e ipv6 e  validar a abertura de socket sem permissão de sudo. 
2. Criar o fluxo de envio e recepção de pacotes ICMP para um único host, implementando medição precisa de latência (RTT) e cancelamento não-bloqueante via contexto com timeout.
3. Implementar o paralelismo real do projeto disparando goroutines simultâneas por host e centralizando os resultados em tempo real através de um canal sem ocorrência de Data Races.

O primeiro passo foi estabelecer um ponto de conexão que viabilizar-se enviar pacotes ICMP do tipo `Echo Resquest` sem a necessidade de privilégio do administrador, ou seja, que rodasse cada requisição de multi-ping sem o comando `sudo` em ambientes linux, além de não precisar estabelecer uma conexão persistente na camada de transporte, via "udp", com o _serviço de sem conexão e sem confirmação_.

No código implementado em `./pkg/icmp/udp4.go`, a função `SocketICMP4(addr string)` recebe como parâmetro um endereço host para abrir o socket, ele funcionará como papel de um "servidor" local, o enderenço enviado é "0.0.0.0" . O pacote `"golang.org/x/net/icmp"` é externo, em [pkg icmp](https://pkg.go.dev/golang.org/x/net/icmp), armazenamos em `xicmp` para que ao chamar uma função dentro desse pacote não crie ambiguidades com o pacote interno `icmp `implementado pela equipe. 

Ao estabelecer uma conexão sem-persistência, na função `PingSingleHost` prepara a mensagem para envio, `Echo Resquest`, utilizando as funções do pacote interno do projeto. Quando a mensagem retorna, tipo `Echo Reply`, a funcção faz um parsing e retorna o resultado do ping com a struct de `Target`, `RTT`, `Success: true`, `Timestamp`. O arquivo principal estar em `./pkg/engine/engine.go`.

Com as funções de socket e ping implementadas, o fluxo para desenvolver o multi-ping se concentra em montar a goroutines que armazenam em channels e não tenha a concorrência de data races. Para o multi-ping, um arquivo separado foi implementado em `pkg/engine/multiping.go`. 


### 5.4. Integrante 4 — Simulação, testes e encerramento seguro

Esta etapa envolveu a criação de testes unitários para verificar o funcionamento dos módulos de ICMP e resolução de DNS.

No módulo ICMP, foram desenvolvidos testes para verificar a interpretação de mensagens, a validação de pacotes e o tratamento de entradas inválidas. Também foram considerados cenários envolvendo mensagens Echo Request e Echo Reply.

No módulo de DNS, foram implementados testes para verificar a resolução de nomes de domínio e o tratamento de diferentes tipos de endereços IP, incluindo IPv4 e IPv6. Também foram considerados cenários de domínios inválidos e entradas incorretas.

Os arquivos de testes estão organizados junto aos respectivos módulos da aplicação:

- `pkg/icmp/icmp_test.go`: testes relacionados à interpretação e validação de mensagens ICMP.
- `pkg/icmp/packet_test.go`: testes relacionados à construção e validação de pacotes ICMP.
- `pkg/cli/dns_test.go`: testes relacionados à resolução de DNS e validação dos alvos.

Além dos testes unitários, foi desenvolvida a funcionalidade de encerramento seguro da aplicação (*Graceful Shutdown*).

Essa funcionalidade utiliza o pacote `os/signal` para capturar o sinal SIGINT, normalmente acionado quando o usuário pressiona Ctrl+C.

Ao receber esse sinal, a aplicação utiliza `context.Context` para solicitar o cancelamento das operações em andamento. O objetivo é permitir que as goroutines sejam encerradas de maneira coordenada, evitando interrupções abruptas.

Após o encerramento das operações, os resultados acumulados são utilizados para apresentar um relatório final de métricas.

A validação da implementação envolve a execução dos testes unitários e do detector de condições de corrida, além da verificação do comportamento da aplicação durante sua execução real, incluindo o envio e recebimento de mensagens ICMP e o encerramento por Ctrl+C.

Os comandos utilizados para executar os testes estão apresentados na seção 6.4.

## 6. Como executar o projeto

### 6.1. Requisitos

- Go instalado e configurado.
- Sistema operacional compatível com a implementação de sockets utilizada.
- Conexão de rede para realizar consultas a hosts externos.

### 6.2. Preparação no Linux

Para utilizar sockets ICMP sem privilégios administrativos, é necessário configurar a permissão do grupo ping no sistema.
- Para liberar o grupo para usar sem o root:
```bash
sudo sysctl -w net.ipv4.ping_group_range="0 2147483647"
sysctl net.ipv4.ping_group_range
```
- Teste com o comando:
```bash 
go run -race ./pkg/cli 127.0.0.1 8.8.8.8
```

### 6.3. Execução

Na pasta principal do projeto, execute:

```bash
go run .
```

Além dos IPs e domínios alvos, o usuário pode alterar as seguintes flags:

[-f arquivo.txt]: Fornece um arquivo com alvos a serem testados.

[-t int]: Define o tempo de timeout dos pacotes enviados, em milissegundos.

[-i int]: Define o intervalo de tempo entre o envio dos pacotes, em milissegundos.

[-c int]: Define a quantidade de pacotes que serão enviados para cada IP.

### 6.4. Execução dos testes

Para executar os testes unitários:

```bash
go test ./...
```

Para executar os testes com o detector de condições de corrida:

```bash
go test -race ./...
```

## 7. Conclusão

O desenvolvimento do MultiPing permite aplicar conceitos importantes de programação concorrente, comunicação em rede, resolução de DNS e gerenciamento de recursos do sistema operacional.

A divisão em módulos possibilita que diferentes funcionalidades sejam desenvolvidas e testadas de maneira independente, facilitando a integração entre os componentes.

Como resultado, o projeto busca oferecer uma ferramenta capaz de consultar múltiplos hosts simultaneamente, consolidar métricas de comunicação e realizar o encerramento seguro da aplicação.