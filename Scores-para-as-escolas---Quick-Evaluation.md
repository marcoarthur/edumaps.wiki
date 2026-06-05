# Fórmulas dos Scores das Escolas (Censo Escolar)

Este documento descreve as fórmulas utilizadas para calcular os scores das escolas ativas (situação de funcionamento = 1) com base nos microdados do Censo Escolar do INEP. Cada score é padronizado na escala **0 a 10** (quanto maior, melhor). Todos os cálculos são implementados na materialized view `clean.mv_escolas_scores`.

---

## 1. Score de Capacidade de Atendimento

**Objetivo:** Avaliar a estrutura de atendimento da escola considerando a densidade de alunos por sala, a variedade de etapas de ensino, a oferta de tempo integral (indiretamente por meio de matrículas em tempo integral) e a disponibilidade de alimentação escolar.

**Fórmula:**

score_capacidade_atendimento = 
    0,4 * (10 * max(0, 1 - (matrículas_totais / salas_utilizadas) / 50))
  + 0,2 * ( (in_comum_creche + in_comum_pre + in_comum_fund_ai + 
             in_comum_fund_af + in_comum_medio_medio + in_eja + 
             in_profissionalizante) / 7 * 10 )
  + 0,2 * ( (matrículas_tempo_integral / matrículas_totais) * 10 )
  + 0,2 * (in_alimentacao * 10)

**Onde:**
- `matrículas_totais` = `qt_mat_bas` (total de matrículas na educação básica)
- `matrículas_tempo_integral` = `qt_mat_bas_int`
- `salas_utilizadas` = `qt_salas_utilizadas`
- As variáveis `in_*` são indicadores binários (0 ou 1) fornecidos pelo censo.

**Proteções:**
- O termo de densidade utiliza `GREATEST(0, ...)` para evitar valores negativos.
- A proporção de tempo integral é limitada ao intervalo [0,1] implicitamente pelos dados; quando os dados permitirem frações >1, aplica-se `LEAST(1, ...)`.

---

## 2. Score de Infraestrutura

**Objetivo:** Medir a disponibilidade de recursos de infraestrutura básica, pedagógica, acessibilidade e tecnologia.

**Fórmula:**
score_infraestrutura = média de quatro categorias (A, B, C, D), cada uma com nota 0–10:

Categoria A (Básico):
  nota_A = ( água_potável + energia_rede_pública + 
             (esgoto_rede_pública OR fossa_séptica) +
             lixo_coleta + banheiro ) / 5 * 10

Categoria B (Pedagógico):
  nota_B = ( (biblioteca OR sala_de_leitura) + lab_ciências +
             lab_informática + quadra_esportes + cozinha +
             refeitório + sala_diretoria + secretaria +
             sala_professor ) / 9 * 10

Categoria C (Acessibilidade):
  nota_C = ( rampas + corrimão + pisos_táteis + sinalização +
             banheiro_acessível ) / 5 * 10

Categoria D (Tecnologia):
  nota_D = ( computadores + internet + lousa_digital +
             equipamento_multimídia +
             (impressora OR impressora_multifuncional) ) / 5 * 10

score_infraestrutura = (nota_A + nota_B + nota_C + nota_D) / 4

**Notas:**
- Todos os indicadores `in_*` são tratados como binários (0/1).
- Nas categorias que admitem alternativas (ex.: esgoto, biblioteca, impressora), utiliza-se `1` se pelo menos um dos recursos estiver presente.

---

## 3. Score de Capacitação Docente

**Objetivo:** Avaliar a qualificação dos professores do ensino básico (formação, pós‑graduação, vínculo efetivo e especializações).

**Fórmula:**
score_docente = 
    0,3 * (proporção_graduação * 10) +
    0,3 * (proporção_pós * 10) +
    0,2 * (proporção_vinculo_concursado * 10) +
    0,2 * (proporção_especializações * 10)

**Onde:**
- `proporção_graduação` = min(1, qt_doc_bas_esco_sup_grad / qt_doc_bas)
- `proporção_pós` = min(1, (qt_doc_bas_esco_sup_pos_espec + qt_doc_bas_esco_sup_pos_mestra + qt_doc_bas_esco_sup_pos_douto) / qt_doc_bas)
- `proporção_vinculo_concursado` = min(1, qt_doc_bas_vinculo_concur / qt_doc_bas)
- `proporção_especializações` = min(1, soma das 18 colunas `qt_doc_bas_espec_*` / qt_doc_bas)

**Proteção:** Cada proporção é limitada ao máximo de 1 utilizando `LEAST(1, ...)`. Divisões por zero são tratadas retornando 0.

---

## 4. Score de Diversidade Discente

**Objetivo:** Capturar a diversidade do corpo discente sob os aspectos étnico‑racial, de gênero, inclusão de pessoas com deficiência (PcD) e oferta de EJA.

**Fórmula:**
score_diversidade = 
    0,35 * (índice_de_Simpson_étnico * 10) +
    0,25 * (equilíbrio_de_gênero * 10) +
    0,20 * (proporção_PcD * 10) +
    0,20 * (proporção_EJA * 10)

**Onde:**
- `índice_de_Simpson_étnico = 1 - Σ (p_i²)`, com p_i sendo a proporção de cada cor/raça (branca, preta, parda, amarela, indígena) entre as matrículas. Cada p_i² é limitado a 1 para evitar distorções.
- `equilíbrio_de_gênero = 2 * min(proporção_feminino, proporção_masculino)`
- `proporção_PcD = min(1, (matrículas_baixa_visão + matrículas_cegueira + ...) / total_matrículas)`
- `proporção_EJA = min(1, matrículas_EJA / total_matrículas)`

**Nota:** Os termos `matrículas_d`, `matrículas_dm`, `matrículas_dv` referem‑se a alunos com deficiência, com múltiplas deficiências e com altas habilidades/superdotação.

---

## 5. Score de Capacidade Gestora

**Objetivo:** Avaliar a qualificação e as condições de trabalho dos gestores escolares, bem como a existência de órgãos colegiados e a proporção de gestores por aluno.

**Fórmula:**
score_gestor = 
    0,3 * média(nota_graduação_gestor, nota_pós_gestor) +
    0,2 * (proporção_especialização_gestão * 10) +
    0,2 * (proporção_gestor_aluno * 10) +
    0,2 * (colegiados_norm / 5 * 10) +
    0,1 * (proporção_acesso_meritocrático * 10)

**Onde:**
- `nota_graduação_gestor = min(1, qt_gest_bas_esco_sup_grad / qt_gest_bas) * 10`
- `nota_pós_gestor = min(1, soma das três colunas de pós‑graduação / qt_gest_bas) * 10`
- `proporção_especialização_gestão = min(1, qt_gest_bas_espec_gestao / qt_gest_bas) * 10`
- `proporção_gestor_aluno = min(1, 200 * qt_gest_bas / matrículas_totais)`
- `colegiados_norm = min(5, soma dos cinco indicadores in_orgao_*)` – cap em 5
- `proporção_acesso_meritocrático = min(1, (concurso + eleição + processo_seletivo) / qt_gest_bas) * 10`

**Proteções:** Todas as frações são cortadas em 1 (ou 5 para colegiados) antes de multiplicar por 10. Divisão por zero é tratada retornando 0.

---

## 6. Score de Sustentabilidade

**Objetivo:** Avaliar práticas sustentáveis da escola quanto a energia, gestão de resíduos, áreas verdes e educação ambiental.

**Fórmula:**
score_sustentabilidade = média de quatro componentes:

  C1 = energia_renovável? 10 : 0
  C2 = (reciclagem OU reutilização)? 10 : 0
  C3 = (área_verde? 10 : 0 + área_plantio? 10 : 0) / 2
  C4 = educação_ambiental? 10 : 0   (presente em pelo menos uma das 6 formas)

score_sustentabilidade = (C1 + C2 + C3 + C4) / 4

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
