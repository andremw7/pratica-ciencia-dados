# Anotações Camila

Neste arquivo, encontram-se as atividades realizadas durante o desenvolvimento do projeto ENEM (2020–2024), bem como as escolhas metodológicas e decisões importantes tomadas ao longo das Etapas 1, 2 e 3.

---

## Etapa 1 — Análise Exploratória Inicial e Distribuição das Notas (06/08 a 17/09)

### 06/08

#### Definição do escopo e levantamento inicial
- **Pergunta norteadora:** Investigar como o desempenho dos participantes do ENEM varia entre estados e regiões do Brasil e quais características socioeconômicas e educacionais (renda, infraestrutura escolar, formação docente, porte e localização urbana/rural) podem ajudar a explicar essas diferenças.
- **Possíveis fontes mapeadas:** Microdados do ENEM, Censo Escolar, Censo Demográfico, ENEM por Escola e indicadores de desenvolvimento.
- **Organização inicial:** Discussão sobre estratificação, identificação de resultados fora do esperado e organização inicial das pastas e notebooks do grupo.

### 13/08

Foi feito um gráfico de barras empilhadas para visualizar onde no Brasil estão as notas altas, médias e baixas. Esse foi o gráfico escolhido, pois ele permite visualizar as proporções das notas entre os estados e dentro deles.

A análise foi feita utilizando os dados de 2024, que são os mais recentes e confiáveis.

- **Definição do recorte do projeto:** Ficou estabelecido o período de **2020 a 2024** (5 edições do ENEM), abrangendo as **27 UFs** e as **5 áreas do conhecimento** (`LC`, `CH`, `CN`, `MT` e `REDACAO`), mantendo a análise em escala nacional em vez de restringir o estudo a São Paulo.

### 20/08

#### Criação de arquivos com as amostras

Temos uma quantidade muito grande de dados, e por isso, foi decidido em grupo que extrairíamos amostras de 10% de cada ano, estratificadas pelos estados (seguindo a proporção de dados dentre os estados), por ano, UF da escola e área (675 estratos, sem reposição e com semente fixa `42`, totalizando 1.910.983 registros de notas). Foram feitas outras amostragens, mas essa servirá para a **padronização** no futuro.

- **Seleção de linhas**: Na nossa análise, focaremos apenas nos alunos que tenham registro válido nas notas (presença na prova e situação regular na Redação) e tenham a UF da escola registrada. Portanto, descartamos as linhas com notas nulas nas colunas `'NU_NOTA_CN'`, `'NU_NOTA_CH'`, `'NU_NOTA_LC'`, `'NU_NOTA_MT'` ou `'NU_NOTA_REDACAO'` (conforme a área analisada) e todas as linhas em que `'SG_UF_ESC'` é nulo. (Obs.: não foi selecionado `'SG_UF_PROVA'`, pois é mais provável que o estudante more ou esteja mais próximo da escola onde concluiu o ensino médio, ao invés do local em que realizou a prova.)

#### Ajustes no gráfico de barras

O gráfico de barras empilhadas foi ajustado para que fosse possível selecionar o ano da visualização.

#### Análise de dados nulos

Foi feita uma análise de dados nulos, com possíveis correlações entre eles e onde eles estão localizados. Para essa análise, foi utilizado o arquivo com todos os dados filtrados.

**Conclusões**
- Há apenas 3 valores de correlação: 1, 0 e -1.
- As correlações 1 possivelmente indicam as variáveis em que, se uma é nula, as outras também serão.
- As correlações -1 seriam das variáveis em que se um é nulo, o outro também deve ser. Esse caso entra para as variáveis que existem nos datasets de 2020, 2021, 2022 e 2023 e não existem no de 2024 e vice-versa.

### 27/08

#### Análise dos anos de conclusão

A ideia era fazer um gráfico de barras com os anos de conclusão do ensino médio para cada ano de aplicação do ENEM analisado. Entretanto, como extraímos a amostra com foco em quem iria concluir o ensino médio naquele ano e nas suas escolas, não há informações de alunos que concluíram o ensino médio em outros anos.

#### Dados do Censo Escolar

Temos um código da escola que cada aluno do terceiro ano do Ensino Médio está no ano analisado. Portanto, buscamos dados do Censo Escolar para ligar aos nossos dados e analisar as condições de estudo dos estudantes, na tentativa de ligá-las ao desempenho no ENEM.

#### Análise das distribuições e escolha da mediana

Foram gerados histogramas, boxplots, quartis, percentis e diagnósticos de normalidade (Shapiro–Wilk e Q–Q). Como as distribuições apresentaram assimetria e valores extremos, adotou-se a **mediana** como medida principal de comparação entre grupos (em vez da média ou da seleção automática por Shapiro–Wilk).

### 03/09

#### Consolidação territorial e revisão da Etapa 1
- **Padronização da UF escolar (`SG_UF_ESC`):** Consolidação do uso de `SG_UF_ESC` em todas as análises territoriais e contabilização explícita dos participantes sem UF escolar informada (mantidos apenas nas análises nacionais de cobertura) --> antes não eram todos os gráficos feitos pelo grupo que utilizavam essa variável de UF.
- **Visualizações consolidadas:** Elaboração de mapas coropléticos das medianas por UF (com escala fixa entre anos), evolução regional e estadual, rankings por área, proporção acima de referenciais ($P_{50}$, $P_{75}$, $P_{90}$) e comparação de dispersão entre as cinco áreas (observando maiores disparidades em Matemática e Ciências da Natureza).
- **Cálculo regional direto:** Definição de que a mediana regional é calculada diretamente sobre as notas dos participantes das UFs da região, e não como média ou mediana das medianas estaduais.

### 17/09

#### Apresentação da 1ª Etapa e direcionamento para a Etapa 2
- **Entrega:** Apresentação dos resultados da análise exploratória inicial.
- **Encaminhamento:** Definido que deveríamos adicionar mais bases (requisito da etapa 1) e a Etapa 2 deveria avançar para a representatividade dos dados (cobertura da UF escolar), comparações por rede e contexto socioeconômico, e integração de bases externas.

---

## Etapa 2 — Composição dos Participantes, Contexto Socioeconômico e Integração de Bases (08/10 a 05/11)

*Período de execução principal: **08/10 a 05/11** (apresentação em **05/11**).*

### O que foi feito
- **Auditoria de cobertura, amostragem e situação escolar:** Comparação entre participantes com e sem `SG_UF_ESC` (cobertura em Matemática passou de 20,8% em 2020 para 39,9% em 2024; diferença de médias com UF menos sem UF inverteu de `+25,1` para `−10,8` pontos). Conferência da amostra de 10% frente aos totais completos (`erro mediano = 0,00 pt` na maioria dos estratos, com desvios maiores em grupos pequenos) e análise da situação escolar (`TP_ST_CONCLUSAO`).
- **Distribuições, queda de 2024 e decomposição de Kitagawa:** Aprofundamento com curvas KDE, ECDF e percentis ($P_{10}$, $P_{20}$, $P_{80}$, $P_{90}$), investigação da queda das notas em 2024 (queda em 19 das 25 combinações região × área, com maior queda em Matemática no Sudeste) e aplicação da **decomposição simétrica de Kitagawa (1955)** em Matemática (2023–2024: redução observada de ~26,5 pontos na média, dividida entre variação interna de −12,77 pts e mudança de composição de −13,75 pts).
- **Redes escolares e perfis individuais:** Comparação entre as quatro redes (`Estadual`, `Federal`, `Municipal` e `Privada`), localização (`Urbana` vs. `Rural`) e recorte Ceará vs. Sudeste. Construção da amostra conjunta de **374.809 participantes** com as quatro provas objetivas válidas e percentis nacionais para analisar perfis relativos entre áreas e cruzamento com faixas de renda familiar (2020–2023; 254.976 registros válidos).
- **Diagnóstico da TRI (2023–2024):** Comparação entre número de acertos e nota final nas quatro objetivas no universo nacional, confirmando ampla dispersão de notas para um mesmo total de acertos.
- **Integração de bases externas e ranking multidimensional:** Integração auditada (675 linhas `27 UFs × 5 anos × 5 áreas`, 135/135 junções sem duplicatas) com **Censo Escolar** (infraestrutura e tempo integral), **PNAD Contínua/IBGE** (renda domiciliar per capita deflacionada pelo IPCA) e **indicadores do INEP** (formação docente AFD e rendimento/abandono). Criação do **Ranking Geral Multidimensional** ($I_u \in [0, 100]$ nas 27 UFs × 25 combinações), análise de consistência (Top 5), **13 cenários de sensibilidade** ($\rho \ge 0{,}98$) e **ranking específico da rede estadual** (liderado por RS = 89,92, enquanto MG = 95,15 lidera o geral).
- **Auditoria para a Etapa 3:** Levantamento da disponibilidade municipal (`CO_MUNICIPIO_ESC`) e escolar (`CO_ESCOLA`) nos microdados de 2020–2024.

### Decisões importantes
- **Totais completos para rankings e trajetórias:** Manter a amostra de 10% apenas para exploração e usar exclusivamente os resumos completos (`enem_uf_2020_2024.csv` e `enem_estadual_completo_2020_2024.csv`) em rankings e séries, evitando ruído amostral em UFs menores.
- **Reconhecimento da ruptura LGPD de 2024:** Em 2024 o INEP separou inscrições/questionário das notas (`PARTICIPANTES_2024` vs. `RESULTADOS_2024`), imputou a escola via Censo e mascarou escolas com `<10` alunos; decidiu-se não cruzar renda/situação individual em 2024 e interpretar a série de 2024 com cautela.
- **Separação da Rede Federal:** Manter a Rede Federal separada das demais redes públicas por possuir perfil socioeconômico e processo seletivo distintos.
- **Exclusão do FUNDEB mensal:** Descartar `fundeb_mensal_disponivel.csv` porque os dados disponíveis cobriam apenas dezembro, não representando investimento anual.
- **Limites interpretativos:** Tratar todas as correlações (Pearson, Spearman, dCor) como descritivas/associativas (sem inferência causal), não usar cursinhos como explicação por falta de dados comparáveis e adotar índice multidimensional em vez de média bruta das cinco áreas.

---

## Etapa 3 — Experimentação, Modelagem Multivariada e Consolidação Final (05/11 a 10/12)

*Período de execução: **05/11 a 10/12** (apresentação final em vídeo entregue em **10/12**).*

### O que foi feito
- **Testes exploratórios iniciais e definição do desenho:**
  - Teste retrospectivo de **previsão temporal do ano seguinte** (2023 e 2024) com persistência e Ridge contextual (`540` transições): o modelo com contexto não superou de forma consistente a persistência (menor MAE ficou com a persistência nas 5 áreas no resumo dos dois anos).
  - Experimentos paralelos avaliando abordagem individual/sistemas `UF × Rede` (PCA de percentis individuais, Random Forest temporal 2020–2023 → 2024 e K-Means/Árvore em 88 sistemas) e estudo de viabilidade de focar apenas em São Paulo (`SARESP`/`Provão Paulista`) ou municípios.
- **Modelagem supervisionada na escala nacional (`ENEM_2020_2024_Etapa3.ipynb`):**
  - Modelagem sobre o painel da **rede estadual** (675 linhas: 27 UFs × 5 anos × 5 áreas; 135 por área), usando **todas as redes** como sensibilidade.
  - Seleção de **6 preditores estruturais** de baixa colinearidade ($\text{VIF} \in [1{,}17;\; 1{,}65]$) + dummies de edição (`ANO`): renda real per capita (PNAD/IPCA), matrículas em tempo integral, formação docente adequada (AFD), taxa de abandono, escolas com internet para alunos e escolas com laboratório de ciências.
  - Validação **Leave-One-Group-Out (LOGO) por UF** (27 dobras, padronização e ajuste de hiperparâmetros dentro do treino sem vazamento) comparando especificações aninhadas (**M0–M5** e ablações) entre **OLS, Ridge, Elastic Net e Random Forest**, com incerteza via *bootstrap* clusterizado por UF ($B = 1.000$).
  - **Resultados principais (M5 Ridge):** $R^2_{\text{OOS}}$ de **0,675** (Linguagens), **0,556** (Humanas), **0,490** (Natureza), **0,373** (Matemática) e **0,661** (Redação). Nas **4 provas objetivas**, a renda concentra quase todo o ganho preditivo ($\Delta R^2$ de `+0,223` a `+0,383` em M5 vs. M4; M1 já alcança `0,439`–`0,735`). Na **Redação**, o padrão se inverte e o **bloco educacional (tempo integral)** traz ganho líquido ($\Delta R^2 = +0{,}070$).
  - **Painel Pooled vs. Two-Way Fixed Effects (TWFE) e sensibilidade:** $R^2_{\text{pooled}}$ entre `0,658` e `0,816` cai para $R^2_{\text{within}}$ entre `0,039` e `0,093` no TWFE (sem coeficientes significativos a 5%), confirmando que o sinal é **estrutural entre UFs**, não de variação anual intra-UF. Execução de análise de resíduos e 6 baterias de sensibilidade (efeito 2024, todas as redes, alvo média, Leave-One-Region-Out com Matemática caindo a `−0,099`, ponderação por $N$ e LOUO).
- **Aprendizado não supervisionado sem circularidade:**
  - **PCA** dos 6 indicadores das 27 UFs **sem notas do ENEM** (64,0% da variância em PC1+PC2), agrupamento **Ward** e **K-Means** ($K = 3$, $\text{ARI} = 0{,}760$), consenso ($B = 200$, média intra-cluster `0,763` vs. `0,191` inter-cluster) e experimentos por blocos (A, B e C). Caracterização **pós-hoc** no ENEM mostrou o Perfil 2 (6 UFs do Nordeste, 40,6% em tempo integral) com a maior média em Redação (`595,3` pts).
- **Consolidação, testes e apresentação final:** Unificação das três etapas em `ENEM_2020_2024_Etapa3.ipynb` (184 células; 88/88 células de código executadas sem erros), exportação de 16 CSVs em `resultados_etapa3/`, aprovação em suítes automatizadas (11 testes da Etapa 2 + 8 testes da Etapa 3) e preparação dos slides de introdução e conclusão.

### Decisões descartadas
-  **Afunilar análise para um único estado**: O grupo cogitou afunilar a pesquisa para uma única UF. Acreditamos que, dessa forma, a representação seria menos genérica e os resultados seriam melhores. Entretanto, isso exigiria refazer grande parte da análise feita na etapa 2. Pelo tempo curto, abortamos a ideia e nos mantivemos na ideia inicial de analisar todas as UFs.

### Decisões importantes
- **Trocar previsão temporal futura por explicação das diferenças entre UFs:** Diante do baixo ganho sobre persistência, da janela curta (5 anos) e da quebra de 2024, o foco final passou a quantificar quanto o contexto explica as disparidades entre as 27 UFs no período, descartando também o ENEM 2025 (fora do escopo e download incompleto).
- **Manter a escala estadual (27 UFs) com foco na rede estadual:** Descartou-se modelagem municipal/escolar ou restrita a SP por cobertura parcial de `CO_MUNICIPIO_ESC` (20,8%–39,9%), indisponibilidade/mascaramento de `CO_ESCOLA` (LGPD) e incompatibilidade de escalas com `SARESP`/`Provão Paulista`.
- **Descartar LDA, inferência causal e modelos complexos:** LDA exigiria cortes arbitrários de notas contínuas; métodos causais e modelos muito profundos não são sustentados por $N=27$ UFs e pela baixa variância intra-UF.
- **Prevenção de vazamento e circularidade:** Exclusão de estatísticas das notas e variáveis redundantes (`HAD`, aprovação/reprovação) dos preditores, e construção da PCA e dos clusters **100% sem variáveis do ENEM** (usando as notas apenas pós-hoc).
- **Interpretação cautelosa:** Reconhecimento de que os clusters formam um gradiente contínuo (silhueta `~0,24`), que modelos não extrapolam bem entre macrorregiões distintas (LORO) e que todas as associações são não causais e restritas ao nível estadual.
