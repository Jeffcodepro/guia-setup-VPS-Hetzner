# 07. Adicionando workers ao Docker Swarm

Este documento apresenta o processo para adicionar uma nova VPS como **worker** em um cluster **Docker Swarm** já iniciado.

O objetivo desta etapa é conectar uma nova máquina ao servidor manager, permitindo que ela participe da infraestrutura Docker Swarm e possa executar serviços conforme definido nas stacks.

Os comandos utilizados neste documento seguem a lógica aplicada no setup.

---

## Sumário

- [1. Visão geral](#1-visão-geral)
- [2. O que é um worker](#2-o-que-é-um-worker)
- [3. Quando adicionar um worker](#3-quando-adicionar-um-worker)
- [4. Preparando a VPS worker](#4-preparando-a-vps-worker)
- [5. Instalando Docker na VPS worker](#5-instalando-docker-na-vps-worker)
- [6. Gerando o token de worker no manager](#6-gerando-o-token-de-worker-no-manager)
- [7. Entrando no Swarm a partir do worker](#7-entrando-no-swarm-a-partir-do-worker)
- [8. Relação entre manager e worker](#8-relação-entre-manager-e-worker)
- [9. Cuidados com firewall](#9-cuidados-com-firewall)
- [10. Cuidados com tokens](#10-cuidados-com-tokens)
- [11. Boas práticas](#11-boas-práticas)
- [12. Checklist de configuração](#12-checklist-de-configuração)
- [13. Próximos passos](#13-próximos-passos)

---

## 1. Visão geral

Após configurar o servidor principal como **manager** do Docker Swarm, é possível adicionar novas VPS ao cluster.

Essas novas máquinas podem atuar como **workers**, ou seja, servidores que executam tarefas distribuídas pelo manager.

Exemplo de estrutura:

```txt
Docker Swarm Cluster
│
├── manager-01
└── worker-01
```

Em uma infraestrutura maior, é possível ter mais de um worker:

```txt
Docker Swarm Cluster
│
├── manager-01
├── worker-01
├── worker-02
└── worker-03
```

No contexto deste guia, a nova VPS pode ser usada como worker para apoiar a execução de serviços ou para separar melhor responsabilidades dentro da infraestrutura.

---

## 2. O que é um worker

Um **worker** é um nó do Docker Swarm responsável por executar tarefas.

Ele não controla o cluster. Essa função pertence ao **manager**.

A função do worker é receber e executar serviços definidos no Swarm.

Exemplo conceitual:

```txt
Manager
  |
  | distribui tarefas
  v
Worker
```

O worker pode executar containers, serviços e aplicações conforme a necessidade do cluster.

---

## 3. Quando adicionar um worker

Adicionar um worker faz sentido quando a infraestrutura precisa de mais capacidade ou melhor separação entre serviços.

Exemplos de motivos para adicionar workers:

- Separar aplicação e banco de dados;
- Distribuir carga entre servidores;
- Preparar ambiente para múltiplas aplicações;
- Evitar que tudo rode em uma única VPS;
- Melhorar organização da infraestrutura;
- Permitir evolução futura do cluster.

No seu setup, a ideia é que uma nova VPS possa ser adicionada ao ambiente para compor a infraestrutura junto com o manager.

---

## 4. Preparando a VPS worker

Antes de adicionar a VPS ao Swarm, ela precisa estar preparada.

A VPS worker deve ter:

- Debian 12 instalado;
- Firewall configurado corretamente;
- Comunicação liberada com o manager;
- Docker instalado;
- Serviços do Docker habilitados para iniciar com o sistema.

A instalação do Docker na worker segue o mesmo bloco usado anteriormente no manager.

---

## 5. Instalando Docker na VPS worker

Para adicionar um worker, primeiro acesse a nova VPS e instale o Docker utilizando o mesmo bloco de instalação usado no manager.

Este é o bloco utilizado no setup:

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

Esse bloco prepara a VPS worker para participar do ambiente Docker.

---

## 6. Gerando o token de worker no manager

Depois de instalar o Docker na VPS worker, volte para o servidor **manager**.

No manager, execute o comando abaixo para gerar o token de entrada de workers:

```bash
docker swarm join-token worker
```

Esse comando gera uma saída contendo o comando necessário para conectar a nova VPS ao cluster.

A saída será parecida com:

```txt
docker swarm join --token TOKEN_DO_SWARM IP_DO_MANAGER:2377
```

O comando gerado deve ser copiado e executado dentro da VPS worker.

> Importante: o token gerado pelo Docker Swarm não deve ser publicado no GitHub.

---

## 7. Entrando no Swarm a partir do worker

Após gerar o token no manager, copie o comando exibido no terminal e execute na VPS worker.

O comando será gerado automaticamente pelo Docker e terá uma estrutura parecida com:

```txt
docker swarm join --token TOKEN_DO_SWARM IP_DO_MANAGER:2377
```

Esse comando conecta a VPS worker ao cluster Docker Swarm.

Se o firewall estiver configurado corretamente e a comunicação entre as VPS estiver funcionando, a máquina será adicionada ao cluster.

---

## 8. Relação entre manager e worker

Depois que o worker entra no Swarm, a estrutura passa a funcionar de forma coordenada.

O manager continua sendo responsável por:

- Controlar o cluster;
- Gerenciar stacks;
- Distribuir tarefas;
- Coordenar serviços;
- Manter o estado desejado da infraestrutura.

O worker passa a ser responsável por:

- Executar tarefas;
- Rodar serviços distribuídos;
- Participar da rede do Swarm;
- Responder às instruções do manager.

Representação simples:

```txt
manager-01
   |
   | coordena
   v
worker-01
```

---

## 9. Cuidados com firewall

Para que o worker consiga entrar no Swarm, o firewall precisa permitir a comunicação entre as VPS.

As portas relacionadas ao Docker Swarm devem estar liberadas apenas entre os servidores do cluster.

Portas importantes para comunicação do Swarm:

```txt
2377/TCP
7946/TCP
7946/UDP
4789/UDP
```

A ideia não é abrir essas portas para o mundo, mas permitir que manager e worker conversem entre si.

Exemplo conceitual:

```txt
manager-01 <-> worker-01
```

Preferencialmente, essa comunicação deve acontecer pela rede privada.

Se o firewall estiver bloqueando a comunicação entre os servidores, o worker pode não conseguir entrar no cluster.

---

## 10. Cuidados com tokens

O comando gerado por:

```bash
docker swarm join-token worker
```

contém um token que permite adicionar novas máquinas ao Swarm.

Por isso, ele deve ser tratado como dado sensível.

Boas práticas:

- Não publicar token real no GitHub;
- Não compartilhar o token em locais públicos;
- Usar placeholders em documentação;
- Gerar novo token caso o antigo seja exposto;
- Copiar o comando apenas para a VPS que será adicionada como worker.

Na documentação pública, use exemplos genéricos como:

```txt
TOKEN_DO_SWARM
IP_DO_MANAGER
```

---

## 11. Boas práticas

Ao adicionar workers ao Swarm, é importante manter a organização da infraestrutura.

Boas práticas recomendadas:

- Instalar o Docker na worker antes de tentar entrar no Swarm;
- Configurar firewall antes de executar o join;
- Usar rede privada sempre que possível;
- Separar papéis entre servidores;
- Manter nomes claros para as VPS;
- Não publicar tokens reais;
- Não expor portas internas do Swarm para o mundo;
- Documentar qual função cada VPS exerce;
- Evitar fazer alterações críticas diretamente pelo Portainer;
- Versionar stacks e configurações no GitHub.

Exemplo de organização:

```txt
manager-01    -> coordenação do Swarm, Traefik e Portainer
worker-01     -> execução de serviços
db-server-01  -> banco de dados ou serviços internos
```

---

## 12. Checklist de configuração

Antes de considerar o worker adicionado corretamente, valide:

- [ ] VPS worker criada;
- [ ] Debian 12 instalado na worker;
- [ ] Firewall da worker configurado;
- [ ] Comunicação com o manager liberada;
- [ ] Docker instalado na worker;
- [ ] Serviços do Docker habilitados na worker;
- [ ] Token gerado no manager com `docker swarm join-token worker`;
- [ ] Comando gerado pelo manager copiado;
- [ ] Comando executado na VPS worker;
- [ ] Worker conectado ao cluster;
- [ ] Token real não publicado no GitHub;
- [ ] Papéis dos servidores documentados.

---

## 13. Próximos passos

Após adicionar workers ao Docker Swarm, a infraestrutura já possui uma base mais preparada para executar aplicações em containers de forma distribuída.

Próximos caminhos possíveis:

- Criar stacks de aplicações;
- Subir serviços internos;
- Configurar banco de dados;
- Criar volumes persistentes;
- Configurar backups;
- Monitorar serviços pelo Portainer;
- Revisar regras de firewall;
- Validar comunicação entre serviços.

---

## Navegação

- [Anterior: 06. Instalação e configuração do Portainer](06-portainer.md)
- [Voltar para o README principal](../README.md)
