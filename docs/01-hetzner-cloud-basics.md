# 01. Fundamentos da Hetzner Cloud

Este documento apresenta os conceitos e etapas iniciais para criação de uma infraestrutura VPS utilizando **Hetzner Cloud** e **Debian 12**.

O objetivo desta etapa é preparar a base da infraestrutura antes da instalação de ferramentas como Docker, Docker Swarm, Traefik e Portainer.

---

## Sumário

- [1. Visão geral](#1-visão-geral)
- [2. Criação do projeto na Hetzner](#2-criação-do-projeto-na-hetzner)
- [3. Escolha da localização do servidor](#3-escolha-da-localização-do-servidor)
- [4. Configuração do IP primário](#4-configuração-do-ip-primário)
- [5. Uso de IPv4 e IPv6](#5-uso-de-ipv4-e-ipv6)
- [6. Configuração de rede privada](#6-configuração-de-rede-privada)
- [7. Placement Groups](#7-placement-groups)
- [8. Criação de um servidor VPS](#8-criação-de-um-servidor-vps)
- [9. Acesso ao servidor via SSH](#9-acesso-ao-servidor-via-ssh)
- [10. Separação entre aplicação e banco de dados](#10-separação-entre-aplicação-e-banco-de-dados)
- [11. Exemplo de arquitetura](#11-exemplo-de-arquitetura)
- [12. Desligamento seguro](#12-desligamento-seguro)
- [13. Snapshots](#13-snapshots)
- [14. Backups](#14-backups)
- [15. Checklist inicial](#15-checklist-inicial)
- [16. Próximos passos](#16-próximos-passos)

---

## 1. Visão geral

Ao criar uma infraestrutura em VPS, é importante pensar além da simples criação de uma máquina virtual.

Uma boa configuração inicial deve considerar:

- Localização do servidor;
- Latência para os usuários finais;
- Configuração de IP público;
- Rede privada entre servidores;
- Separação entre aplicação e banco de dados;
- Segurança no acesso via SSH;
- Estratégia de snapshots;
- Estratégia de backups;
- Organização dos papéis de cada servidor.

Neste guia, a infraestrutura será baseada em:

- Hetzner Cloud como provedor de VPS;
- Debian 12 como sistema operacional;
- Rede privada para comunicação interna;
- Separação entre servidor de aplicação e servidor de banco de dados;
- Docker Swarm como próxima etapa da configuração.

---

## 2. Criação do projeto na Hetzner

Na Hetzner Cloud, o primeiro passo recomendado é criar um projeto específico para organizar os recursos da infraestrutura.

Um projeto pode conter:

- Servidores VPS;
- IPs primários;
- Redes privadas;
- Firewalls;
- Volumes;
- Snapshots;
- Placement Groups;
- Chaves SSH.

Criar um projeto separado ajuda a manter a infraestrutura mais organizada, principalmente quando existem ambientes diferentes, como:

```txt
production
staging
development
```

Ou, em português:

```txt
producao
homologacao
desenvolvimento
```

Para projetos pequenos, também é possível organizar por cliente ou por aplicação:

```txt
cliente-x-app
cliente-x-database
```

---

## 3. Escolha da localização do servidor

A primeira decisão importante ao criar um servidor é escolher a região.

O ideal é selecionar uma localização que ofereça a menor latência possível para os usuários finais da aplicação.

Por exemplo, se a maior parte dos usuários está no Brasil, é importante escolher a região que entregue o melhor tempo de resposta disponível a partir da América do Sul.

Dependendo do provedor, pode não existir uma região local próxima dos usuários. Nesse caso, o melhor caminho é escolher a região mais estável e com menor latência disponível para a necessidade da aplicação.

Ao escolher a região, considere:

- Distância geográfica dos usuários;
- Latência esperada;
- Disponibilidade dos tipos de servidores;
- Custo dos recursos;
- Necessidade de redundância;
- Possibilidade de escalar no futuro.

---

## 4. Configuração do IP primário

O IP primário é o endereço público associado ao servidor em nuvem.

Ele pode ser utilizado para:

- Acessar a VPS via SSH;
- Apontar registros DNS;
- Publicar aplicações na internet;
- Manter um endpoint público estável;
- Reatribuir o IP a outro servidor quando necessário.

Em ambientes de produção, trocar o IP público com frequência pode gerar problemas com:

- Propagação de DNS;
- Integrações externas;
- Regras de firewall;
- Serviços de terceiros;
- Certificados;
- Liberações de acesso por IP.

Por isso, utilizar um IP primário ajuda a manter maior previsibilidade na infraestrutura.

Também é importante observar a reputação do IP. Caso um IP tenha sido usado anteriormente para spam, bots ou atividades abusivas, ele pode possuir uma reputação negativa.

Essa análise é especialmente importante quando o servidor será usado para:

- Envio de e-mails;
- APIs públicas;
- Aplicações acessadas por clientes;
- Serviços que dependem de reputação de rede.

---

## 5. Uso de IPv4 e IPv6

Para comunicação interna entre servidores, uma abordagem simples e previsível é utilizar endereços IPv4 privados fornecidos pela rede privada.

Isso facilita a configuração de:

- Banco de dados;
- Docker;
- Docker Swarm;
- APIs internas;
- Regras de firewall;
- Comunicação entre aplicação e serviços internos.

O IPv6 também pode ser utilizado, principalmente em comunicação pública, mas deve ser configurado com atenção.

Em muitos ambientes, utilizar IPv4 privado para comunicação interna é mais simples de administrar.

Exemplo de fluxo:

```txt
Servidor da Aplicação  ->  IPv4 privado  ->  Servidor do Banco de Dados
Internet Pública       ->  IPv4 público   ->  Servidor da Aplicação
```

O banco de dados não deve ser exposto diretamente à internet pública, a menos que exista uma necessidade técnica muito específica e uma configuração segura para isso.

---

## 6. Configuração de rede privada

Após configurar o IP primário, o próximo passo é criar uma rede privada.

Na Hetzner Cloud, a rede privada permite que servidores se comuniquem entre si usando endereços internos.

Essa abordagem melhora a segurança e a organização da infraestrutura, porque os serviços internos não precisam ser expostos diretamente à internet.

Exemplo de rede privada:

```txt
Rede privada: 10.0.0.0/16

Servidor da aplicação: 10.0.0.2
Servidor do banco:     10.0.0.3
```

Benefícios da rede privada:

- Comunicação interna entre servidores;
- Menor exposição pública;
- Melhor organização da infraestrutura;
- Gerenciamento mais simples de firewall;
- Acesso mais seguro ao banco de dados;
- Possibilidade de separar papéis entre servidores.

Uma estrutura comum seria:

```txt
app-server-01  -> público e privado
db-server-01   -> apenas privado ou com acesso público altamente restrito
```

O servidor da aplicação pode receber tráfego público, enquanto o banco de dados deve ser acessado preferencialmente apenas pela rede privada.

---

## 7. Placement Groups

Os **Placement Groups** ajudam a melhorar a disponibilidade da infraestrutura.

Ao trabalhar com mais de um servidor, é possível usar Placement Groups para distribuir as VPS em hosts físicos diferentes.

Isso reduz o risco de múltiplos servidores serem afetados ao mesmo tempo caso uma máquina física entre em manutenção ou apresente falha.

Exemplo em um ambiente com Docker Swarm:

```txt
Manager Node  -> Host físico A
Worker Node 1 -> Host físico B
Worker Node 2 -> Host físico C
```

Dessa forma, se um host físico for afetado, a chance de toda a infraestrutura sair do ar ao mesmo tempo é menor.

Placement Groups são especialmente úteis em cenários com:

- Docker Swarm;
- Aplicações com múltiplos nós;
- Separação entre aplicação e banco de dados;
- Ambientes de produção;
- Estratégias de alta disponibilidade.

Mesmo em ambientes pequenos, esse recurso ajuda a criar uma base mais preparada para crescimento.

---

## 8. Criação de um servidor VPS

Para criar um novo servidor, acesse o painel da Hetzner Cloud e escolha a opção de adicionar um servidor.

Durante a criação, é importante definir:

- Região;
- Tipo de servidor;
- Sistema operacional;
- Chave SSH;
- Rede privada;
- Placement Group;
- IP primário;
- Nome do servidor.

Nesta configuração, foi utilizado o **Debian 12** como sistema operacional.

O Debian é uma boa escolha para ambientes VPS porque é:

- Estável;
- Leve;
- Amplamente usado em servidores;
- Adequado para ambientes próximos de produção;
- Compatível com Docker e ferramentas de infraestrutura.

Exemplo de padrão de nomes:

```txt
app-server-01
db-server-01
worker-server-01
manager-server-01
```

Ter um padrão de nomes facilita a administração da infraestrutura conforme o ambiente cresce.

---

## 9. Acesso ao servidor via SSH

Após criar o servidor, será necessário acessá-lo via SSH.

Caso uma chave SSH não tenha sido configurada no momento da criação, a Hetzner pode enviar os dados de acesso por e-mail.

Para acessar o servidor pelo terminal:

```bash
ssh root@IP_PUBLICO_DO_SERVIDOR
```

Exemplo:

```bash
ssh root@123.123.123.123
```

No primeiro acesso, o terminal pode perguntar se você confia na assinatura do servidor.

Exemplo de mensagem:

```txt
Are you sure you want to continue connecting?
```

Ao confirmar, o servidor será adicionado à lista de hosts conhecidos da sua máquina local.

Ferramentas como o Termius também podem ser utilizadas para organizar visualmente múltiplos servidores, facilitando o gerenciamento de ambientes com várias VPS.

> Boa prática: após o primeiro acesso, é recomendado criar um usuário não-root, configurar chave SSH e restringir o acesso direto como root quando apropriado.

---

## 10. Separação entre aplicação e banco de dados

Uma boa prática em ambientes de produção é separar o servidor da aplicação do servidor do banco de dados.

Em vez de executar tudo na mesma VPS, uma arquitetura mais organizada seria:

```txt
Servidor da Aplicação
- Código-fonte
- Containers Docker
- Servidor web
- Proxy reverso
- Logs
- Serviços da aplicação

Servidor do Banco de Dados
- PostgreSQL/MySQL
- Arquivos do banco
- Backups
- Menor quantidade possível de serviços extras
```

Essa separação ajuda em:

- Desempenho;
- Segurança;
- Escalabilidade;
- Manutenção;
- Estratégia de backup;
- Redução de conflitos de recursos.

O servidor de banco de dados deve permanecer o mais limpo possível.

Já o servidor da aplicação pode conter mais ferramentas operacionais, código, containers, logs e serviços auxiliares.

Essa separação também evita que o crescimento de logs, imagens Docker ou arquivos da aplicação prejudique diretamente o desempenho do banco.

---

## 11. Exemplo de arquitetura

Uma arquitetura inicial simples e organizada pode ser representada assim:

```txt
                Internet Pública
                       |
                       v
              Servidor da Aplicação
                IPv4 público
                       |
                 Rede Privada
                       |
                       v
              Servidor do Banco
                IPv4 privado
```

Nesse modelo:

- A internet pública acessa apenas o servidor da aplicação;
- O servidor da aplicação se comunica com o banco pela rede privada;
- O banco de dados não fica exposto publicamente;
- O firewall controla quais portas podem ser acessadas;
- A infraestrutura fica mais segura e organizada.

---

## 12. Desligamento seguro

Ao desligar um servidor, é melhor utilizar a opção de **shutdown** seguro em vez de forçar o desligamento da máquina.

O shutdown permite que o sistema operacional, containers, banco de dados e outros processos sejam encerrados corretamente.

Recomendado:

```txt
Shutdown
```

Evitar quando possível:

```txt
Power off
Power cycle
```

Desligamentos forçados podem aumentar o risco de:

- Corrupção de arquivos;
- Interrupção de transações do banco de dados;
- Inconsistências na aplicação;
- Problemas em containers;
- Falhas na inicialização posterior.

Antes de desligar uma VPS que executa banco de dados ou containers importantes, é recomendado validar se os serviços foram encerrados corretamente.

---

## 13. Snapshots

Um snapshot é uma cópia instantânea do servidor em um determinado momento.

Snapshots são úteis antes de:

- Grandes atualizações na aplicação;
- Alterações no banco de dados;
- Atualizações do sistema operacional;
- Mudanças em Docker ou infraestrutura;
- Migração de servidor;
- Upgrade de plano;
- Testes que podem impactar o ambiente.

Processo recomendado antes de uma grande alteração:

```txt
1. Fazer shutdown seguro do servidor
2. Criar um snapshot
3. Ligar o servidor novamente
4. Aplicar as alterações necessárias
5. Validar a aplicação
```

Snapshots ajudam a restaurar rapidamente o estado anterior da máquina em caso de problema.

Porém, snapshots não devem ser tratados como substitutos de backups, principalmente quando existe banco de dados envolvido.

---

## 14. Backups

Snapshots são úteis, mas não são a mesma coisa que backups de banco de dados.

Para bancos de dados, é importante criar rotinas específicas de backup.

Exemplo com PostgreSQL:

```bash
pg_dump nome_do_banco > backup.sql
```

Uma boa estratégia de backup deve considerar:

- Backups automáticos;
- Armazenamento externo;
- Rotação de backups;
- Testes de restauração;
- Dumps específicos do banco de dados;
- Uso de snapshots antes de alterações de infraestrutura;
- Separação entre backup da aplicação e backup do banco.

Um backup só é realmente confiável se já foi testado em um processo de restauração.

---

## 15. Checklist inicial

Antes de avançar para instalação do Docker e configuração do Swarm, valide:

- [ ] Projeto criado na Hetzner Cloud;
- [ ] Região escolhida;
- [ ] IP primário configurado;
- [ ] Rede privada criada;
- [ ] Servidor criado com Debian 12;
- [ ] Acesso SSH validado;
- [ ] Chave SSH configurada, se aplicável;
- [ ] Nome dos servidores definido;
- [ ] Separação entre aplicação e banco planejada;
- [ ] Banco de dados não exposto publicamente;
- [ ] Estratégia de snapshots definida;
- [ ] Estratégia de backups planejada;
- [ ] Placement Group configurado, se necessário;
- [ ] Firewall planejado para a próxima etapa.

---

## 16. Próximos passos

Após concluir os fundamentos da Hetzner Cloud, o próximo passo é configurar o firewall.

Continue em:

[02. Firewall e segurança de rede](02-firewall.md)

---

## Navegação

- [Voltar para o README principal](../README.md)
- [Próximo: 02. Firewall e segurança de rede](02-firewall.md)
