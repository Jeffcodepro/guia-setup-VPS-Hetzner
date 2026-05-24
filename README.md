# Guia de Setup VPS Hetzner

Este repositório documenta uma configuração prática de infraestrutura utilizando **Hetzner Cloud**, **Debian 12**, **Docker**, **Docker Swarm**, **Traefik** e **Portainer**.

O objetivo é registrar um processo completo de provisionamento e configuração de VPS, incluindo rede privada, firewall, instalação do Docker, criação de cluster Swarm, proxy reverso, painel administrativo, separação entre aplicação e banco de dados, snapshots, backups e boas práticas de segurança.

Este guia foi criado como parte dos meus estudos em infraestrutura, DevOps e deploy de aplicações em ambiente VPS.

---

## Sumário

- [Visão geral](#visão-geral)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como a documentação está organizada](#como-a-documentação-está-organizada)
  - [1. Fundamentos da Hetzner Cloud](#1-fundamentos-da-hetzner-cloud)
  - [2. Firewall e segurança de rede](#2-firewall-e-segurança-de-rede)
  - [3. Instalação do Docker no Debian 12](#3-instalação-do-docker-no-debian-12)
  - [4. Configuração do Docker Swarm](#4-configuração-do-docker-swarm)
  - [5. Configuração do Traefik](#5-configuração-do-traefik)
  - [6. Instalação e configuração do Portainer](#6-instalação-e-configuração-do-portainer)
  - [7. Adicionando workers ao Docker Swarm](#7-adicionando-workers-ao-docker-swarm)
- [Stacks disponíveis](#stacks-disponíveis)
- [Fluxo recomendado de uso](#fluxo-recomendado-de-uso)
- [Boas práticas adotadas](#boas-práticas-adotadas)
- [Status do projeto](#status-do-projeto)
- [Aviso de segurança](#aviso-de-segurança)
- [Conclusão](#conclusão)

---

## Visão geral

Ao subir uma aplicação em um provedor de VPS, é importante pensar além da simples criação de uma máquina.

Uma infraestrutura bem organizada deve considerar:

- Escolha da região e latência;
- Configuração de IP primário;
- Uso de rede privada;
- Regras de firewall;
- Acesso via SSH;
- Separação entre servidor de aplicação e banco de dados;
- Instalação do Docker;
- Criação de cluster com Docker Swarm;
- Uso de proxy reverso com Traefik;
- Gerenciamento visual com Portainer;
- Estratégia de snapshots e backups;
- Versionamento das stacks de infraestrutura.

A proposta deste repositório é organizar esse processo em páginas separadas, facilitando a consulta, manutenção e evolução do conteúdo.

---

## Tecnologias utilizadas

- Hetzner Cloud
- Debian 12
- Linux
- SSH
- Docker
- Docker Compose Plugin
- Docker Swarm
- Traefik
- Portainer
- Private Network
- Edge Firewall
- PostgreSQL/MySQL
- Let's Encrypt
- Git e GitHub

---

## Estrutura do repositório

Este repositório foi organizado para separar a documentação explicativa dos arquivos de infraestrutura.

O arquivo `README.md` funciona como a página inicial do projeto, apresentando a proposta do guia, as tecnologias utilizadas, a ordem recomendada de estudo e os links para cada etapa da configuração.

A pasta `docs/` contém os arquivos detalhados da documentação em português.

A pasta `stacks/` contém os arquivos YAML utilizados para configuração de serviços, como o Traefik.

```txt
guia-setup-VPS-Hetzner/
├── README.md
├── docs/
│   ├── 01-hetzner-cloud-basics.md
│   ├── 02-firewall.md
│   ├── 03-docker-installation.md
│   ├── 04-docker-swarm.md
│   ├── 05-traefik.md
│   ├── 06-portainer.md
│   └── 07-adding-workers.md
│
└── stacks/
    └── traefik/
        ├── traefik-v2.yml
        └── traefik-v3.yml
```

---

## Como a documentação está organizada

A documentação foi dividida em páginas menores para facilitar a leitura, manutenção e evolução do projeto.

Cada arquivo dentro de `docs/` representa uma etapa da configuração da infraestrutura.

---

### 1. Fundamentos da Hetzner Cloud

Arquivo:

[docs/01-hetzner-cloud-basics.md](docs/01-hetzner-cloud-basics.md)

Assuntos abordados:

- Criação do projeto na Hetzner;
- Escolha da região;
- Latência;
- Configuração de IP primário;
- Uso de IPv4 e IPv6;
- Criação de rede privada;
- Placement Groups;
- Criação de servidores VPS;
- Acesso via SSH;
- Separação entre aplicação e banco de dados;
- Snapshots;
- Backups;
- Boas práticas iniciais.

---

### 2. Firewall e segurança de rede

Arquivo:

[docs/02-firewall.md](docs/02-firewall.md)

Assuntos abordados:

- Conceito de firewall;
- Edge Firewall;
- Controle de portas;
- Restrição de acesso por IP;
- Portas utilizadas pelo Docker Swarm;
- Portas HTTP e HTTPS;
- Proteção do banco de dados;
- Boas práticas para exposição pública de serviços.

---

### 3. Instalação do Docker no Debian 12

Arquivo:

[docs/03-docker-installation.md](docs/03-docker-installation.md)

Assuntos abordados:

- Atualização inicial do Debian;
- Instalação de dependências;
- Configuração da chave GPG oficial do Docker;
- Adição do repositório oficial do Docker;
- Instalação do Docker Engine;
- Instalação do Docker Compose Plugin;
- Teste com `docker ps`;
- Configuração do Docker para iniciar automaticamente com o sistema.

---

### 4. Configuração do Docker Swarm

Arquivo:

[docs/04-docker-swarm.md](docs/04-docker-swarm.md)

Assuntos abordados:

- Conceito de manager node;
- Inicialização do Docker Swarm;
- Uso do `--advertise-addr`;
- Geração de token para workers;
- Verificação dos nós do cluster;
- Criação de rede overlay;
- Criação da rede `network_swarm_public`;
- Cuidados com tokens e dados sensíveis.

---

### 5. Configuração do Traefik

Arquivo:

[docs/05-traefik.md](docs/05-traefik.md)

Assuntos abordados:

- Conceito de proxy reverso;
- Uso do Traefik com Docker Swarm;
- Configuração de entrypoints HTTP e HTTPS;
- Redirecionamento automático para HTTPS;
- Integração com Let's Encrypt;
- Uso da rede `network_swarm_public`;
- Cuidados com e-mail, domínio e arquivos sensíveis;
- Direcionamento para as stacks versionadas.

Stacks disponíveis:

- [Traefik v2](stacks/traefik/traefik-v2.yml)
- [Traefik v3](stacks/traefik/traefik-v3.yml)

---

### 6. Instalação e configuração do Portainer

Arquivo:

[docs/06-portainer.md](docs/06-portainer.md)

Assuntos abordados:

- Conceito do Portainer;
- Configuração de DNS antes do deploy;
- Uso de subdomínio para painel administrativo;
- Deploy do Portainer em Docker Swarm;
- Primeiro acesso ao painel;
- Criação de usuário administrador;
- Uso de senha forte;
- Atualização do Portainer e Portainer Agent;
- Boas práticas para evitar alterações manuais fora do Git.

---

### 7. Adicionando workers ao Docker Swarm

Arquivo:

[docs/07-adding-workers.md](docs/07-adding-workers.md)

Assuntos abordados:

- Preparação de uma nova VPS worker;
- Instalação do Docker no worker;
- Geração do token no manager;
- Execução do comando `docker swarm join`;
- Validação com `docker node ls`;
- Comunicação entre manager e worker;
- Cuidados com firewall;
- Organização entre servidor de aplicação e servidor de banco de dados.

---

## Stacks disponíveis

As stacks ficam organizadas no diretório `stacks/`.

### Traefik

```txt
stacks/
└── traefik/
    ├── traefik-v2.yml
    └── traefik-v3.yml
```

Arquivos:

- [Traefik v2](stacks/traefik/traefik-v2.yml)
- [Traefik v3](stacks/traefik/traefik-v3.yml)

A ideia é manter os arquivos YAML separados da documentação principal, facilitando manutenção, comparação entre versões e reutilização em outros ambientes.

---

## Fluxo recomendado de uso

A ordem recomendada de estudo e aplicação deste guia é:

```txt
1. Entender a estrutura da Hetzner Cloud
2. Criar IP primário, rede privada e servidores
3. Configurar firewall
4. Acessar a VPS via SSH
5. Instalar Docker no Debian 12
6. Inicializar o Docker Swarm no manager
7. Criar a rede overlay
8. Configurar e subir o Traefik
9. Configurar DNS
10. Subir o Portainer
11. Adicionar workers ao cluster
12. Versionar stacks e melhorias no GitHub
```
