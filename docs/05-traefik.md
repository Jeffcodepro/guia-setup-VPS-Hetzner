# 05. Configuração do Traefik

Este documento apresenta a configuração inicial do **Traefik** em um ambiente com **Docker Swarm**.

O objetivo desta etapa é utilizar o Traefik como proxy reverso da infraestrutura, permitindo que aplicações e serviços sejam acessados por domínio, com entrada centralizada pelas portas HTTP e HTTPS.

Neste projeto, a stack do Traefik será mantida em arquivos separados, permitindo escolher entre diferentes versões de configuração.

---

## Sumário

- [1. Visão geral](#1-visão-geral)
- [2. O que é o Traefik](#2-o-que-é-o-traefik)
- [3. Papel do Traefik na infraestrutura](#3-papel-do-traefik-na-infraestrutura)
- [4. Dependência da versão escolhida](#4-dependência-da-versão-escolhida)
- [5. Arquivos de stack do Traefik](#5-arquivos-de-stack-do-traefik)
- [6. Download da imagem do Traefik](#6-download-da-imagem-do-traefik)
- [7. Deploy da stack do Traefik v2](#7-deploy-da-stack-do-traefik-v2)
- [8. Deploy da stack do Traefik v3](#8-deploy-da-stack-do-traefik-v3)
- [9. Bloco utilizado no setup](#9-bloco-utilizado-no-setup)
- [10. Explicação dos comandos](#10-explicação-dos-comandos)
- [11. Cuidados importantes](#11-cuidados-importantes)
- [12. Checklist de configuração](#12-checklist-de-configuração)
- [13. Próximos passos](#13-próximos-passos)

---

## 1. Visão geral

O Traefik será utilizado como proxy reverso da infraestrutura.

Em uma arquitetura com Docker Swarm, ele recebe as requisições externas nas portas `80` e `443` e encaminha o tráfego para os serviços internos publicados no cluster.

Fluxo simplificado:

```txt
Internet
   |
   v
Traefik
   |
   v
Serviços no Docker Swarm
```

Essa abordagem evita que cada aplicação precise expor uma porta pública própria.

Em vez disso, o Traefik centraliza a entrada pública e direciona as requisições com base em domínios, subdomínios e regras definidas nas stacks.

---

## 2. O que é o Traefik

O Traefik é um proxy reverso moderno, muito utilizado em ambientes com containers.

Ele consegue se integrar ao Docker e ao Docker Swarm para identificar serviços e rotear requisições automaticamente com base nas configurações definidas.

No contexto deste projeto, o Traefik será responsável por:

- Receber tráfego HTTP;
- Receber tráfego HTTPS;
- Redirecionar HTTP para HTTPS, quando configurado na stack;
- Gerenciar certificados via Let's Encrypt, quando configurado;
- Encaminhar requisições para aplicações internas;
- Trabalhar conectado à rede pública do Swarm;
- Servir como entrada principal da infraestrutura.

---

## 3. Papel do Traefik na infraestrutura

Neste setup, o Traefik atua como a porta de entrada das aplicações.

As portas públicas do servidor ficam concentradas principalmente em:

```txt
80/TCP
443/TCP
```

Essas portas recebem o tráfego externo.

Depois disso, o Traefik encaminha a requisição para o serviço correto dentro do Docker Swarm.

Exemplo:

```txt
app.seudominio.com
        |
        v
     Traefik
        |
        v
 Serviço da aplicação
```

Outro exemplo:

```txt
painel.seudominio.com
        |
        v
     Traefik
        |
        v
     Portainer
```

Essa estrutura ajuda a manter a infraestrutura mais organizada, porque o acesso externo fica centralizado.

---

## 4. Dependência da versão escolhida

A configuração do Traefik depende da versão escolhida para a aplicação.

Neste repositório, a ideia é manter duas opções de stack:

- Traefik v2;
- Traefik v3.

A pessoa deve escolher qual versão deseja utilizar e executar o deploy correspondente.

A versão escolhida precisa ser compatível com o arquivo de stack utilizado.

Por exemplo:

```txt
traefik-v2.yaml
traefik-v3.yaml
```

Se a pessoa escolher a stack v2, deve executar o comando referente ao arquivo `traefik-v2.yaml`.

Se a pessoa escolher a stack v3, deve executar o comando referente ao arquivo `traefik-v3.yaml`.

---

## 5. Arquivos de stack do Traefik

Os arquivos de stack ficam separados da documentação principal.

Estrutura esperada:

```txt
stacks/
└── traefik/
    ├── traefik-v2.yaml
    └── traefik-v3.yaml
```

Arquivos:

- [Traefik v2](../stacks/traefik/traefik-v2.yaml)
- [Traefik v3](../stacks/traefik/traefik-v3.yaml)

A ideia é manter os arquivos YAML versionados no GitHub, facilitando manutenção, comparação entre versões e reaproveitamento em outros ambientes.

> Importante: o nome do arquivo usado no comando precisa ser igual ao nome real do arquivo salvo no repositório e no servidor.

---

## 6. Download da imagem do Traefik

Antes de executar a stack, é possível baixar a imagem do Traefik que será utilizada.

O comando utilizado neste setup foi:

```bash
# Faz o download da imagem do traefik v2
docker pull traefik:v3.6.1
```

Esse comando baixa a imagem `traefik:v3.6.1`.

A imagem baixada será usada posteriormente no deploy da stack, dependendo da versão configurada no arquivo YAML.

> Observação: o comentário do bloco informa "traefik v2", mas a imagem usada no comando é `traefik:v3.6.1`.
> Como este guia preserva os comandos exatamente como foram utilizados no setup, o bloco foi mantido sem alteração.

---

## 7. Deploy da stack do Traefik v2

Para executar a stack do Traefik v2, utilize o comando correspondente ao arquivo `traefik-v2.yaml`.

```bash
# Executa o Stack do Traefik v2
docker stack deploy --prune --detach=false --resolve-image always -c traefik-v2.yaml traefik
```

Esse comando faz o deploy da stack chamada `traefik`.

O arquivo utilizado como base será:

```txt
traefik-v2.yaml
```

---

## 8. Deploy da stack do Traefik v3

Para executar a stack do Traefik v3, utilize o comando correspondente ao arquivo `traefik-v3.yaml`.

```bash
# Executa o Stack do Traefik v3
docker stack deploy --prune --detach=false --resolve-image always -c traefik-v3.yaml traefik
```

Esse comando também faz o deploy da stack chamada `traefik`.

O arquivo utilizado como base será:

```txt
traefik-v3.yaml
```

A diferença entre usar v2 ou v3 estará no conteúdo do arquivo YAML escolhido.

---

## 9. Bloco utilizado no setup

Este é o bloco utilizado para baixar a imagem do Traefik e executar a stack conforme a versão escolhida.

```bash
#!/bin/bash

# Faz o download da imagem do traefik v2
docker pull traefik:v3.6.1

# Executa o Stack do Traefik v2
docker stack deploy --prune --detach=false --resolve-image always -c traefik-v2.yaml traefik

# Executa o Stack do Traefik v3
docker stack deploy --prune --detach=false --resolve-image always -c traefik-v3.yaml traefik
```

A pessoa deve executar o comando de deploy correspondente à versão que deseja utilizar.

Ou seja, se for usar a stack v2, execute o comando da v2.

Se for usar a stack v3, execute o comando da v3.

---

## 10. Explicação dos comandos

### Shebang do script

```bash
#!/bin/bash
```

Indica que o script deve ser interpretado pelo Bash.

---

### Download da imagem

```bash
docker pull traefik:v3.6.1
```

Faz o download da imagem do Traefik definida no comando.

---

### Deploy da stack v2

```bash
docker stack deploy --prune --detach=false --resolve-image always -c traefik-v2.yaml traefik
```

Esse comando executa o deploy da stack `traefik` usando o arquivo `traefik-v2.yaml`.

Parâmetros utilizados:

| Parâmetro | Função |
|---|---|
| `docker stack deploy` | Faz o deploy de uma stack no Docker Swarm |
| `--prune` | Remove serviços antigos que não estão mais definidos no arquivo da stack |
| `--detach=false` | Mantém o processo aguardando o resultado do deploy |
| `--resolve-image always` | Resolve a imagem antes do deploy |
| `-c traefik-v2.yaml` | Define o arquivo YAML da stack |
| `traefik` | Define o nome da stack |

---

### Deploy da stack v3

```bash
docker stack deploy --prune --detach=false --resolve-image always -c traefik-v3.yaml traefik
```

Esse comando executa o deploy da stack `traefik` usando o arquivo `traefik-v3.yaml`.

A estrutura do comando é a mesma da v2, mudando apenas o arquivo utilizado.

---

## 11. Cuidados importantes

Antes de executar o deploy do Traefik, valide:

- Docker instalado no servidor manager;
- Docker Swarm iniciado;
- Rede `network_swarm_public` criada;
- Firewall liberando as portas `80/TCP` e `443/TCP`;
- Arquivo YAML da versão escolhida disponível no servidor;
- Domínio ou subdomínio apontando corretamente para o servidor;
- E-mail configurado corretamente na stack, caso esteja usando Let's Encrypt;
- Nome da rede no YAML igual ao nome da rede criada no Swarm;
- Apenas uma versão da stack deve ser escolhida para o ambiente.

Também é importante manter as stacks versionadas no GitHub e evitar alterações manuais diretamente na VPS ou pelo Portainer.

---

## 12. Checklist de configuração

Antes de avançar para o Portainer, valide:

- [ ] Docker instalado;
- [ ] Docker Swarm iniciado;
- [ ] Rede `network_swarm_public` criada;
- [ ] Arquivo `traefik-v2.yaml` criado, caso use Traefik v2;
- [ ] Arquivo `traefik-v3.yaml` criado, caso use Traefik v3;
- [ ] Versão do Traefik escolhida;
- [ ] Comando de deploy correspondente executado;
- [ ] Portas `80/TCP` e `443/TCP` liberadas no firewall;
- [ ] Domínio ou subdomínio apontando para o servidor;
- [ ] Nome da rede conferido no arquivo YAML;
- [ ] Dados sensíveis removidos antes de publicar no GitHub.

---

## 13. Próximos passos

Após configurar o Traefik, o próximo passo é configurar o Portainer.

Continue em:

[06. Instalação e configuração do Portainer](06-portainer.md)

---

## Navegação

- [Anterior: 04. Configuração do Docker Swarm](04-docker-swarm.md)
- [Voltar para o README principal](../README.md)
- [Próximo: 06. Instalação e configuração do Portainer](06-portainer.md)
