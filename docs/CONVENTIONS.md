# Convenção de nomes de CI/CD

Padrão para nomear workflows, jobs, status checks, tags e títulos de PR. Objetivo: qualquer pessoa entende, pela lista do Actions, **o que** cada workflow faz e **onde** ele age, sem abrir o arquivo.

## Base

Não existe um padrão oficial do GitHub para nomes de workflow. Esta convenção é interna e se apoia em vocabulário reconhecido:

| Referência                                                            | O que usamos dela                                                                                  |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| _The Twelve-Factor App_, fator V "Build, release, run" (12factor.net) | Etapas separadas e nomeadas pelo verbo: build, release, deploy                                     |
| _Continuous Delivery_ (Jez Humble e David Farley)                     | Vocabulário de _deployment pipeline_ e promoção entre ambientes                                    |
| Distinção _deploy_ × _release_ (literatura de entrega contínua)       | _deploy_ = colocar uma versão em um ambiente; _release_ = versionar/disponibilizar (tag + Release) |
| Termos do GitHub: _environments_, _deployments_, _reusable workflows_ | O alvo do nome é o nome do Environment; reutilizáveis ficam na raiz de `.github/workflows`         |
| Semantic Versioning (semver.org)                                      | Tags `vMAJOR.MINOR.PATCH`                                                                          |
| Conventional Commits (conventionalcommits.org)                        | Títulos de PR (viram o commit no squash)                                                           |

> Antes de levar esta convenção para outros times, valide as referências nas fontes originais.

## Regras

### 1. Workflows de entrada: `<ação>-<alvo>.yml`

Workflows disparados por eventos (push, PR, manual, cron).

- **kebab-case**, em inglês.
- **Ação**, de uma lista fechada:

  | Ação       | Quando usar                                                         |
  | ---------- | ------------------------------------------------------------------- |
  | `ci`       | validação sem publicar nada (lint, testes, build). Arquivo `ci.yml` |
  | `deploy`   | publica em um ou mais ambientes                                     |
  | `rollback` | republica uma versão anterior                                       |
  | `trigger`  | só repassa eventos para outro workflow (não monta nem publica)      |

  Uma ação nova entra na lista por decisão do time, não por PR isolada.

- **Alvo**: o nome do Environment do GitHub, exatamente igual (`dev`, `homol`, `production`). Nunca abreviar (`prod`). Vários ambientes: `envs`.
- **`name:`** (o que aparece no Actions): `<Ação> <alvo>` legível, ex.: `Deploy production`, `Deploy homol`. Um workflow por ambiente.

### 2. Workflows reutilizáveis: `_<ação>-<alvo>.yml`

Workflows que **só** têm o gatilho `workflow_call`: ninguém os executa pelo Actions, só outros workflows.

- Prefixo `_` (privado/interno). Na listagem de arquivos, ficam agrupados.
- Se o workflow também puder ser executado manualmente (`workflow_dispatch`) ou por evento, **não** leva `_`.
- O GitHub exige que todos fiquem na raiz de `.github/workflows` (sem subpastas): o prefixo é o que os diferencia.

### 3. Jobs

Um verbo da etapa: `release`, `build`, `test`, `assemble`, `notify`, `deploy`, `verify`, `trigger`. Em reutilizáveis chamados por ambiente, o Actions mostra `<ambiente> / <job>` (ex.: `homol / deploy`).

### 4. Status checks gravados pelos workflows

`<ambiente>-<estado>`, em inglês e no particípio: `homol-published`, `dev-published`. O nome descreve **o fato** verificado, não uma intenção (`homol-validado` foi descartado por sugerir validação de QA).

### 5. Concorrência

`concurrency.group` = nome do arquivo sem extensão e sem `_`; em jobs por ambiente, acrescentar `-<job>-<ambiente>`: `deploy-production`, `deploy-env-deploy-homol`. Workflows que não podem rodar juntos (deploy e rollback de produção) compartilham o grupo.

### 6. Tags e releases

SemVer com prefixo `v` (`v1.4.2`). Bump `patch` por padrão; labels `release:minor` e `release:major` na PR alteram.

### 7. Títulos de PR

Conventional Commits: `feat: …`, `fix: …`, `chore: …`, `docs: …`, `refactor: …`, com escopo opcional (`fix(env): …`). Com squash, o título vira a mensagem do commit na `main`.

## Aplicação neste repositório

| Arquivo                   | Tipo         | `name:`             | Gatilhos                                               |
| ------------------------- | ------------ | ------------------- | ------------------------------------------------------ |
| `ci.yml`                  | entrada      | CI                  | PR                                                     |
| `deploy-dev.yml`          | entrada      | Deploy dev          | push na `main`, fim do CI, manual, trigger             |
| `deploy-homol.yml`        | entrada      | Deploy homol        | push na `main`, fim do CI, manual, trigger             |
| `trigger-deploy-envs.yml` | entrada      | Trigger deploy envs | eventos e reviews de PR                                |
| `deploy-production.yml`   | entrada      | Deploy production   | push na `main`                                         |
| `rollback-production.yml` | entrada      | Rollback production | manual                                                 |
| `_deploy-env.yml`         | reutilizável | Deploy environment  | `workflow_call` (só pelos `deploy-dev`/`deploy-homol`) |

| Antes                | Depois                                |
| -------------------- | ------------------------------------- |
| `env-sync.yml`       | `deploy-dev.yml` + `deploy-homol.yml` |
| `env-sync-relay.yml` | `trigger-deploy-envs.yml`             |
| `env-deploy.yml`     | `_deploy-env.yml`                     |
| `release-prod.yml`   | `deploy-production.yml`               |
| `rollback-prod.yml`  | `rollback-production.yml`             |

## Checklist para padronizar outro repositório

1. Listar os workflows e classificar cada um em entrada ou reutilizável.
2. Renomear arquivos e `name:` pelas regras 1 e 2; ajustar `uses:` e `gh workflow run <arquivo>`.
3. Conferir os Environments do GitHub: nomes iguais aos alvos.
4. Renomear status checks gravados por scripts e **atualizar o ruleset** na mesma janela (senão o merge trava).
5. Ajustar `concurrency.group`.
6. Atualizar README/docs. Runs antigos continuam no histórico com o nome antigo.
