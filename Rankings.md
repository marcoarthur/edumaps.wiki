## Wiki – Ranking das Escolas no Edumaps

### Tema geral – Introdução

O ranking de escolas é uma ferramenta de síntese que transforma múltiplos indicadores educacionais em uma ordenação única. No Edumaps, o ranking é construído a partir dos cálculos de **índices de desempenho** (ex.: proficiência em português e matemática, taxas de aprovação) e **medidas de efetividade** (ganho de aprendizagem ajustado pelo contexto socioeconômico). O objetivo não é apontar “a melhor escola” de forma absoluta, mas oferecer uma visão comparativa que estimule a melhoria contínua e a transparência.

Esta página explica:

- Como os **scores** (pontuações) são calculados.
- Como esses scores são transformados em **posições (rankings)**.
- O que **significa** a posição de uma escola.
- Quais **cuidados** devem ser tomados na interpretação.

---

## 1. Metodologia de cálculo dos scores

O ranking começa com a criação de **scores padronizados** para cada escola. Esses scores são derivados de dois grupos de indicadores:

### 1.1 Índices de desempenho (script `indices.R`)

- **Proficiência média** em Língua Portuguesa e Matemática (com base em avaliações internas ou externas, como o SAEB/Prova Brasil).
- **Taxa de aprovação** (promoção) no ensino fundamental e médio.
- **Taxa de abandono** (inverso, quanto menor melhor).

Cada um desses componentes é normalizado para uma escala comum (ex.: de 0 a 10) e agregado por média ponderada, gerando um **Índice de Desempenho Bruto (IDB)**.

### 1.2 Efetividade (script `efetividade.R`)

Indicadores brutos são fortemente influenciados pelo **nível socioeconômico dos alunos** (NSE). Para medir o que a escola efetivamente agrega, calculamos:

- **Valor agregado** – diferença entre o desempenho observado e o desempenho esperado dado o NSE da escola.
- Modelo de regressão multinível que controla fatores externos (renda familiar, escolaridade dos pais, etc.).

O resultado é o **Índice de Efetividade (IE)**: quanto maior o IE, mais a escola supera as expectativas para seu contexto.

### 1.3 Score final

O **Score Final (SF)** de cada escola é uma combinação do IDB e do IE:

```
SF = (IDB * 0,4) + (IE * 0,6)
```

Os pesos (0,4 e 0,6) são definidos para dar maior importância ao que a escola **consegue agregar**, reduzindo o viés socioeconômico. Esses pesos podem ser revistos periodicamente com a participação da comunidade escolar.

---

## 2. Construção do ranking

De posse do SF para todas as escolas de um determinado segmento (ex.: anos finais do fundamental) e rede (municipal, estadual ou privada), o ranking é gerado por:

1. **Ordenação decrescente** do SF – a escola com maior SF fica em 1º lugar.
2. **Critério de desempate**: se duas escolas têm o mesmo SF (dentro de uma tolerância de 0,01 ponto), o desempate é feito pelo IE (maior efetividade); persistindo, pelo IDB; por fim, sorteio (mas isso é extremamente raro).
3. **Apresentação de percentis e decis** – além da posição ordinal, cada escola recebe:
   - **Percentil**: posição percentual (0 a 100) em relação às demais.
   - **Decil**: agrupamento em 10 faixas (1º decil = 10% piores, 10º decil = 10% melhores).

Essas medidas adicionais ajudam a evitar a armadilha de focar em pequenas diferenças de posição.

Exemplo:  
- Escola com SF = 8,5 → posição 42 de 500 → percentil 92 → 10º decil (top 10%).

---

## 3. O que significa a posição da escola?

### 3.1 Interpretação correta

- **1º lugar** não significa “escola perfeita” – apenas que, com os indicadores disponíveis e o modelo adotado, ela teve o melhor score entre as comparadas.
- **50ª posição** (mediana) indica desempenho típico para aquele grupo; não é “fracasso”.
- Variações pequenas (subir/descer 2 ou 3 posições) são **irrelevantes estatisticamente** – o ranking tem incerteza associada. Prefira olhar o **decil ou percentil** para entender o patamar.

### 3.2 O que o ranking **não** mede?

- A qualidade do projeto pedagógico, a felicidade dos alunos, o envolvimento familiar ou a infraestrutura (embora alguns desses aspectos possam ser adicionados no futuro).
- O esforço recente da escola – se ela melhorou muito em um ano, o ranking pode ainda não refletir essa tendência (é um retrato do período avaliado).

### 3.3 Comparações justas

O Edumaps oferece **filtros** para comparar apenas escolas com características semelhantes:
- Mesma rede (pública/privada).
- Mesmo porte (número de alunos).
- Mesmo nível socioeconômico médio (quartis do NSE).

Sempre que possível, analise o ranking dentro desses estratos – isso neutraliza fatores externos.

---

## 4. Implicações para gestores e comunidade

### 4.1 Para a escola classificada

- **Posições altas (1º a 10º decil)**: indicam que a escola está entre as que mais agregam valor. É um incentivo para compartilhar boas práticas.
- **Posições médias (4º a 7º decil)**: a escola está no “meio do pelotão”. Isso pode significar estabilidade, mas também espaço para crescimento. Recomenda-se investigar os componentes (IDB vs. IE) para ver onde focar.
- **Posições baixas (1º a 3º decil)**: alerta para a necessidade de intervenção. Mas note: se o IE for alto e o IDB baixo, a escola está superando seu contexto – o problema pode ser de recursos externos. Se o IE também é baixo, é hora de revisar práticas de ensino e gestão.

### 4.2 Para a secretaria de educação

- O ranking deve ser usado como **ferramenta de diagnóstico**, não como punição.
- Escolas com IE consistentemente baixo merecem assistência técnica (formação de professores, apoio psicopedagógico).
- Escolas com IE alto mesmo com IDB baixo merecem reconhecimento e estudo de caso.

### 4.3 Para pais e alunos

- A posição oferece um **ponto de partida** para escolher escolas, mas não a única referência. Visite a escola, converse com diretores, verifique se há projetos de interesse.
- Lembre-se: uma escola no 7º decil pode ser excelente para um aluno com necessidades específicas, enquanto outra no 9º decil pode não oferecer suporte adequado.

---

## 5. Limitações e transparência

O ranking é **sensível a mudanças metodológicas**. Se alterarmos os pesos ou os indicadores, as posições podem mudar mesmo sem mudança real no desempenho escolar. Por isso, **disponibilizamos**:

- Fórmulas completas e código fonte (via repositório do Edumaps).
- Periodicamente, um relatório de estabilidade – mostrando quanto o ranking varia quando os dados são reamostrados (intervalos de confiança).
- A opção de **ver a posição da escola ao longo dos anos** (tendência).

Sempre que um novo ranking for publicado, uma nota explicativa destacará mudanças metodológicas, se houver.

---

## 6. Conclusão – Use o ranking com sabedoria

O ranking das escolas no Edumaps não é um veredito final, mas um **indicador composto** que sintetiza desempenho e efetividade. Seu valor máximo aparece quando:

- É interpretado junto a outros dados (questionários, infraestrutura, clima escolar).
- É usado para direcionar políticas de melhoria, não para estigmatizar.
- É comunicado de forma clara para a comunidade, evitando ranqueamentos simplistas.

Estamos sempre abertos a sugestões para aprimorar essa ferramenta. Participe do fórum do Edumaps ou envie sua opinião por e-mail.

---

**Tempo de leitura estimado:** 6–8 minutos.

**Referências internas:**  
- Scripts `indices.R` e `efetividade.R` no submódulo `analytics`.  
- Documentação técnica sobre padronização e modelo de valor agregado: [link para docs internas].