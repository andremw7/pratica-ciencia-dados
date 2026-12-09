# 📊 Análise Exploratória, Correlações e Modelagem do ENEM: Desempenho Regional, Rede Escolar e Impacto Socioeconômico (2020–2024)

## 📌 Apresentação e Objetivos do Projeto
Este projeto analisa as disparidades de desempenho no Exame Nacional do Ensino Médio (ENEM) entre **2020 e 2024**. Ao longo de três etapas complementares, investigamos como fatores estruturais — renda familiar, rede administrativa da escola, localização e recorte territorial — se relacionam com as notas dos estudantes concluintes do Ensino Médio, evoluindo da análise exploratória inicial para estudos de correlação, validação comparativa de técnicas multivariadas/preditivas e consolidação do notebook principal do projeto.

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
- **Direcionamento para a Etapa 3:** Para a fase final, definiu-se conduzir um **ciclo estruturado de testes e validação comparativa de abordagens analíticas** — avaliando técnicas de redução de dimensionalidade, modelagem preditiva e clusterização — com o propósito de embasar a escolha da arquitetura mais adequada, interpretável e estatisticamente defensável para o **notebook principal** do projeto.

---

## 🔹 ETAPA 3 — Experimentação Metodológica, Validação de Abordagens e Consolidação do Notebook Principal (12/11 a 10/12)

> **Nota Metodológica da Etapa:** Antes de fixar o pipeline definitivo do notebook principal, o grupo conduziu experimentos paralelos em diferentes níveis de granularidade (participante individual vs. sistemas escolares `UF × Rede`) e famílias de modelos (PCA, Random Forest, K-Means e Árvore de Decisão). Esses estudos de viabilidade permitiram aferir o ganho real de informação de cada técnica, mapear o teto explicativo das variáveis disponíveis e fundamentar com rigor científico as decisões incorporadas à entrega final.

### 📅 12/11 — Estudo de Viabilidade via PCA e Trajetórias Rede × Renda
- **Objetivo Técnico:** Testar a viabilidade da redução de dimensionalidade sobre as quatro provas objetivas para verificar se as variações entre disciplinas justificam análises segregadas por área no pipeline principal e como as redes escolares se comportam ao longo das faixas de renda.
- **Procedimento Executado:** Aplicação experimental de **Análise de Componentes Principais (PCA)** sobre os percentis padronizados (`StandardScaler`) dos 374.809 estudantes, gerando o gráfico de variância explicada (*Scree Plot*), o mapa de pesos (*Loadings*) e o mapa de trajetórias médias no plano `PC1 × PC2` para cada combinação de `Rede × Faixa de Renda`.
- **Principais Achados e Contribuição à Decisão do Grupo:**
  - **Dois eixos explicam 87,0% da variância total:** o **PC1 (76,9%)** representa o *Desempenho Geral* (pesos quase idênticos de ~+0,50 nas quatro áreas), enquanto o **PC2 (10,1%)** captura a polarização estrutural entre **Humanidades** (`LC: +0,50`, `CH: +0,46`) e **Exatas/Natureza** (`CN: -0,37`, `MT: -0,63`).
  - **Trajetórias no Plano PCA:** O aumento da renda desloca fortemente o desempenho geral (`PC1`) para a direita em todas as redes. Em todas as faixas de renda, a curva da **Rede Federal** posiciona-se simultaneamente à direita (maior desempenho geral) e abaixo (maior inclinação para Exatas) da própria **Rede Privada**, enquanto alunos de `≤ 1 SM` nas redes Federal e Privada atingem desempenho geral equivalente ao de alunos de `3 a 6 SM` nas redes Estadual e Municipal.
  - **Subsídio ao Notebook Principal:** O experimento confirmou matematicamente que, embora exista forte colinearidade entre as quatro provas, o contraste Exatas vs. Humanidades é o segundo eixo estrutural do exame — validando a decisão de manter a separação analítica entre áreas e de não agrupar a Rede Federal com as demais redes públicas.

### 📅 19/11 — Benchmark Preditivo com Validação Temporal (2020–2023 → 2024)
- **Objetivo Técnico:** Avaliar, por meio de um *benchmark* preditivo rigoroso fora da amostra, qual é o poder explicativo real das variáveis socioeconômicas e escolares disponíveis, identificando quais alvos possuem sinal estatístico consistente e quais apresentam alto ruído individual.
- **Procedimento Executado:** Treinamento experimental de modelos de *Random Forest* (Regressão e Classificação) nos dados de **2020 a 2023** (~299.831 alunos) com validação temporal em **2024** (74.978 alunos), utilizando exclusivamente variáveis de contexto (`GRUPO_RENDA_FAMILIAR`, `REDE`, `LOCALIZACAO`, `SITUACAO_ESCOLAR` e `UF_ESCOLA`).

#### 📊 Resultados do Benchmark Preditivo no Conjunto de Teste (ENEM 2024)

| Abordagem / Alvo Testado | Métrica Principal | Métrica Complementar |
| :--- | :--- | :--- |
| **Regressão — Percentil Matemática (`MT`)** | **$R^2 = 32,16\%$** | MAE = 19,20 pontos percentis |
| **Regressão — Percentil Linguagens (`LC`)** | **$R^2 = 21,13\%$** | MAE = 20,76 pontos percentis |
| **Regressão — Vantagem em Exatas (`pp`)** | **$R^2 = 1,48\%$** | MAE = 13,07 pontos percentis |
| **Classificação — Top 25% Nacional (`MT`)** | **AUC-ROC = 0,805** | Baseline aleatório = 0,500 |
| **Classificação — Top 25% Nacional (`LC`)** | **AUC-ROC = 0,752** | Baseline aleatório = 0,500 |
| **Classificação — 3 Faixas em Matemática** | **Acurácia = 52,6%** | Recall: Baixo 72,0% \| Médio 24,8% \| Alto 60,7% |

- **Principais Achados e Contribuição à Decisão do Grupo:**
  - O contexto socioeconômico explica **52% mais variância em Matemática ($32,16\%$) do que em Linguagens ($21,13\%$)** e atinge **AUC = 0,805** para discriminar o Top 25% nacional em Matemática. Na Matriz de Confusão, o contexto delimita com precisão os extremos (piso e teto), mas apresenta baixa previsibilidade na faixa intermediária (24,8% de recall).
  - **Subsídio ao Notebook Principal:** O teste foi fundamental para calibrar o escopo do modelo final: demonstrou que tentar prever a vantagem em Exatas no nível individual produz baixo ganho explicativo ($R^2 = 1,48\%$, dominado por afinidade pessoal), direcionando o foco do projeto principal para padrões estruturais consistentes e evitando superajuste (*overfitting*) sobre ruído individual.

### 📅 26/11 — Prototipagem de Clusterização Não Supervisionada ("Teste Cego") em Sistemas Escolares (`UF × Rede`)
- **Objetivo Técnico:** Testar uma unidade de análise intermediária — **sistemas escolares (`UF × Rede`)** — como alternativa à agregação estadual simples (27 UFs), avaliando se o agrupamento não supervisionado puramente por desempenho gera estratos interpretáveis e estatisticamente coesos.
- **Procedimento Executado:**
  - Agregação da base em **88 sistemas escolares** com no mínimo 50 participantes (27 Estaduais, 27 Federais, 27 Privadas e 7 Municipais).
  - Execução experimental do **K-Means** exclusivamente sobre 6 indicadores de desempenho padronizados (medianas de `LC`, `CH`, `CN`, `MT`, desigualdade interna `IQR_MT` e `Vantagem_Exatas`), validado pelo **Método do Cotovelo** e pelo **Silhouette Score** ($k = 4$, Silhouette = 0,35), ocultando do algoritmo qualquer informação de rede, região ou renda.

#### 📊 Perfil dos 4 Grupos Descobertos no Teste Cego (88 Sistemas Escolares)

| Grupo | Qtd. Sistemas | Composição Principal (Revelada Após o Cluster) | Med. LC | Med. CH | Med. CN | Med. MT | Vant. Exatas (pp) | % Baixa Renda | % Alta Renda |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Grupo 0** | 33 | 79% Estadual (26 UFs) + 21% Municipal (7 UFs) | 40,3 | 40,5 | 41,9 | 40,7 | ~+0,3 | ~46,8% | ~2,7% |
| **Grupo 1** | 11 | 91% Federal (10 UFs N/NE) + `DF-Est` (9%) | 56,6 | 55,6 | 59,4 | 59,5 | ~+2,9 | ~34,5% | ~7,9% |
| **Grupo 2** | 18 | 56% Privada + 44% Federal (Norte, NE e CO) | 66,1 | 65,2 | 67,1 | 68,8 | ~+2,1 | ~15,9% | ~22,7% |
| **Grupo 3** | 26 | 65% Privada + 35% Federal (SE, Sul, CO e parte NE) | 77,1 | 77,1 | 79,6 | 81,2 | ~+3,8 | ~5,2% | ~38,8% |

### 📅 03/12 — Explicabilidade dos Grupos, Seleção Metodológica e Consolidação do Notebook Principal
- **Objetivo Técnico:** Avaliar a explicabilidade dos agrupamentos testados, mensurar o peso relativo de cada variável contextual e consolidar a decisão técnica sobre quais modelagens e recortes deveriam compor a arquitetura principal do projeto.
- **Procedimento Executado:**
  - **Ranking de Força de Separação (escala de 0 a 1):** O cálculo de $Eta^2$ e $V\text{ de Cramér}$ demonstrou que a concentração de renda e a rede administrativa superam a geografia isolada na separação dos grupos: `% Alta Renda > 6 SM` (**0,80**), `% Baixa Renda ≤ 1 SM` (**0,75**), `Rede Escolar` (**0,65**), `Região do Brasil` (**0,41**) e `% Escolas Urbanas` (**0,28**).
  - **Árvore de Decisão Explicativa (profundidade máxima = 3):** Com apenas 3 regras de contexto (iniciando em `% Alta Renda <= 13,71%`, seguido por `Rede Federal` e `Região Norte` / `% Baixa Renda`), o modelo recuperou o grupo real de **86,4% dos sistemas escolares** (76 de 88).
  - **Mapeamento das 12 Exceções:** O contraste entre grupo real e previsto identificou **7 exceções positivas** (`RN-Pri`, `CE-Pri`, `PB-Pri`, `PI-Pri`, `TO-Pri`, `PA-Fed` e `DF-Est`) e **5 exceções negativas** (`GO-Pri`, `AL-Fed`, `BA-Fed`, `PI-Fed` e `MA-Fed`).
- **🧭 Decisão Arquitetural e Contribuição dos Testes para o Notebook Principal:**
  - **Critério de Parcimônia e Clareza Analítica:** A bateria de testes conduzida entre 12/11 e 03/12 permitiu ao grupo comparar objetivamente o custo de complexidade versus o ganho interpretativo de cada técnica (PCA, Random Forest individual, K-Means por sistema e Árvore de Decisão). A partir desse diagnóstico comparativo, o grupo selecionou a linha metodológica mais coesa e direta para o **notebook principal**, evitando redundância de modelos e garantindo foco na pergunta central do trabalho.
  - **Validação de Premissas e Blindagem da Entrega Final:** Mesmo atuando como camada de prototipagem e validação paralela, esses experimentos forneceram evidências quantitativas essenciais que orientaram diretamente a estrutura do notebook principal: (i) comprovaram a necessidade de evitar médias estaduais genéricas, (ii) confirmaram a prioridade das variáveis de renda e rede escolar sobre a localização isolada, (iii) estabeleceram limites seguros contra interpretações causais indevidas na Rede Federal e (iv) validaram a consistência temporal da base entre 2020 e 2024.

### 📅 10/12 — Apresentação da 3ª Etapa (Entrega Final)
- **Entrega Realizada:** Apresentação consolidada do **notebook principal** e dos achados finais do projeto, demonstrando a maturidade evolutiva das três etapas: diagnóstico exploratório das distribuições (Etapa 1), correlações socioeconômicas e controle do viés de seleção (Etapa 2), e modelagem final fundamentada em testes comparativos de validação, explicabilidade e rigor metodológico (Etapa 3).

---

## 💡 Síntese dos Achados e Cuidados Metodológicos

- **Valor da Experimentação Comparativa:** A avaliação prévia de múltiplas abordagens (PCA, modelos preditivos temporais e clusterização explicável) garantiu que o notebook principal fosse construído com base em evidências empíricas sobre o comportamento dos dados, priorizando parcimônia, interpretabilidade e coerência com o problema de pesquisa.
- **Desigualdade assimétrica entre áreas:** Embora 76,9% da variação nas notas corresponda ao desempenho geral (PC1), os testes preditivos confirmaram que o contexto socioeconômico e escolar pesa com intensidade significativamente maior em **Matemática** ($R^2 = 32,16\%$; AUC = 0,805) do que em **Linguagens** ($R^2 = 21,13\%$; AUC = 0,752).
- **Renda e Rede separam mais do que a Geografia isolada:** Nos testes por sistemas escolares (`UF × Rede`), a concentração de alta renda ($Eta^2 = 0,80$), baixa renda ($0,75$) e a rede administrativa ($V = 0,65$) explicam os padrões de desempenho com força superior à região geográfica sozinha ($V = 0,41$).
- **Cautela na interpretação da Rede Federal:** Embora os sistemas federais empatem ou superem redes privadas mesmo com renda média inferior — liderando inclusive em vantagem nas Exatas —, essa associação **não deve ser lida como causalidade pura**, pois grande parte das escolas federais (IFs e Colégios Militares) possui processos seletivos de ingresso (*efeito de seleção*), somando-se à maior infraestrutura escolar.
