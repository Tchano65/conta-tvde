# Agente de pesquisa (Claude Code)

Dois agentes que pesquisam, verificam fontes e escrevem um relatório:

| Ficheiro | Papel |
|---|---|
| `CLAUDE.md` | Regras: escopo, fontes prioritárias, formato do relatório, factos vs. inferências |
| `.claude/agents/pesquisador.md` | Pesquisa (WebSearch/WebFetch), divide em frentes paralelas, grava o relatório |
| `.claude/agents/verificador.md` | Abre cada link, confere datas, aponta afirmações sem sustentação |
| `relatorios/` | Onde ficam os relatórios (`AAAA-MM-DD-<tema>.md`) |

## Como usar

Precisa do Claude Code instalado (plano Pro/Max, Console ou provedor compatível).

```bash
cd pesquisa
claude --agent pesquisador
```

Depois escreva o pedido, por exemplo:

> Compare cinco softwares de faturação/contabilidade para um motorista TVDE em
> Portugal. Pesquise preços atuais, integrações (Uber, Bolt, AT/e-Fatura) e
> limitações. Cite fontes oficiais e apresente critérios de escolha.

Ou, numa sessão normal aberta nesta pasta: `@pesquisador (agent) ...`.

## Dicas
- **Sem resultados web?** Confirme que `WebSearch` está nos `tools:` do agente e
  que a sessão tem acesso à web.
- **Fontes estranhas?** Peça: "Passe o relatório de novo ao verificador."
- **Mais qualidade?** Troque `model: sonnet` por `model: opus` no agente.
- Defina prazo e orçamento no pedido e confirme as informações decisivas antes de
  contratar.
