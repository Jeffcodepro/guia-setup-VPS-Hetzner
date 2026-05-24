# 03. Instalação do Docker no Debian 12

Este documento apresenta o processo de instalação do **Docker Engine** em uma VPS com **Debian 12**.

O objetivo desta etapa é preparar o servidor para executar containers e, posteriormente, configurar o **Docker Swarm**, o **Traefik** e o **Portainer**.

Os comandos utilizados neste documento seguem exatamente o bloco aplicado na VPS durante o setup.

---

## Sumário

- [1. Visão geral](#1-visão-geral)
- [2. Onde esta instalação deve ser feita](#2-onde-esta-instalação-deve-ser-feita)
- [3. Atualizando os pacotes do sistema](#3-atualizando-os-pacotes-do-sistema)
- [4. Instalando dependências necessárias](#4-instalando-dependências-necessárias)
- [5. Criando o diretório de chaves do APT](#5-criando-o-diretório-de-chaves-do-apt)
- [6. Adicionando a chave GPG oficial do Docker](#6-adicionando-a-chave-gpg-oficial-do-docker)
- [7. Adicionando o repositório oficial do Docker](#7-adicionando-o-repositório-oficial-do-docker)
- [8. Instalando o Docker Engine](#8-instalando-o-docker-engine)
- [9. Habilitando o Docker para iniciar com o sistema](#9-habilitando-o-docker-para-iniciar-com-o-sistema)
- [10. Instalação em bloco único](#10-instalação-em-bloco-único)
- [11. Observações importantes](#11-observações-importantes)
- [12. Checklist de instalação](#12-checklist-de-instalação)
- [13. Próximos passos](#13-próximos-passos)

---

## 1. Visão geral

O Docker é uma ferramenta utilizada para criar, executar e gerenciar containers.

Em uma infraestrutura de VPS, ele permite empacotar aplicações e serviços de forma mais organizada, facilitando o deploy, a manutenção e a escalabilidade.

Neste projeto, o Docker será a base para:

- Executar aplicações em containers;
- Configurar serviços com Docker Swarm;
- Subir o Traefik como proxy reverso;
- Gerenciar o ambiente com Portainer;
- Organizar serviços em stacks versionadas.

Antes de configurar o Docker Swarm, é necessário garantir que o Docker esteja instalado corretamente em cada servidor que fará parte da infraestrutura.

---

## 2. Onde esta instalação deve ser feita

A instalação do Docker deve ser feita em todas as VPS que farão parte da infraestrutura Docker.

Exemplos de servidores:

```txt
manager-01
worker-01
db-server-01
```

No contexto deste guia:

- O **manager** será o servidor principal do Docker Swarm;
- Os **workers** serão servidores adicionais conectados ao cluster;
- Um servidor de banco de dados também pode receber Docker, caso ele participe do Swarm ou execute serviços em containers.

Nesta etapa, o foco é apenas instalar o Docker corretamente no Debian 12.

A configuração do modo Swarm será feita no próximo documento.

---

## 3. Atualizando os pacotes do sistema

O primeiro comando atualiza a lista de pacotes disponíveis nos repositórios configurados no Debian.

```bash
apt-get update
```

Esse passo é necessário antes de instalar dependências ou novos pacotes.

---

## 4. Instalando dependências necessárias

Antes de instalar o Docker, são instaladas algumas dependências utilizadas para configurar o repositório oficial, manipular chaves GPG e facilitar a administração da VPS.

```bash
apt install -y sudo gnupg2 wget ca-certificates apt-transport-https curl gnupg nano htop
```

Descrição dos pacotes utilizados:

| Pacote | Finalidade |
|---|---|
| `sudo` | Permite executar comandos com privilégios administrativos |
| `gnupg2` | Utilizado para manipular chaves GPG |
| `wget` | Utilizado para baixar arquivos via terminal |
| `ca-certificates` | Permite validar certificados SSL |
| `apt-transport-https` | Permite uso de repositórios via HTTPS |
| `curl` | Utilizado para baixar arquivos via terminal |
| `gnupg` | Utilizado na validação e conversão da chave GPG |
| `nano` | Editor de texto simples no terminal |
| `htop` | Ferramenta para monitorar processos e recursos da VPS |

---

## 5. Criando o diretório de chaves do APT

Este comando cria o diretório onde a chave GPG do Docker será armazenada.

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

O diretório `/etc/apt/keyrings` é utilizado para guardar chaves de repositórios externos de forma organizada.

---

## 6. Adicionando a chave GPG oficial do Docker

Este comando baixa a chave GPG oficial do Docker e a converte para o formato utilizado pelo APT.

```bash
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

Depois, este comando ajusta a permissão da chave para que ela possa ser lida corretamente pelo sistema.

```bash
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

A chave GPG é usada para validar se os pacotes instalados realmente vêm do repositório oficial do Docker.

---

## 7. Adicionando o repositório oficial do Docker

Este comando adiciona o repositório oficial do Docker à lista de repositórios do Debian.

```bash
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" |
  sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
```

Depois de adicionar o repositório, a lista de pacotes é atualizada novamente.

```bash
sudo apt-get update
```

Esse passo permite que o Debian encontre os pacotes oficiais do Docker durante a instalação.

---

## 8. Instalando o Docker Engine

Este comando instala o Docker Engine e os principais componentes necessários para criar, executar e gerenciar containers no Debian.

```bash
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Componentes instalados:

| Pacote | Função |
|---|---|
| `docker-ce` | Docker Engine Community Edition |
| `docker-ce-cli` | Cliente de linha de comando do Docker |
| `containerd.io` | Runtime de containers usado pelo Docker |
| `docker-buildx-plugin` | Plugin para builds avançados de imagens |
| `docker-compose-plugin` | Plugin do Docker Compose integrado ao Docker CLI |

Após essa instalação, o servidor já estará preparado para executar containers.

---

## 9. Habilitando o Docker para iniciar com o sistema

Depois da instalação, estes comandos configuram o Docker e o containerd para iniciarem automaticamente quando a VPS for reiniciada.

```bash
sudo systemctl enable docker.service
sudo systemctl enable containerd.service
```

Isso garante que, após uma reinicialização do servidor, os serviços necessários para execução dos containers sejam iniciados automaticamente.

---

## 10. Instalação em blocos

As etapas anteriores foram separadas para explicar o que cada parte faz.

Na prática, em uma VPS nova, é possível executar em blocos.

Este é o bloco utilizado neste setup:

```bash
# Docker GPG key:
apt-get update
apt install -y sudo gnupg2 wget ca-certificates apt-transport-https curl gnupg nano htop
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
--------------------------

# Docker Apt sources:
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" |
  sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt-get update

--------------------------
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
--------------------------

# Coloca o docker para iniciar com o sistema
sudo systemctl enable docker.service
--------------------------
sudo systemctl enable containerd.service
--------------------------
```

Esse bloco realiza a preparação inicial do Debian, adiciona a chave GPG oficial do Docker, configura o repositório oficial, instala os pacotes principais e habilita os serviços para iniciarem com o sistema.

---

## 11. Observações importantes

Esta etapa deve ser feita antes da configuração do Docker Swarm.

Também é importante lembrar:

- O firewall deve estar configurado antes de expor serviços;
- O Docker deve ser instalado no manager e nos workers;
- O mesmo processo será repetido em novas VPS que forem adicionadas como workers;
- A configuração do Swarm deve ser feita primeiro no servidor manager;
- Em ambientes de produção, evite instalar pacotes desnecessários no servidor;
- A VPS deve permanecer organizada e com apenas os serviços necessários para sua função.

---

## 12. Checklist de instalação

Antes de avançar para o Docker Swarm, valide:

- [ ] Debian 12 preparado para instalação;
- [ ] Lista de pacotes atualizada;
- [ ] Dependências instaladas;
- [ ] Diretório `/etc/apt/keyrings` criado;
- [ ] Chave GPG oficial do Docker adicionada;
- [ ] Permissão da chave GPG ajustada;
- [ ] Repositório oficial do Docker configurado;
- [ ] Lista de pacotes atualizada após adicionar o repositório;
- [ ] Docker Engine instalado;
- [ ] Docker CLI instalado;
- [ ] Containerd instalado;
- [ ] Docker Buildx Plugin instalado;
- [ ] Docker Compose Plugin instalado;
- [ ] Serviço `docker.service` habilitado;
- [ ] Serviço `containerd.service` habilitado.

---

## 13. Próximos passos

Após instalar o Docker no Debian 12, o próximo passo é configurar o Docker Swarm no servidor manager.

Continue em:

[04. Configuração do Docker Swarm](04-docker-swarm.md)

---

## Navegação

- [Anterior: 02. Firewall e segurança de rede](02-firewall.md)
- [Voltar para o README principal](../README.md)
- [Próximo: 04. Configuração do Docker Swarm](04-docker-swarm.md)
