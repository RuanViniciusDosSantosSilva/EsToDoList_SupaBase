# EsToDoList

Sistema web para cadastro e gerenciamento de tarefas, desenvolvido em Python com Flask e MySQL.

## Sobre o projeto

O EsToDoList permite organizar tarefas por categoria, prazo, prioridade e status. A aplicação oferece autenticação por login e operações para cadastrar, consultar, editar, concluir, reabrir e excluir tarefas.

Projeto acadêmico desenvolvido por **Ruan Vinicius dos Santos Silva**, na turma de **Técnico em Desenvolvimento de Sistemas – 2026**, do SENAI/SESI Itapeva.

**Unidades curriculares:** Projetos de Software I, Programação Back-end, Levantamento de Requisitos e Banco de Dados  
**Professores:** João Paulo Lepinsk de Macedo e Rafael Ribas de Lima

## Funcionalidades

- Login e encerramento de sessão.
- Proteção das páginas internas para usuários autenticados.
- Cadastro de tarefas com nome, descrição, categoria, prazo e prioridade.
- Listagem ordenada por prazo e prioridade.
- Edição e exclusão com confirmação.
- Conclusão e reabertura de tarefas.
- Validação de campos, categorias, prioridades e datas.

## Tecnologias

- Python 3
- Flask e Jinja2
- HTML, Tailwind CSS e CSS3
- MySQL e `mysql-connector-python`

## Requisitos

- Python 3 instalado.
- MySQL Server instalado e em execução.
- Git (opcional, para clonar o repositório).

## Como executar

### 1. Obtenha o projeto

```bash
git clone https://github.com/RuanViniciusDosSantosSilva/EsToDoList---arrumado.git
cd EsToDoList---arrumado
```

Se você já tem os arquivos do projeto, abra o terminal na pasta que contém `app.py`.

### 2. Instale as dependências

```bash
python -m pip install Flask mysql-connector-python
```

### 3. Crie o banco de dados

Execute o arquivo `scriptbd.sql` no MySQL. Ele cria o banco `estodolist` e a tabela `tarefa`.

> **Atenção:** `scriptbd.sql` começa com `DROP DATABASE IF EXISTS estodolist`. Executá-lo novamente apaga o banco existente e todas as tarefas armazenadas nele.

Opcionalmente, depois de criar o banco, execute `dados_teste.sql` para inserir registros de exemplo.

### 4. Configure o acesso ao MySQL

A conexão está definida na função `conectar()` de `database.py`. Por padrão, ela usa `localhost`, usuário `root`, senha `senai` e banco `estodolist`. Altere os valores para corresponder à configuração do seu MySQL.

### 5. Inicie a aplicação

```bash
python app.py
```

Acesse **http://localhost:5000** no navegador. O aplicativo inicia em modo de depuração apenas se `FLASK_DEBUG` estiver definido como `1`.

### Login

As credenciais padrão estão em `app.py`:

- E-mail: `ruan.silva.senai@gmail.com`
- Senha: `1234`

Elas podem ser substituídas pelas variáveis de ambiente `ADMIN_EMAIL` e `ADMIN_SENHA`. A chave da sessão pode ser definida por `SECRET_KEY`.

## Telas

| Login | Lista de tarefas |
|:---:|:---:|
| ![Tela de login](docs/login.png) | ![Lista de tarefas](docs/Lista_de_tarefas.png) |

| Cadastro de tarefa | Reabrir tarefa |
|:---:|:---:|
| ![Cadastro de tarefa](docs/cadastrar_tarefa.png) | ![Reabrir tarefa](docs/reabrir.png) |

## Rotas

As rotas internas exigem uma sessão autenticada.

| Rota | Método | Descrição |
|---|---|---|
| `/login` | GET, POST | Exibe o formulário e autentica o usuário. |
| `/logout` | GET | Encerra a sessão. |
| `/` | GET | Exibe a lista de tarefas. |
| `/adicionar` | GET, POST | Exibe o formulário e cadastra uma tarefa. |
| `/editar/<id>` | GET, POST | Exibe o formulário e atualiza uma tarefa. |
| `/concluir/<id>` | POST | Marca uma tarefa como concluída. |
| `/reabrir/<id>` | POST | Marca uma tarefa concluída como pendente. |
| `/excluir/<id>` | GET, POST | Solicita confirmação e exclui uma tarefa. |

## Banco de dados

O banco `estodolist` contém a tabela `tarefa`:

| Campo | Tipo | Descrição |
|---|---|---|
| `idTarefa` | INT, chave primária, auto incremento | Identificador da tarefa. |
| `nomeTarefa` | VARCHAR(30) | Nome obrigatório. |
| `descricao` | VARCHAR(100) | Descrição opcional. |
| `categoria` | VARCHAR(30) | Categoria da tarefa. |
| `dataPrazo` | DATE | Prazo para conclusão. |
| `prioridade` | ENUM | `ALTA`, `MEDIA` ou `BAIXA`. |
| `status` | ENUM | `Pendente`, `Concluída` ou `Não realizada`; inicia como `Pendente`. |

As categorias aceitas pela aplicação são Escola, Trabalho, Projetos, Pessoal, Saúde e Outros.

## Estrutura de arquivos

```text
EsToDoList---arrumado/
├── app.py
├── database.py
├── scriptbd.sql
├── dados_teste.sql
├── teste_banco.py
├── README.md
├── docs/
│   ├── login.png
│   ├── Lista_de_tarefas.png
│   ├── cadastrar_tarefa.png
│   └── reabrir.png
├── static/
│   └── style.css
└── templates/
    ├── base.html
    ├── _mensagens.html
    ├── index.html
    ├── formulario.html
    ├── confirmar_exclusao.html
    ├── erro404.html
    └── login.html
```
