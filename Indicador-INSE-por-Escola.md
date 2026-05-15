Com base na leitura da Nota Técnica do INSE 2023 (SAEB) e na amostra dos dados fornecida, apresento uma avaliação detalhada para **ingestão no banco de dados do EduMaps**, incluindo a descrição, o tipo adequado, a origem (nota técnica) e comentários práticos para modelagem e uso analítico.

---

## 📌 Visão geral da tabela

A tabela contém **dados agregados por escola** do Indicador de Nível Socioeconômico (INSE) do SAEB 2023.  
Cada linha representa uma escola, com informações de localização, rede, médias e a **distribuição percentual de alunos por nível INSE** (do nível I ao VIII).

> ⚠️ Importante: os dados são **escolares** (não alunos individuais). Os percentuais (`PC_NIVEL_*`) somam 100% por escola.

---

## 🧾 Dicionário de variáveis para modelagem (EduMaps)

| Coluna original | Tipo recomendado | Origem na nota técnica | Comentário para ingestion |
|----------------|------------------|------------------------|----------------------------|
| `NU_ANO_SAEB` | `INT` | Ano da avaliação | Fixo em 2023. Útil para séries históricas futuras. |
| `CO_UF` | `INT` | Código IBGE da UF | Chave estrangeira para tabela de UFs. |
| `SG_UF` | `CHAR(2)` | Sigla da UF | Ex: RO, SP. |
| `NO_UF` | `VARCHAR` | Nome da UF | Ex: Rondônia. |
| `CO_MUNICIPIPIO` | `INT` | Código IBGE do município | Importante para junções com outras bases educacionais. |
| `NO_MUNICIPIO` | `VARCHAR` | Nome do município | Padronizar maiúsculas/minúsculas. |
| `ID_ESCOLA` | `INT` | Identificador único da escola no Censo Escolar | **Chave primária composta com `NU_ANO_SAEB`**. |
| `NO_ESCOLA` | `VARCHAR` | Nome da escola | Apenas referência; não usar como chave. |
| `TP_TIPO_REDE` | `INT` | 1 = Federal, 2 = Estadual, 3 = Municipal, 4 = Privada | Ver nota técnica: usado para estratificação. |
| `TP_LOCALIZACAO` | `INT` | 1 = Urbana, 2 = Rural | Evidência de validade: média rural < urbana (p. 27). |
| `TP_CAPITAL` | `INT` | 1 = Capital, 2 = Interior | Diferenças médias mostradas na Tabela 3 (p. 28). |
| `QTD_ALUNOS_INSE` | `INT` | Nº de alunos com **pelo menos 8 respostas válidas** nos 17 itens do INSE | Importante: **não é o total de alunos da escola**, só os que compõem o indicador. |
| `MEDIA_INSE` | `DECIMAL(5,2)` | Média do escore INSE da escola (escala de 2019: média Brasil = 5,0; DP = 1,0) | Escala contínua. Valores típicos entre 3 e 7. |
| `INSE_CLASSIFICACAO` | `VARCHAR` | Classificação da escola de acordo com a média: Nível I a VIII | Baseada nos cortes da Figura 1 (p. 20). |
| `PC_NIVEL_1` a `PC_NIVEL_8` | `DECIMAL(5,2)` | Percentual de alunos da escola em cada nível INSE (1 = mais baixo, 8 = mais alto) | **Devem somar 100%** (validar ao inserir). |

---

## 📖 Significado dos `PC_NIVEL_*` (fundamental)

Os níveis são definidos na **Figura 1 (p. 20)** e descritos no **Quadro 3 (p. 22-24)**:

| Nível | Faixa INSE | Interpretação resumida (posse de bens + escolaridade dos pais) |
|-------|-------------|---------------------------------------------------------------|
| I     | até 3,0     | Muito baixo: geladeira, TV, 1 banheiro, 1 celular c/ internet |
| II    | 3,0 a 4,0   | Wi-Fi, máquina de lavar (parte) |
| III   | 4,0 a 4,5   | Freezer, 2+ celulares, TV por internet |
| IV    | 4,5 a 5,0   | 3+ celulares, freezer, TV por internet |
| V     | 5,0 a 5,5   | Carro, garagem, micro-ondas, mesa de estudo |
| VI    | 5,5 a 6,0   | Aspirador de pó, computador (parte) |
| VII   | 6,0 a 7,0   | 2+ computadores, 3+ quartos, aspirador |
| VIII  | 7,0 ou mais | Superior completo, 2+ geladeiras, 3+ TVs, 3+ banheiros |

> 💡 **Uso no EduMaps**: os `PC_NIVEL_*` permitem análises de **desigualdade dentro da escola**, não apenas a média. Ex: uma escola com média "V" pode ter alta dispersão (alunos nos níveis II e VIII).

---

## 🧱 Sugestão de schema SQL (para referência)

```sql
CREATE TABLE inse_escola_2023 (
    nu_ano_saeb INT NOT NULL,
    id_escola INT NOT NULL,
    no_escola VARCHAR(200),
    co_uf INT,
    sg_uf CHAR(2),
    no_uf VARCHAR(50),
    co_municipio INT,
    no_municipio VARCHAR(100),
    tp_tipo_rede INT,
    tp_localizacao INT,
    tp_capital INT,
    qtd_alunos_inse INT,
    media_inse DECIMAL(5,2),
    inse_classificacao VARCHAR(10),
    pc_nivel_1 DECIMAL(5,2),
    pc_nivel_2 DECIMAL(5,2),
    pc_nivel_3 DECIMAL(5,2),
    pc_nivel_4 DECIMAL(5,2),
    pc_nivel_5 DECIMAL(5,2),
    pc_nivel_6 DECIMAL(5,2),
    pc_nivel_7 DECIMAL(5,2),
    pc_nivel_8 DECIMAL(5,2),
    PRIMARY KEY (nu_ano_saeb, id_escola)
);
```

---

## 🔍 Validações recomendadas antes da ingestão

1. **Soma dos percentuais**  
   `ABS(PC_NIVEL_1 + ... + PC_NIVEL_8 - 100) < 0.01` — caso contrário, registrar alerta.

2. **Consistência entre média e níveis**  
   A média ponderada pelos níveis (usando os pontos médios de cada faixa) deve se aproximar de `MEDIA_INSE`. Pequenas diferenças são aceitáveis (a nota técnica usa média contínua por aluno, não por faixa).

3. **QTD_ALUNOS_INSE**  
   Deve ser ≥ 8 (mínimo para cálculo, p. 17). Valores muito baixos geram estimativas instáveis.

4. **Cobertura geográfica**  
   Verificar se todos os `CO_MUNICIPIO` existem em tabela auxiliar de municípios.

---

## 📊 Potenciais usos no EduMaps (com base na nota técnica)

- **Equidade educacional**: comparar distribuição dos níveis INSE entre escolas da mesma rede.
- **Contextualização do desempenho**: ao cruzar com proficiências SAEB (que você pode ter em outra tabela).
- **Efeito escola**: escolas com mesma média INSE, mas diferentes níveis de dispersão.
- **Validade externa**: a nota técnica correlaciona INSE com IDHM (r=0,88), renda per capita (r=0,86) e alfabetização (r=0,85) — útil para checagem.

---

## ⚠️ Cuidados documentados na nota técnica

- O INSE **não é uma medida de desigualdade** (p. 11), mas sim um escore individual agregado.
- O item `Q13b` (Rede Wi-Fi) apresentou **DIF entre 2019 e 2023** (p. 16) — por isso os dados de 2023 foram equalizados.
- Não use `QTD_ALUNOS_INSE` como denominador de proficiência sem verificar a amostragem (escolas privadas são amostrais, p. 20).

