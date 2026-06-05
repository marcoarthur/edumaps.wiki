
**Observações:**
- Todos os indicadores são binários (0/1) após normalização.
- O componente C4 considera se a escola aborda educação ambiental como conteúdo, na matriz curricular, eixo transversal, eventos, projetos ou de forma geral.

---

## Notas Gerais sobre a Implementação

- Os cálculos são realizados no **PostgreSQL** dentro de uma materialized view.
- Todas as divisões que produzem proporções são protegidas com `LEAST(1, ...)` para evitar que somas de categorias excedam o total de matrículas/docentes/gestores, o que poderia gerar scores >10.
- Colunas binárias (`in_*`) são normalizadas para aceitar apenas 0 ou 1 (valores NULL são convertidos para 0, e qualquer valor >0 é convertido para 1).
- A materialized view é atualizada periodicamente com `REFRESH MATERIALIZED VIEW clean.mv_escolas_scores`.

---

## Referência dos Dados

- **Fonte primária:** Censo Escolar da Educação Básica – INEP/MEC  
- **Tabelas envolvidas:** `clean.censo_escolas`, `clean.censo_matriculas`, `clean.censo_docentes`, `clean.censo_gestor`  
- **Colunas utilizadas:** conforme descrito acima (prefixos `qt_`, `in_`, `co_entidade`, `nu_ano_censo`).

Para maiores detalhes, consulte o dicionário de dados do Censo Escolar disponível no portal do INEP.
