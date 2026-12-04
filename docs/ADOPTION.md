# Guia de adoção do Modelo R

Guia para aplicar o Modelo R (ambientes montados a partir de PRs) em outro repositório. Escrito para ser executado por um agente de código, com um humano aprovando as etapas marcadas como **decisão humana**.

Leia o guia inteiro antes do primeiro passo.

## Como usar

1. Copie este arquivo para o repositório alvo (ex.: `docs/MODELO-R.md`).
2. Peça ao agente: _"aplique o Modelo R neste repositório seguindo `docs/MODELO-R.md`"_.

A **implementação de referência** é o piloto público `https://github.com/lucas-santosP/trunk-flags-pilot`, na tag `modelo-r-ref-1`. O código dela é a fonte de verdade do comportamento: este guia diz o que copiar, o que adaptar e como validar. Clone-a numa pasta temporária, fora do repositório alvo:

```bash
git clone --depth 1 --branch modelo-r-ref-1 https://github.com/lucas-santosP/trunk-flags-pilot "$TMPDIR/modelo-r-ref"
```

Antes da adoção na empresa, a referência deve ir para um repositório da organização (aprovação do techlead/segurança). Troque a URL acima quando isso acontecer.

Vocabulário usado no guia:

- **núcleo**: arquivos copiados sem alteração. Implementam as regras do modelo.
- **ponto de encaixe**: lugar onde o projeto alvo difere da referência (build, publicação, URLs). Cada um tem um **contrato** que a adaptação precisa cumprir.
- **robô**: os workflows `deploy-dev`, `deploy-homol` e `_deploy-env`.

## O modelo

```text
main      = produção (cada merge gera uma release que aguarda aprovação)
env/dev   = main + PRs com review aprovado (as de homol primeiro)
env/homol = main + PRs com label "homol"
```

`env/dev` e `env/homol` são recriadas do zero pelo robô a cada mudança. Ninguém faz PR para elas: uma PR por feature, sempre contra `main`.

## Invariantes

Toda adaptação preserva estas regras. Se um ponto de encaixe não consegue cumpri-las no projeto alvo, pare e leve a questão ao humano.

**Montagem**

1. Entram em dev e homol PRs abertas contra `main`, não draft, do próprio repositório, com CI verde. Dev exige review aprovado (desligável com `ENV_REQUIRE_APPROVED_REVIEW=false`). Homol exige o label `homol`. CI pendente deixa a PR "aguardando".
2. Ordem = ordem de entrada no ambiente. Homol: momento do label `homol`. Dev: primeiro as PRs de homol, depois as demais pela aprovação do review. Dev é sempre superconjunto de homol.
3. Conflito de merge: a PR que chegou depois é pulada, com comentário e status vermelho.
4. Build quebrado: o robô confirma que a `main` builda e soma as PRs uma a uma. Sai só a PR que quebra o build somada às anteriores.
5. Aprovação de homol só quando entra código novo (PR nova, commit novo, commit na `main` que não passou por homol). Remoção de PR e mudança na lista de puladas sobem sem aprovação. Dev nunca pede aprovação.

**Merge e produção**

6. O status `homol-published` é check obrigatório do merge. Significa "este commit está publicado em homol", não "validado pelo QA". Push novo zera o status.
7. Hotfix: o label `hotfix`, aplicado por `maintain`/`admin`, dispensa homol **só para o commit atual**. A dispensa roda apenas no evento do label. Depois do merge, homol recebe a correção sem pedir aprovação.
8. Cada merge na `main` cria a tag `vX.Y.Z` como pre-release e um deploy de produção aguardando aprovação. Release nova cancela a pendente.
9. Rollback roda a partir da `main`, com a tag como parâmetro: ferramentas da `main`, código da tag.
10. Cada PR tem um único comentário de status (dev / homol / merge / produção) editado pelo robô.

**Segurança**

11. O código das PRs é buildado num job sem secrets e com token só de leitura. Os secrets de publicação existem apenas no job de deploy, que publica um artefato já pronto.
12. Os scripts do robô vêm sempre da `main` (copiados antes de montar): uma PR não altera as regras que a avaliam.
13. Eventos de PR (`pull_request_target`, review) só disparam workflows na `main`. O job disparado por esses eventos nunca faz checkout do código da PR.
14. Produção publica apenas `/version.json`. O manifesto e o painel de ambientes ficam fora do build de produção, e o CI falha se vazarem.

**Nomes**: seguem [CONVENTIONS.md](CONVENTIONS.md) (workflows `<ação>-<alvo>.yml`, status `<env>-<estado>`, tags SemVer, títulos em Conventional Commits).

## Passo 0: levantamento

Preencha a tabela com fatos do repositório alvo. O que não estiver no código vira pergunta ao humano.

| Fato                                                    | Onde procurar                                  |
| ------------------------------------------------------- | ---------------------------------------------- |
| Tipo de app (SPA estática, Next, outro)                 | `package.json`, config do framework            |
| Gerenciador de pacotes e comando de install             | lockfile                                       |
| Como cada ambiente é buildado (mode, `.env.*`, vars)    | scripts de build, workflows atuais             |
| Variáveis que o build precisa e se alguma é secreta     | `.env*`, workflows atuais, config do framework |
| Provedor e destino de publicação de cada ambiente       | workflows atuais; senão, perguntar             |
| Autenticação do deploy (OIDC/role, token)               | workflows atuais; senão, perguntar             |
| URLs públicas de dev, homol e produção                  | perguntar                                      |
| Dev e homol acessíveis pelo runner do GitHub (sem VPN)? | perguntar                                      |
| O projeto tem ambiente dev?                             | perguntar                                      |
| Nome do job de CI que valida a PR                       | `.github/workflows`                            |
| Branch padrão é `main`?                                 | `gh repo view --json defaultBranchRef`         |
| Time de techleads (para `CODEOWNERS` e environments)    | perguntar                                      |
| Banco de dados e migrations por ambiente                | config do ORM/CMS; perguntar                   |

**Concluído quando** todas as linhas têm resposta. Se o app não é uma SPA estática (SSR, Next, Payload), leia [Apps com servidor](#apps-com-servidor) e resolva as decisões de lá com o humano antes do passo 1.

## Passo 1: copiar o núcleo

Copie da referência para os mesmos caminhos no repositório alvo:

| Arquivos                                                                                                                                | Tratamento                                     |
| --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| `shared/env-manifest.ts`                                                                                                                | núcleo                                         |
| `scripts/lib/*.ts` e seus `*.test.ts`, exceto `environment.ts` e `vite-env-files.ts`                                                    | núcleo                                         |
| `scripts/env-plan.ts`, `env-approval.ts`, `env-notify.ts`, `env-publish.ts`, `hotfix-waiver.ts`, `release-notify.ts`, `next-version.ts` | núcleo                                         |
| `.github/workflows/trigger-deploy-envs.yml`, `deploy-homol.yml`, `deploy-dev.yml` (só se houver dev)                                    | núcleo                                         |
| `scripts/env-assemble.ts`, `scripts/check-production-bundle.ts`, `scripts/lib/environment.ts`                                           | encaixe (passo 2)                              |
| `.github/workflows/_deploy-env.yml`, `deploy-production.yml`, `rollback-production.yml`, `.github/actions/*`                            | encaixe (passo 2)                              |
| `.github/workflows/ci.yml`                                                                                                              | mesclar com o CI existente (ver E5)            |
| `scripts/lib/vite-env-files.ts`, `src/env-panel/*`, `src/environment-badge.tsx`                                                         | opcional; só em SPA Vite + React (ver E2 e E8) |

Requisitos do núcleo no projeto alvo:

- Os scripts rodam com **Bun** (`oven-sh/setup-bun` nos workflows), mesmo que o app use npm/pnpm/yarn.
- Imports usam extensão `.ts`: o `tsconfig` que cobre `scripts/` e `shared/` precisa de `allowImportingTsExtensions` (ver `tsconfig.node.json` da referência).
- Os testes usam Vitest. Se o projeto usa outro runner, inclua `scripts/**/*.test.ts` e `shared/**/*.test.ts` num Vitest só para eles.
- Adicione ao `package.json` os scripts `env:*`, `release:*`, `hotfix:waiver` e `check:production-bundle` da referência.

**Concluído quando** typecheck e testes de `scripts/` e `shared/` passam no repositório alvo.

## Passo 2: pontos de encaixe

Adapte cada ponto ao levantamento do passo 0. O contrato é o que precisa continuar verdadeiro. A referência mostra como ele foi cumprido com Vite + Cloudflare Pages.

### E1. Build por ambiente

**Contrato**

- Existe um comando de build por ambiente que gera uma pasta estática (`dist`).
- O build recebe as variáveis `APP_VERSION`, `COMMIT_SHA`, `MAIN_SHA` e, em dev e homol, `ENV_MANIFEST_FILE` (caminho do manifesto da montagem).
- O build de dev e homol funciona **sem secrets**: roda no job de montagem, que executa código de PR (invariante 11). Configuração pública vai versionada (ex.: `.env.homol`).

**Onde adaptar**

- `scripts/env-assemble.ts`, função `build`: comandos de install e build. A referência usa `bun install --frozen-lockfile` e `bun run build:<env>`.
- `.github/actions/build-deploy/action.yml`: mesmos comandos, usados por produção e rollback.

### E2. Arquivos publicados

**Contrato**

- Todo ambiente serve `/version.json` com `{ environment, version, sha }`.
- Dev e homol servem `/manifest.json` com o conteúdo do arquivo apontado por `ENV_MANIFEST_FILE`.
- Os dois respondem sem cache (`Cache-Control: no-store`).
- Produção **não** serve `/manifest.json`.
- O runner do GitHub consegue ler `/manifest.json` de dev e homol pela URL. O robô compara com o manifesto anterior para decidir se há mudança e se precisa de aprovação.
  - Se a leitura falha, todo deploy é tratado como o primeiro: sempre pede aprovação.
  - Se dev ou homol forem internos (VPN, autenticação), **decisão humana**: como o runner lê o manifesto anterior. Ex.: um caminho liberado só para o manifesto, ou guardar o manifesto num bucket ou na API do GitHub.

**Referência**

- `scripts/lib/vite-env-files.ts`: plugin Vite que emite os dois JSON e o arquivo `_headers` do Cloudflare.
- Em outro provedor, defina o `Cache-Control` no upload (ex.: metadados do objeto no S3).

### E3. Publicação

**Contrato**

- Uma action local recebe a pasta já buildada, o ambiente, a versão e o sha, e publica no destino do ambiente.
- Credenciais entram só nessa action. Ela roda no job `deploy`, que tem `environment:` para as aprovações valerem.
- A ação de rollback usa a mesma action.

**Referência**

- `.github/actions/pages-deploy` publica com `wrangler pages deploy`.
- `.github/actions/build-deploy` builda e chama a anterior (produção e rollback).
- Renomeie para o provedor (ex.: `s3-deploy`) e troque o `uses:` em `_deploy-env.yml` e em `build-deploy`.

Esboço para AWS S3 + CloudFront (**não validado no piloto**; valores entre `<>` são fictícios):

```yaml
- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ inputs.aws-role-arn }}
    aws-region: <regiao>
- shell: bash
  env:
    DIRECTORY: ${{ inputs.directory }}
    BUCKET: ${{ inputs.bucket }}
    DISTRIBUTION_ID: ${{ inputs.distribution-id }}
  run: |
    aws s3 sync "$DIRECTORY" "s3://$BUCKET" --delete \
      --exclude index.html --exclude version.json --exclude manifest.json \
      --cache-control "public,max-age=31536000,immutable"
    for file in index.html version.json manifest.json; do
      if [ -f "$DIRECTORY/$file" ]; then
        aws s3 cp "$DIRECTORY/$file" "s3://$BUCKET/$file" --cache-control "no-store"
      fi
    done
    aws cloudfront create-invalidation --distribution-id "$DISTRIBUTION_ID" \
      --paths /index.html /version.json /manifest.json
```

Requisitos de segurança para AWS:

- OIDC com uma role por ambiente, sem chave estática. A trust policy de cada role aceita só o environment correspondente (`repo:<org>/<repo>:environment:<env>`).
- Cada role tem permissão mínima: escrita no bucket do ambiente e invalidação na distribuição do ambiente.
- O job precisa de `permissions: id-token: write`.
- Bucket, distribuição (com fallback de SPA para `index.html`), provedor OIDC e roles são infraestrutura: vêm do time de infra ou de IaC, com chamado e dupla validação. O agente não os cria.

### E4. URLs dos ambientes

**Contrato**: as URLs de dev, homol e produção vêm de configuração, não de padrão do provedor.

**Onde adaptar**

- Crie as variáveis de repositório `ENV_URL_DEV`, `ENV_URL_HOMOL` e `ENV_URL_PRODUCTION`. Use-as em:
  - `environment.url` dos jobs `deploy` (`_deploy-env.yml`, `deploy-production.yml`, `rollback-production.yml`);
  - `PREVIOUS_MANIFEST_URL` em `_deploy-env.yml`;
  - `scripts/lib/environment.ts`, que alimenta os links do painel.
- Remova `CF_PAGES_PROJECT` e o padrão `*.pages.dev`.

### E5. Check de CI

**Contrato**: o robô só monta PRs cujo check de CI concluiu com sucesso. O nome do check é a constante `CI_CHECK_NAME` (`scripts/lib/github.ts`, valor `checks`) e é o mesmo exigido no ruleset.

**Onde adaptar**

- Mescle o `ci.yml` da referência com o CI existente, num único job que valida tudo (format, lint, typecheck, testes, builds, `check:production-bundle`).
- Se o nome do job for outro, troque `CI_CHECK_NAME`.
- O `name:` do workflow precisa ser `CI`: `deploy-dev.yml` e `deploy-homol.yml` escutam `workflow_run` de `[CI]`.

### E6. Produção limpa

**Contrato**: o build de produção tem `version.json` com `environment: production`, não tem `manifest.json` e não contém o painel. O CI e o deploy de produção falham caso contrário.

**Onde adaptar**: em `scripts/check-production-bundle.ts`, troque `FORBIDDEN_MARKERS` por textos que só existem no painel do projeto alvo. Sem painel, deixe apenas as verificações de `manifest.json` e `version.json`.

### E7. Dev opcional

**Contrato**: dev existe se e só se `.github/workflows/deploy-dev.yml` existe na `main`. O trigger e o comentário de status já tratam a ausência.

**Onde adaptar**: projeto sem dev não copia `deploy-dev.yml` e não cria o environment `dev`.

### E8. Painel de ambientes (opcional)

Matriz PR × ambiente exibida em dev e homol, lida do `/manifest.json`.

- Referência para React + Vite: `src/env-panel/` e as definições `__APP_ENV__`/`__ENV_PANEL__` em `vite.config.ts`.
- Em produção, o painel some por eliminação de código morto (`__APP_ENV__ !== 'production'`).
- Mostra títulos de PR: dev e homol precisam ser internos ou protegidos.

**Concluído quando**:

- cada contrato de E1 a E7 é verdadeiro no projeto alvo;
- `grep -rn "pages.dev\|wrangler\|CF_PAGES\|CLOUDFLARE"` não encontra nada, exceto se o destino for de fato o Cloudflare Pages;
- CI completo passa localmente.

## Passo 3: configuração do GitHub (decisão humana)

O agente prepara a lista e os comandos `gh`. A execução depende de autorização explícita do humano. Em repositórios da empresa, alterações de ruleset, environments e `CODEOWNERS` são mudanças de controle de acesso: chamado, dupla validação e aprovação formal.

**Labels**: `homol`, `hotfix`, `release:minor`, `release:major`.

**Política de Actions (só repositório público)**: desde 2 de dezembro de 2026 o GitHub bloqueia `pull_request_target` em repositórios públicos sem política própria, e o _Trigger deploy envs_ falha com _startup failure_. Crie em _Settings → Actions → Policies_ uma política `active` que permita o evento `pull_request_target`. Repositórios privados e internos não são afetados.

**Variáveis**

- `ENV_URL_DEV`, `ENV_URL_HOMOL`, `ENV_URL_PRODUCTION`.
- As do provedor (ex.: role ARN, bucket, distribuição por ambiente).
- Opcional: `HOTFIX_ALLOWED_ROLES` (padrão `admin,maintain`).
- `ENV_REQUIRE_APPROVED_REVIEW` fica ausente no projeto real.

**Environments**

| Environment  | Reviewers         | Branches e tags   |
| ------------ | ----------------- | ----------------- |
| `dev`        | nenhum            | `main`            |
| `homol`      | time de techleads | `main`            |
| `homol-sync` | nenhum            | `main`            |
| `production` | time de techleads | `main` e tag `v*` |

`homol-sync` é usado quando a remontagem de homol não traz código novo (invariante 5).

**Pull requests**: só squash merge, com mensagem padrão = título da PR.

**`CODEOWNERS`**: `.github/`, `scripts/` e `shared/` pertencem ao time de techleads.

**Ruleset da `main`**

- Status obrigatórios: `checks` (ou o nome de E5) e `homol-published`.
- Sem "Require branches to be up to date".
- PR obrigatória, com:
  - aprovações ≥ 1;
  - review de Code Owners;
  - dismiss stale approvals;
  - approval of the most recent reviewable push.
- Só squash; bloquear force push.

**Ordem**: aplique o ruleset **depois** do merge da PR de adoção e do primeiro deploy de homol. Antes disso, `homol-published` não existe e travaria a própria PR de adoção.

**Concluído quando** cada item acima está aplicado ou registrado como pendente com responsável.

## Passo 4: primeira execução

1. Merge da PR de adoção. O _Deploy production_ cria a primeira tag e aguarda aprovação: aprove.
2. _Deploy dev_ e _Deploy homol_ rodam pelo push. A primeira montagem de homol pede aprovação (primeiro deploy): aprove.
3. Confira:
   - `/version.json` em produção;
   - `/manifest.json` em homol;
   - produção sem painel.
4. Aplique o ruleset (passo 3).

## Passo 5: validação

Rode os cenários com PRs de teste pequenas (texto, cor) e registre o resultado na PR de adoção.

| #   | Cenário                                             | Esperado                                                                                                                  |
| --- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| 1   | PR com review → label `homol` → merge               | dev automático; homol pede aprovação; `homol-published` verde; prod aguarda aprovação; homol e dev remontam sem aprovação |
| 2   | Duas PRs em homol, merge de uma                     | produção recebe só a mergeada; a outra continua em homol                                                                  |
| 3   | Duas PRs alteram a mesma linha, label em ambas      | a segunda é pulada com "conflita com #N"; status vermelho                                                                 |
| 4   | Duas PRs verdes isoladas que quebram o build juntas | só a que chegou depois sai, com "build falha com esta PR somada a #N"                                                     |
| 5   | Label `hotfix` por techlead → merge                 | homol dispensado só para o commit atual; push novo trava o merge; homol recebe sem aprovação                              |
| 6   | Remover o label `homol`                             | homol remonta sem a PR e sem aprovação; status volta para pendente                                                        |
| 7   | Fechar PR sem merge                                 | sai de dev e homol                                                                                                        |
| 8   | _Rollback production_ com a tag anterior            | produção volta; a tag vira Latest; PRs revertidas marcadas no comentário                                                  |
| 9   | Label `hotfix` por quem não é `maintain`/`admin`    | label removido com comentário                                                                                             |

**Concluído quando** todos os cenários aplicáveis passaram. Os que dependem de uma segunda conta (9 e review obrigatório) ficam registrados como pendentes se não houver segunda conta.

## Apps com servidor

A referência cobre SPA estática. Para Next.js (SSR) e Payload CMS, as decisões abaixo são do humano. O agente apresenta as opções e não segue sem resposta.

| Tema       | Diferença                                                                                                                    | Opções                                                                                                                                                                                  |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Artefato   | O build gera um servidor (`.next` standalone ou imagem de container), não uma pasta estática                                 | E3 publica uma imagem (registry + serviço) ou um bundle de servidor; o job `assemble` passa a gerar o artefato e o `deploy` só o publica                                                |
| Build      | `next build` pode precisar de variáveis secretas ou de banco (SSG, `generateStaticParams`, config do Payload)                | Build sem acesso a dados (renderização dinâmica nas páginas que leem o banco); ou build no job de deploy, aceitando o risco de rodar código de PR com secrets (exige aval de segurança) |
| Migrations | Homol é compartilhado: a migration de uma PR não mergeada roda no banco de homol; tirar a PR de homol não desfaz a migration | Só migrations aditivas (expand/contract); banco de homol recriado de um snapshot a cada montagem; ou migrations só depois do merge                                                      |
| JSON fixos | `/version.json` e `/manifest.json`                                                                                           | Arquivos em `public/` gerados antes do build, ou route handlers                                                                                                                         |
| Painel     | Componente React reaproveitável                                                                                              | Renderizar só quando o ambiente não é produção, no servidor                                                                                                                             |

## Limitações conhecidas

- A atualização das branches `env/*` é best-effort: o `GITHUB_TOKEN` não publica mudanças em `.github/workflows`, então uma PR que altera workflow não atualiza a branch. O deploy não é afetado.
- O robô lê no máximo 100 PRs abertas contra `main` (`fetchOpenPullRequests`).
- A branch `main` está fixa nos workflows e scripts.
- O nome "Modelo R" é interno. A base é trunk-based development, branch de integração descartável (`seen` em `gitworkflows(7)`) e merge queue. Valide as referências nas fontes antes de apresentar.
- Não validados no piloto: review obrigatório com segunda conta, recusa do `hotfix` por quem não tem permissão, projeto sem dev e o adaptador AWS.
