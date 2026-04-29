# 📊 Indicadores de Gestão e Docentes - EduMaps

## Visão Geral

Os indicadores de gestão e docentes são métricas calculadas a partir dos dados do Censo Escolar 2025, fornecendo uma avaliação quantitativa da qualidade da gestão escolar e do corpo docente de cada instituição de ensino.

As funções implementadas no PostgreSQL retornam scores normalizados na escala **0 a 10**, onde valores mais altos indicam melhores condições.

---

## 🎯 1. Score de Gestão Escolar

### Equação

```
Score_Gestão = (Q_Formação × 0,30) + (P_Estável × 0,20) + (A_Democrático × 0,30) + (P_Diversidade × 0,10) + (F_Específica × 0,10)
```

### Onde:

| Componente | Descrição | Peso | Fórmula Interna |
|------------|-----------|------|-----------------|
| **Q_Formação** | Pontuação de qualificação do gestor | 30% | `(Superior×2 + Licenciatura×3 + Especialização×4 + Mestrado×5 + Doutorado×6) / Total_Gestores` |
| **P_Estável** | Percentual de gestores estáveis (concursados) | 20% | `(Concursados / Total_Gestores) × 100` |
| **A_Democrático** | Pontuação de acesso democrático ao cargo | 30% | `(Eleição×10 + Concurso×8) / Total_Gestores` |
| **P_Diversidade** | Percentual de gestoras femininas | 10% | `(Gestoras_Feminino / Total_Gestores) × 100` |
| **F_Específica** | Presença de formação em gestão escolar | 10% | `1 se Gestor_Formação_Gestão > 0, senão 0` |

### Componentes Detalhados:

#### Q_Formação (Pontuação de Formação - escala 0-10)
A pontuação de formação é calculada com pesos diferenciados por nível educacional:

| Nível de Formação | Peso | Justificativa |
|-------------------|------|----------------|
| Ensino Superior (graduação) | 2 | Formação básica superior |
| Licenciatura | 3 | Formação específica para docência/gestão |
| Especialização (lato sensu) | 4 | Aprofundamento em área específica |
| Mestrado (stricto sensu) | 5 | Pesquisa e aprofundamento teórico |
| Doutorado (stricto sensu) | 6 | Máxima titulação acadêmica |

#### A_Democrático (Acesso Democrático - escala 0-10)
Avalia o quão democrático foi o processo de seleção do gestor:

| Critério de Acesso | Peso | Justificativa |
|--------------------|------|----------------|
| Processo eleitoral com comunidade | 10 | Máxima participação democrática |
| Concurso público | 8 | Meritocracia com transparência |
| Processo seletivo + nomeação | 5 | Mérito sem participação comunitária |
| Indicação/escolha da gestão | 2 | Baixa participação democrática |
| Proprietário/sócio (escola privada) | 1 | Critério mercadológico |

### Informações Coletadas para Score de Gestão:

- **Total de gestores** - Quantidade absoluta
- **Perfil de formação** (5 níveis)
- **Vínculo empregatício** (concursado, contratado, CLT, terceirizado)
- **Critério de acesso ao cargo** (eleição, concurso, indicação, seleção)
- **Dados demográficos:**
  - Sexo (feminino/masculino/não declarado)
  - Raça/cor (branca, preta, parda, amarela, indígena)
  - Idade (7 faixas etárias)
  - Pessoas com deficiência (PcD)
- **Formação continuada** (≥80h em 20 áreas de especialização)
- **Cargo ocupado** (diretor ou outro)

---

## 👩‍🏫 2. Score do Corpo Docente

### Equação

```
Score_Docente = (Q_Qualificação × 0,35) + (P_Estável × 0,25) + (E_Experiência × 0,25) + (P_Diversidade × 0,05) + (I_Inclusão × 0,10)
```

### Onde:

| Componente | Descrição | Peso | Fórmula Interna |
|------------|-----------|------|-----------------|
| **Q_Qualificação** | Pontuação de qualificação acadêmica dos docentes | 35% | `(Superior×1 + Licenciatura×2 + Especialização×3 + Mestrado×4 + Doutorado×5) / Total_Docentes` |
| **P_Estável** | Percentual de docentes estáveis (concursados) | 25% | `(Concursados / Total_Docentes) × 100` |
| **E_Experiência** | Pontuação baseada na experiência profissional | 25% | `(Id_30-39×5 + Id_40-49×4 + Id_50-59×3) / Total_Docentes` |
| **P_Diversidade** | Percentual de docentes do sexo feminino | 5% | `(Docentes_Feminino / Total_Docentes) × 100` |
| **I_Inclusão** | Presença de apoio à educação especial | 10% | `1 se (Apoio_PcD + Acessibilidade) > 0, senão 0` |

### Componentes Detalhados:

#### Q_Qualificação (Qualificação Acadêmica - escala 0-10)
Sistema de pesos para o nível educacional dos docentes:

| Nível de Formação | Peso | Justificativa |
|-------------------|------|----------------|
| Ensino Superior (graduação) | 1 | Formação mínima para docência |
| Licenciatura | 2 | Formação pedagógica específica |
| Especialização (lato sensu) | 3 | Aprofundamento em área de atuação |
| Mestrado (stricto sensu) | 4 | Pesquisa e inovação pedagógica |
| Doutorado (stricto sensu) | 5 | Excelência acadêmica e liderança |

#### E_Experiência (Experiência Profissional - escala 0-10)
Faixas etárias e seus pesos para experiência:

| Faixa Etária | Peso | Justificativa |
|--------------|------|----------------|
| Até 24 anos | 1 | Início de carreira (baixa experiência) |
| 25-29 anos | 2 | Experiência inicial |
| 30-39 anos | 5 | Alto desempenho e produtividade |
| 40-49 anos | 4 | Experiência consolidada |
| 50-59 anos | 3 | Experiência avançada (próximo à aposentadoria) |
| 60+ anos | 1 | Experiência madura (rendimento variável) |

### Informações Coletadas para Score Docente:

- **Total de docentes** - Quantidade absoluta
- **Qualificação acadêmica** (6 níveis)
- **Vínculo empregatício** (concursado, contratado, CLT, terceirizado)
- **Distribuição etária** (7 faixas etárias)
- **Dados demográficos:**
  - Sexo (feminino/masculino/não declarado)
  - Raça/cor (5 categorias)
  - Pessoas com deficiência (PcD)
- **Acessibilidade e inclusão:**
  - Proficiência em Libras
  - Intérpretes de Libras
  - Apoio a PcD
  - Guias-intérpretes
- **Áreas de atuação:**
  - Regencia de classe
  - Educação profissional (instrutores)
  - Apoio educacional especializado
  - Atividades complementares
- **Disciplinas lecionadas** (42 áreas do conhecimento)
- **Relação aluno-docente** (combinado com dados de matrícula)

---

## 🏫 3. Score Consolidado da Escola

### Equação

```
Score_Escola = (Score_Gestão + Score_Docente) / 2
```

### Classificação Qualitativa

| Faixa do Score | Classificação | Interpretação |
|----------------|---------------|---------------|
| 9.0 - 10.0 | **Excelente** | Gestão e docentes com indicadores máximos de qualidade |
| 7.0 - 8.9 | **Bom** | Boas práticas consolidadas, poucos pontos de melhoria |
| 5.0 - 6.9 | **Regular** | Atende requisitos básicos, com oportunidades de avanço |
| 3.0 - 4.9 | **Baixo** | Deficiências significativas em múltiplas dimensões |
| 0.0 - 2.9 | **Crítico** | Múltiplas carências estruturais e de qualificação |

---

## 🔄 Relação com Outros Indicadores do EduMaps

Os scores de gestão e docentes integram o ecossistema de indicadores da escola, complementando:

1. **Infraestrutura básica** (água, esgoto, energia, lixo)
2. **Tecnologia e conectividade** (internet, computadores, laboratórios)
3. **Espaços físicos** (biblioteca, quadra, cozinha, refeitório)
4. **Acessibilidade** (rampas, banheiros adaptados, pisos táteis)
5. **Apoio multiprofissional** (psicólogo, fonoaudiólogo, assistente social)
6. **Material pedagógico** (recursos didáticos disponíveis)
7. **Diversidade de oferta** (modalidades de ensino)
8. **Gestão e participação** (conselho escolar, grêmio estudantil)

---

## 🛠️ Funções SQL Implementadas

### Gestor Indicators
```sql
SELECT clean.gestor_indicators(co_entidade);
```
Retorna JSON com perfil do gestor, formação, vínculo, acesso ao cargo, diversidade e formação continuada.

### Docente Indicators
```sql
SELECT clean.docente_indicators(co_entidade);
```
Retorna JSON com qualificação docente, vínculo, distribuição etária, diversidade, inclusão e relação aluno-docente.

### School Indicators (Consolidado)
```sql
SELECT clean.school_indicators(co_entidade);
```
Retorna JSON com ambos os indicadores + scores normalizados.

---

## 📈 Exemplo de Uso e Interpretação

### Consulta para uma escola específica (ex: código 11000023)

```sql
SELECT clean.school_indicators(11000023);
```

### Resultado esperado (valores ilustrativos):

```json
{
  "co_entidade": 11000023,
  "gestor": {
    "total_gestores": 2,
    "perfil_formacao": {
      "superior": 2,
      "mestrado": 1,
      "pontuacao_qualificacao": 7.5
    },
    "vinculo": {
      "concursados": 2,
      "percentual_estavel": 100.0
    },
    "acesso_cargo": {
      "eleicao": 2,
      "pontuacao_democratico": 10.0
    }
  },
  "docente": {
    "total_docentes": 45,
    "qualificacao_academica": {
      "mestrado": 12,
      "doutorado": 3,
      "pontuacao_qualificacao": 8.2
    },
    "relacao_aluno_docente": {
      "alunos_por_docente": 18.5
    }
  },
  "score_gestao": 8.7,
  "score_docente": 7.9
}
```

**Interpretação do exemplo:**
- `score_gestao = 8.7` → **Bom** (gestão qualificada, estável e democrática)
- `score_docente = 7.9` → **Bom** (docentes bem qualificados, estáveis e experientes)

---

## 📚 Referência dos Dados

Todos os indicadores são calculados a partir das tabelas:

- `clean.censo_gestor` (Gestores Escolares)
- `clean.censo_docentes` (Docentes)
- `clean.censo_matriculas` (Matrículas, para relação aluno-docente)

Os dados são originados do **Censo Escolar da Educação Básica 2025** (INEP/MEC).

---

## 🔄 Atualização dos Indicadores

Os indicadores são **dinâmicos** e refletem o estado atual dos dados no banco. Recomenda-se:

1. Recalcular após cada importação de novo ano censitário
2. Utilizar em dashboards com cache apropriado (atualização diária/semanal)
3. Comparar evolução temporal quando múltiplos anos estiverem disponíveis

---

## 🤝 Contribuições

Para sugerir novos indicadores ou ajustes nos pesos existentes, abra uma issue no repositório do EduMaps com a documentação da proposta e justificativa estatística/pedagógica.