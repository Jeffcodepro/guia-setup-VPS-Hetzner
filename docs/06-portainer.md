# 06. Instalação e configuração do Portainer

Este documento apresenta a instalação e configuração inicial do **Portainer** em um ambiente com **Docker Swarm**.

O objetivo desta etapa é utilizar o Portainer como uma interface visual para gerenciar o ambiente Docker, facilitando a visualização de containers, serviços, stacks, volumes, redes e nós do Swarm.

Os comandos utilizados neste documento seguem exatamente o bloco aplicado no setup.

---

## Sumário

- [1. Visão geral](#1-visão-geral)
- [2. O que é o Portainer](#2-o-que-é-o-portainer)
- [3. Papel do Portainer na infraestrutura](#3-papel-do-portainer-na-infraestrutura)
- [4. Configuração de DNS antes do deploy](#4-configuração-de-dns-antes-do-deploy)
- [5. Arquivo de stack do Portainer](#5-arquivo-de-stack-do-portainer)
- [6. Download da imagem do Portainer](#6-download-da-imagem-do-portainer)
- [7. Deploy da stack do Portainer](#7-deploy-da-stack-do-portainer)
- [8. Bloco utilizado no setup](#8-bloco-utilizado-no-setup)
- [9. Explicação dos comandos](#9-explicação-dos-comandos)
- [10. Primeiro acesso ao Portainer](#10-primeiro-acesso-ao-portainer)
- [11. Atualização do Portainer](#11-atualização-do-portainer)
- [12. Cuidados importantes](#12-cuidados-importantes)
- [13. Checklist de configuração](#13-checklist-de-configuração)
- [14. Próximos passos](#14-próximos-passos)

---

## 1. Visão geral

O Portainer será utilizado como painel administrativo para gerenciar o ambiente Docker.

Embora seja possível administrar o Docker totalmente pela linha de comando, o Portainer facilita o processo por meio de uma interface gráfica.

Com ele, é possível visualizar e gerenciar:

- Containers;
- Imagens;
- Volumes;
- Redes;
- Stacks;
- Serviços;
- Nós do Docker Swarm;
- Ambientes conectados ao Docker.

Neste projeto, o Portainer será executado como uma stack dentro do Docker Swarm.

---

## 2. O que é o Portainer

O Portainer é uma ferramenta de gerenciamento visual para Docker.

Ele funciona como uma interface gráfica conectada ao ambiente Docker, permitindo administrar vários recursos sem precisar executar todos os comandos manualmente no terminal.

Na prática, ele ajuda a economizar tempo porque permite visualizar o estado da infraestrutura de forma mais simples.

O Portainer não substitui o conhecimento de Docker, mas facilita a operação diária do ambiente.

---

## 3. Papel do Portainer na infraestrutura

Neste setup, o Portainer será usado para facilitar o gerenciamento do Docker Swarm.

Ele pode ajudar na administração de:

```txt
Docker Swarm
Stacks
Serviços
Containers
Volumes
Redes
Nodes
```

Exemplo conceitual:

```txt
Administrador
     |
     v
Portainer
     |
     v
Docker Swarm
```

A ideia é usar o Portainer como apoio visual, mas manter os arquivos principais de configuração versionados no GitHub.

Ou seja, as alterações importantes devem continuar sendo feitas nos arquivos de stack, e não diretamente de forma manual no painel.

---

## 4. Configuração de DNS antes do deploy

Antes de subir o Portainer, é importante configurar o DNS do painel.

A ordem recomendada é:

```txt
1. Configurar DNS
2. Aguardar ou validar propagação
3. Subir a stack do Portainer
4. Acessar o painel
5. Criar o usuário administrador
```

Essa ordem ajuda a evitar problemas de acesso após o deploy.

Uma boa prática é usar um subdomínio específico para o painel.

Exemplo:

```txt
painel.seudominio.com
```

A ideia é evitar nomes muito acoplados ao serviço interno e utilizar um endereço claro para administração.

---

## 5. Arquivo de stack do Portainer

O deploy do Portainer será feito a partir de um arquivo de stack.

Neste setup, o arquivo utilizado é:

```txt
portainer.yaml
```

Esse arquivo deve conter a configuração necessária para subir o Portainer no Docker Swarm.

O comando de deploy depende desse arquivo estar disponível no diretório onde o comando será executado.

---

## 6. Download da imagem do Portainer

Antes de executar a stack, é feito o download da imagem do Portainer.

O comando utilizado neste setup foi:

```bash
docker pull portainer/portainer-ce:sts
```

Esse comando baixa a imagem `portainer/portainer-ce:sts`.

A imagem baixada será utilizada no deploy da stack do Portainer, conforme definido no arquivo `portainer.yaml`.

---

## 7. Deploy da stack do Portainer

Após baixar a imagem e preparar o arquivo `portainer.yaml`, a stack do Portainer pode ser executada no Docker Swarm.

O comando utilizado neste setup foi:

```bash
docker stack deploy --prune --detach=false --resolve-image always -c portainer.yaml portainer
```

Esse comando faz o deploy da stack chamada:

```txt
portainer
```

usando como base o arquivo:

```txt
portainer.yaml
```

---

## 8. Bloco utilizado no setup

Este é o bloco utilizado para baixar a imagem do Portainer e executar a stack.

```bash
#!/bin/bash

docker pull portainer/portainer-ce:sts

docker stack deploy --prune --detach=false --resolve-image always -c portainer.yaml portainer
```

Esse bloco deve ser executado no ambiente em que o Docker Swarm já foi iniciado e onde o arquivo `portainer.yaml` está disponível.

---

## 9. Explicação dos comandos

### Shebang do script

```bash
#!/bin/bash
```

Indica que o script deve ser interpretado pelo Bash.

---

### Download da imagem do Portainer

```bash
docker pull portainer/portainer-ce:sts
```

Faz o download da imagem do Portainer Community Edition com a tag `sts`.

---

### Deploy da stack do Portainer

```bash
docker stack deploy --prune --detach=false --resolve-image always -c portainer.yaml portainer
```

Esse comando executa o deploy da stack `portainer`.

Parâmetros utilizados:

| Parâmetro | Função |
|---|---|
| `docker stack deploy` | Faz o deploy de uma stack no Docker Swarm |
| `--prune` | Remove serviços antigos que não estão mais definidos no arquivo da stack |
| `--detach=false` | Mantém o processo aguardando o resultado do deploy |
| `--resolve-image always` | Resolve a imagem antes do deploy |
| `-c portainer.yaml` | Define o arquivo YAML da stack |
| `portainer` | Define o nome da stack |

---

## 10. Primeiro acesso ao Portainer

Após subir a stack, é importante acessar o painel do Portainer rapidamente.

O Portainer possui um período inicial para criação do usuário administrador. Caso esse tempo expire, o acesso inicial pode travar e será necessário ajustar o ambiente.

Durante o primeiro acesso:

- Crie o usuário administrador;
- Use uma senha forte;
- Evite nomes de usuário muito óbvios;
- Guarde as credenciais com segurança;
- Verifique se o ambiente Docker Swarm foi identificado corretamente.

O ideal é fazer esse primeiro acesso logo após o deploy.

---

## 11. Atualização do Portainer

Para atualizar o Portainer, a lógica deve ser parecida com a utilizada nas outras stacks do Swarm.

A recomendação é evitar alterações manuais diretamente no servidor ou diretamente pelo painel.

O fluxo ideal é:

```txt
1. Alterar o arquivo de stack localmente
2. Versionar a alteração no GitHub
3. Enviar a stack atualizada para o servidor
4. Executar novamente o deploy da stack
```

Outro ponto importante é manter compatibilidade entre o Portainer e seus componentes.

Caso exista Portainer Agent no ambiente, o ideal é manter o Portainer Server e o Portainer Agent em versões compatíveis.

---

## 12. Cuidados importantes

Antes de subir o Portainer, valide:

- Docker instalado;
- Docker Swarm iniciado;
- Traefik configurado, se o acesso for por domínio;
- DNS do painel configurado;
- Arquivo `portainer.yaml` disponível;
- Firewall configurado;
- Portas administrativas protegidas;
- Senha forte para o usuário administrador;
- Stack versionada no GitHub.

Boas práticas:

- Não expor painel administrativo sem necessidade;
- Preferir acesso por domínio com HTTPS;
- Evitar alterações manuais diretamente no Portainer;
- Manter o arquivo `portainer.yaml` versionado;
- Atualizar Portainer e Agent de forma compatível;
- Não publicar senhas, tokens ou dados sensíveis no GitHub.

---

## 13. Checklist de configuração

Antes de avançar para a adição de workers, valide:

- [ ] Docker instalado;
- [ ] Docker Swarm iniciado;
- [ ] Traefik configurado, se aplicável;
- [ ] DNS do painel configurado;
- [ ] Arquivo `portainer.yaml` disponível;
- [ ] Imagem `portainer/portainer-ce:sts` baixada;
- [ ] Stack `portainer` executada;
- [ ] Primeiro acesso ao painel realizado;
- [ ] Usuário administrador criado;
- [ ] Senha forte configurada;
- [ ] Ambiente Docker Swarm reconhecido pelo Portainer;
- [ ] Stack versionada no GitHub;
- [ ] Dados sensíveis removidos antes de publicar qualquer arquivo.

---

## 14. Próximos passos

Após configurar o Portainer, o próximo passo é adicionar workers ao Docker Swarm.

Continue em:

[07. Adicionando workers ao Docker Swarm](07-adding-workers.md)

---

## Navegação

- [Anterior: 05. Configuração do Traefik](05-traefik.md)
- [Voltar para o README principal](../README.md)
- [Próximo: 07. Adicionando workers ao Docker Swarm](07-adding-workers.md)
