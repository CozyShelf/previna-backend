# AGENTS.md — previna-backend

Guia para agentes de IA (Codex, opencode, Cursor, Gemini, Claude Code). Curto de propósito: os detalhes estão no
`README.md` e em `docs/`; leia sob demanda pelo índice no fim.

## O que é

API REST do Previna: a gestante ganha pontos por consulta ou exame confirmado pelo médico e troca por cupons das
empresas parceiras. Perfis: `ADMIN`, `MEDICO`, `EMPRESA_PARCEIRA` (portal web) e `GESTANTE` (app). Ver `README.md`.

## Stack

Java 21, Spring Boot 3.5 (Web, Data JPA, Security, Validation, Mail), PostgreSQL + Flyway, JWT (jjwt),
springdoc-openapi, JUnit 5 + Mockito + AssertJ, JaCoCo. Build com Maven (`pom.xml`).

## Comandos

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=dev   # só a API, com PostgreSQL local (dev carrega db/seed)
mvn test                                             # unidade + controller; integração só com PREVINA_TEST_DB_URL
mvn -B -ntp verify                                   # o que a CI roda (testes + pisos do JaCoCo)
```

Pilha completa (API, banco, portal, app, MailHog): `docker compose up` no `previna-development`.
Testes de integração lá dentro:

```bash
docker compose exec db psql -U previna -d postgres -c "CREATE DATABASE previna_test"   # uma vez
docker compose exec -e PREVINA_TEST_DB_URL=jdbc:postgresql://db:5432/previna_test backend mvn test
```

`PREVINA_TEST_DB_URL` deve apontar para um banco **descartável**: as migrações são aplicadas nele.

## Regras obrigatórias

- Identificadores, mensagens e commits em português. Não traduza nomes existentes.
- Camadas: `controller` → `application/service` (regras) → `domain/repository`; DTOs em `application/dto`.
- Erros: dado inválido `400` (`DadosInvalidosException`), inexistente `404` (`NaoEncontradoException`), regra de
  negócio `409` (`ConflitoException`). **Nunca 422.** Corpo `{"message": "..."}`.
- Erro que o front trata de forma própria leva `codigo` (constante de `CodigoErro`). Os fronts decidem pelo
  `codigo`, nunca pelo texto; renomear uma constante quebra o contrato.
- Recurso de outro usuário responde igual ao inexistente (`404`). Gestante e empresa vêm do token, nunca da URL.
- Schema só por migração nova `V<n>__*.sql`. **Nunca edite migração já aplicada** (`ddl-auto: validate`).
- `db/seed` só carrega no profile `dev`; dado que precisa existir em produção vai em migração.
- Endpoint novo: adicione a linha em `ROTAS` do `MatrizAutorizacaoTest` (o teste falha sem ela).
- Listagens paginadas: `ListagemRequest` + `PaginaResponse`, ordem fixa no servidor, desempate por `id`.
- Concorrência: unicidade decidida por índice/constraint no banco, não por consulta antes de gravar; edições
  leem com `SELECT ... FOR UPDATE`; saldo só por `UPDATE` atômico. Prove com teste de integração.
- Mudou regra ou contrato: atualize `README.md`, `docs/README.md` (seção "Decisões") e o diagrama afetado.
- Cobertura subiu: suba os pisos `cobertura.linhas` e `cobertura.branches` do `pom.xml`.
- Branches de trabalho partem da `development` e voltam por PR, no padrão Conventional Commits (`feat:`, `fix:`,
  `test:`, `docs:`).
- A `development` só sobe para a `main` quando um módulo inteiro termina (ex.: o módulo de cupons). O deploy é feito
  depois, a partir da `main`. Não abra PR para a `main` no meio de um módulo.

## Definição de pronto

- `mvn -B -ntp verify` verde **com** `PREVINA_TEST_DB_URL` definido (igual à CI em `.github/workflows/ci.yml`,
  que sobe PostgreSQL 18 e reprova abaixo dos pisos do JaCoCo).
- Testes de unidade, de controller e, se houver banco ou concorrência envolvidos, de integração.
- Documentação e diagramas atualizados quando a regra ou o contrato mudou.

## Memória do projeto

- **Decisões** que ainda não viraram código (ou cujo porquê não cabe no código) vão para `docs/decisoes/`, um
  arquivo por decisão, `AAAA-MM-DD-assunto.md`, no modelo de `docs/decisoes/README.md`. As decisões já
  implementadas estão consolidadas em `docs/README.md` ("Decisões"); ao implementar uma nova, leve-a para lá.
- **Troca de agente:** antes de parar no meio de uma tarefa, escreva `HANDOFF.md` na raiz com estado, decisões
  tomadas, próximos passos e dúvidas abertas. O próximo agente o lê antes de começar e o atualiza ou apaga ao terminar. O arquivo está no
  `.gitignore`: é passagem de bastão, não documentação.
- Conhecimento durável (comandos, armadilhas, regras) vai para este arquivo ou para `docs/`, versionado, e não
  só na memória privada de uma ferramenta.

## Índice de `docs/`

| Caminho | Conteúdo |
| --- | --- |
| `docs/README.md` | Como gerar os diagramas (PlantUML), decisões de arquitetura e tabela de códigos de erro |
| `docs/domain/` | Modelo lógico do banco (segue as migrações) |
| `docs/use-cases/` | Casos de uso por perfil |
| `docs/sequence-diagrams/` | Diagramas de sequência de cada fluxo |
| `docs/implementation-diagrams/` | Fluxos internos da API por camada |
| `docs/superpowers/plans/` | Planos de implementação já executados (histórico) |
| `docs/decisoes/` | Registro de decisões (modelo no README da pasta) |
