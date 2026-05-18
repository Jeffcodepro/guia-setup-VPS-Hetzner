# Guia de Deploy em VPS com Hetzner

Este repositório documenta uma configuração prática de infraestrutura utilizando a Hetzner Cloud e Debian 12, com foco na criação de servidores VPS, configuração de rede privada, acesso via SSH, separação entre aplicação e banco de dados, snapshots e boas práticas de deploy.

O objetivo é demonstrar uma compreensão prática sobre infraestrutura em nuvem, gerenciamento de servidores, redes, segurança e operação de aplicações em ambiente próximo de produção.

---

## Sumário

- [Visão geral](#visão-geral)
- [1. Escolha da localização do servidor](#1-escolha-da-localização-do-servidor)
- [2. Configuração do IP primário](#2-configuração-do-ip-primário)
- [3. Uso de IPv4 e IPv6](#3-uso-de-ipv4-e-ipv6)
- [4. Configuração de rede privada](#4-configuração-de-rede-privada)
- [5. Placement Groups](#5-placement-groups)
- [6. Criação de um servidor VPS](#6-criação-de-um-servidor-vps)
- [7. Acesso ao servidor via SSH](#7-acesso-ao-servidor-via-ssh)
- [8. Separação entre aplicação e banco de dados](#8-separação-entre-aplicação-e-banco-de-dados)
- [9. Exemplo de arquitetura](#9-exemplo-de-arquitetura)
- [10. Desligamento seguro](#10-desligamento-seguro)
- [11. Snapshots](#11-snapshots)
- [12. Backups](#12-backups)
- [13. Checklist básico de segurança](#13-checklist-básico-de-segurança)
- [14. Próximos passos possíveis](#14-próximos-passos-possíveis)
- [Conclusão](#conclusão)

---

## Visão geral

Ao subir uma aplicação em um provedor de VPS como a Hetzner, é importante pensar além da simples criação de uma máquina.

Uma boa configuração de infraestrutura deve considerar:

- Localização do servidor e latência
- Configuração do IP primário
- Rede privada
- Placement groups
- Acesso via SSH
- Separação entre servidor de aplicação e servidor de banco de dados
- Desligamento seguro
- Snapshots antes de grandes alterações
- Estratégia de backup
- Boas práticas básicas de segurança

Este guia descreve as principais etapas que sigo ao configurar um ambiente baseado em VPS.

---

## 1. Escolha da localização do servidor

A primeira decisão ao criar um servidor é escolher a região.

O ideal é escolher uma localização que ofereça a menor latência possível para os usuários da aplicação. Por exemplo, estando no Brasil, é importante escolher uma região que entregue o melhor tempo de resposta possível para usuários da América do Sul.

Dependendo da disponibilidade do provedor, nem sempre haverá uma região local próxima dos usuários finais. Nesse caso, o melhor caminho é escolher a região mais estável e com menor latência disponível para a necessidade da aplicação.

---

## 2. Configuração do IP primário

Antes de criar ou conectar serviços, é importante entender o conceito de IP primário.

O IP primário é o endereço público associado ao servidor em nuvem. Ele é importante para:

- Manter um ponto de acesso público estável
- Apontar registros de DNS para o servidor
- Preservar a continuidade do acesso
- Reatribuir o IP a outro servidor quando necessário
- Evitar alterações desnecessárias em integrações externas

Em ambientes de produção, trocar o IP público com frequência pode gerar problemas com DNS, integrações, regras de firewall e serviços externos.

Também é uma boa prática observar a reputação do IP. Caso um IP tenha sido usado anteriormente para spam, bots ou atividades abusivas, ele pode ter uma reputação negativa. Por isso, monitorar a reputação de IPs públicos pode ser útil, principalmente quando o servidor será usado para serviços relacionados a e-mail.

---

## 3. Uso de IPv4 e IPv6

Para comunicação interna entre servidores, normalmente prefiro utilizar endereços IPv4 privados fornecidos pela rede privada.

Isso torna a comunicação entre serviços mais simples e previsível, principalmente ao trabalhar com bancos de dados, Docker, APIs internas e regras de firewall.

O IPv6 também pode ser útil, especialmente para comunicação pública, mas deve ser configurado de forma planejada e cuidadosa.

Em muitos cenários, utilizar IPv4 privado para comunicação interna é mais simples de manter.

Exemplo:

```txt
Servidor da Aplicação  ->  IPv4 privado  ->  Servidor do Banco de Dados
Internet Pública       ->  IPv4 público  ->  Servidor da Aplicação
```

O banco de dados não deve ser exposto diretamente à internet pública, a menos que exista um motivo técnico muito específico e seguro para isso.

---

## 4. Configuração de rede privada

Após configurar o IP primário, o próximo passo é criar uma rede privada.

Na Hetzner Cloud, a rede privada permite que os servidores se comuniquem entre si usando endereços internos. Isso melhora a segurança e o desempenho, pois os serviços não precisam se comunicar pela internet pública.

Uma configuração comum seria:

```txt
Rede privada: 10.0.0.0/16

Servidor da aplicação: 10.0.0.2
Servidor do banco:     10.0.0.3
```

Benefícios da rede privada:

- Comunicação interna entre servidores
- Menor exposição à internet pública
- Melhor organização da infraestrutura
- Gerenciamento mais simples de firewall
- Acesso mais seguro ao banco de dados

O servidor da aplicação pode ser público, mas o servidor do banco de dados deve, preferencialmente, ser acessível apenas pela rede privada.

---

## 5. Placement Groups

Os placement groups ajudam a melhorar a disponibilidade da infraestrutura.

Ao utilizar múltiplos servidores, os placement groups podem ser usados para distribuir as máquinas em hosts físicos diferentes. Isso reduz o risco de vários servidores serem afetados ao mesmo tempo caso uma máquina física entre em manutenção ou apresente falha.

Por exemplo, em um ambiente com Docker Swarm, é possível ter:

```txt
Manager Node  -> Host físico A
Worker Node 1 -> Host físico B
Worker Node 2 -> Host físico C
```

Dessa forma, se um host físico for afetado, a chance de toda a infraestrutura sair do ar ao mesmo tempo é menor.

Placement groups são especialmente úteis em cenários com:

- Docker Swarm
- Aplicações de alta disponibilidade
- Múltiplos nós de aplicação
- Separação entre aplicação e banco de dados
- Ambientes de produção

---

## 6. Criação de um servidor VPS

Para criar um novo servidor, basta acessar o painel da Hetzner Cloud e escolher a opção de adicionar um servidor.

Durante a criação, é importante definir:

- Região
- Tipo de servidor
- Sistema operacional
- Chave SSH
- Rede privada
- Placement group
- IP primário

Nesta configuração, foi utilizado o **Debian 12** como sistema operacional.

O Debian é uma boa escolha para ambientes VPS porque é estável, leve, amplamente utilizado em servidores e adequado para deployments com foco em produção.

Exemplo de nomes para servidores:

```txt
app-server-01
db-server-01
worker-server-01
```

Ter um padrão claro de nomes facilita a organização da infraestrutura.

---

## 7. Acesso ao servidor via SSH

Após criar o servidor, a Hetzner envia as informações de acesso por e-mail caso uma chave SSH não tenha sido configurada durante a criação.

Para acessar o servidor pelo terminal:

```bash
ssh root@IP_PUBLICO_DO_SERVIDOR
```

Exemplo:

```bash
ssh root@123.123.123.123
```

No primeiro acesso, o terminal pode perguntar se você confia na assinatura do servidor. Após a confirmação, o servidor será adicionado à lista de hosts conhecidos.

Eu também gosto de utilizar ferramentas como o Termius, pois elas facilitam a organização visual de vários servidores.

---

## 8. Separação entre aplicação e banco de dados

Uma boa prática em produção é separar o servidor da aplicação do servidor do banco de dados.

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

- Desempenho
- Segurança
- Escalabilidade
- Manutenção
- Estratégia de backup
- Redução de conflitos de recursos

O servidor de banco de dados deve permanecer o mais limpo possível, enquanto o servidor da aplicação pode conter mais ferramentas operacionais, código, containers e logs.

---

## 9. Exemplo de arquitetura

Uma arquitetura simples e organizada poderia ser representada assim:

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

A internet pública acessa apenas o servidor da aplicação.

O servidor da aplicação se comunica com o banco de dados pela rede privada.

---

## 10. Desligamento seguro

Ao desligar um servidor, é melhor utilizar a opção de shutdown seguro em vez de forçar o desligamento da máquina.

O shutdown permite que o sistema operacional, os containers Docker, o banco de dados e outros processos sejam encerrados corretamente.

Recomendado:

```txt
Shutdown
```

Evitar quando possível:

```txt
Power off
Power cycle
```

Desligamentos forçados podem aumentar o risco de corrupção de arquivos, interrupção de transações no banco de dados e inconsistências na aplicação.

---

## 11. Snapshots

Um snapshot é uma cópia instantânea do servidor em um determinado momento.

Snapshots são úteis antes de:

- Grandes atualizações na aplicação
- Alterações no banco de dados
- Atualizações do sistema operacional
- Mudanças em Docker ou infraestrutura
- Migração de servidor
- Upgrade de plano

Processo recomendado antes de uma grande alteração:

```txt
1. Fazer shutdown seguro do servidor
2. Criar um snapshot
3. Ligar o servidor novamente
4. Aplicar as alterações necessárias
5. Validar a aplicação
```

Snapshots são recursos manuais e não devem substituir uma estratégia real de backup, principalmente para bancos de dados.

---

## 12. Backups

Snapshots são úteis, mas não são a mesma coisa que backups de banco de dados.

Para bancos de dados, é importante criar rotinas próprias de backup.

Exemplo com PostgreSQL:

```bash
pg_dump nome_do_banco > backup.sql
```

Uma boa estratégia de backup deve considerar:

- Backups automáticos
- Armazenamento externo
- Rotação de backups
- Testes de restauração
- Dumps específicos do banco de dados
- Uso de snapshots antes de alterações de infraestrutura

Um backup só é confiável se já foi testado.

---

## 13. Checklist básico de segurança

Antes de considerar o servidor pronto, costumo verificar:

- Autenticação por chave SSH configurada
- Acesso root restrito quando apropriado
- Firewall ativado
- Apenas portas necessárias abertas
- Banco de dados não exposto publicamente
- Debian 12 instalado e atualizado
- Pacotes do sistema atualizados
- Rede privada configurada
- Backups planejados
- Snapshots criados antes de grandes mudanças
- Papéis dos servidores bem definidos

---

## 14. Próximos passos possíveis

Após a configuração básica da VPS, a infraestrutura pode evoluir para incluir:

- Docker
- Docker Compose
- Docker Swarm
- Traefik ou Nginx como proxy reverso
- Certificados SSL
- PostgreSQL ou MySQL
- Pipeline de CI/CD
- Monitoramento
- Gerenciamento de logs
- Backups automatizados

---

## Conclusão

Essa configuração fornece uma base organizada para subir aplicações em um ambiente VPS.

A ideia principal é não tratar uma VPS apenas como um computador remoto. A infraestrutura deve ser planejada considerando rede, segurança, escalabilidade, backups e manutenção.

Ao separar responsabilidades entre servidores, utilizar redes privadas, aplicar placement groups e criar snapshots antes de grandes alterações, o ambiente se torna mais organizado, seguro e fácil de manter.
