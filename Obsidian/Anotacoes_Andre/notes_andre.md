# 📊 Análise Exploratória, Correlações e Modelagem do ENEM: Desempenho Regional, Rede Escolar e Impacto Socioeconômico (2020–2024)

## 📌 Apresentação e Objetivos do Projeto
Este projeto analisa as disparidades de desempenho no Exame Nacional do Ensino Médio (ENEM) entre **2020 e 2024**. Ao longo de três etapas complementares, investigamos como fatores estruturais — renda familiar, rede administrativa da escola, localização e recorte territorial — se relacionam com as notas dos estudantes concluintes do Ensino Médio, partindo da análise exploratória inicial até estudos de correlação, redução de dimensionalidade (PCA), clusterização de sistemas escolares e modelagem preditiva.

---

## 🗓️ Cronograma Metodológico e Histórico de Desenvolvimento

---

## 🔹 ETAPA 1 — Análise Exploratória Inicial e Distribuição das Notas (06/08 a 17/09)

### 📅 06/08 — Definição do Escopo, Levantamento das Bases e Entendimento dos Microdados
- **Objetivo Técnico:** Estruturar a pergunta de pesquisa do grupo e mapear a arquitetura dos microdados públicos do INEP referentes às edições de 2020 a 2024.
- **Procedimento Executado:**
  - Definição do recorte temporal (5 edições do ENEM: 2020 a 2024) e levantamento das variáveis disponíveis (notas das cinco áreas, localização da escola, dependência administrativa e questionário socioeconômico).
  - Organização da estrutura de pastas e notebooks compartilhados no Google Drive/Colab para padronizar a leitura e o versionamento das bases do grupo.

### 📅 13/08 — Amostragem Estratificada e Preparação dos Dados
- **Objetivo Técnico:** Reduzir a carga computacional sem comprometer a representatividade estatística do território nacional.
- **Procedimento Executado:** Como os microdados brutos abarcavam milhões de inscritos por edição, foi desenvolvida uma rotina de **amostragem aleatória estratificada** proporcional às Unidades Federativas (UFs) e aos anos de aplicação (2020 a 2024). Essa técnica garantiu que estados com menor densidade demográfica mantivessem sua representatividade proporcional, permitindo cruzamentos sem viés de seleção regional.

### 📅 20/08 — Análise Exploratória Geral com Boxplots por Área
- **Objetivo Técnico:** Avaliar a dispersão, assimetria e presença de valores discrepantes (*outliers*) na distribuição das notas.
- **Procedimento Executado:** Criação de diagramas de caixa (*Boxplots*) para as cinco áreas do conhecimento:
  - Matemática e suas Tecnologias (`NU_NOTA_MT`)
  - Redação (`NU_NOTA_REDACAO`)
  - Linguagens, Códigos e suas Tecnologias (`NU_NOTA_LC`)
  - Ciências Humanas e suas Tecnologias (`NU_NOTA_CH`)
  - Ciências da Natureza e suas Tecnologias (`NU_NOTA_CN`)
- **Ajuste Estatístico:** A média aritmética mostrou-se sensível aos desempenhos atípicos nas extremidades. Estabeleceu-se formalmente a **mediana (Q2 / percentil 50)** como o indicador de centralidade oficial do projeto, isolando o efeito de *outliers*.

### 📅 27/08 — Segregação Regional e Mapeamento dos Estados Extremos
- **Objetivo Técnico:** Mapear a assimetria educacional inter e intra-regional.
- **Procedimento Executado:** Os dados foram rotulados pelas cinco regiões geográficas do Brasil (Sudeste, Nordeste, Sul, Centro-Oeste e Norte). Para cada cruzamento entre **Ano × Área do Conhecimento × Região**, o algoritmo calcula as medianas dos 27 estados e seleciona automaticamente:
  - 🏆 **Estado Campeão:** A Unidade Federativa com a maior mediana regional.
  - 🔻 **Estado com Menor Desempenho:** A Unidade Federativa com a menor mediana regional.

### 📅 03/09 — Mapas de Calor Estaduais, Dispersão por Área e Consolidação da Etapa 1
- **Objetivo Técnico:** Comparar visualmente a amplitude das desigualdades estaduais entre as áreas do exame e consolidar o diagnóstico exploratório para a primeira entrega.
- **Procedimento Executado:**
  - Construção de **mapas de calor (heatmaps)** das medianas por UF ao longo dos anos (2020–2024), permitindo visualizar o posicionamento relativo de todos os estados simultaneamente.
  - Comparação da variância e amplitude interquartil entre as provas, identificando que **Matemática** e **Ciências da Natureza** concentram as maiores disparidades visuais entre estados — hipótese registrada para aprofundamento nas etapas seguintes, considerando também o efeito das escalas da TRI.
  - Revisão final das tabelas, gráficos e narrativa exploratória para a apresentação da Etapa 1.

### 📅 17/09 — Apresentação da 1ª Etapa
- **Entrega Realizada:** Apresentação dos resultados da Análise Exploratória Inicial (amostragem estratificada, justificativa estatística da mediana, boxplots por área, extremos regionais e mapas de calor das medianas por UF).
- **Direcionamento para a Etapa 2:** Com base nas discussões em sala e nas observações sobre os limites de analisar apenas notas agregadas por estado, definiu-se que a etapa seguinte deveria avançar para **análises de correlação**, integrando variáveis socioeconômicas, estrutura escolar e cobertura do exame.

---

## 🔹 ETAPA 2 — Correlações, Contexto Socioeconômico, Rede Escolar e Viés de Seleção (08/10 a 05/11)

### 📅 08/10 — Análise de Densidade (KDE), Bimodalidade e Base de Perfis Individuais
- **Objetivo Técnico:** Investigar a forma real da distribuição das notas na rede pública e construir uma base unificada no nível individual (`1 linha = 1 participante`) para viabilizar correlações sem perda de informação.
- **Procedimento Executado:**
  - **Gráficos de Densidade (KDE):** A visualização das curvas por região, área e ano comprovou que as notas não seguem distribuição normal simétrica, apresentando assimetria e comportamentos bimodais em diversos recortes — reforçando o uso da mediana e da análise da forma das distribuições.
  - **Padronização da Base de Perfis (`perfis_contexto_escolar.parquet`):** Filtragem rigorosa para **374.809 concluintes do Ensino Médio** (`Concluinte do EM`), sem valores nulos, balanceados entre 2020 e 2024 (~75 mil alunos/ano). As notas das 4 áreas objetivas foram convertidas em **percentis nacionais (0 a 100)** (`PERCENTIL_LC`, `PERCENTIL_CH`, `PERCENTIL_CN`, `PERCENTIL_MT`), eliminando distorções de escala da TRI entre disciplinas e anos.

### 📅 15/10 — Correlações Socioeconômicas, Rede Escolar e Embate Regional (Ceará vs. Sudeste)
- **Objetivo Técnico:** Investigar as correlações entre desempenho, faixa de renda familiar, rede administrativa e localização, além de comparar diretamente o desempenho da rede pública estadual do Ceará contra os estados do Sudeste (SP, RJ, MG e ES).
- **Procedimento Executado:**
  - **Análises de Correlação:** Cruzamento entre faixas de renda familiar (`GRUPO_RENDA_FAMILIAR`), tipo de rede (`Estadual`, `Municipal`, `Federal`, `Privada`), localização (`Urbana` vs. `Rural`) e percentis das quatro provas, mantendo a **Rede Federal** separada das demais redes públicas por apresentar perfil de desempenho distinto apesar do menor volume amostral (4,7% dos concluintes).
  - **Painel Interativo Regional:** Construção de painel dinâmico (`ipywidgets`, `seaborn` e `matplotlib`) sobrepondo as curvas de densidade da rede pública do Ceará e do Sudeste (2020–2024). Evidenciou-se como o modelo cearense reduz a "cauda inferior" (elevando o piso de desempenho de alunos de menor renda), mantendo competitividade frente a estados economicamente mais ricos.

### 📅 29/10 — Revisão Metodológica, Viés de Seleção e Indicadores Estruturais
- **Objetivo Técnico:** Reavaliar as correlações regionais à luz das orientações do professor, incorporando o controle pelo **Viés de Seleção** e cruzamentos com indicadores educacionais externos.
- **Procedimento Executado:**
  - **Diagnóstico do Viés de Seleção (Taxa de Cobertura):** Ao observar curvas onde o Sudeste superava o Ceará em provas ligadas a capital cultural (como Ciências Humanas em 2024), concluiu-se que a nota bruta sofre forte efeito de cobertura: no Ceará, políticas públicas levam quase toda a coorte da rede estadual a fazer o ENEM, enquanto em outros estados apenas a parcela mais preparada realiza a prova, inflacionando artificialmente as curvas.
  - **Integração de Indicadores e Métricas Derivadas:** Organização das tabelas complementares por UF e rede (`cobertura_uf_escola.csv`, `censo_uf_rede_2020_2024.csv`, `renda_uf_2020_2024.csv`, `indicador_afd_uf_rede.csv` e `fundeb_mensal_disponivel.csv`) e criação da métrica **`VANTAGEM_EXATAS_PP`** (diferença, em pontos percentis, entre a média de Exatas/Natureza e a média de Linguagens/Humanas).

### 📅 05/11 — Apresentação da 2ª Etapa
- **Entrega Realizada:** Apresentação das análises de **correlação** entre contexto socioeconômico, estrutura escolar, renda e desempenho em percentis, acompanhada da comparação Ceará vs. Sudeste e da discussão metodológica sobre o viés de seleção pela Taxa de Cobertura.
- **Direcionamento para a Etapa 3:** Para a etapa final, definiu-se avançar das correlações descritivas para técnicas de **Análise Multivariada (PCA)**, **Modelagem Preditiva com Validação Temporal** e **Clusterização Não Supervisionada** — evitando tanto a perda de informação de médias estaduais genéricas quanto agrupamentos triviais.

---

## 🔹 ETAPA 3 — Análise Multivariada (PCA), Modelagem Preditiva e Clusterização de Sistemas Escolares (12/11 a 10/12)

### 📅 12/11 — Análise de Componentes Principais (PCA) e Trajetórias Rede × Renda
- **Objetivo Técnico:** Verificar matematicamente quais dimensões concentram a variância das quatro provas objetivas e mapear como as diferentes redes escolares evoluem conforme aumenta a renda familiar.
- **Procedimento Executado:** Aplicação de **PCA** sobre os percentis padronizados (`StandardScaler`) dos 374.809 estudantes, gerando o gráfico de variância explicada (*Scree Plot*), o mapa de pesos (*Loadings*) e o mapa de trajetórias médias no plano `PC1 × PC2` para cada combinação de `Rede × Faixa de Renda`.
- **Principais Achados:**
  - **Dois eixos explicam 87,0% da variância total:** o **PC1 (76,9%)** representa o *Desempenho Geral* (pesos quase idênticos de ~+0,50 nas quatro áreas), enquanto o **PC2 (10,1%)** representa exatamente a polarização entre **Humanidades** (`LC: +0,50`, `CH: +0,46`) e **Exatas/Natureza** (`CN: -0,37`, `MT: -0,63`).
  - **Trajetórias no Plano PCA:** O aumento da renda desloca fortemente o desempenho geral (`PC1`) para a direita em todas as redes. Em todas as faixas de renda, porém, a curva da **Rede Federal** posiciona-se simultaneamente à direita (maior desempenho geral) e abaixo (maior inclinação para Exatas) da própria **Rede Privada**, enquanto alunos de `≤ 1 SM` nas redes Federal e Privada atingem desempenho geral equivalente ao de alunos de `3 a 6 SM` nas redes Estadual e Municipal.

### 📅 19/11 — Modelagem Preditiva com Validação Temporal (2020–2023 → 2024)
- **Objetivo Técnico:** Quantificar o poder preditivo exclusivo do contexto socioeconômico e escolar sobre o desempenho em um ano inédito, comparando a sensibilidade de Matemática versus Linguagens.
- **Procedimento Executado:** Treinamento de modelos de *Random Forest* nos dados de **2020 a 2023** (~299.831 alunos) e teste rigoroso fora da amostra em **2024** (74.978 alunos), utilizando apenas variáveis de contexto (`GRUPO_RENDA_FAMILIAR`, `REDE`, `LOCALIZACAO`, `SITUACAO_ESCOLAR` e `UF_ESCOLA`).

#### 📊 Resultados da Regressão e Classificação no Conjunto de Teste (ENEM 2024)

| Abordagem / Alvo Previsto | Métrica Principal | Métrica Complementar |
| :--- | :--- | :--- |
| **Regressão — Percentil Matemática (`MT`)** | **$R^2 = 32,16\%$** | MAE = 19,20 pontos percentis |
| **Regressão — Percentil Linguagens (`LC`)** | **$R^2 = 21,13\%$** | MAE = 20,76 pontos percentis |
| **Regressão — Vantagem em Exatas (`pp`)** | **$R^2 = 1,48\%$** | MAE = 13,07 pontos percentis |
| **Classificação — Top 25% Nacional (`MT`)** | **AUC-ROC = 0,805** | Baseline aleatório = 0,500 |
| **Classificação — Top 25% Nacional (`LC`)** | **AUC-ROC = 0,752** | Baseline aleatório = 0,500 |
| **Classificação — 3 Faixas em Matemática** | **Acurácia = 52,6%** | Recall: Baixo 72,0% \| Médio 24,8% \| Alto 60,7% |

- **Principais Achados:** O contexto socioeconômico explica **52% mais variância em Matemática ($32,16\%$) do que em Linguagens ($21,13\%$)** e alcança **AUC = 0,805** para identificar quem chega ao Top 25% nacional em Matemática. Na Matriz de Confusão, o modelo prevê com alta assertividade os extremos (piso e teto da distribuição), mas perde precisão na faixa intermediária (24,8% de recall), onde fatores individuais passam a dominar. Já a vantagem individual em Exatas ($R^2 = 1,48\%$) confirma-se majoritariamente dependente de afinidade pessoal, apesar das diferenças médias entre redes.

### 📅 26/11 — Clusterização Não Supervisionada ("Teste Cego") por Sistemas Escolares (`UF × Rede`)
- **Objetivo Técnico:** Superar a limitação de agregar dados por estado (27 UFs) agrupando os **sistemas escolares (`UF × Rede`)** puramente pelo seu comportamento acadêmico, ocultando do algoritmo qualquer informação de rede, região ou renda.
- **Procedimento Executado:**
  - Agregação da base em **88 sistemas escolares** com no mínimo 50 participantes (27 Estaduais, 27 Federais, 27 Privadas e 7 Municipais).
  - Execução do **K-Means** exclusivamente sobre 6 indicadores de desempenho padronizados (medianas de `LC`, `CH`, `CN`, `MT`, desigualdade interna `IQR_MT` e `Vantagem_Exatas`), validado pelo **Método do Cotovelo** e pelo **Silhouette Score** ($k = 4$, Silhouette = 0,35).

#### 📊 Perfil dos 4 Grupos Descobertos no Teste Cego (88 Sistemas Escolares)

| Grupo | Qtd. Sistemas | Composição Principal (Revelada Após o Cluster) | Med. LC | Med. CH | Med. CN | Med. MT | Vant. Exatas (pp) | % Baixa Renda | % Alta Renda |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Grupo 0** | 33 | 79% Estadual (26 UFs) + 21% Municipal (7 UFs) | 40,3 | 40,5 | 41,9 | 40,7 | ~+0,3 | ~46,8% | ~2,7% |
| **Grupo 1** | 11 | 91% Federal (10 UFs N/NE) + `DF-Est` (9%) | 56,6 | 55,6 | 59,4 | 59,5 | ~+2,9 | ~34,5% | ~7,9% |
| **Grupo 2** | 18 | 56% Privada + 44% Federal (Norte, NE e CO) | 66,1 | 65,2 | 67,1 | 68,8 | ~+2,1 | ~15,9% | ~22,7% |
| **Grupo 3** | 26 | 65% Privada + 35% Federal (SE, Sul, CO e parte NE) | 77,1 | 77,1 | 79,6 | 81,2 | ~+3,8 | ~5,2% | ~38,8% |

### 📅 03/12 — Explicabilidade dos Grupos, Árvore de Decisão e Detecção de Exceções
- **Objetivo Técnico:** Mensurar objetivamente **quais variáveis contextuais melhor separam os 4 grupos descobertos** e identificar sistemas escolares que contrariam o desempenho previsto pelo seu contexto.
- **Procedimento Executado:**
  - **Ranking de Força de Separação (escala de 0 a 1):** Calculou-se o $Eta^2$ (para variáveis numéricas) e o $V\text{ de Cramér}$ (para categóricas), demonstrando que a renda familiar supera a rede e a geografia na separação dos grupos: `% Alta Renda > 6 SM` (**0,80**), `% Baixa Renda ≤ 1 SM` (**0,75**), `Rede Escolar` (**0,65**), `Região do Brasil` (**0,41**) e `% Escolas Urbanas` (**0,28**).
  - **Árvore de Decisão Explicativa (profundidade máxima = 3):** Com apenas 3 regras de contexto (iniciando pelo corte de `% Alta Renda <= 13,71%`, seguido por `Rede Federal` e `Região Norte` / `% Baixa Renda`), o fluxograma acertou o grupo real de **86,4% dos sistemas escolares** (76 de 88).
  - **Mapeamento das 12 Exceções:** A comparação entre o grupo real e o grupo previsto pela árvore revelou **7 exceções positivas** — sistemas que superam o patamar esperado para seu contexto socioeconômico/regional (`RN-Pri`, `CE-Pri`, `PB-Pri`, `PI-Pri`, `TO-Pri`, `PA-Fed` e `DF-Est`, única rede estadual fora do Grupo 0) — e **5 exceções negativas** (`GO-Pri`, `AL-Fed`, `BA-Fed`, `PI-Fed` e `MA-Fed`), que permaneceram um degrau abaixo do previsto.

### 📅 10/12 — Apresentação da 3ª Etapa (Entrega Final)
- **Entrega Realizada:** Apresentação consolidada do projeto completo, integrando a evolução metodológica das três etapas: exploração inicial das distribuições (Etapa 1), correlações socioeconômicas e controle do viés de seleção (Etapa 2), e análise multivariada via PCA, modelagem preditiva temporal e clusterização explicável de sistemas escolares (Etapa 3).

---

## 💡 Síntese dos Achados e Cuidados Metodológicos

- **Desigualdade assimétrica entre áreas:** Embora 76,9% da variação nas notas corresponda ao desempenho geral (PC1), a desigualdade socioeconômica e escolar pesa com intensidade significativamente maior em **Matemática** ($R^2 = 32,16\%$; AUC = 0,805) do que em **Linguagens** ($R^2 = 21,13\%$; AUC = 0,752).
- **Renda e Rede separam mais do que a Geografia isolada:** No nível de sistemas escolares (`UF × Rede`), a concentração de alta renda ($Eta^2 = 0,80$), baixa renda ($0,75$) e a rede administrativa ($V = 0,65$) explicam os grupos de desempenho com muito mais força do que a região geográfica sozinha ($V = 0,41$).
- **Cautela na interpretação da Rede Federal:** Embora os sistemas federais empatem ou superem redes privadas mesmo com renda média inferior — liderando inclusive em vantagem nas Exatas —, essa associação **não deve ser lida como causalidade pura**, pois grande parte das escolas federais (IFs e Colégios Militares) possui processos seletivos de ingresso (*efeito de seleção*), somando-se à maior infraestrutura escolar.
