# governance

Governança determinística de ações: classificação, confirmação vinculada e auditoria, independente da Cognição.

Repositório: https://github.com/ThinkIac/governance.

## Uso no ThinkIac

Este pacote foi extraído de `packages/governance`. Preserve a identidade `governance` do manifest ao instalá-lo em um workspace Lógos. Views, rotas, ferramentas e hooks são descobertos pelo runtime e dependem dos provedores correspondentes. Esta extração publica o código atual; não converte JavaScript para LógosType nem implementa instalação por perfil.

## Dependências e validação

Dependências declaradas: `logos`.

Scripts disponíveis: `npm run test`.

## Segurança e dados locais

Credenciais devem ser configuradas no ambiente de destino. Não acompanham esta extração bancos, sessões, uploads, perfis pessoais, arquivos `.env`, caches ou backups. As exclusões foram registradas em relatório externo à publicação. Configure segredos pelo host, sem incluí-los em commits.

## Documentação anterior

# Governance

Camada determinística de segurança para ações do agente. Classifica cada ação
como `safe`, `needs_confirmation` ou `blocked`; as confirmações são vinculadas
ao hash da ação e só podem ser resolvidas uma vez via StructuredInput.

O enforcement ocorre no loop do Aurora antes da execução. O hook `tool_before`
apenas observa integrações externas e nunca tenta pausar processos que não
ofereçam contrato de retomada.

Regras iniciais: consultas são seguras; escrita, rede, custo e execução exigem
confirmação; segredos, bypasses e operações irreversíveis específicas bloqueiam.
Os argumentos são redigidos na auditoria.

## Modos de aprovação por sessão

Cada sessão escolhe, na InputBar, como as ações são aprovadas. A policy fica em
`data/policies.json` (config de UI, fora da auditoria) e é aplicada por cima da
classificação determinística do engine:

| Modo | Comportamento |
| --- | --- |
| `auto` | Executa direto o que exigiria confirmação e registra como risco assumido. O que é `blocked` (segredos, bypass) continua bloqueado. |
| `semi` (default) | Uma LLM classifica ações permitidas pelo preset, e a matriz determinística aplica o limite. Falha de LLM ou resposta inválida sempre pede confirmação. |
| `manual` | Toda ação que altera estado precisa de aprovação; leituras (`get`/`list`/`read`/…) passam direto. |

Presets do modo `semi`:

| Preset | Comportamento |
| --- | --- |
| `read_only` (default) | Apenas leituras comprovadas são executadas. Qualquer alteração, execução, custo ou efeito externo pede aprovação. |
| `workspace_edits` | A LLM pode liberar apenas criações e edições locais no workspace. Exclusões, movimentos, execução, rede e publicação continuam pedindo aprovação. |
| `custom` | A LLM avalia o texto da política do usuário; ações ambíguas continuam pedindo aprovação. |

Rotas: `GET /governance/policy?sessionId=…` e
`POST /governance/policy { sessionId, mode, preset, prompt }`.

O card de confirmação carrega o comando real (`pacote.tool`) e cada argumento
já redigido — a UI mostra os parâmetros, não uma pergunta genérica.

## Registros encontrados no código

- `hook`: `device:response`, `logos:governance:resolve`, `tool_before`.
- `router`: `confirmations/pending`, `confirmations/resolve`, `confirmations/settings`, `decisions`, `evaluate`, `policy`, `system/action`, `system/view`.
- `tool`: `evaluateGovernanceAction`, `getGovernancePolicy`, `listGovernanceDecisions`, `listGovernancePolicies`, `listPendingConfirmations`, `resolveGovernanceConfirmation`, `setGovernancePolicy`.

A lista é um inventário estático e pode incluir registros em testes; não garante disponibilidade sem os provedores do host.

Há imports relativos para diretórios superiores. A instalação isolada e a composição por perfil precisam resolver esses vínculos antes de remover a cópia da base.

