# IMPLICACOES_LGPD_MINERACAO_CES

# Trabalho de Conclusão de Curso: Implicações da LGPD na Mineração de Dados Abertos da Educação Superior

Este repositório reúne os códigos e scripts do trabalho de pesquisa **“Implicações da LGPD na Mineração de Dados Abertos da Educação Superior”**.  
O projeto investiga desafios e soluções para o uso de dados abertos educacionais em conformidade com a LGPD, incluindo análises e resultados obtidos.

---

## Estrutura dos Códigos

### Código Complementar
- **Objetivo:** Replicar os resultados obtidos no TED utilizando um código desenvolvido a partir dos anexos matemáticos do TED 8750 - PRICE.  
- **Descrição:** Implementa métricas de inferência de atributos baseadas em quase-identificadores, simulando ataques em que um adversário tenta adivinhar valores de atributos sensíveis.

### Experimento 1 
- **Objetivo:** Avaliar o impacto da alteração de atributos sensíveis definidos no TED 8750.  
- **Mudanças analisadas:**  
  - De: `IN_FINANCIAMENTO_ESTUDANTIL` e `IN_DEFICIENCIA`  
  - Para: `IN_APOIO_BOLSA_PERMANENCIA` e `IN_RESERVA_VAGAS`  

### Experimento 2 
- **Objetivo:** Avaliar o impacto da substituição do quase-identificador `CO_CURSO` por alternativas.  
- **Conjuntos de Quase-identificadores testados:**  
  - `CO_CINE_AREA_GERAL`  
  - `CO_MUNICIPIO`  
  - `CO_UF`  
  - `CO_IES`  
  - `TP_CATEGORIA_ADMINISTRATIVA`  

### Experimento 3.1 
- **Objetivo:** Avaliar métricas não exploradas no estudo original do TED, sem a utilização da Suavização de Laplace.  
- **Métricas utilizadas:**  
  - Weight of Evidence (WoE) e Information Value (IV)  
- **Descrição:** Complementam a análise da relação entre variáveis e o atributo-alvo.

### Experimento 3.2
- **Objetivo:** Avaliar a aplicação da Suavização de Laplace as métricas Weight of Evidence (WoE) e Information Value (IV), aplicadas no Experimento 5.  
- **Descrição:** Mitigar problemas recorrentes no cálculo do WoE, especialmente aqueles relacionados a divisões por zero.

### Experimento 4.1 - Modificações na Data de Nascimento
- **Objetivo:** Avaliar diferentes formas de transformação dos quase-identificadores relacionados à **data de nascimento**.  
- **Descrição:** Explora três abordagens para modificar a granularidade dos quase-identificadores formados pela data de nascimento do aluno.

### Experimento 4.2 - Modificações na Data de Nascimento e Remoções Seletivas
- **Objetivo:** Avaliar o impacto da substituição dos insghts obtidos nos Experimentos Anteriores, com a substituição de data de nascimento, por FAIXA_IBGE e a remoção do código de município de nasicmento do estudante.  
- **Conjuntos de Quase-identificadores testados:**  
  - `CO_CINE_AREA_GERAL`  
  - `CO_MUNICIPIO`  
  - `CO_UF`  
  - `CO_IES`  
  - `TP_CATEGORIA_ADMINISTRATIVA`  

### Experimento 5 - Substituição do Código Curso pela CINE Brasil
- **Objetivo:** Aprofundar a análise da substituição do código do curso pelos códigos CINE Brasil.
- **Conjuntos de Quase-identificadores testados:**  
  - `CO_CINE_AREA_GERAL`  
  - `CO_CINE_AREA_ESPECIFICA`  
  - `CO_CINE_AREA_DETALHADA`  
  - `CO_CINE_ROTULO`

### Experimento 6 - Análise da Utilidade Estatística via Modelagem Preditiva
- **Objetivo:** Avaliar diferentes formas de transformação dos quase-identificadores relacionados à **data de nascimento**.  
- **Descrição:** Explora três abordagens para modificar a granularidade dos quase-identificadores formados pela data de nascimento do aluno.

### Experimento 7 - Anonimização de Dados
- **Objetivo:** Avaliar o impacto final das substituições realizadas no experimento anterior na utilidade estatística dos dados, comparando o conjunto de QIs generalizados com o baseline original do estudo PRICE.
- **Descrição:** Pré-processamento com Label Encoding e divisão estratificada (75/25) em XGBoost (taxa de aprendizado 0,05 e profundidade 4) para generalização, avaliado pelo recall na detecção de risco de evasão para apoiar políticas de permanência. Utilizados três bases (Baseline, Com código da CINE Rótulo e com código da CINE Área Geral.)

## Como executar

Os experimentos podem ser executados no **Google Colab** ou em ambiente **Python local** com as dependências necessárias instaladas.

### Experimentos 0 a 5 (Inferência de atributos)
1. **Prepare os dados:** abra o notebook, conecte o armazenamento (se usar Colab), carregue o dataset `.parquet` e remova duplicatas por `ID_ALUNO`.
2. **Configure o cenário:** defina os quase-identificadores (`qid_attrs`, ex.: `['CO_CURSO']`) e o atributo sensível (`sensitive_attr`, ex.: `'IN_FINANCIAMENTO_ESTUDANTIL'`).
3. **Execute e compare:** rode as funções de sucesso (*a priori* e *a posteriori*, nos modos determinístico e probabilístico) e avalie a perda de privacidade:
   * **Degradação determinística:** *a posteriori* − *a priori*
   * **Degradação probabilística:** *a posteriori* ÷ *a priori*
   * Quanto maior o valor, maior a degradação de privacidade. Repita alterando `qid_attrs` e/ou `sensitive_attr` para comparar os cenários.

### Experimento 6 (Predição de evasão com XGBoost)
1. **Prepare o ambiente:** garanta `pandas`, `numpy`, `scikit-learn` e `xgboost` instalados.
2. **Carregue os dados:** abra o arquivo `.parquet` da base e confira as colunas e valores.
3. **Rode os scripts:** execute o preparo dos dados, a divisão em treino/teste, o treinamento do modelo e a avaliação dos resultados.

### Experimento 7 (Métricas de anonimização)
1. **Prepare o ambiente:** garanta `pandas` e `pycanon` instalados.
2. **Carregue os dados:** abra o arquivo `.parquet` da base e confira a estrutura inicial.
3. **Rode a avaliação:** execute o cálculo das métricas de anonimização para cada conjunto de atributos e compare os resultados exibidos.
