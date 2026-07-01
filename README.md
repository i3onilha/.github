# i3onilha/.github

Repositório de configuração compartilhada da organização **i3onilha** no GitHub e no Cursor.

## Conteúdo

| Arquivo | Descrição |
|---------|-----------|
| [`review.prompt.md`](review.prompt.md) | Prompt de agente para revisão técnica de alterações em stage |

## Revisão de código (`review.prompt.md`)

Prompt em modo agente que analisa o diff em stage (`git diff --staged`) e reporta apenas problemas relevantes — bugs, regressões, segurança, concorrência, casos de borda, performance, violações de convenção e lacunas de teste.

A revisão considera as convenções do projeto definidas em `.github/instructions/` de cada repositório.

### Uso no Cursor

1. Faça stage das alterações que deseja revisar (`git add …`).
2. Abra o chat do Cursor e referencie o prompt, por exemplo:
   - anexe `@review.prompt.md`, ou
   - use o prompt como comando personalizado, se configurado no projeto.
3. O agente analisa apenas o que está em stage e responde no formato estruturado definido no arquivo (severidade, problema, impacto e sugestão).

Se não houver pontos relevantes, a resposta esperada é:

> ✅ Nenhum problema relevante encontrado na revisão.

## Contribuindo

Alterações neste repositório afetam fluxos compartilhados da organização. Ao adicionar novos prompts ou instruções, documente o propósito e o uso esperado neste README.
