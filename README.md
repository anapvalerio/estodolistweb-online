<!--
=====================================================================
TEMPLATE DE README.md - EsToDoList (Propragramação Backend, Projetos de Software I e Banco de Dados)

COMO USAR:
1. Salve este arquivo como README.md, na pasta principal do projeto
   (ao lado do app.py).
2. Troque tudo que estiver entre \[colchetes] pelas suas informações.

e depois APAGUE todos eles, inclusive este bloco.
4. Salve, faça o commit e o push. O GitHub mostra o README
automaticamente na página do repositório.

DICA: o README é o cartão de visitas do seu projeto. Quem abrir o
repositório (um recrutador, um colega, você daqui a um ano) precisa
entender o que é, como rodar e o que foi feito, sem perguntar nada.
===

\-->

# EsToDoList

> \[Uma frase sobre o projeto. Exemplo: Sistema web para organizar tarefas com categoria, prazo e prioridade.]

<!-- Depois de tirar os prints (veja a seção "Telas"), você pode colocar o print da lista aqui, logo abaixo do título. -->

**Autor(a):** Ana Elisa Petry Valerio<br>
**Turma:** 2ºB Técnico em Desenvolvimento de Sistemas, 2026/2<br>
**Unidades curriculares:** Projetos de Software I - Programação Back-end - Banco de Dados<br>
**Professores:** João Paulo Lepinsk de Macedo | Rafael Ribas de Lima<br>
**Escola:** SENAI/SESI Itapeva

\---

## Sobre o projeto

<!-- Escreva 3 a 5 linhas com as suas palavras: qual problema o sistema resolve, quem usa e o que dá para fazer nele. Não copie do enunciado. -->

O projeto tem como objetivo ajudar com a organização do usuário. O EsToDoList pode ser usado por aqueles que desejam administrar suas tarefas de forma mais organizada, e conta com um sistema de login e logou, opções de criar, editar, concluir, reabrir e excluir tarefas.

## Funcionalidades

<!-- Marque com \[x] o que o SEU sistema faz hoje. Deixe \[ ] no que ainda não faz. Seja honesto(a): é isso que mostra a evolução do projeto. -->

* \[x] Entrar no sistema com login e sair (logout)
* \[x] Proteger as páginas: sem login, o sistema manda para a tela de entrada
* \[x] Cadastrar tarefa, com nome, descrição, categoria, prazo e prioridade
* \[x] Listar as tarefas, com a prioridade e o status de cada uma
* \[x] Validar o formulário (campos obrigatórios e prazo válido)
* \[x] Concluir tarefa
* \[x] Editar tarefa
* \[x] Excluir tarefa, com tela de confirmação
* \[x] Reabrir tarefa concluída (desafio da Aula 19)
* \[ ] Publicar o sistema na internet (deploy), previsto para a próxima aula

## Telas
![alt text](image.png)
![alt text](<static/img/Login celular.png>)

![alt text](<static/img/Nova tarefa.png>)
![alt text](<static/img/Nova tarefa celular.png>)

![alt text](<static/img/Tarefa concluída .png>)
![alt text](image-1.png)

![alt text](<static/img/Excluir tarefa.png>)

## Tecnologias usadas

|Parte|Tecnologia|
|-|-|
|Linguagem|Python 3|
|Framework web|Flask|
|Páginas (templates)|HTML com Jinja|
|Estilo|Tailwind CSS (pela CDN) e um `style.css`|
|Banco de dados|MySQL|
|Conexão com o banco|mysql-connector-python|
|Controle de versão|Git e GitHub|

## Como rodar no seu computador

### O que você precisa ter instalado

* Python 3 (confira com `python --version`)
* MySQL Server e MySQL Workbench
* Git

### Passo a passo

**1. Baixe o projeto**

```
git clone https://github.com/\[SEU-USUARIO]/\[NOME-DO-REPOSITORIO].git
cd \[NOME-DO-REPOSITORIO]
```

**2. Instale as bibliotecas**

```
pip install flask mysql-connector-python
```

**3. Crie o banco de dados**

Abra o arquivo `scriptbd.sql` no MySQL Workbench e clique no raio para executar.

> \*\*Atenção:\*\* esse script apaga o banco `estodolist` e todas as tarefas cadastradas toda vez que é executado.

**4. Confira a conexão com o banco**

No arquivo `database.py`, na função `conectar`, confira se `host`, `user`, `password` e `database` são os do **seu** MySQL.

**5. Ligue o sistema**

```
python app.py
```

**6. Abra no navegador**

Acesse `http://localhost:5000`. O login de teste está definido no início do `app.py` (`ADMIN\_EMAIL` e `ADMIN\_SENHA`).

<!-- Se o seu projeto tem algum passo a mais (outro arquivo SQL, outra biblioteca, outra porta), acrescente aqui. Teste os passos em uma pasta nova para ter certeza de que funcionam. -->

## Estrutura do projeto

<!-- Confira se a árvore abaixo é a mesma da sua pasta. Se tiver arquivos a mais ou a menos, ajuste. -->

```
EsToDoList/
├── app.py                 # Rotas do site (o "cérebro")
├── database.py            # Funções que conversam com o banco (SQL)
├── scriptbd.sql           # Cria o banco e a tabela
├── static/
│   └── style.css          # Estilos próprios
├── templates/
│   ├── base.html          # Molde de todas as páginas
│   ├── \_mensagens.html    # Mensagens (flash) de aviso
│   ├── index.html         # Lista de tarefas
│   ├── formulario.html    # Cadastrar e editar tarefa
│   ├── confirmar\_exclusao.html
│   └── login.html
└── README.md
```

## Rotas do sistema

|Rota|Método|O que faz|
|-|-|-|
|`/`|GET|Mostra a lista de tarefas|
|`/login`|GET e POST|Mostra o formulário e confere e-mail e senha|
|`/logout`|GET|Encerra o acesso e volta para o login|
|`/adicionar`|GET e POST|Mostra o formulário e cadastra a tarefa|
|`/editar/<id>`|GET e POST|Mostra o formulário preenchido e salva a alteração|
|`/concluir/<id>`|POST|Muda o status da tarefa para Concluída|
|`/reabrir/<id>`|POST|Volta a tarefa concluída para Pendente|
|`/excluir/<id>`|GET e POST|Pede a confirmação e apaga a tarefa|

## Banco de dados

Tabela `tarefa`:

|Coluna|Tipo|Observação|
|-|-|-|
|`idTarefa`|INT|Chave primária, numerada sozinha pelo MySQL|
|`nomeTarefa`|VARCHAR(30)|Obrigatório|
|`descricao`|VARCHAR(100)|Opcional|
|`categoria`|VARCHAR(30)|Obrigatório|
|`dataPrazo`|DATE|Obrigatório|
|`prioridade`|ENUM|`ALTA`, `MEDIA` ou `BAIXA`|
|`status`|ENUM|`Pendente`, `Concluída` ou `Não realizada` (padrão: Pendente)|

## Desafio da Aula 19: reabrir tarefa

A função muda o status da tarefa, que foi marcada como concluída, para pendente novamente.

**O problema:** A função de reabrir tarefa permite com que o usuário deixe o status da tarefa como pendente. Antes, caso o usuário concluísse a tarefa sem querer, seria necessário excluí-la e criar uma nova.

**Como resolvi:**

* Em `database.py`: A função "reabrir_tarefa" muda o status da tarefa no banco de dados para "Pendente" com o comando "UPDATE tarefa SET status="Pendente".
* Em `app.py`: A rota "/reabrir/<id>" confere o id da tarefa para analisar se ela existe no banco de dados. Essa rota aceita somente o POST pois o GET apenas lê as informações, enquanto o POST faz as alterações.
* Em `index.html`: Para aparecer apenas nas tarefas concluídas, usamos um bloco {% if tarefa.status="Concluída"%} para que o botão apareça apenas quando a tarefa deixou de ser pendente.

**O que aprendi / maior dificuldade:** Aprendi sobre os blocos de if e else dentro do HTML, além de identificar quando o GET e o POST são usados para diferentes funções. Minha maior dificuldade foi começar a trabalhar com os botões de mudanças no banco de dados (como excluir e editar tarefas).

## Limitações conhecidas

<!-- Todo projeto real tem pontos a melhorar. Listar os seus mostra maturidade. Mantenha os dois primeiros e acrescente o que você notou. -->

* A chave secreta da sessão, a senha do MySQL e o login de teste ainda estão escritos **dentro do código**. Isso é aceitável só no meu computador. Antes de publicar o sistema na internet, esses segredos vão para variáveis de ambiente (assunto da próxima aula).
* Existe um único usuário de teste; não há cadastro de usuários.
* Ao escrever um título muito grande e maiúsculo de uma tarefa, ele "quebra" e os botões de editar, concluir e excluir mudam de lugar.

## Próximos passos

* \[ ] Publicar o sistema na internet (deploy)
* \[ ] Mover os segredos do código para variáveis de ambiente

## Autor(a)

**Ana Elisa Petry Valerio**

* GitHub: https://github.com/anapvalerio
* E-mail: ana.valerio.senai@gmail.com

<!-- Projeto desenvolvido para fins de estudo na disciplina de Projetos de Software I. -->

