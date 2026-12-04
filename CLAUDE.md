# sampabylucca

Regras do projeto: ver PROJETO.md no guia (PROJETOS\sampabylucca\).

## Padrão Cognitionis (seção comum a todos os projetos)

Este projeto segue o guia `COGNITIONIS-PROJETOS-GUIA` (OneDrive: `<OneDrive>\COGNITIONIS-PROJETOS-GUIA`). Em toda sessão:

1. **Início:** ler `PROJETOS\sampabylucca\PENDENCIAS.md` e as últimas entradas de `HISTORICO.md` do guia; rodar `git status -sb`. Itens `P0` (padronização) abertos são feitos **antes** de qualquer outra manutenção.
2. **Durante:** registrar decisões do usuário no `HISTORICO.md`; SQL entregue entra em `PENDENCIAS.md` até o usuário confirmar a execução.
3. **Fim:** acrescentar entrada no `HISTORICO.md` (feito, commits, SQL, decisões), atualizar `PENDENCIAS.md`, informar o que está commitado e não enviado.
4. **Fonte da verdade:** código = GitHub `Cognitionis-Br/sampabylucca` branch `main`; dados = Supabase; segredos = painel do Netlify / `.env` (nunca no git).
5. **Deploy:** push em `main` com Netlify ligado ao git (ver `03_DEPLOY_PADRAO.md` do guia). Não fazer push sem o usuário pedir. SQL só o usuário executa; arquivos em `sql/AAAA-MM-DD_slug.sql`, idempotentes, com `_reverter.sql`.
6. **Skills e Gabarito:** o Gabarito de trabalho e o catálogo de skills do guia (`GABARITO\`, `SKILLS\CATALOGO.md`) valem aqui. Antes de cada tarefa, invocar a skill correspondente; registrar `Skills usadas:` no histórico.
7. **Nada é apagado:** arquivar em `C:\claude\_arquivo-antigo\` com marcação.
