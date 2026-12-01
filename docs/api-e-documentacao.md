# Referência da API web e importância da documentação

## 1. Escopo e formato

Esta referência descreve a interface HTTP implementada pelo Sistema de Matrícula. A aplicação usa controladores Spring MVC e renderiza páginas HTML com Thymeleaf. Ela não possui, nesta versão, controladores REST, respostas JSON de recursos ou uma API voltada a integrações máquina a máquina.

O contrato OpenAPI correspondente está em [`openapi.yaml`](openapi.yaml), no formato OpenAPI 3.1.0. Ele documenta as rotas reais, inclusive a codificação dos formulários, os redirecionamentos e as páginas HTML devolvidas. Isso permite consultar e importar o contrato em ferramentas compatíveis com OpenAPI, mas não transforma as rotas em endpoints JSON.

### Endereço local

```text
http://localhost:8080
```

A porta padrão é 8080. A aplicação requer MongoDB; a URI padrão é `mongodb://localhost:27017/matricula_db` e pode ser substituída por `SPRING_DATA_MONGODB_URI`.

## 2. Convenções HTTP

- Os formulários são enviados como `application/x-www-form-urlencoded`, como ocorre por padrão em formulários HTML sem arquivos.
- As respostas de leitura e os formulários inválidos são páginas `text/html` renderizadas no servidor.
- Após gravações bem-sucedidas, e também após algumas rejeições de regra de negócio, a aplicação responde com `302 Found` e redireciona para a listagem. Mensagens de sucesso ou erro são exibidas na página de destino.
- Erros de validação de campos e regras de negócio tratados pelo formulário retornam a própria página com status `200 OK`; as mensagens aparecem junto aos campos ou no resumo do formulário.
- Uma entidade consultada por identificador inexistente resulta em `404 Not Found`. O Spring Boot gera o corpo de erro conforme a negociação de conteúdo; a aplicação não define um formato JSON de erro estável.
- Os identificadores são strings geradas pelo MongoDB. Trate-os como valores opacos e use o identificador recebido nas páginas da aplicação.
- Não há autenticação, paginação ou formato de erro JSON implementados nesta versão.

### Resumo das rotas

| Método | Caminho | Finalidade | Resposta de sucesso |
|---|---|---|---|
| `GET` | `/` | Acessar a página inicial | Redireciona para `/alunos` |
| `GET` | `/alunos` | Listar alunos | HTML |
| `GET` | `/alunos/novo` | Exibir cadastro de aluno | HTML |
| `POST` | `/alunos/salvar` | Cadastrar aluno | Redireciona para `/alunos` |
| `GET` | `/alunos/{id}/editar` | Exibir edição de aluno | HTML |
| `POST` | `/alunos/{id}/atualizar` | Atualizar aluno | Redireciona para `/alunos` |
| `POST` | `/alunos/{id}/excluir` | Excluir aluno | Redireciona para `/alunos` |
| `GET` | `/cursos` | Listar cursos | HTML |
| `GET` | `/cursos/novo` | Exibir cadastro de curso | HTML |
| `POST` | `/cursos/salvar` | Cadastrar curso | Redireciona para `/cursos` |
| `GET` | `/cursos/{id}` | Consultar alunos e vagas de um curso | HTML |
| `GET` | `/cursos/{id}/editar` | Exibir edição de curso | HTML |
| `POST` | `/cursos/{id}/atualizar` | Atualizar curso | Redireciona para `/cursos` |
| `POST` | `/cursos/{id}/excluir` | Excluir curso | Redireciona para `/cursos` |
| `GET` | `/matriculas` | Listar matrículas | HTML |
| `GET` | `/matriculas/novo` | Exibir cadastro de matrícula | HTML |
| `POST` | `/matriculas/salvar` | Registrar matrícula | Redireciona para `/matriculas` |
| `GET` | `/matriculas/{id}/editar` | Exibir edição de matrícula | HTML |
| `POST` | `/matriculas/{id}/atualizar` | Atualizar matrícula | Redireciona para `/matriculas` |
| `POST` | `/matriculas/{id}/excluir` | Excluir matrícula | Redireciona para `/matriculas` |

## 3. Recursos e campos

Os nomes abaixo correspondem aos campos enviados pelos formulários e às entidades persistidas.

### Aluno

| Campo | Tipo | Regras |
|---|---|---|
| `id` | string | Gerado pela persistência; não enviado nos formulários de criação ou edição. |
| `nome` | string | Obrigatório; até 120 caracteres. |
| `cpf` | string | Obrigatório; aceita 11 dígitos (`12345678901`) ou o formato pontuado (`123.456.789-01`). O servidor remove a pontuação antes de verificar duplicidade e persistir. |
| `email` | string | Obrigatório; deve ter formato de e-mail e até 160 caracteres. |

O CPF é verificado quanto ao formato e à duplicidade; esta versão não valida os dígitos verificadores do documento.

### Curso

| Campo | Tipo | Regras |
|---|---|---|
| `id` | string | Gerado pela persistência; não enviado nos formulários de criação ou edição. |
| `nome` | string | Obrigatório; até 120 caracteres. |
| `cargaHoraria` | integer | Obrigatória; valor mínimo 1. Unidade: horas. |
| `vagas` | integer | Obrigatória; valor mínimo 1. Não pode ser reduzido abaixo do total de matrículas existentes. |

### Matrícula

| Campo | Tipo | Regras |
|---|---|---|
| `id` | string | Gerado pela persistência; não enviado nos formulários de criação ou edição. |
| `alunoId` | string | Obrigatório; deve identificar um aluno existente. |
| `cursoId` | string | Obrigatório; deve identificar um curso existente. |
| `dataMatricula` | string (`date`) | Obrigatória; formato ISO 8601 `YYYY-MM-DD`, por exemplo `2026-11-18`. |

## 4. Regras de negócio

1. **CPF único:** dois alunos não podem compartilhar o mesmo CPF normalizado. Na edição, o aluno pode manter o próprio CPF.
2. **Integridade de referências:** uma matrícula requer um aluno e um curso existentes.
3. **Uma matrícula por par:** não se permite mais de uma matrícula para a combinação aluno-curso. A edição da matrícula atual não é considerada duplicidade dela mesma.
4. **Limite de vagas:** uma nova matrícula só é aceita se o curso ainda tiver vaga. Ao transferir uma matrícula para outro curso, também se verifica a disponibilidade no destino.
5. **Alteração de capacidade:** não se pode reduzir `vagas` abaixo da quantidade de matrículas já existentes no curso.
6. **Exclusão protegida:** aluno ou curso com matrículas não pode ser excluído. Exclua as matrículas associadas primeiro.

Uma rejeição das regras 1 a 6 durante o envio de um formulário mostra a mensagem ao usuário. No cadastro ou edição de aluno e curso, a página do formulário é renderizada novamente com status 200. A exclusão de aluno ou curso retorna redirecionamento à listagem com mensagem de erro.

## 5. Exemplos de chamadas

Os exemplos abaixo mostram o primeiro retorno HTTP do servidor. Um navegador normalmente segue o `302` e apresenta a listagem de destino.

### Listar a página de alunos

```bash
curl -i http://localhost:8080/alunos
```

Resposta esperada: `200 OK`, `Content-Type: text/html`.

### Cadastrar um aluno

```bash
curl -i -X POST http://localhost:8080/alunos/salvar \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'nome=Maria da Silva' \
  --data-urlencode 'cpf=123.456.789-01' \
  --data-urlencode 'email=maria@example.com'
```

Com campos válidos e CPF disponível, a resposta é `302 Found` com `Location: /alunos`. Se houver erro de validação ou CPF duplicado, o servidor retorna a página do formulário com status 200 e as mensagens de erro.

### Cadastrar um curso

```bash
curl -i -X POST http://localhost:8080/cursos/salvar \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'nome=Engenharia de Software' \
  --data-urlencode 'cargaHoraria=160' \
  --data-urlencode 'vagas=25'
```

Com campos válidos, a resposta é `302 Found` com `Location: /cursos`.

### Registrar uma matrícula

```bash
curl -i -X POST http://localhost:8080/matriculas/salvar \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'alunoId=ID_DO_ALUNO' \
  --data-urlencode 'cursoId=ID_DO_CURSO' \
  --data-urlencode 'dataMatricula=2026-11-18'
```

Use os IDs efetivamente exibidos nas páginas. Se as referências forem válidas, não houver matrícula duplicada e houver vaga, a resposta é `302 Found` com `Location: /matriculas`. Se uma regra for violada, o formulário é exibido novamente com status 200 e uma mensagem.

### Consultar os alunos de um curso

```bash
curl -i http://localhost:8080/cursos/ID_DO_CURSO
```

Resposta esperada: `200 OK` e uma página HTML com alunos matriculados, total de matrículas e vagas disponíveis. Para um curso inexistente, o retorno é `404 Not Found`.

## 6. Importar o contrato OpenAPI

O arquivo [`openapi.yaml`](openapi.yaml) pode ser aberto em editores ou visualizadores compatíveis com OpenAPI 3.1. O contrato descreve respostas HTML, formulários codificados como URL e respostas de redirecionamento. Ao experimentar operações de gravação, considere que a aplicação foi concebida para submissões de navegador: o resultado contém HTML ou redireciona para outra página, não um objeto JSON.

## 7. Análise: por que documentar software e APIs

A documentação de software registra como os componentes funcionam, quais decisões orientam sua implementação e quais comportamentos outros desenvolvedores podem esperar. A documentação de API cumpre uma função contratual: relaciona caminhos, métodos HTTP, parâmetros, formatos de entrada, respostas e regras que afetam consumidores. Quando o contrato está ausente, cada pessoa precisa deduzir esse comportamento lendo o código ou experimentando requisições; isso consome tempo e abre espaço para interpretações incompatíveis.

### Efeito no desenvolvimento

Uma referência clara ajuda uma pessoa nova na equipe a entender o sistema antes de alterar código. Neste projeto, a documentação registra que o cadastro de aluno recebe `application/x-www-form-urlencoded`, e que o sucesso redireciona para `/alunos`. Sem essa informação, alguém construindo uma tela JavaScript poderia enviar JSON e esperar uma resposta JSON, embora o controlador atual espere um objeto de formulário e devolva HTML. O contrato esclarece a integração suportada e evita retrabalho.

A documentação também compartilha regras de negócio entre interface, serviço e futuros consumidores. Por exemplo, conhecer os limites de `nome`, o formato aceito para CPF e os campos obrigatórios de `Matricula` permite preparar formulários corretos antes de enviá-los. Os exemplos `curl` oferecem uma maneira rápida de conferir o formato de uma chamada e de reproduzir um fluxo sem navegar por todas as telas.

### Efeito na manutenção

Sistemas mudam: novas regras podem ser adicionadas, campos podem ser renomeados e fluxos podem ser modificados. Uma descrição atualizada do contrato ajuda a equipe a avaliar o alcance de uma alteração. Se a regra de vagas não estiver registrada, um ajuste no formulário de edição pode reduzir a capacidade de um curso abaixo do número de alunos já matriculados. Se a proteção de exclusão for esquecida, uma mudança pode deixar matrículas apontando para registros removidos.

A especificação OpenAPI também fornece uma base compartilhada para revisão de mudanças e, conforme a equipe evolui o projeto, para geração de documentação navegável, clientes e verificações automatizadas de contrato. A equipe pode revisar uma alteração de campo observando no mesmo lugar o esquema do formulário e a operação afetada, em vez de procurar cada consumidor manualmente. Para obter esse benefício, a especificação deve acompanhar as mudanças no código; documentação desatualizada pode induzir erros com a mesma facilidade que a falta de documentação.

### Contrato atual e evolução possível

OpenAPI é frequentemente usado para documentar APIs REST que trocam JSON. Aqui, a interface pública é uma aplicação web tradicional: operações de escrita usam `POST`, páginas são HTML e respostas bem-sucedidas normalmente redirecionam. Registrar essas características no OpenAPI ajuda a tornar o contrato consultável, mas não altera o desenho da aplicação nem oferece automaticamente recursos como respostas JSON estáveis, códigos `201`/`204`, autenticação ou erros padronizados.

Se o sistema vier a atender aplicativos móveis ou integrações externas, uma evolução possível é criar uma API REST versionada, por exemplo sob `/api/v1`, com DTOs JSON, métodos HTTP adequados para cada operação, códigos de status consistentes e um formato estruturado de erro. Nesse cenário, documentar os dois contratos separadamente preservaria o fluxo HTML existente e deixaria explícito o contrato destinado às integrações. Essa evolução é uma recomendação futura; não faz parte da implementação atual descrita neste documento.
