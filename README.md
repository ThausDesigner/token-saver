# token-saver

Skill única e enxuta para agentes de código (**Claude Code**, **Antigravity**, **Codex**, **Cursor**) que reduz o consumo de tokens combinando 3 estratégias sem adicionar overhead de MCP nem binários externos:

1. **Saída comprimida (estilo Caveman):** corta saudações, confirmações e resumos óbvios; suporta modos `enxuto` (padrão), `ultra` e `normal`.
2. **Terminal silencioso (estilo RTK):** prioriza flags compactas (`git status -sb`, `git diff --stat`, testes só com falhas) e limita saídas longas no terminal.
3. **Contexto cirúrgico (estilo Context Mode):** busca antes de ler, lê apenas faixas de linhas necessárias, redireciona logs grandes para arquivo temporário e mantém higiene de sessão (`/clear` / `/compact`).

---

## Instalação

### Via CLI (`skills`)
```bash
npx skills add ThausDesigner/token-saver
```

### Manual (Claude Code / Cursor / Codex / Antigravity)
Copie a pasta [`skills/token-saver/`](./skills/token-saver/) para o diretório de skills do seu agente (ex.: `~/.claude/skills/token-saver/`).

### Claude.ai / Claude Desktop
Baixe [`skills/token-saver/SKILL.md`](./skills/token-saver/SKILL.md) (ou compacte a pasta `token-saver/` em `.zip`) e importe nas configurações de Skills.

---

## Como usar

- Ativar modo padrão: `token-saver` ou `modo enxuto`
- Ativar compressão máxima: `modo ultra`
- Desativar temporariamente: `modo normal` ou `stop token-saver`

## Licença

MIT
