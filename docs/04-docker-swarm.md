# 04. Configuração do Docker Swarm

Este documento apresenta a configuração inicial do **Docker Swarm** no servidor principal da infraestrutura, chamado de **manager**.

O objetivo desta etapa é transformar a VPS principal em um nó manager do Swarm e criar a rede overlay que será utilizada pelos serviços publicados no cluster, como Traefik, Portainer e aplicações futuras.

Os comandos utilizados neste documento seguem exatamente o bloco aplicado no setup.

---

## Sumário

- [1. Visão geral](#1-visão-geral)
- [2. Onde esta configuração deve ser feita](#2-onde-esta-configuração-deve-ser-feita)
- [3. O que é o Docker Swarm](#3-o-que-é-o-docker-swarm)
- [4. Papel do manager](#4-papel-do-manager)
- [5. Iniciando o Swarm](#5-iniciando-o-swarm)
- [6. Sobre o advertise address](#6-sobre-o-advertise-address)
- [7. Comando gerado para adicionar workers](#7-comando-gerado-para-adicionar-workers)
- [8. Criando a rede overlay do Swarm](#8-criando-a-rede-overlay-do-swarm)
- [9. Importância da rede network_swarm_public](#9-importância-da-rede-network_swarm_public)
- [10. Cuidados importantes](#10-cuidados-importantes)
- [11. Checklist de configuração](#11-checklist-de-configuração)
- [12. Próximos passos](#12-próximos-passos)

---

## 1. Visão geral

O Docker Swarm é o modo de orquestração nativo do Docker.

Ele permite organizar múltiplas VPS como um cluster, distribuindo serviços entre diferentes máquinas.

Neste setup, o Swarm será usado para:

- Organizar os serviços em stacks;
- Permitir uso de múltiplos servidores;
- Criar redes overlay entre containers;
- Subir o Traefik como proxy reverso;
- Subir o Portainer para gerenciamento visual;
- Conectar workers ao manager;
- Preparar a infraestrutura para deploy de aplicações.

A configuração inicial do Swarm deve ser feita no servidor principal, chamado de **manager**.

---

## 2. Onde esta configuração deve ser feita

Esta configuração deve ser feita apenas no servidor principal da infraestrutura.

Neste guia, esse servidor será chamado de:

```txt
manager
```

ou:

```txt
manager-01
```

O manager é a VPS responsável por coordenar o cluster Docker Swarm.

Os workers serão adicionados depois, em uma etapa separada.

---

## 3. O que é o Docker Swarm

O Docker Swarm permite transformar uma ou mais máquinas Docker em um cluster.

Em vez de executar containers isolados em uma única VPS, o Swarm permite trabalhar com serviços distribuídos.

Exemplo conceitual:

```txt
Docker Swarm Cluster
│
├── manager-01
├── worker-01
└── worker-02
```

O manager controla o estado do cluster e os workers executam serviços conforme a configuração definida nas stacks.

---

## 4. Papel do manager

O manager é o nó principal do Swarm.

Ele é responsável por:

- Inicializar o cluster;
- Gerenciar os serviços;
- Distribuir tarefas para os workers;
- Manter o estado desejado das stacks;
- Permitir que novos nós sejam adicionados ao cluster;
- Coordenar redes overlay.

Por esse motivo, o comando de inicialização do Swarm deve ser executado no manager.

---

## 5. Iniciando o Swarm

Para iniciar o Docker Swarm no servidor manager, utilize o comando abaixo.

Antes de executar, substitua `000000` pelo IP do servidor manager.

```bash
# Inicia o Swarm

docker swarm init --advertise-addr=000000
```

Exemplo conceitual:

```txt
docker swarm init --advertise-addr=IP_DO_SERVIDOR_MANAGER
```

O IP utilizado no `--advertise-addr` deve ser o endereço pelo qual os outros servidores conseguirão encontrar o manager.

Após a execução, o Docker inicializa o Swarm e define a VPS atual como manager do cluster.

---

## 6. Sobre o advertise address

O parâmetro `--advertise-addr` informa qual endereço o manager irá anunciar para os outros nós do cluster.

Em outras palavras, ele define qual IP será usado para comunicação entre o manager e os futuros workers.

No setup, esse valor deve ser substituído pelo IP do servidor manager.

Exemplo:

```txt
000000 -> IP_DO_SERVIDOR_MANAGER
```

Se o servidor possuir rede privada configurada, o ideal é avaliar qual IP será usado na comunicação entre as VPS.

O mais importante é que os workers consigam alcançar o manager pelo IP definido nesse parâmetro.

---

## 7. Comando gerado para adicionar workers

Após iniciar o Swarm, o Docker exibirá no terminal um comando de entrada para adicionar workers ao cluster.

Esse comando contém um token de acesso ao Swarm.

Esse token deve ser tratado com cuidado, pois permite conectar novas máquinas ao cluster.

Exemplo conceitual da saída:

```txt
docker swarm join --token TOKEN_DO_SWARM IP_DO_MANAGER:2377
```

Esse comando será utilizado posteriormente no arquivo:

```txt
07-adding-workers.md
```

> Importante: não publique tokens reais do Docker Swarm no GitHub.

---

## 8. Criando a rede overlay do Swarm

Após iniciar o Swarm, a próxima etapa é criar a rede overlay que será usada pelos serviços publicados no cluster.

```bash
###################################
# Etapa 2
#
# Configura a Rede do Docker Swarm
#

docker network create --driver=overlay network_swarm_public
```

Essa rede será utilizada para conectar serviços como Traefik, Portainer e aplicações que precisam ser expostas por meio do proxy reverso.

---

## 9. Importância da rede network_swarm_public

A rede criada neste setup recebe o nome:

```txt
network_swarm_public
```

Esse nome é importante porque será referenciado posteriormente nos arquivos de stack.

Por exemplo, na configuração do Traefik, a stack precisa apontar para a mesma rede:

```txt
network_swarm_public
```

Se o nome da rede for alterado, será necessário alterar também todos os arquivos `.yml` que dependem dela.

Por isso, é importante manter consistência entre:

```txt
Nome da rede criada no Swarm
Nome da rede configurada nas stacks
Nome da rede usada pelo Traefik
```

---

## 10. Cuidados importantes

Antes de iniciar o Swarm, valide:

- O Docker já foi instalado no servidor manager;
- O firewall foi configurado corretamente;
- As portas necessárias para o Swarm estão liberadas entre as VPS;
- O IP usado no `--advertise-addr` está correto;
- O servidor escolhido realmente será o manager;
- O token gerado pelo Swarm não será publicado no GitHub;
- A rede `network_swarm_public` será usada nas stacks futuras.

Também é importante lembrar que a configuração inicial do Swarm deve ser feita apenas uma vez no manager.

---

## 11. Checklist de configuração

Antes de avançar para a configuração do Traefik, valide:

- [ ] Docker instalado no servidor manager;
- [ ] Firewall configurado;
- [ ] IP do manager definido;
- [ ] Comando `docker swarm init --advertise-addr=000000` executado com o IP correto;
- [ ] Swarm iniciado no servidor manager;
- [ ] Comando de entrada dos workers gerado pelo Docker;
- [ ] Token do Swarm mantido fora do GitHub;
- [ ] Rede overlay criada;
- [ ] Rede `network_swarm_public` criada com o nome correto;
- [ ] Nome da rede anotado para uso nas stacks.

---

## 12. Próximos passos

Após configurar o Docker Swarm e criar a rede overlay, o próximo passo é configurar o Traefik.

Continue em:

[05. Configuração do Traefik](05-traefik.md)

---

## Navegação

- [Anterior: 03. Instalação do Docker no Debian 12](03-docker-installation.md)
- [Voltar para o README principal](../README.md)
- [Próximo: 05. Configuração do Traefik](05-traefik.md)
