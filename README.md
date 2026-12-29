# shared-ci

Workflow central reutilizável (`workflow_call`) para aplicar o **Quality Gate, Security & Code Health CI** em todos os projetos. Qualquer melhoria enviada para a branch `main` deste repositório passa a valer automaticamente no próximo push/PR de todos os repositórios que o chamam.

## Estrutura

- `.github/workflows/code-health-ci.yml` — workflow central parametrizado.
- `templates/caller-ci.yml` — arquivo enxuto para copiar como `.github/workflows/ci.yml` em cada projeto.
- `configs/.jscpd.default.json` e `configs/knip.default.json` — configs opcionais para copiar para um projeto caso queira customizar regras localmente.

## Como ativar

1. Crie o repositório **público** `Davi-Lv/shared-ci` no GitHub (repositórios pessoais exigem visibilidade pública para compartilhar workflows com outros repos privados ou públicos).
2. Suba o conteúdo desta pasta para a branch `main`.
3. Em cada projeto, substitua o `.github/workflows/*.yml` atual pelo conteúdo de `templates/caller-ci.yml` (salvo como `.github/workflows/ci.yml`) e ajuste as flags em `with:`.

## Inputs disponíveis

| Input | Tipo | Padrão | Descrição |
| --- | --- | --- | --- |
| `node_version` | string | `'20'` | Versão do Node.js |
| `working_dir` | string | `'.'` | Subpasta do `package.json` (ex.: `'app'` em monorepos) |
| `is_nextjs` | boolean | `false` | Ativa análise de bundle `.next` |
| `has_firestore` | boolean | `false` | Verifica existência de `firestore.rules` |
| `has_env_example` | boolean | `true` | Verifica existência de `.env.example` |
| `run_codeql` | boolean | `false` | Executa CodeQL (exige repo público ou GitHub Advanced Security) |
| `run_semgrep` | boolean | `true` | Executa Semgrep (`p/default`, `p/typescript`, `p/react`) |
| `strict_semgrep` | boolean | `false` | Faz Semgrep bloquear o CI em erros |
| `run_osv` | boolean | `true` | Executa Google OSV-Scanner nas dependências |
| `strict_osv` | boolean | `false` | Faz OSV-Scanner bloquear o CI em CVEs |
| `run_madge` | boolean | `true` | Detecta imports circulares em `src_dir` |
| `strict_madge` | boolean | `false` | Faz Madge bloquear o CI em imports circulares |
| `run_tests` | boolean | `true` | Roda `npm test` se existir script de teste real |
| `run_smoke` | boolean | `false` | Roda smoke test Playwright + Axe após o build |
| `smoke_routes` | string | `'/'` | Rotas separadas por espaço testadas no smoke test |
| `run_typecheck` | boolean | `true` | Roda `npm run typecheck` (ou `npx tsc --noEmit`) |
| `run_lint` | boolean | `true` | Roda `npm run lint` se o script existir |
| `run_build` | boolean | `true` | Executa build de produção |
| `run_lighthouse` | boolean | `false` | Roda Lighthouse CI após o build |
| `src_dir` | string | `'src/'` | Pasta analisada por JSCPD e Lychee (manter `/` no final) |
| `public_dir` | string | `'public/'` | Pasta de assets verificada (manter `/` no final) |
| `max_image_kb` | number | `500` | Limite em KB para alerta de imagens |
| `build_command` | string | `'npm run build'` | Comando simples de build |
| `start_command` | string | `'npm run start'` | Comando simples para subir app no Lighthouse |
| `lighthouse_url` | string | `'http://localhost:3000'` | URL auditada pelo Lighthouse |
