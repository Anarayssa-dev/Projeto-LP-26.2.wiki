# CLI com flags personalizadas e resolução de DNS

......



# Core do ICMP


......

# Integrante 3 - Gerenciamento de sockets e construções intermediaria do multi-ping

Nessa parte do projeto, os sockets, que são um ponto de conexão para comunicação entre as redes (servidor-cliente), concentra as principais funções do funcionamento geral, como a abertura do socket via usando o ICMP real e não-privilegiado, função que envia o ping, e criação da arquitetura de correncia do multi-ping. Antes de iniciar cada etapa, as seguintes issues foram definidas: 

| Issue| Task | Implementação |
| -- | --- | --- |
|[[#24] Sockets UDP e Definição da Struct de Resultado ](https://github.com/Anarayssa-dev/Projeto-LP-26.2/issues/24) | Estruturar o contrato de dados que circulará nos canais de concorrência e abrir conexões de socket. Implementar a abertura de socket ICMP não-privilegiado via "udp" para endereços ipv4 e ipv6 e  validar a abertura de socket sem permissão de sudo. | Arquivo principal:`./pkg/icmp/udp4.go` <br/> Arquivo de teste:`./pkg/icmp/udp4_test.go` |
| [[#29] Lógica de Ping Individual e Controladores de Timeout Integrante](https://github.com/Anarayssa-dev/Projeto-LP-26.2/issues/29) | Criar o fluxo de envio e recepção de pacotes ICMP para um único host, implementando medição precisa de latência (RTT) e cancelamento não-bloqueante via contexto com timeout. | -- |
|[[#35] Arquitetura de Concorrência do Multi-Ping](https://github.com/Anarayssa-dev/Projeto-LP-26.2/issues/35) | Implementar o paralelismo real do projeto disparando goroutines simultâneas por host e centralizando os resultados em tempo real através de um canal sem ocorrência de Data Races. | -- |

## Trabalhando com abertura do socket

O primeiro passo foi estabelecer um ponto de conexão que viabilizar-se enviar pacotes ICMP do tipo `Echo Resquest` sem a necessidade de privilégio do administrador, ou seja, que rodasse cada requisição de multi-ping sem o comando `sudo` em ambientes linux, além de não precisar estabelecer uma conexão persistente na camada de transporte, via "udp", com o _serviço de sem conexão e sem confirmação_.

No código implementado em `./pkg/icmp/udp4.go`, a função `SocketICMP4(addr string)` recebe como parâmetro um endereço já resolvido. O pacote `"golang.org/x/net/icmp"` é do próprio go, em [pkg icmp](https://pkg.go.dev/golang.org/x/net/icmp), armazenamos em `xicmp` para que ao chamar uma função dentro desse pacote não crie ambiguidades com o pacote interno `icmp `implementado pela equipe. 
<details>
<summary> Código implementado em ./pkg/icmp/udp4.go </summary>

```go
package icmp

import	xicmp "golang.org/x/net/icmp"		
	
// Socket udp4 não-privilegiado: Criar um ponto de conexão de comunicação 
func SocketICMP4(addr string) (*xicmp.PacketConn, error){
	
	// Abrir a conexão do socket com o protocolo udp para somente ipv4 sem privilégio
	// Caso não consiga estabelecer um conexão não persistente, retorne nil e o tipo de erro
	conCliente, erro := xicmp.ListenPacket("udp4", addr)
	if erro != nil { 
		return nil, erro
	}	
	
	return conCliente, nil
	
} 
```
</details>

### 


## Estrutura do projeto
- Arquivo principal: **src/index.js**
- Documentação: `docs/README.md`

> 
> dsfsdfssdf
>dfsdfsdf
## Instalação
...


# Simulação e Testes



........


