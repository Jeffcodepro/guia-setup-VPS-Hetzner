# 02. Firewall e segurança de rede

Este documento apresenta a organização das regras de firewall para uma infraestrutura VPS utilizando **Hetzner Cloud**, **Debian 12**, **Docker Swarm**, **Traefik**, **Portainer** e serviços internos como banco de dados, Redis, RabbitMQ e MongoDB.

O objetivo desta etapa é documentar a lógica utilizada para liberar somente as portas necessárias, restringir acessos administrativos e evitar que serviços internos fiquem expostos publicamente.

---

## Sumário

- [1. Visão geral](#1-visão-geral)
- [2. O que é um firewall](#2-o-que-é-um-firewall)
- [3. Conceito estudado: Edge Firewall](#3-conceito-estudado-edge-firewall)
- [4. Modelo de permissões utilizado](#4-modelo-de-permissões-utilizado)
- [5. Verificando seu IP público](#5-verificando-seu-ip-público)
- [6. Tabela principal de portas](#6-tabela-principal-de-portas)
- [7. Portas públicas](#7-portas-públicas)
- [8. Porta de acesso SSH](#8-porta-de-acesso-ssh)
- [9. Portas do Docker Swarm](#9-portas-do-docker-swarm)
- [10. Portas de bancos de dados e serviços internos](#10-portas-de-bancos-de-dados-e-serviços-internos)
- [11. Portas do Portainer](#11-portas-do-portainer)
- [12. Exemplo de regras por tipo de servidor](#12-exemplo-de-regras-por-tipo-de-servidor)
- [13. Cuidados importantes](#13-cuidados-importantes)
- [14. Checklist de firewall](#14-checklist-de-firewall)
- [15. Próximos passos](#15-próximos-passos)

---

## 1. Visão geral

O firewall é uma das primeiras camadas de segurança de uma VPS.

Ele funciona como uma forma de fechar portas dos servidores, permitindo que cada serviço seja acessado apenas em situações específicas e por origens controladas.

A ideia principal é controlar:

- Quem pode acessar o servidor;
- Quais portas ficam públicas;
- Quais portas ficam restritas às VPS;
- Quais portas podem ser acessadas pelo administrador;
- Quais serviços não devem ser expostos diretamente à internet.

Em uma infraestrutura com Docker Swarm, Traefik, Portainer e banco de dados, essa configuração precisa ser bem planejada.

A regra geral utilizada neste guia é:

```txt
Liberar para o mundo apenas o que precisa ser público.
Restringir ao máximo serviços administrativos e internos.
```

---

## 2. O que é um firewall

Um firewall é uma camada de controle de tráfego de rede.

Ele define quais conexões podem entrar no servidor e quais origens podem acessar cada porta.

Exemplo simplificado:

```txt
Internet pública
      |
      v
Firewall
      |
      v
Servidor VPS
```

Sem firewall, uma porta aberta pode ficar acessível para qualquer pessoa na internet.

Com firewall, é possível definir regras mais seguras, como:

```txt
80/TCP    -> Mundo
443/TCP   -> Mundo
22/TCP    -> VPS + Você
2377/TCP  -> Somente VPS
5432/TCP  -> VPS + Você
9001/TCP  -> Somente VPS
```

---

## 3. Conceito estudado: Edge Firewall

O **Edge Firewall** foi estudado como conceito, mas não foi a abordagem aplicada diretamente nesta etapa do setup.

A ideia do Edge Firewall é mover parte da proteção para uma camada anterior ao servidor, geralmente no provedor de nuvem.

Nesse modelo, o tráfego indesejado é bloqueado antes de chegar à VPS.

Exemplo conceitual:

```txt
Internet
   |
   v
Edge Firewall no provedor
   |
   v
Servidor VPS
```

A vantagem desse modelo é evitar que bots, spam, scanners ou acessos indevidos consumam recursos da própria VPS.

Ou seja, em vez de o servidor gastar memória, CPU e rede para receber e bloquear tráfego indesejado, parte desse bloqueio acontece antes, na camada da nuvem.

Neste guia, o Edge Firewall aparece apenas como entendimento conceitual.

A configuração prática considerada aqui é a definição das portas que devem ser liberadas ou restringidas para a VPS e para a comunicação entre os servidores.

---

## 4. Modelo de permissões utilizado

Para organizar melhor as regras de firewall, este guia utiliza três grupos de permissão:

```txt
Mundo
VPS + Você
Somente VPS
```

---

### Mundo

Significa que a porta pode ser acessada publicamente pela internet.

Esse tipo de permissão deve ser usado somente para serviços realmente públicos.

Normalmente, apenas as portas HTTP e HTTPS entram nesse grupo:

```txt
80/TCP
443/TCP
```

Exemplo:

```txt
Origem: qualquer IP
Destino: VPS
Porta: 80/TCP
```

ou:

```txt
Origem: qualquer IP
Destino: VPS
Porta: 443/TCP
```

---

### VPS + Você

Significa que a porta pode ser acessada pelas VPS autorizadas e também pelo seu IP público.

Esse modelo é útil para portas administrativas ou serviços internos que podem precisar de acesso manual em momentos específicos.

Exemplos:

```txt
22/TCP    -> SSH
3306/TCP  -> MySQL
5432/TCP  -> PostgreSQL
5672/TCP  -> RabbitMQ
6379/TCP  -> Redis
27017/TCP -> MongoDB
```

Exemplo de origens permitidas:

```txt
- IP privado da VPS manager
- IP privado da VPS worker
- IP privado da VPS de aplicação
- Seu IP público
```

Esse modelo não significa abrir para o mundo.

Significa liberar apenas para os servidores da infraestrutura e para o IP do administrador.

---

### Somente VPS

Significa que a porta deve ser acessível apenas entre os servidores da infraestrutura.

Esse modelo é usado para comunicação interna entre máquinas, principalmente no Docker Swarm e no Portainer Agent.

Exemplos:

```txt
2377/TCP
2376/TCP
7946/TCP
7946/UDP
4789/UDP
9001/TCP
9443/TCP
```

Exemplo de origens permitidas:

```txt
- IP privado do manager
- IP privado dos workers
- IP privado do servidor de banco
```

Sempre que possível, esse tráfego deve acontecer pela rede privada.

---

## 5. Verificando seu IP público

Antes de configurar regras que liberam acesso para o seu próprio IP, é necessário descobrir qual é o IP público da sua máquina local.

No terminal do seu computador, execute:

```bash
curl ifconfig.me
```

O retorno será parecido com:

```txt
179.000.000.000
```

Esse IP pode ser usado para liberar acesso administrativo, como SSH ou acesso temporário ao banco de dados.

Exemplo:

```txt
Porta: 22/TCP
Origem permitida: SEU_IP_PUBLICO
Destino: VPS
```

Se o IP da sua internet mudar, a regra do firewall precisará ser atualizada.

---

## 6. Tabela principal de portas

A tabela abaixo organiza as portas consideradas neste setup.

| Porta | Protocolo | Descrição | Permissão |
|---:|---|---|---|
| 80 | TCP | Porta HTTP | Mundo |
| 443 | TCP | Porta HTTPS | Mundo |
| 22 | TCP | Porta de acesso SSH | VPS + Você |
| 2377 | TCP | Comunicação de gerenciamento do Docker Swarm | Somente VPS |
| 2376 | TCP | Docker API remota com TLS, se utilizada | Somente VPS |
| 7946 | TCP | Descoberta e comunicação entre nodes do Docker Swarm | Somente VPS |
| 7946 | UDP | Descoberta e comunicação entre nodes do Docker Swarm | Somente VPS |
| 4789 | UDP | Rede overlay do Docker Swarm | Somente VPS |
| 3306 | TCP | Porta para MySQL/MariaDB | VPS + Você |
| 5432 | TCP | Porta para PostgreSQL | VPS + Você |
| 5672 | TCP | Porta para RabbitMQ | VPS + Você |
| 6379 | TCP | Porta para Redis | VPS + Você |
| 9001 | TCP | Porta interna do Portainer Agent | Somente VPS |
| 9443 | TCP | Porta HTTPS do Portainer Server, se usada diretamente | Somente VPS |
| 27017 | TCP | Porta para MongoDB | VPS + Você |

> Observação: a porta `2376/TCP` não é obrigatória para o funcionamento padrão do Docker Swarm. Ela aparece em alguns setups quando existe uso da Docker API remota com TLS. Se essa API não estiver sendo usada, essa porta não precisa ser liberada.

---

## 7. Portas públicas

As portas públicas são aquelas que precisam receber tráfego da internet.

Neste setup, as portas públicas são:

| Porta | Protocolo | Uso | Permissão |
|---:|---|---|---|
| 80 | TCP | HTTP | Mundo |
| 443 | TCP | HTTPS | Mundo |

Essas portas são usadas pelo Traefik para receber requisições web.

Fluxo esperado:

```txt
Internet
   |
   v
80/443
   |
   v
Traefik
   |
   v
Serviços internos no Docker Swarm
```

Em uma configuração com Traefik, as aplicações não precisam expor portas próprias diretamente para o mundo.

O Traefik centraliza a entrada pública e encaminha o tráfego para os serviços internos.

---

## 8. Porta de acesso SSH

A porta `22/TCP` é usada para acesso SSH ao servidor.

| Porta | Protocolo | Uso | Permissão |
|---:|---|---|---|
| 22 | TCP | SSH | VPS + Você |

Essa porta não deve ficar aberta para qualquer origem.

O ideal é liberar apenas para:

```txt
- Seu IP público
- IPs privados das VPS autorizadas, se necessário
```

Exemplo:

```txt
Porta: 22/TCP
Origem: SEU_IP_PUBLICO
```

Evite:

```txt
Porta: 22/TCP
Origem: 0.0.0.0/0
```

Permitir SSH para o mundo aumenta o risco de tentativas automatizadas de login.

---

## 9. Portas do Docker Swarm

O Docker Swarm precisa de algumas portas liberadas entre os nós do cluster.

Essas portas devem ficar restritas às VPS que fazem parte da infraestrutura.

| Porta | Protocolo | Descrição | Permissão |
|---:|---|---|---|
| 2377 | TCP | Gerenciamento do cluster Swarm | Somente VPS |
| 7946 | TCP | Comunicação e descoberta entre nodes | Somente VPS |
| 7946 | UDP | Comunicação e descoberta entre nodes | Somente VPS |
| 4789 | UDP | Tráfego da rede overlay | Somente VPS |

Exemplo de comunicação esperada:

```txt
manager-01 -> worker-01
worker-01  -> manager-01
manager-01 -> db-server-01
db-server-01 -> manager-01
```

Preferencialmente, use os IPs privados da rede interna:

```txt
10.0.0.2 -> 10.0.0.3
10.0.0.3 -> 10.0.0.2
```

### Sobre a porta 2376

A porta `2376/TCP` pode aparecer em algumas listas de firewall por estar relacionada à Docker API remota com TLS.

Neste guia, ela fica documentada como porta opcional.

Use apenas se houver uma necessidade real, como:

- Gerenciamento remoto do Docker por API;
- Ferramenta externa que dependa da Docker API via TCP;
- Arquitetura específica que exija essa comunicação.

Se não houver uso da Docker API remota, não libere essa porta.

---

## 10. Portas de bancos de dados e serviços internos

Bancos de dados e serviços internos não devem ficar públicos.

Neste setup, eles são tratados como `VPS + Você`, ou seja:

```txt
Acesso permitido para VPS autorizadas + seu IP público
```

| Porta | Protocolo | Serviço | Permissão |
|---:|---|---|---|
| 3306 | TCP | MySQL/MariaDB | VPS + Você |
| 5432 | TCP | PostgreSQL | VPS + Você |
| 5672 | TCP | RabbitMQ | VPS + Você |
| 6379 | TCP | Redis | VPS + Você |
| 27017 | TCP | MongoDB | VPS + Você |

Exemplo com PostgreSQL:

```txt
Servidor da aplicação: 10.0.0.2
Servidor do banco:     10.0.0.3
Porta:                 5432/TCP
```

Regra recomendada:

```txt
Origem:
- IP privado da VPS de aplicação
- Seu IP público, se precisar administrar externamente

Destino:
- Servidor do banco

Porta:
- 5432/TCP
```

Evite:

```txt
Origem: qualquer IP
Porta: 5432/TCP
```

Isso deixaria o banco exposto publicamente.

---

## 11. Portas do Portainer

O Portainer será utilizado como uma interface visual para gerenciar o ambiente Docker.

Ele facilita a administração do Docker e do Swarm por meio de uma interface gráfica.

As portas principais são:

| Porta | Protocolo | Descrição | Permissão |
|---:|---|---|---|
| 9001 | TCP | Comunicação do Portainer Agent | Somente VPS |
| 9443 | TCP | Interface/API HTTPS do Portainer Server, se acessada diretamente | Somente VPS |

A porta `9001/TCP` deve ser usada apenas para comunicação interna entre o Portainer Server e os Portainer Agents.

A porta `9443/TCP` é usada pela interface HTTPS do Portainer Server quando o acesso é feito diretamente por porta.

Neste setup, como a ideia é utilizar Traefik, o acesso ao Portainer deve ser feito preferencialmente por domínio com HTTPS.

Exemplo:

```txt
https://painel.seudominio.com
```

Fluxo recomendado:

```txt
Internet
   |
   v
443/TCP
   |
   v
Traefik
   |
   v
Portainer
```

Dessa forma, não é necessário expor diretamente a porta `9443/TCP` para o mundo.

---

## 12. Exemplo de regras por tipo de servidor

Abaixo está uma organização sugerida considerando uma infraestrutura com:

```txt
manager-01
worker-01
db-server-01
```

---

### Manager

| Porta | Protocolo | Origem | Permissão |
|---:|---|---|---|
| 22 | TCP | Seu IP + VPS autorizadas | VPS + Você |
| 80 | TCP | Qualquer origem | Mundo |
| 443 | TCP | Qualquer origem | Mundo |
| 2377 | TCP | VPS do cluster | Somente VPS |
| 2376 | TCP | VPS autorizadas, somente se usado | Somente VPS |
| 7946 | TCP | VPS do cluster | Somente VPS |
| 7946 | UDP | VPS do cluster | Somente VPS |
| 4789 | UDP | VPS do cluster | Somente VPS |
| 9001 | TCP | VPS do cluster, se necessário | Somente VPS |
| 9443 | TCP | VPS autorizadas, se usado diretamente | Somente VPS |

---

### Worker

| Porta | Protocolo | Origem | Permissão |
|---:|---|---|---|
| 22 | TCP | Seu IP + VPS autorizadas | VPS + Você |
| 2376 | TCP | VPS autorizadas, somente se usado | Somente VPS |
| 7946 | TCP | VPS do cluster | Somente VPS |
| 7946 | UDP | VPS do cluster | Somente VPS |
| 4789 | UDP | VPS do cluster | Somente VPS |
| 9001 | TCP | Manager/Portainer Server | Somente VPS |

---

### Servidor de banco de dados

| Porta | Protocolo | Origem | Permissão |
|---:|---|---|---|
| 22 | TCP | Seu IP + VPS autorizadas | VPS + Você |
| 3306 | TCP | VPS autorizadas + seu IP, se necessário | VPS + Você |
| 5432 | TCP | VPS autorizadas + seu IP, se necessário | VPS + Você |
| 5672 | TCP | VPS autorizadas + seu IP, se necessário | VPS + Você |
| 6379 | TCP | VPS autorizadas + seu IP, se necessário | VPS + Você |
| 27017 | TCP | VPS autorizadas + seu IP, se necessário | VPS + Você |
| 7946 | TCP | VPS do cluster, se fizer parte do Swarm | Somente VPS |
| 7946 | UDP | VPS do cluster, se fizer parte do Swarm | Somente VPS |
| 4789 | UDP | VPS do cluster, se fizer parte do Swarm | Somente VPS |

> Caso o servidor de banco também seja adicionado como worker no Swarm, ele precisará das portas internas do Swarm liberadas entre as VPS.

---

## 13. Cuidados importantes

Antes de aplicar as regras de firewall, revise cuidadosamente o que está sendo liberado.

Boas práticas:

- Não liberar SSH para o mundo;
- Não expor banco de dados publicamente;
- Não expor Redis publicamente;
- Não expor RabbitMQ publicamente;
- Não expor MongoDB publicamente;
- Não expor Portainer Agent publicamente;
- Não expor portas do Docker Swarm para qualquer origem;
- Liberar portas do Swarm apenas entre VPS autorizadas;
- Usar rede privada sempre que possível;
- Usar HTTPS para aplicações e painéis;
- Documentar o motivo de cada porta aberta;
- Revisar regras sempre que adicionar uma nova VPS;
- Criar snapshots antes de alterações críticas de infraestrutura.

Evite regras como:

```txt
Allow all inbound traffic
```

ou:

```txt
0.0.0.0/0 em portas administrativas
```

Em geral, apenas as portas `80/TCP` e `443/TCP` devem ficar abertas para o mundo.

---

## 14. Checklist de firewall

Antes de avançar para a instalação do Docker, valide:

- [ ] Seu IP público foi identificado com `curl ifconfig.me`;
- [ ] Porta `80/TCP` liberada para o mundo;
- [ ] Porta `443/TCP` liberada para o mundo;
- [ ] Porta `22/TCP` restrita a você e VPS autorizadas;
- [ ] Porta `2377/TCP` liberada apenas entre VPS do Swarm;
- [ ] Porta `2376/TCP` liberada apenas se realmente for usada;
- [ ] Porta `7946/TCP` liberada apenas entre VPS do Swarm;
- [ ] Porta `7946/UDP` liberada apenas entre VPS do Swarm;
- [ ] Porta `4789/UDP` liberada apenas entre VPS do Swarm;
- [ ] Porta `9001/TCP` liberada apenas entre Portainer Server e Agents;
- [ ] Porta `9443/TCP` não está exposta publicamente se o acesso for via Traefik;
- [ ] Bancos e serviços internos estão restritos a VPS autorizadas e ao seu IP, se necessário;
- [ ] PostgreSQL não está aberto para o mundo;
- [ ] MySQL/MariaDB não está aberto para o mundo;
- [ ] Redis não está aberto para o mundo;
- [ ] RabbitMQ não está aberto para o mundo;
- [ ] MongoDB não está aberto para o mundo;
- [ ] Regras de firewall foram documentadas;
- [ ] Rede privada foi considerada na configuração;
- [ ] O conceito de Edge Firewall foi entendido, mas não tratado como etapa aplicada neste setup.

---

## 15. Próximos passos

Após configurar e validar as regras de firewall, o próximo passo é instalar o Docker no Debian 12.

Continue em:

[03. Instalação do Docker no Debian 12](03-docker-installation.md)

---

## Navegação

- [Anterior: 01. Fundamentos da Hetzner Cloud](01-hetzner-cloud-basics.md)
- [Voltar para o README principal](../README.md)
- [Próximo: 03. Instalação do Docker no Debian 12](03-docker-installation.md)
