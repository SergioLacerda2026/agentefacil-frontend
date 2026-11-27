Ao criar ou alterar qualquer coisa visual (tela, componente, site, banner, e-mail, imagem), siga a skill `identidade-visual` em `.claude/skills/identidade-visual/SKILL.md` (a paleta fica só lá).

## Contexto

Frontend do AgenteFácil (Convert IA): a plataforma inteira está em `plataforma-agente.html`, publicada pela Vercel a partir do `master` da origin. O backend fica em outro repositório.

## Regras de trabalho

- Trabalhe normalmente na pasta principal.
- Worktree ou cópia separada só com motivo concreto, explicado ao proprietário em uma frase, e com a autorização dele, antes de criar.
- Depois de toda publicação, atualize o `master` da pasta principal (`git fetch` e `git merge --ff-only origin/master`) e confirme que está igual à `origin/master`.
- Não publique sem autorização do proprietário, e nunca com force.
- Mostre o diff antes de qualquer commit.
- Banco de dados: somente leitura.
- Não rode testes do backend a partir deste repositório.
- Nada é apagado (arquivos, branches, worktrees, stash) sem pedido do proprietário.
