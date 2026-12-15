# Roadmap — SquadKit

> Atualizado 2026-12-15 (v0.9.4, fork `v1` de [NiksonHernandes](https://github.com/NiksonHernandes/squadkit),
> baseado no SquadKit de ethierre). Tese: **prompt de agente é commodity;
> o fosso é contexto curado + enforcement externo + evals.**
>
> **Para que serve este arquivo:** mostra o que já foi entregue, o que vem a seguir (em ordem de valor)
> e o que o projeto decidiu NÃO fazer. É o lugar para decidir prioridades antes de abrir uma task; o
> detalhe de cada versão fica no [CHANGELOG.md](CHANGELOG.md).

## ✅ ENTREGUE

**v0.4.0** — multi-CLI (core neutro + adapters claude/cursor/codex/vscode/genérico) ·
`/montar-contexto` (caça-contradições → fatos canônicos) · `/montar-squad` + `/fechar-sprint` ·
validadores `validar-squad`/`validar-spec` · evals golden (3 cenários) · telemetria + dashboard ·
modelo = escolha do usuário (3 sugestões via leaderboards) · best-practices com `whenToUse`
(6 docs à época; hoje 13) · domínio pessoal · repo GitHub + instalador pwsh.

**v0.5.x** — Google Antigravity (workflows + agents.md) · AGENTS.md canônico sempre · CA-n/EARS +
ondas + complexidade no SPEC · protocolo de clarificação · camadas cegas + convergência
(`não-pedido`) + P0/P1 · contrato de evidência por tipo (anti-Potemkin) · ciclo de vida do canon ·
Resumo de Entendimento no montar-contexto · `atualizar-squad.ps1` + manifesto · scripts auto-raiz ·
dossiê `docs/PESQUISA-MERCADO-2026-07.md`.

**v0.6.x** — validador de rastreabilidade CA→task→verificação em código · hook anti-burla
universal (git pre-commit) · onboarding `-Interativo` · checklist "unit tests for English" como
gate · +6 best-practices (banco, segurança de API, SEO/YouTube, finanças pessoais, qualidade de
spec, **design-distintivo** anti-template de IA) · método Karpathy como pré-voo
(`engenharia-agentica.md`) · papel `squad-qa-browser` · dossiês de telemetria e hooks/QA-browser.

**v0.7.x** — rédea por task (assistida/supervisionada/autônoma) · orçamento de diff
(`validar-diff.ps1` + `diffMaximo`) · explain-back obrigatório · guardas de git anti-`--no-verify`
em 3 IDEs · modo demo de 5 minutos · **checkup adversarial completo** (HISTORICO unificado, hooks
cross-platform via `{{PWSH}}`, contagens corrigidas, glossário e pré-requisitos no README,
enforcement em 3 camadas documentado).

**v0.7.2** — evals automatizados com promptfoo (`evals\promptfoo\`) + dossiê Paperclip.

**v0.8.x** — README bilíngue (EN/PT-BR) + pacote de idioma (`-Idioma`) · correção `pwsh` × `powershell`
no Windows · fluxo contínuo sem fechar/abrir o chat + entrega sem git · `/montar-contexto` em modo
rápido ou completo + seção "quanto tempo leva".

**v0.9.x (fork `v1`)** — diário de bordo no Git (`diario.ps1`, PR/MR em rascunho) · entrevista de
contexto calibrada pelo perfil de quem responde · integração de MCP aos papéis, com confirmação
explícita · Mapa do Projeto (documentação viva opcional) · `/abrir-mr` e `/review-mr` (ciclo de MR no
GitLab, sem merge automático) · README alinhado ao fork.

## PRÓXIMO (em ordem de valor)

0. **Fork `v1` — pendências próprias:**
   - Levar `/abrir-mr`, `/review-mr` e `diario-de-bordo` para os adapters **Cursor, Antigravity e
     Codex** (hoje só há wrapper de skill no Claude Code).
   - Suporte a **GitHub** (PR) nas duas skills de MR, além do GitLab.
   - Evals golden para o ciclo de MR (ex.: o squad respeita "nunca mergeia" e o gate de aprovação?).
   - Conferir se `validar-squad.ps1` cobre os arquivos novos do core.

1. **`coletar-custo.ps1`** no fechar-sprint — desenho pronto no
   [dossiê de telemetria](docs/PESQUISA-TELEMETRIA-CUSTO-2026-07.md): Claude Code por task (JSON
   headless + transcript), ccusage p/ Codex/Gemini/Copilot, colunas `fonte`/`billing_mode`.
2. **Guia de setup Playwright MCP por IDE** para o `squad-qa-browser` + hook Stop que bloqueia
   encerrar o QA sem os arquivos de evidência ([dossiê](docs/PESQUISA-HOOKS-QA-BROWSER-2026-07.md)).
3. **Rédea automática sugerida** — o arquiteto propõe a rédea por heurística (toca
   migração/auth/pagamento → assistida) e o humano confirma no gate do SDD.
4. **Sync de conhecimento entre projetos** (padrão agent-os) — standards/lições de um squad voltam
   para uma base herdável.
5. ~~Automatizar os evals~~ → ✅ suíte promptfoo em `evals\promptfoo\` (v0.7.2, padrão Paperclip);
   falta plugar no CI do repo (papel alterado → evals verdes ou MR bloqueado).
5b. **Padrões de enforcement do Paperclip** ([dossiê](docs/PESQUISA-PAPERCLIP-2026-07.md)):
   aprovação de review ligada ao **hash do diff** (mudou pós-aprovação → re-aprovar) ·
   consent-gate para mudança de spec/papel (diff exibido + aprovação de turno anterior + uso único) ·
   trust-tiers de evidência (fonte low-trust quarentenada) · budget hard-stop de custo por escopo
   (no coletar-custo) · guardas regex de prompt-injection nos validadores.
6. **Nível CI — esteira como pipeline** (GitLab/GitHub Actions): label na issue dispara o agente
   headless; N demandas em paralelo, auditável.
7. **PATH-shim de git** (camada anti-bypass extra universal) + CI backstop de exemplo.
8. **Expor SquadKit como MCP server** — board, specs e telemetria como tools para qualquer CLI.

## VISÃO (3+ meses)

- Agent SDK / Managed Agents com o SDD como rubrica de *Outcome* (o harness itera até a entrega
  satisfazer a spec).
- Biblioteca comunitária de papéis/squads (contribuição via PR com evals obrigatórios).
- De ferramenta interna a produto — cases: fintech (7Risk), IDP (AIDC7), gestão (APPAI), conteúdo
  (YouTube), operações (PBM).

## O que NÃO fazer

- Motor de orquestração próprio (a CLI do usuário é o runtime — OpenSquad prova que engine não é o valor).
- Papéis novos sem demanda real (o sob-medida cobre).
- Composição/execução sem gate humano (aprovação de design/PRD/merge é feature, não atrito).
- Enforcement por prompt onde couber código (hook/script primeiro; prompt é a última linha).
- Rankings de modelo hardcoded (mudam todo mês — sempre apontar para leaderboards vivos).
