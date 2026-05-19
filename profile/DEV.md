# Guia para desenvolvimento do TCC v1.0

## Dados do guia
Este guia é valido para os seguintes projetos:
* [App](https://github.com/CorallusEtec/artConnectMobile)
* [Web](https://github.com/CorallusEtec/art-connect)
* [Back-End](https://github.com/CorallusEtec/artConnectBackEnd)

Data da atualização do documento: 07/03/2026

Escrito por: [SamuMeneDev](https://github.com/SamuMeneDev)

## Sumário
1. Padrões de código
2. Git/Github e Workflow
    1. Introdução e comandos

### Padrões de código

Para mantermos uma boa organização no projeto, seguimos notações e boas práticas que, ao longo prazo, criam uma solidez á um projeto e como consequência, facilidade de manutenção e etc.

A seguir, estão algumas boas práticas e padrões que **Devem** ser seguidos nos projetos listados na seção *Dados do guia*:

- Identar código
- Comentar em lógicas de funções e classes para o entendimento ao longo prazo e manutenção
- Nomes de classes e componentes com a primeira letra Maiúscula ex: `Home.js`, `ArtistaService.js`, `LoginController.java` 
- Nomes de variáveis e estados (de componentes) em português (exceção para nomenclaturas que derivam do Inglês ou outro idioma)

### Git/Github e Workflow

Se você está lendo esse guia, certamente já usa Git e Github. para organizar e estruturar o fluxo de trabalho, usaremos notações e estruturas de branchs definidas, além de prefixos das branchs para identificação da mesma.

#### Introdução e comandos

Para dar suporte aos desenvolvedores, aqui está uma passo a passo que tem em comum nos repositórios do projeto, no que diz respeito a o pre desenvolvimento (preparação do repositório local e criação de branchs)

Se é a primeira vez baixando um repositório, siga os comandos do abaixo. Caso já tenha o repositório na sua máquina, vá para o tópico `2. Preparando ambiente`

1.  Incializando Repositório

Entre na pasta que deseja que o projeto fique no seu Computador e no terminal do seu computador execute o seguinte comando:

```bash
git clone <url-do-repositorio>
```
Caso não saiba a url do repositório que deseja clonar, vá na pagina do repositório em questão, no botão escrito `<> code` aparecerá o url pronto para ser copiado.
Após a clonagem do repositório, uma pasta com os arquivos do projeto se formarão, basta entrar neste diretório e abrir com o seu editor de código/IDE.

2. Preparando ambiente

Com o repositório já instalado, antes de iniciar as tarefas, é necessário atualizar o seu projeto local com o remoto (projeto que está no Github). Certifique-se que está na branch `main` do repositório e use o seguinte comando dentro da pasta do projeto no terminal:

```bash
git pull origin main
```
Este comando atualizará o seu projeto com os arquivos que estão no repositório do Github. Em seguida criaremos as branchs para desenvolvermos a nossa tarefa.

### Organização de branchs
<img width="1489" height="829" alt="git flow adaptado" src="https://github.com/user-attachments/assets/83d27c27-107a-412d-acf9-8484e30c9c83" />

Baseando-se nesse fluxo, vamos seguir essa estrutura para todos os repositórios
Tipos de branchs
- `main`: Branch final que será usada na apresentação das prévias, (produção)
- Branchs com prefixo `hotfix/`: servem pra corrigir falhas que subiram para a main.
- `develop`: Branch que vai agregar todas as funcionalidades do sistema e onde serão feitos os testes e correções antes de mandar pra produção.
- Branchs com prefixo `fix/`: Servem para corrigir erros que subiram para a branch `develop`.
- Branchs com prefixo `feature/`: Todas as funcionalidades que forem criadas devem ser criadas a partir da branch `develop` com esse prefixo. Depois
  realizar o pull request para a `develop` novamente.

#### Exemplos:
* Para resolver uma tarefa, use a seguinte notação
```bash
git checkout -b feature/nome-da-sua-branch
```
* Para resolver uma falha grave, use a seguinte notação
```bash
git checkout -b hotfix/nome-da-sua-branch
```

Com a branch criada, ja podemos começar a desenvolver!
Para salvar as alterações e o código use os seguintes comandos
```bash
git add .
git commit -m "nome-do-commit"
git push origin nome-da-sua-branch
```
Com isso, seu código foi salvo no repositório remoto (salvo na 'nuven').
Quando **toda** a tarefa foi finalizada é necessário fazer um pull request para juntar a sua parte com a branch `develop`. Para isso, você deve ir à página do repositório no Github e criar um pull request da sua branch para a develop

**Aviso: Apenas crie o pull request, não o aprove em seguida**

Este foi um guia de apoio para os desenvolvedores dos repositórios da Corallus. Vale ressaltar que é importante e extremamente importante entender os comandos sem o auxílio deste guia, este serve apenas para guiar no começo do desenvolvimento, mas ao longo prazo será cobrado um certo domínio da ferramenta, então é importante o estudo dela.

Desejo sucesso para nós como equipe, para qualquer dúvida ou sugestão não hesite em mandar mensagem ou contatar presencialmente, afinal, nós somos uma equipe e devemos nos ajudar. Obrigado pela atenção e bora codar!
Abraços [Samuel](https://github.com/SamuMeneDev)
