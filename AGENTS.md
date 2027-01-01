# AGENTS.md

## Skills de design e engenharia para agentes

Antes de implementar ou revisar código, verifique as skills locais com `bash scripts/install-agent-skills.sh --check`. Em um checkout novo, se faltarem, execute `bash scripts/install-agent-skills.sh` para instalar as revisões oficiais fixadas para Codex e Claude Code. Se o ambiente bloquear a instalação, registre a limitação e use as skills disponíveis; não afirme que foram executadas.

- **Ponytail** (`.agents/skills/ponytail/SKILL.md`): obrigatório em tarefas de código e revisão. Reutilize padrões existentes, evite abstrações/dependências desnecessárias e faça a menor alteração completa, com testes proporcionais ao risco.
- **Frontend Design** (`.agents/skills/frontend-design/SKILL.md`) e **Hallmark** (`.agents/skills/hallmark/SKILL.md`): obrigatórios em design, UX/UI, componentes e revisão visual. Use Hallmark para nova UI ou auditoria/redesign solicitado; em manutenção visual pequena use apenas os critérios pertinentes. Não redesenhe interfaces existentes sem solicitação expressa. Verifique a interface real em mobile/desktop ou nos tamanhos nativos pertinentes.
- As regras do repositório, a arquitetura, a identidade visual/tokens e os fluxos aprovados prevalecem. Não omita segurança, acessibilidade, validações, testes ou requisitos para reduzir código. Não execute hooks opcionais, geração externa de imagens nem downloads de assets externos sem autorização específica; não adicione APIs/serviços pagos, envio de dados privados nem dependências de produção para usar estas skills.

São ferramentas de desenvolvimento; os arquivos locais gerados são ignorados no Git. Não são executadas no build nem no deploy.

