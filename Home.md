# Bem-vindo ao "ada_versionamento" Wiki

Este repositório é um guia prático para aprender a usar o controle de versão com Git e GitHub. Aqui você encontrará informações e tutoriais que o ajudarão a entender e dominar os conceitos básicos e avançados do versionamento de código.

## Tabela de Conteúdos

1. [Introdução](#introdução)
   - O que é controle de versão?
   - Por que usar o Git e o GitHub?
   
2. [Configuração Inicial](#configuração-inicial)
   - Configurando o Git
   - Criando uma conta no GitHub
   - Conectando o Git ao GitHub

3. [Comandos Básicos](#comandos-básicos)
   - `git init`
   - `git clone`
   - `git add`
   - `git commit`
   - `git push`
   - `git pull`

4. [Branches](#branches)
   - O que é um branch?
   - Criando e alternando entre branches
   - Mesclando branches
   - Resolvendo conflitos de mesclagem

5. [Colaboração](#colaboração)
   - Forking
   - Pull Requests
   - Revisões de código
   - Trabalho em equipe

6. [Tópicos Avançados](#tópicos-avançados)
   - Submódulos
   - Hooks
   - Reflog
   - Comandos avançados

7. [Dicas e Truques](#dicas-e-truques)
   - .gitignore
   - Aliases
   - Gerenciando grandes arquivos
   - Trabalhando offline

8. [Recursos Extras](#recursos-extras)
   - Livros recomendados
   - Cursos online
   - Comunidades

9. [Perguntas Frequentes](#perguntas-frequentes)
   - Respostas para perguntas comuns

## Introdução

### O que é controle de versão?

O controle de versão é um sistema que permite rastrear as alterações feitas em arquivos ao longo do tempo. Ele é essencial para o desenvolvimento de software, pois ajuda a controlar e gerenciar o código-fonte de um projeto.

### Por que usar o Git e o GitHub?

O Git é um sistema de controle de versão distribuído amplamente utilizado, e o GitHub é uma plataforma que hospeda repositórios Git na nuvem. Juntos, eles oferecem uma maneira eficiente de colaborar em projetos de software, acompanhar o histórico de alterações e gerenciar o trabalho em equipe.

## Configuração Inicial

Nesta seção, abordaremos como configurar o ambiente inicial para começar a usar o Git e o GitHub.

### Configurando o Git

Para começar, você precisará configurar o Git em sua máquina local. 

#### Instalação do Git

Se você ainda não tem o Git instalado, siga as instruções para sua plataforma no site oficial do [Git](https://git-scm.com/).

#### Configuração Inicial

Após a instalação, você deve configurar seu nome de usuário e endereço de e-mail no Git usando os seguintes comandos:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
