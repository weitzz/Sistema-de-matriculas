# Sistema de Matrícula

Aplicação web acadêmica em Java com Spring MVC, Thymeleaf, MongoDB e Docker para gerenciar alunos, cursos e matrículas.

O projeto organiza a aplicação em camadas MVC: controladores recebem as requisições, serviços aplicam as regras de negócio, repositórios acessam o MongoDB e templates Thymeleaf renderizam as páginas.

## Executar com Docker

Na raiz do projeto, execute:

```bash
docker compose up --build
```

Depois, acesse [http://localhost:8080](http://localhost:8080). O Docker Compose inicia o MongoDB e aguarda o banco ficar disponível antes de iniciar a aplicação. Os dados ficam no volume `mongodb_data`.

## Deploy no Render

O arquivo `render.yaml` configura a aplicação como um serviço Docker no Render. O banco é externo e deve ser criado no MongoDB Atlas.

Acesse a aplicação publicada: [Sistema de Matrícula](https://sistema-de-matriculas-l47t.onrender.com/alunos).

1. No Atlas, crie um cluster, um usuário de banco e uma base chamada `matricula_db`. Copie a URI de conexão fornecida pelo Atlas.
2. No Atlas, configure **Network Access** para permitir conexões do serviço hospedado. Restrinja o acesso aos endereços de saída do serviço sempre que possível. Evite `0.0.0.0/0` com dados reais, pois essa regra permite conexões de qualquer endereço.
3. No Render, crie um Blueprint conectado a este repositório e aplique o `render.yaml`.
4. Quando solicitado, defina `SPRING_DATA_MONGODB_URI` com a URI do Atlas. Mantenha usuário e senha somente nas variáveis de ambiente do Render; não os grave no repositório.
5. Acompanhe o deploy. Quando ele concluir, abra a URL pública gerada pelo Render e confira as páginas de alunos, cursos e matrículas.

A aplicação lê a porta da variável `PORT` definida pela plataforma; quando essa variável não existe, usa `8080`. O `docker-compose.yml` continua sendo a opção para execução local e conecta a aplicação ao serviço `mongodb` da rede Docker.

## Executar localmente

Requisitos: Java 21, Maven e MongoDB disponível em `localhost:27017`.

```bash
mvn spring-boot:run
```

A URI pode ser alterada pela variável de ambiente `SPRING_DATA_MONGODB_URI`. O valor padrão é `mongodb://localhost:27017/matricula_db`.

## Funcionalidades

- Cadastro, consulta, edição e exclusão de alunos, com CPF único e validação de e-mail.
- Cadastro, consulta, edição e exclusão de cursos, com carga horária e limite de vagas.
- Cadastro, consulta, edição e exclusão de matrículas entre alunos e cursos.
- Consulta dos alunos matriculados, seus dados e as vagas disponíveis em cada curso pela ação **Ver alunos**.
- Bloqueio de matrículas duplicadas e de novas matrículas quando todas as vagas do curso estão ocupadas.
- Proteção contra a exclusão de alunos e cursos que ainda tenham matrículas vinculadas.
- Validação dos formulários no servidor e mensagens de erro junto aos campos.

## Prévia das telas

As imagens abaixo são prévias ilustrativas dos templates, geradas com dados demonstrativos. A aplicação não estava em execução nesta sessão, então elas não são capturas de uma execução ao vivo. A carga inicial cria alunos e cursos, mas não cria matrículas; os vínculos mostrados nas duas últimas telas são apenas exemplos visuais.

### Alunos

![Prévia da listagem de alunos](screenshots/alunos.png)

### Cursos

![Prévia da listagem de cursos com a ação Ver alunos](screenshots/cursos.png)

### Alunos matriculados em um curso

![Prévia dos alunos matriculados e das vagas de um curso](screenshots/alunos-do-curso.png)

### Matrículas

![Prévia da listagem de matrículas](screenshots/matriculas.png)

As páginas são renderizadas no servidor com Thymeleaf. As rotas principais são:

- `/alunos` — gerenciamento de alunos.
- `/cursos` — gerenciamento de cursos.
- `/cursos/{id}` — detalhes do curso e alunos matriculados.
- `/matriculas` — gerenciamento de matrículas.

Na inicialização, a aplicação completa as coleções de alunos e cursos até haver cinco registros em cada uma, sem sobrescrever os registros existentes. Os dados de exemplo são demonstrativos; matrículas não são criadas automaticamente.

## Estrutura do projeto

- `controller/` — controladores MVC e rotas web.
- `service/` — regras de negócio e dados de apresentação.
- `model/` — entidades persistidas no MongoDB.
- `repository/` — consultas e operações de persistência.
- `src/main/resources/templates/` — páginas Thymeleaf.
- `src/main/resources/static/` — arquivos CSS e demais recursos estáticos.

## Documentação da API

A aplicação oferece uma interface HTTP MVC renderizada com Thymeleaf. A referência descreve as rotas, formulários, respostas e regras atualmente implementados; ela não representa uma API REST JSON.

- [Referência da API e análise da documentação](docs/api-e-documentacao.md)
- [Contrato OpenAPI 3.1](docs/openapi.yaml)
