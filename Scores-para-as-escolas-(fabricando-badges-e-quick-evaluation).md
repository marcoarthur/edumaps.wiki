# 1. Princípio dos scores

Cada score:

- seleciona variáveis relevantes
- atribui pesos
- soma os pesos dos itens presentes
- divide pelo peso máximo possível

Resultado:

```math
score = \frac{\sum pesos_{ativos}}{\sum pesos_{totais}}
```

Forma geral:

```math
score = \frac{\sum w_i x_i}{\sum w_i}
```

Onde:

- $\(x_i \in \{0,1\}\)$
- $\(w_i\)$ representa a importância/peso da variável

---

# 2. `internet_score`

| campo | peso | motivo |
|---|---:|---|
| `in_internet` | 3 | requisito base |
| `in_banda_larga` | 3 | qualidade |
| `in_internet_aprendizagem` | 2 | uso pedagógico |
| `in_laboratorio_informatica` | 2 | infraestrutura |
| `in_acesso_internet_computador` | 1 | acesso coletivo |
| `in_aces_internet_disp_pessoais` | 1 | BYOD / acesso móvel |
| `qt_desktop_aluno > 10` | 1 | escala |
| `qt_tablet_aluno > 10` | 1 | inclusão digital |
| `in_equip_lousa_digital` | 1 | modernização |

**Peso total:** `15`

Exemplo:

Uma escola com:

- internet
- banda larga
- laboratório de informática
- internet para aprendizagem

teria:

```math
score = \frac{3 + 3 + 2 + 2}{15} = 0.66
```

Equação geral:

```math
internet\_score = \frac{\sum w_i x_i}{15}
```

---

# 3. `infra_score`

Objetivos:

- infraestrutura pedagógica
- infraestrutura básica
- conforto escolar

| campo | peso |
|---|---:|
| `in_biblioteca` | 2 |
| `in_laboratorio_ciencias` | 2 |
| `in_quadra_esportes` | 2 |
| `in_refeitorio` | 1 |
| `in_cozinha` | 1 |
| `in_banheiro` | 2 |
| `in_agua_potavel` | 3 |
| `in_energia_rede_publica` | 3 |
| `in_esgoto_rede_publica` | 2 |
| `qt_salas_utilizadas > 10` | 1 |
| `qt_salas_utiliza_climatizadas > 5` | 1 |

**Peso total:** `20`

Equação:

```math
infra\_score = \frac{\sum w_i x_i}{20}
```

---

# 4. `accessibility_score`

Indicador importante para inclusão e acessibilidade física.

| campo | peso |
|---|---:|
| `in_acessibilidade_rampas` | 3 |
| `in_banheiro_pne` | 3 |
| `in_acessibilidade_pisos_tateis` | 2 |
| `in_acessibilidade_sinal_visual` | 1 |
| `in_acessibilidade_elevador` | 1 |

Penalidade possível:

- `in_acessibilidade_inexistente`

Estratégia recomendada:

- aplicar penalidade severa
- ou zerar completamente o score caso essa flag exista

Equação:

```math
accessibility\_score = \frac{\sum w_i x_i}{10}
```

---

# 5. `support_staff_score`

Indicador de suporte multidisciplinar da escola.

| campo | peso |
|---|---:|
| `qt_prof_psicologo > 0` | 3 |
| `qt_prof_assist_social > 0` | 3 |
| `qt_prof_nutricionista > 0` | 2 |
| `qt_prof_bibliotecario > 0` | 2 |
| `qt_prof_coordenador > 1` | 1 |

**Peso total:** `11`

Equação:

```math
support\_staff\_score = \frac{\sum w_i x_i}{11}
```
