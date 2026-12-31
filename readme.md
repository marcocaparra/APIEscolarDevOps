# API Escolar — Gestão acadêmica e práticas de DevOps

API REST para cadastrar alunos e cursos, registrar matrículas e consultar os vínculos entre eles. Marco Caparra desenvolveu o projeto durante a Imersão DevOps da Alura e do Google Cloud para praticar a execução local, a construção de imagens Docker e a implantação no Cloud Run.

## Demonstração e histórico

- [Aulas 1 e 2 no LinkedIn](https://www.linkedin.com/posts/marco-caparra-b20b5a333_devops-docker-github-activity-7346330101766098944-jGux?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFP_ksgBN6ccTjfnbT5DTD4IIRQLNzkZoUoD)
- [Aula 3 no LinkedIn](https://www.linkedin.com/posts/marco-caparra-b20b5a333_ontem-dando-continuidade-%C3%A0-minha-jornada-activity-7346881469547499520-xff0?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFP_ksgBN6ccTjfnbT5DTD4IIRQLNzkZoUo)
- [Relato da implantação no Google Cloud Run](api-gcloud.md)

O relato registra a implantação durante a imersão. O endereço de documentação retornou HTTP 500 na última consulta. Para explorar as rotas, use a instância local.

## Como a API funciona

O [app.py](app.py) registra os roteadores do FastAPI e cria as tabelas ausentes em `escola.db`. O [Pydantic](schemas.py) valida as entradas e define as respostas. O SQLAlchemy gerencia as [sessões SQLite](database.py) e os [relacionamentos](models.py) entre alunos, cursos e matrículas.

| Recurso | Operações disponíveis |
| --- | --- |
| [Alunos](routers/alunos.py) | `GET` e `POST` em `/alunos`. Consulta, atualização e exclusão por ID em `/alunos/{aluno_id}`. Busca por nome ou e-mail em `/alunos/nome/{nome_aluno}` e `/alunos/email/{email_aluno}`. |
| [Cursos](routers/cursos.py) | `GET` e `POST` em `/cursos`. Consulta e atualização por código com `GET` e `PUT` em `/cursos/{codigo_curso}`. |
| [Matrículas](routers/matriculas.py) | `POST /matriculas` vincula um aluno a um curso. `GET /matriculas/aluno/{nome_aluno}` usa o primeiro aluno cujo nome contém o trecho pesquisado. `GET /matriculas/curso/{codigo_curso}` lista os alunos do curso. |

## Execução local

Com Git instalado, clone o projeto e entre na pasta:

```bash
git clone https://github.com/marcocaparra/APIEscolarDevOps.git
cd APIEscolarDevOps
```

Para testar com um banco vazio, copie apenas `app.py`, `database.py`, `models.py`, `schemas.py`, `requirements.txt` e a pasta `routers/` para uma pasta nova. Execute os comandos abaixo nessa pasta. O SQLite cria o banco ao lado de `database.py`. Se o arquivo já existir, a API reutiliza os dados.

### Python 3.13

Crie o ambiente virtual e instale as [dependências](requirements.txt). No Windows, use o PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app:app --reload
```

No Linux ou macOS:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m uvicorn app:app --reload
```

### Docker Compose

Como alternativa, copie também o [Dockerfile](Dockerfile), o [docker-compose.yml](docker-compose.yml) e o `.dockerignore` para a pasta de teste. Execute com Docker e Compose disponíveis:

```bash
docker compose up --build
```

O Compose monta a pasta de trabalho em `/app`. As alterações no banco persistem nessa pasta. Para encerrar, pressione Ctrl+C e execute `docker compose down`.

## Validação manual

Abra o [Swagger UI](http://127.0.0.1:8000/docs) com a API em execução. Use dados fictícios em um banco novo.

1. Em `POST /alunos`, envie `{"nome":"Teste","email":"teste@example.com","telefone":"0000"}`.
2. Em `POST /cursos`, envie `{"nome":"Curso","codigo":"C01","descricao":"Teste"}`.
3. Em `POST /matriculas`, envie `{"aluno_id":1,"curso_id":1}` para os primeiros registros do banco novo. A resposta esperada é HTTP 201.
4. Consulte `GET /matriculas/aluno/Teste` e `GET /matriculas/curso/C01`. Confira se o curso e o aluno aparecem nas respectivas respostas.

As respostas de alunos e cursos omitem os IDs exigidos pela matrícula. Para confirmar os identificadores no banco de teste, execute estas consultas em um cliente SQLite:

```sql
SELECT id, nome FROM alunos;
SELECT id, codigo FROM cursos;
```

## Integração contínua

O [workflow do GitHub Actions](.github/workflows/docker-image.yml) constrói a imagem Docker em pushes para `main` e pull requests destinados a essa branch. A publicação no Google Cloud foi uma etapa separada da imersão. O projeto não inclui testes automatizados.
