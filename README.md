# Customer Complaints Analytics | Predictive Modeling & Customer Intelligence

Projeto de **Ciência de Dados aplicado à análise do comportamento de clientes e modelagem preditiva de reclamações**, utilizando informações cadastrais, perfil financeiro e características do relacionamento com produtos e serviços bancários.

O objetivo é desenvolver uma solução analítica capaz de estimar a quantidade de reclamações associadas a cada cliente, identificar padrões de comportamento e investigar fatores relacionados à experiência do consumidor.

O projeto combina validação e tratamento de dados, engenharia de atributos, análise exploratória e algoritmos de Machine Learning para apoiar estratégias de prevenção de reclamações e melhoria do relacionamento com clientes.

## Objetivo do Projeto

Construir um modelo preditivo para estimar a quantidade de reclamações associadas aos clientes, utilizando informações cadastrais e de relacionamento disponíveis na base.

A análise busca responder a questões como:

- Quais características dos clientes estão associadas a um maior volume de reclamações?
- Como inconsistências cadastrais se relacionam com a experiência do cliente?
- A complexidade do relacionamento com produtos e serviços influencia o comportamento de reclamações?
- Quais variáveis apresentam maior relevância para a modelagem?
- Como utilizar modelos preditivos para apoiar estratégias de prevenção e gestão de reclamações?

## Dataset

A base contém informações de clientes em diferentes referências temporais, incluindo atributos cadastrais, demográficos, financeiros e indicadores de relacionamento com produtos e serviços.

A variável alvo utilizada na modelagem é `qtdreclamacao`, que representa a quantidade de reclamações associadas ao cliente.

### Principais grupos de variáveis

| Grupo | Variáveis e informações |
|---|---|
| Identificação | Identificador do cliente e data de referência |
| Demográficas | Sexo, estado civil e escolaridade |
| Perfil financeiro | Tipo e faixa de renda, benefício e vínculo empregatício |
| Comportamentais | Jornada comercial e indicadores de ações cíveis |
| Produtos | Cartões consignados, cartões benefício e categorias de produtos |
| Relacionamento | Quantidade de produtos e indicadores de relacionamento |
| Qualidade cadastral | Indicadores de inconsistência e ausência de informações |
| Variável alvo | Quantidade de reclamações |

## Metodologia

O desenvolvimento foi organizado em quatro etapas principais.

### 1. Data Validation

A primeira etapa teve como objetivo compreender a estrutura da base e avaliar a qualidade das informações antes da construção dos modelos.

Principais atividades:

- Análise da estrutura e tipagem das variáveis.
- Identificação de valores ausentes e inconsistências.
- Investigação de registros duplicados.
- Análise de divergências cadastrais entre diferentes registros do mesmo cliente.
- Avaliação da distribuição e consistência da variável alvo.
- Definição de critérios para tratamento de valores ausentes.

### 2. Feature Engineering

Nesta etapa, foi construída uma visão consolidada dos clientes, denominada **Single Customer View (SCV)**, permitindo centralizar informações originalmente distribuídas em diferentes registros.

Principais transformações:

- Consolidação dos registros por identificador de cliente.
- Agregação de variáveis cadastrais e de relacionamento.
- Padronização de categorias e valores ausentes.
- Construção de indicadores relacionados aos produtos.
- Criação de variáveis derivadas do histórico de relacionamento.
- Desenvolvimento de flags para identificação de inconsistências cadastrais.
- Construção de um Score de Inconsistência para representar divergências nas informações dos clientes.

A engenharia de atributos também contemplou o cuidado com informações que poderiam gerar *target leakage*, evitando utilizar variáveis derivadas das próprias reclamações na etapa de treinamento.

### 3. Análise Exploratória (EDA)

A análise exploratória buscou compreender o comportamento da variável alvo, caracterizar os perfis dos clientes e investigar fatores associados à ocorrência de reclamações.

Principais análises:

- Distribuição da quantidade de reclamações.
- Caracterização do perfil demográfico e financeiro dos clientes.
- Análise de reclamações por perfil e características cadastrais.
- Investigação da relação entre produtos e volume de reclamações.
- Análise da complexidade do relacionamento com o banco.
- Investigação de inconsistências cadastrais.
- Correlações entre variáveis numéricas.
- Associação entre variáveis categóricas.
- Identificação e avaliação de outliers.
- Aplicação do teste não paramétrico de Mann-Whitney U para comparação entre grupos.

### 4. Modelagem Preditiva

O problema foi tratado como uma tarefa de **regressão supervisionada**, utilizando a quantidade de reclamações como variável alvo.

Foram avaliados três algoritmos:

- **Random Forest:** modelo baseado em árvores de decisão, capaz de capturar relações não lineares e interações entre variáveis.
- **XGBoost:** algoritmo de Gradient Boosting com regularização e otimização sequencial de árvores.
- **LightGBM:** implementação eficiente de Gradient Boosting, adequada para trabalhar com conjuntos de dados estruturados e relações não lineares.

**Pré-processamento e validação**

- Separação entre variáveis explicativas e variável alvo.
- Tratamento de valores ausentes utilizando SimpleImputer.
- Codificação de variáveis categóricas com OneHotEncoder.
- Organização do pré-processamento utilizando ColumnTransformer.
- Construção de pipelines integrados com os modelos.
- Separação entre treinamento e teste.
- Validação cruzada utilizando K-Fold Cross Validation.
- Avaliação por métricas de regressão, incluindo MAE e R².

A utilização de pipelines permite manter o pré-processamento integrado ao treinamento e reduzir riscos de vazamento de informação durante a validação.

## Interpretabilidade

A interpretação dos modelos é realizada por meio da análise de importância das variáveis (*Feature Importance*).

Essa etapa busca compreender quais características cadastrais e de relacionamento possuem maior relevância para as previsões, permitindo investigar aspectos como:

- Complexidade do relacionamento com produtos bancários.
- Perfil socioeconômico dos clientes.
- Qualidade e consistência das informações cadastrais.
- Características relacionadas à jornada comercial.

A interpretabilidade é importante para transformar previsões em informações compreensíveis e potencialmente úteis para as áreas de negócio.

## Tecnologias e Bibliotecas

- **Linguagem:** Python
- **Manipulação de dados:** Pandas e NumPy
- **Processamento de dados:** PyArrow
- **Machine Learning:** Scikit-learn
- **Modelagem:** LightGBM e XGBoost
- **Análise estatística:** SciPy
- **Visualização:** Matplotlib e Seaborn
- **Ambiente de desenvolvimento:** Jupyter Notebook

## Estrutura do Projeto

```text
customer-complaints-analytics/
│
├── data/
│   ├── dataset.xlsx
│   └── customer.parquet
│
├── notebooks/
│   ├── 01_data_validation.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_eda.ipynb
│   └── 04_modeling.ipynb
│
├── presentation/
│   └── presentation.pdf
│
├── requirements.txt
└── README.md
```

## Limitações e Próximos Passos

Algumas oportunidades de evolução para ampliar a robustez e a aplicabilidade da solução incluem:

- Explorar modelos específicos para dados de contagem, como Poisson e Negative Binomial Regression.
- Investigar estratégias de tratamento para distribuições altamente assimétricas.
- Avaliar técnicas adicionais de seleção e construção de atributos.
- Explorar métodos de interpretabilidade, como SHAP.
- Investigar a inclusão de variáveis comportamentais e temporais.
- Desenvolver estratégias de monitoramento de desempenho e estabilidade dos modelos.
- Avaliar abordagens temporais para identificar mudanças no comportamento de reclamações.

## Considerações sobre a Modelagem

O modelo tem como objetivo estimar o nível de reclamações associado aos clientes com base nas informações disponíveis na base histórica.

A abordagem não representa necessariamente uma previsão de reclamações futuras, uma vez que a base não estabelece uma separação temporal explícita entre as variáveis explicativas e a variável alvo.

As análises de associação e importância das variáveis também não devem ser interpretadas como evidências de causalidade.