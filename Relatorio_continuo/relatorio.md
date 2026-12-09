# Relatório Contínuo - Dados do ENEM

## 06/08

O tema escolhido para o projeto da disciplina foi **Educação: Como as condições socioeconômicas e educacionais das regiões brasileiras estão relacionadas ao desempenho dos participantes do ENEM.** A seguir, seguem algumas bases de dados que poderiam ser utilizadas ao longo do desenvolvimento do projeto:

- Microdados do ENEM
- Censo Demográfico
- Microdados do ENEM por Escola
- Censo Escolar


## 13/08

### Expectativas iniciais
Inicialmente, deve ser verificado se o estado de São Paulo (SP) apresenta uma quantidade maior de participantes em comparação aos demais estados. Isso porque partimos da preposição que os participantes do ENEM são majoritariamente de SP, devido à cultura, acesso, tamanho da população, entre outros fatores.

Caso seja confirmada uma concentração significativamente maior de participantes em São Paulo, poderá ser realizado um recorte da análise exclusivamente para o estado, desde que essa escolha seja justificada pelos resultados obtidos.

A partir dos resultados iniciais, deverão ser identificadas outras bases de dados que possam complementar a análise e contribuir para a interpretação dos padrões encontrados.

### Observações do professor
- Fazer o mapeamento das notas nos estados, pois não temos acesso a dados que nos permitem calcular taxas (como por exemplo, número total de estudantes por estado). Dessa forma, podedrá ser identificado posteriormente onde estão concentradas as maiores e as menores notas, bem como quais estados apresentam maior concentração de participantes em determinadas faixas de desempenho.
- Realizar uma análise temporal considerando, no mínimo, cinco anos de dados. Essa abordagem permitirá avaliar se os padrões identificados em um único ano representam um comportamento persistente ou se são resultado de circunstâncias específicas daquele período.
- Extra: No contexto atual da disciplina e do projeto, uma estratégia baseada em aleatoriedade computacional ou reamostragem é suficiente para uma boa amostragem, uma vez que os dados apresentam diversas limitações e problemas de qualidade. Por outro lado, em contextos nos quais os dados sejam extremamente precisos e estejam devidamente tratados e limpos, até mesmo pequenos vieses introduzidos pelo processo computacional de amostragem podem afetar os resultados. Nesses casos, deverá ser considerado um tratamento estatístico mais rigoroso e adequado às características da base.

### Tarefas
**Tarefa geral**: avaliar qual tipo de gráfico representa melhor a distribuição das notas por **cidade, escola e região**. Além disso, buscar maneiras para lidar com o grande volume de dados.

**Tarefas individuais**:
- André: boxplots por área
- Camila: gráfico de barras empilhadas
- Guilherme: *faltou*
- Vinicius: mapa coroplético


## 20/08

### Observações do professor
- Recomendação: fazer uma linha do tempo com tudo o que foi feito.
- Análise dos dados: analisar o que é possível utilizar, quais valores são nulos, quais podem ser relacionados, etc.
- Para o mapa coroplético: não utilizar a média como medida descritiva. Deve-se verificar a distribuição dos dados para ver quais medidas são mais adequadas.

### Tarefas
**Tarefas individuais**:
- André: segregação regional e mapeamento dos estados exrtemos
- Camila: refazer gráficos de barras empilhadas e análise de valores nulos
- Guilherme: *faltou*
- Vinicius: mapa coroplético


## 27/08

### Expectativas iniciais
Foram feitas várias análises iniciais com relação às notas, entretanto, cada um utilizou uma amostra diferente. Por isso, iremos extrair uma amostra para padronizar os dados dos gráficos. Além disso, faremos outras análises e correlações com os dados disponíveis, que estejam relacionados aos possíveis fatores socioeconômicos influentes no desempenho no ENEM.

### Tarefas
**Tarefa geral**: ajustar os gráficos já feitos para adequarem-se a amostra e continuar com as análises.

**Tarefas individuais**:
- André: Modelagem Preditiva Por Área do Conhecimento e Matriz de Importância
- Camila: selecionar amostra e análise de ano de conclusão
- Guilherme: modelar amostra em um banco de dados
- Vinicius: ajustar mapas à amostra


## 03/09

Parte dessa aula foi utilizada para apresentação do que cada grupo fez até o momento. O restante da aula foi destinada para a continuação do desenvolvimento do projeto. 

### Expectativas iniciais
Tendo analisado já os microdados do ENEM, verificamos que é possível ligá-los com os dados do Censo Escolar. Portanto, utilizaremos essa junção para avaliar se é possível que a infraestrutura da escola que cada aluno frequentou durante o ensino médio está relacionada ao seu desempenho na prova.


## 17/09 - Apresentação da 1ª etapa

Nesta aula foi apresentada a **Etapa 1** do projeto, consolidando a análise exploratória da distribuição das notas do ENEM entre estados, regiões, áreas do conhecimento e edições.

### Desenvolvimento e resultados apresentados
- **Recorte temporal e critérios de elegibilidade:** Estruturamos a série de cinco edições do ENEM (**2020 a 2024**), cobrindo as **27 UFs**, as **5 regiões** e as **5 áreas do conhecimento** (`Linguagens`, `Ciências Humanas`, `Ciências da Natureza`, `Matemática` e `Redação`). Consideramos elegíveis apenas participantes presentes (`TP_PRESENCA = 1`) com nota válida — e, em Redação, também `TP_STATUS_REDACAO = 1` (utilizando a presença de Linguagens). Decidimos **não imputar** `SG_UF_ESC` ausente pela UF de residência ou da prova, distinguindo formalmente inscritos, presentes, notas válidas, elegíveis com UF escolar e sem UF escolar.
- **Padronização e auditoria da amostra:** Para lidar com o grande volume de microdados em leitura por blocos (`250.000` linhas) mantendo reprodutibilidade (`SEMENTE = 42`), extraímos uma **amostra estratificada de 10% sem reposição** por `ANO × UF_ESCOLA × AREA`, totalizando **1.910.983 notas amostrais** em **675 estratos** (`5 anos × 27 UFs × 5 áreas`). A auditoria confirmou `DIFERENCA_DO_ESPERADO <= 0,51` em 100% dos estratos e erro mediano da mediana de **`+0,00 pt`** em relação ao universo completo (`IQR` de `-1,25` a `+1,60 pts`). Ainda assim, definimos como regra que rankings e trajetórias territoriais utilizam exclusivamente os resumos do universo completo (`enem_uf_2020_2024.csv`), reservando a amostra para histogramas, densidades e quantis não pré-agregados.
- **Medidas robustas e forma das distribuições:** Adotamos a **mediana** como medida central principal, acompanhada de média, quartis (`Q1`, `Q3`), `IQR`, dispersão interdecílica (`D90-10`) e desvio-padrão. Em São Paulo (2024), por exemplo, em Matemática (`N = 21.772`) a média (`548,97`) superou a mediana (`535,25`) em `+13,72 pts` (`IQR = 185,90`, `D90-10 = 294,29`, `DP = 113,93`), enquanto em Redação (`N = 22.046`) média (`661,64`) e mediana (`660,00`) ficaram próximas (`IQR = 220,00`, `D90-10 = 420,00`, `DP = 151,10`). Todos os resumos regionais (`125` grupos) e nacionais passaram a ser calculados diretamente sobre os participantes individuais. Construímos histogramas pela regra de **Freedman-Diaconis** nas provas objetivas e faixas exatas de **20 pontos** em Redação, com testes exploratórios de **Shapiro-Wilk** (subamostras de até `5.000` notas; SP Matemática 2024: `W = 0,9609`, `p < 0,001`) e gráficos **Q-Q**.
- **Mapeamento espacial, trajetórias e síntese inicial:** Elaboramos mapas coropléticos por UF (`malha_ufs_plotly.geojson`), evolução temporal (`2020–2024`), rankings relativos (`0` a `100` com posto médio, sem desempate alfabético), mapas de calor regionais — nos quais, em 2024, o **Sudeste** ficou em 1º em Linguagens (`542,00`), Humanas (`529,30`), Matemática (`527,70`) e empatado na liderança em Redação (`660,00`), o **Sul** liderou em Natureza (`503,90`) e o **Norte** ocupou o 5º lugar em todas as áreas —, proporção acima de referenciais nacionais (`P50`, `P75`, `P90`) e associação entre volume elegível (escala log) e mediana estadual (Matemática 2024: Spearman `ρ = +0,41`). Ao final da etapa, foram consolidadas as tabelas-base estadual (`675 × 22`) e regional (`125 × 14`).


## 08/10

### Expectativas iniciais
Iniciamos o desenvolvimento da **Etapa 2**, voltada a investigar quem faz o ENEM em cada recorte territorial, auditar a cobertura dos microdados ao longo dos cinco anos e decompor as mudanças observadas nas distribuições de notas antes de cruzar os dados com fontes externas.

### Desenvolvimento
- **Formalização das quatro populações analíticas:** Para evitar mistura de denominadores, separamos explicitamente todas as análises em quatro universos: (1) *Nacional abrangente* (todas as notas válidas); (2) *Territorial com UF escolar* (27 UFs); (3) *Individual conjunta* (participantes com UF escolar e notas válidas simultâneas nas 4 provas objetivas — `374.809` inscrições na amostra de 10%, com erro absoluto mediano de composição `rede × localização` entre `0,14` e `0,19 p.p.`); e (4) *Rede estadual com UF escolar* (`TP_DEPENDENCIA_ADM_ESC = 2`).
- **Auditoria de cobertura e quebra estrutural de 2024 (LGPD):** Identificamos uma alteração metodológica decisiva na série oficial. Entre **2020 e 2023**, `SG_UF_ESC` era autodeclarada, cobria **100,0%** de concluintes declarados no recorte territorial (frente a `13,4%` a `16,8%` entre quem não informava UF em Matemática) e mantinha vínculo individual com o questionário socioeconômico (cobertura em Matemática variando de `20,8%` em 2020 a `29,5%` em 2022 e `26,9%` em 2023). Em **2024**, com a adequação à LGPD, o INEP separou `RESULTADOS_2024.csv` e `PARTICIPANTES_2024.csv` sem chave individual — inviabilizando cruzar renda (`Q006`), escolaridade dos pais (`Q001/Q002`) e situação escolar às notas — e passou a imputar UF e escola via **Censo Escolar 2024** (priorizando a rede pública e mascarando escolas com menos de 10 participantes). Como resultado, a cobertura em Matemática saltou de **`26,9%`** (2023) para **`39,9%`** (2024), a participação da rede estadual subiu de **`63,4%`** (`459.355` notas) para **`73,7%`** (`882.396` notas), e a diferença de médias (com UF − sem UF) inverteu de **`+17,9 pts`** para **`−10,76 pts`**.
- **Distribuições, redes escolares e Decomposição de Kitagawa (1955):** Avaliamos sensibilidade por KDE, ECDF, caudas (`P20`/`P80`) e diferenças entre as quatro redes (`Estadual`, `Municipal`, `Federal`, `Privada`) e localização (`Urbana` vs. `Rural`, como no CE estadual em Matemática 2024: `468,6` urbana vs. `450,4` rural). Na passagem `2023 → 2024`, **19 das 25** combinações `região × área` recuaram, com maiores quedas em Matemática no **Sudeste (`-55,2 pts`)** e **Sul (`-52,5 pts`)**. Aplicando a **decomposição simétrica de Kitagawa** em Matemática (`2023 → 2024`, sobre `153` grupos comuns `UF × rede × localização` com `N ≥ 30`), constatamos que a queda total da média (**`-26,52 pts`**, de `547,03` para `520,51`) decompôs-se em **`-12,77 pts`** de efeito desempenho interno e **`-13,75 pts`** de efeito composição — evidenciando que mais da metade da queda aparente decorreu da mudança de composição em 2024.


## 15/10

### Expectativas iniciais
Com a quebra estrutural de 2024 diagnosticada, avançamos na análise individual do período homogêneo (`2020–2023`) para quantificar o gradiente socioeconômico de renda familiar, os perfis relativos entre áreas do conhecimento e o comportamento da Teoria de Resposta ao Item (TRI).

### Desenvolvimento
- **Gradiente socioeconômico de renda familiar (`2020–2023`):** Sobre a base individual auditada com renda válida (**`254.976` inscrições**, excluídos `490` casos sem renda em 2020 e os `119.343` de 2024 sem vínculo LGPD), observamos um gradiente acentuado: em **Matemática**, a mediana do percentil saltou de **`33,37`** (*Até 1,5 SM*) para **`75,9`** (*Mais de 4 SM*), uma diferença de **`+42,5 pontos percentis`** (padrão semelhante em Linguagens `33,42 → 73,45`, Humanas `34,21 → 74,13` e Natureza `34,94 → 74,59`).
- **Cruzamento Rede × Renda:** Mesmo dentro da mesma faixa de renda, as disparidades entre redes escolares permaneceram elevadas em Matemática — na faixa de até 1,5 SM: Estadual (`30,67`), Municipal (`29,71`), Privada (`53,82`) e Federal (`56,72`); na faixa de 1,5 a 4 SM: Estadual (`46,34`), Municipal (`52,25`), Privada (`65,43`) e Federal (`70,90`). Também registramos o protocolo futuro para incorporar escolaridade dos pais (`Q001` e `Q002`) via microdados brutos de 2020–2023.
- **Perfis individuais relativos entre pares de áreas:** Comparamos o desempenho intrapessoal entre `MT/CN` e `LC/CH`. Na rede estadual em 2023 (`45.867` participantes), `54,6%` situaram-se em *Baixo nos dois*, `24,6%` em *Alto nos dois*, `9,0%` em *Alto MT/CN* e `11,8%` em *Alto LC/CH*. A parcela *Alto nos dois* cresceu fortemente com a renda: `16,91%` (≤ 1,5 SM) → `33,75%` (1,5–4 SM) → `45,64%` (> 4 SM).
- **Contexto histórico e diagnóstico TRI (`2023–2024`):** Documentamos marcos contextuais do período (suspensão de aulas presenciais em `2020–2021`, criação do Programa Escola em Tempo Integral em `31/07/2023` e apoio de transporte no Ceará em `31/10/2024`), registrando explicitamente que os dados não permitem atribuir causalmente a queda de 2024 a um "lag da pandemia". No diagnóstico de acertos vs. notas (TRI, universo nacional), evidenciamos grande dispersão para o mesmo número de acertos: com exatamente **20 acertos em Matemática**, a média foi **`644,5`** em 2023 (`76.687` participantes, amplitude `293,6 pts`: `408,0` a `701,6`) e **`667,2`** em 2024 (`53.653` participantes, amplitude `248,4 pts`: `460,5` a `708,9`).


## 29/10

### Expectativas iniciais
Concretizamos a proposta desenhada anteriormente de integrar os microdados do ENEM com o Censo Escolar e demais bases contextuais oficiais, avaliando tanto a desigualdade interna das notas em cada UF quanto a robustez estatística das associações entre contexto e desempenho.

### Desenvolvimento
- **Desigualdade interna das notas por UF (`IQR` e `D90-10`):** Calculamos a dispersão média entre as 27 UFs (`2020–2024`), com maiores amplitudes em **Redação** (`Mediana 635,41`, `IQR 249,04`, `D90-10 453,4`) e **Matemática** (`512,50`, `IQR 166,50`, `D90-10 287,4`), seguidas por **Humanas** (`512,35`, `IQR 122,53`, `D90-10 222,7`), **Natureza** (`483,16`, `IQR 109,15`, `D90-10 193,7`) e **Linguagens** (`515,04`, `IQR 98,78`, `D90-10 187,4`). A correlação entre nível mediano e IQR médio nas 27 UFs foi `Spearman ρ = 0,339` (`p = 0,083`).
- **Integração auditada de fontes externas:** Realizamos a junção `muitos-para-um` em painel balanceado (`675 linhas × 58 colunas`, zero ausentes nos indicadores auditados) unindo **ENEM (INEP)**, **Censo Escolar (INEP)**, **PNAD Contínua (IBGE 7531, deflacionada pelo IPCA 1737 para R$ de 2024 e base 2020)** e **Indicadores Educacionais do INEP**, com exclusão documentada do FUNDEB de dezembro por incompatibilidade temporal/orçamentária. Exportamos as bases `base_territorial_2020_2024.csv` (todas as redes) e `base_rede_estadual_2020_2024.csv` (rede estadual, `N mín. = 816`).
- **Contrastes estaduais e estabilidade das associações:** Na rede estadual em 2024, evidenciamos fortes disparidades de infraestrutura e oferta: internet para alunos (`PA 3,06%` vs. `ES 97,59%`), laboratório de ciências (`RR 19,14%` vs. `CE 88,20%`) e tempo integral (`RR 3,97%` vs. `PE 71,23%`), além de alta colinearidade entre tempo integral e horas-aula (`Spearman +0,82`). Testamos a estabilidade das associações por múltiplos métodos: Pearson, Spearman com *leave-one-UF-out* (ex.: Matemática × Renda 2024 com `ρ ∈ [0,73; 0,82]`), Correlação de Distâncias (`R_n`), `999` permutações intrarregionais com correção FDR (Benjamini-Yekutieli), correlação parcial nos postos e primeiras diferenças anuais.


## 05/11 - Apresentação da 2ª etapa

Nesta aula foi apresentada a **Etapa 2** completa, integrando a auditoria de cobertura, o perfil socioeconômico, a base externa auditada, o ranking multidimensional consolidado e a definição do nível de granularidade para a modelagem final.

### Desenvolvimento e resultados apresentados
- **Ranking multidimensional (`2020–2024`) — Geral vs. Rede Estadual:** Consolidamos o índice de desempenho relativo (`0` a `100`) sobre as `25` combinações (`5 áreas × 5 anos`). No ranking geral (todas as redes), lideraram **MG** (`95,15`), **SP** (`88,23`), **RJ** (`85,92`), **SC** (`85,85`) e **RS** (`81,15`), enquanto **CE** (`14,31`), **MA** (`7,77`) e **AM** (`4,23`) ficaram nas últimas posições. Na rede estadual, **RS** assumiu o 1º lugar (`89,92`), seguido por **SP** (`88,92`), **SC** (`88,77`) e **MG** (`85,38`). A concordância entre os dois rankings foi de `Spearman ρ = 0,8988` (`Kendall τ_b = 0,7190`, `MAE = 2,78 posições`).
- **Sensibilidade e síntese regional:** A análise de sensibilidade em `13` cenários confirmou elevada robustez frente ao escore padronizado robusto `Z*` (`ρ = 0,9980`), remoção de áreas (`ρ ∈ [0,983; 0,999]`) e remoção de anos (`ρ ∈ [0,992; 0,998]`). Na síntese regional calculada diretamente sobre participantes, a ordenação foi: **Sudeste** (`97,00`, mediana média `563,14`), **Sul** (`70,00`, `553,90`), **Centro-Oeste** (`51,50`, `538,68`), **Nordeste** (`31,50`, `518,98`) e **Norte** (`0,00`, `504,65`).
- **Auditoria de granularidade e transição para a Etapa 3:** Apresentamos uma matriz programática da disponibilidade oficial de 11 variáveis entre 2020 e 2024 nos níveis estadual, municipal e escolar, justificando tecnicamente a condução da Etapa 3 em painel balanceado de **27 UFs** (registrando recortes municipais/escolares e `Q001/Q002` como agenda futura).


## 12/11

### Expectativas iniciais
Iniciamos a **Etapa 3**, dedicada à modelagem multivariada das desigualdades educacionais brasileiras a partir do painel integrado auditado na etapa anterior.

### Desenvolvimento
- **Definição do escopo da modelagem:** Estabelecemos a **rede estadual** (`base_estadual`, `675` linhas = `135` UF-anos por área, zero duplicatas e zero ausentes) como foco principal, mantendo todas as redes (`base_integrada`) como universo complementar, e a **`MEDIANA`** como variável-alvo modelada separadamente em cada uma das 5 áreas do conhecimento.
- **Seleção de atributos e diagnóstico multivariado:** Selecionamos **6 preditores estruturais** organizados em 3 blocos (com auditoria explícita de variáveis de sensibilidade e excluídas):
  - *Socioeconômico:* renda domiciliar per capita (R$ de 2024 pelo IPCA; média `1.592,60`, `VIF = 1,65`, `91,7%` de variância entre-UF).
  - *Educacional:* matrículas em tempo integral (`18,21%`, `VIF = 1,37`, `88,7%` entre-UF), docentes com formação adequada (`67,95%`, `VIF = 1,38`, `84,8%` entre-UF) e taxa de abandono no EM (`4,63%`, `VIF = 1,17`, `39,0%` entre-UF / `61,0%` intra-UF).
  - *Infraestrutura:* escolas com internet para alunos (`66,82%`, `VIF = 1,61`, `79,1%` entre-UF) e escolas com laboratório de ciências (`41,70%`, `VIF = 1,56`, `91,7%` entre-UF).
- **Estrutura de variância e colinearidade:** O diagnóstico confirmou baixa multicolinearidade (`VIF < 2` para todos os 6 preditores) e mostrou que, com exceção do abandono escolar, entre **79% e 92%** da variância dos indicadores concentra-se nas diferenças estruturais entre estados.


## 19/11

### Expectativas iniciais
Com os preditores validados, estruturamos o protocolo de validação fora da amostra sem vazamento de dados (*zero leakage*) para testar o poder preditivo dos blocos de variáveis (`M0` a `M5`) e comparar diferentes famílias de algoritmos por área do conhecimento.

### Desenvolvimento
- **Protocolo Leave-One-Group-Out (LOGO) por UF:** Implementamos validação cruzada **LOGO** por `UF_ESCOLA` (27 dobras), garantindo que padronização (`StandardScaler`), dummies de edição (`ANO`) e seleção interna de hiperparâmetros (`GroupKFold`) ocorressem estritamente dentro de cada dobra de treino.
- **Experimento progressivo `M0` a `M5` (Regressão Ridge, `R²` e `MAE` fora da amostra):** O modelo completo regularizado (`M5 Ridge`) superou o baseline temporal (`M0`) em todas as cinco áreas, atingindo `R²` de `0,675` em Linguagens (`MAE = 10,00 pts`), `0,556` em Ciências Humanas (`11,78`), `0,490` em Ciências da Natureza (`7,94`), `0,373` em Matemática (`15,38`) e `0,661` em Redação (`12,50`). Nas quatro provas objetivas, o modelo apenas socioeconômico (`M1`, já alcançando `R²` entre `0,439` e `0,735`) superou o modelo completo (`M5`): **Linguagens** (`M1 = 0,735` vs. `M5 = 0,675`), **Ciências Humanas** (`0,636` vs. `0,556`), **Ciências da Natureza** (`0,547` vs. `0,490`) e **Matemática** (`0,439` vs. `0,373`). Em **Redação**, o padrão se inverteu: o bloco educacional liderou entre os blocos isolados (`M2 = 0,663`, frente a `M1 = 0,591`), e a combinação **Socioeconômico + Educacional** atingiu o melhor resultado da área (`R² = 0,682`, `MAE = 12,05 pts`).
- **Comparação de algoritmos em `M5` (`OLS`, `Ridge`, `ElasticNet`, `Random Forest`):** Sob o mesmo protocolo LOGO, o **Random Forest** superou os modelos lineares em **Ciências Humanas** (`R² = 0,662`), **Ciências da Natureza** (`0,569`) e **Matemática** (`0,499`), empatando virtualmente em **Linguagens** (`0,665` contra `0,675–0,676`), sugerindo não linearidades moderadas nas provas objetivas, mas com menor interpretabilidade e maior risco de sobreajuste na amostra pequena (`135 UF×ano`). Em **Redação**, os modelos lineares (`OLS` e `Ridge = 0,661`) superaram a Floresta Aleatória com folga (`0,457`). Como ilustração de predição real fora da amostra (M5 OLS em Matemática, SP 2024, treinado nas outras 26 UFs), a mediana observada foi `491,10` frente à estimada de `487,64` (resíduo `+3,46 pts`).


## 26/11

### Expectativas iniciais
Para aprofundar a interpretação dos modelos, avançamos na quantificação da contribuição incremental de cada bloco de variáveis, na comparação entre regressão agrupada e efeitos fixos em painel, e no mapeamento dos resíduos fora da amostra por UF.

### Desenvolvimento
- **Contribuição incremental e coeficientes padronizados:** Aplicando bootstrap clusterizado por UF (`B = 1.000`) na comparação de `M5` contra os modelos reduzidos (Ridge), confirmamos que o bloco **Socioeconômico** concentra os maiores ganhos fora da amostra nas quatro objetivas (`M5` vs. `M4` sem renda): Linguagens (`ΔR² +0,383`, redução de `MAE +35,5%`), Humanas (`+0,328`, `+28,5%`), Natureza (`+0,326`, `+25,4%`) e Matemática (`+0,223`, `+18,8%`). Em contrapartida, adicionar os blocos educacional ou de infraestrutura sobre a renda nas provas objetivas gerou ganhos OOS nulos ou negativos (penalização por variância amostral com `N = 27` UFs e colinearidade parcial). Em **Redação**, o bloco educacional — puxado pelo tempo integral — entregou ganho líquido positivo sobre `Socio+Infra` (`ΔR² = +0,070`). Nos coeficientes padronizados de `M5` (pontos por `+1 DP`), a **renda per capita** dominou nas objetivas (Linguagens `+16,12`, Matemática `+15,57`, Humanas `+15,12`, Natureza `+8,93`), o **tempo integral** liderou em **Redação** (`+8,85` frente a `+4,46` da renda), a **internet para alunos** manteve sinal positivo em todas as áreas (`+5,60` em Matemática) e a **taxa de abandono** tendeu a associar-se negativamente ao desempenho.
- **Painel Pooled vs. Efeitos Fixos Bidirecionais (TWFE):** Enquanto o modelo empilhado (*Pooled*) explicou entre `65,8%` (Matemática) e `81,6%` (Linguagens) da variância total — com renda significativa a `p < 0,001` nas quatro objetivas e tempo integral significativo a `p < 0,001` em Redação — e `R² Total TWFE` situou-se entre `0,901` e `0,979`, o **`R² Within (TWFE)` caiu para `0,039` a `0,093`**, sem nenhum coeficiente significativo a 5%. Esse contraste confirmou o principal achado estrutural da etapa: na janela de cinco anos (`2020–2024`), a associação dos seis indicadores com o desempenho estadual no ENEM ocorre primordialmente **entre estados**, e não por choques anuais de curto prazo dentro da mesma UF.
- **Análise de resíduos fora da amostra (`e = y − ŷ`, M5 Ridge, média das 5 áreas):** Identificamos os maiores resíduos positivos persistentes em **MG** (`+21,26 pts`, persistência `96%`), **PE** (`+20,16`, `96%`), **ES** (`+14,59`, `100%`), **SC** (`+13,42`, `100%`) e **SP** (`+12,49`, `92%`, recuando para `+1,88` em 2024), com destaque para desempenhos acima do previsto em redes estaduais específicas do Nordeste em Redação; e os maiores resíduos negativos em **DF** (`-29,43`, `92%`), **TO** (`-15,51`, `100%`), **CE** (`-13,98`, `92%`, passando a `+0,43` em 2024), **AL** (`-13,52`, `96%`) e **PI** (`-12,15`, `88%`), sinalizando subdesempenhos relativos inclusive em estados de renda mais alta com maior desigualdade interna. Registramos expressamente que os resíduos misturam fatores institucionais/pedagógicos não capturados pelos seis agregados com seletividade e composição, não configurando medida causal de "eficiência" das redes.


## 03/12

### Expectativas iniciais
Na última etapa analítica antes do fechamento, investigamos se os estados brasileiros se organizam em perfis territoriais coerentes a partir exclusivamente de suas condições socioeconômicas, educacionais e de infraestrutura (sem circularidade com o ENEM), caracterizamos esses perfis pós-hoc frente às notas e submetemos os modelos a testes rigorosos de sensibilidade.

### Desenvolvimento
- **Regra anti-circularidade e redução dimensional (PCA):** Construímos os agrupamentos das `27 UFs` usando **exclusivamente** as médias `2020–2024` dos 6 preditores contextuais, sem incluir nenhuma nota, mediana, ranking ou resíduo do ENEM (estabilidade `2020–2024` vs. `2020–2023` com `r` de `0,985` a `0,999`). Na **PCA**, `PC1` explicou **39,1%** da variância (autovalor `2,44`: internet `+0,523`, lab. ciências `+0,518`, formação docente `+0,442`, renda `+0,438`, abandono `-0,268`) e `PC2` explicou **24,9%** (autovalor `1,55`, **64,0%** acumulada: tempo integral `+0,725` e menor abandono `-0,464` contrapostos à renda `-0,389`, refletindo a expansão nordestina do tempo integral).
- **Seleção de `K`, sensibilidade e agrupamento por consenso:** Comparando `K ∈ {2, 3, 4, 5}` via Ward e K-Means, os métodos convergiram para **`K = 3`**, maximizando a Silhueta (`0,237` em Ward e `0,234` em K-Means) e Calinski-Harabasz (`8,91`), produzindo grupos balanceados (`6`, `8` e `13` UFs no Ward), alta concordância entre algoritmos (`ARI = 0,760`) e alta estabilidade temporal (`ARI = 0,875`), com corte no dendrograma Ward em distância `≈ 6,57`. Na sensibilidade à remoção de extremos (Ward, `K = 3`), retirar `PE`, `CE` ou `RS` manteve partição idêntica (`ARI = 1,000`), enquanto retirar `DF` (`ARI = 0,511`) ou `AC` (`ARI = 0,536`) deslocou fronteiras intermediárias. No **agrupamento por consenso** (Monti et al., 2003, `B = 200` subamostragens de 80% = 22 UFs, `seed = 42`, mínimo de `113` co-amostragens por par), o **consenso intra-cluster atingiu `0,763`** frente a **`0,191` inter-cluster**; contudo, a silhueta moderada e **`PAC(0,1; 0,9) = 0,672`** confirmaram que as 27 UFs formam um **gradiente socioeducacional contínuo em torno de três polos**, e não clusters isolados.
- **Comparação entre blocos contextuais no agrupamento (Experimentos A, B e C):** Agrupar apenas por **renda (B)** isolou o DF em grupo unitário e praticamente não separou Redação (`η² = 0,033`). Agrupar apenas por **educação e infraestrutura (A)** reduziu a separação nas objetivas (`η²` médio nas 5 áreas de `0,298`). Já o **esquema integrado balanceado (C, peso 1/3 por bloco)** produziu os grupos mais equilibrados (`8`, `9` e `10` UFs), a maior estabilidade (`0,802`) e separação pós-hoc consistente tanto nas objetivas (`η²` de `0,584` a `0,624`) quanto em Redação (`0,373`, com `η²` geral de `0,592`).
- **Caracterização pós-hoc das notas nos perfis contextuais (Ward `K = 3`):** Cruzando descritivamente os grupos congelados com as notas do ENEM, o **Perfil 1** (`13` UFs com maior renda e infraestrutura consolidada) liderou nas quatro provas objetivas (média de **`512,7 pts`** nas cinco áreas; `586,8 pts` em Redação), enquanto o **Perfil 2** (`6` UFs do Nordeste — `AL, CE, PB, PE, PI, SE` — com menor renda média, `40,6%` de tempo integral e `79,1%` de internet) alcançou a **maior média pós-hoc em Redação (`595,3 pts`, contra `586,8` no Perfil 1 e `576,5` no Perfil 3)**.
- **Análise de sensibilidade (`M5 Ridge` — quebra de 2024, LORO e Todas as redes):**
  - *Quebra de 2024:* treinar em `2020–2024` e avaliar no recorte comum `2020–2023` (`R² ∈ [0,342; 0,670]`) acompanhou ou superou o treino restrito a `2020–2023` (`0,277–0,645`), demonstrando que a inclusão de 2024 não degrada o ajuste estrutural.
  - *Generalização regional (`Leave-One-Region-Out` — LORO):* retirar macrorregiões inteiras do treino reduziu o desempenho em todas as áreas (chegando a `R² = -0,099` em Matemática), evidenciando os limites de extrapolação para regiões não observadas.
  - *Universo complementar (Todas as redes):* preservou o padrão nas objetivas (`R² = 0,442` em Matemática), mas reduziu o poder explicativo em Redação (`0,435`), reforçando o papel específico da rede estadual nessa prova.


## 10/12 - Apresentação da 3ª etapa

Consolidação final do notebook `ENEM_2020_2024_Etapa3.ipynb` e apresentação da **Etapa 3**, encerrando o ciclo do projeto com a resposta objetiva às **12 questões científicas norteadoras**, o arquivamento dos artefatos exportados em `dados/` e `resultados_etapa3/` e o quadro-síntese final de evidências e limitações:

### Síntese final das perguntas científicas, evidências empíricas e limitações

| Pergunta científica | Evidência encontrada | Limitação |
| :--- | :--- | :--- |
| **1. Poder preditivo OOS do modelo completo (`M5 Ridge`)** | Supera `M0` nas 5 áreas (LOGO por UF): `R²` de `0,373` (MT) a `0,675` (LC) e `0,661` (RED); `MAE` de `7,94` (CN) a `15,38` (MT). | Painel agregado em 27 UFs; não estima notas individuais nem capta dispersão intraestadual. |
| **2. Peso do bloco socioeconômico (renda per capita)** | Concentra o ganho OOS nas 4 objetivas (`M5` vs. `M4`: `ΔR²` entre `+0,223` e `+0,383`; `M1` já alcança `0,439–0,735`). | Renda estadual (PNAD) é média territorial e não mede a renda familiar dos participantes do ENEM. |
| **3. Contribuição incremental de educação e infraestrutura** | Ganho OOS nulo/negativo sobre renda nas objetivas; em Redação, bloco educacional agrega `ΔR² = +0,070` (`Socio+Educ` `R² = 0,682`, `MAE = 12,05`). | Colinearidade parcial e `N = 27` UFs aumentam variância OOS; indicadores medem oferta, não qualidade pedagógica. |
| **4. Modelos lineares vs. Random Forest (`M5`)** | Random Forest supera lineares em CH (`0,662`), CN (`0,569`) e MT (`0,499`), empata em LC (`0,665`) e cai em RED (`0,457` vs. `0,661`). | Amostra pequena (`135 UF×ano`) eleva risco de sobreajuste e reduz interpretabilidade de árvores. |
| **5. Associação estrutural entre-UFs vs. intra-UF (`TWFE`)** | `R²` pooled entre `0,658` e `0,816` (renda `p < 0,001` nas objetivas; integral `p < 0,001` em RED), mas `R² within` cai para `0,039–0,093` (sem `p < 0,05`). | Janela curta de 5 anos (com pandemia e quebra de 2024) oferece baixa variância temporal dentro das UFs. |
| **6. Direção dos coeficientes padronizados (`M5`)** | Renda domina positivamente nas 4 objetivas; tempo integral lidera em Redação; abandono tende a sinal negativo. | Coeficientes refletem associações condicionais observacionais, sem identificação causal. |
| **7. Resíduos fora da amostra (desempenho além do contexto)** | Estados específicos superam consistentemente o esperado em Redação, enquanto outros ficam abaixo do previsto pela renda. | Resíduos misturam práticas de gestão/currículo com fatores não observados e seletividade de inscrição. |
| **8. Estrutura latente contextual (`PCA` sem ENEM)** | `PC1` (`39,1%`) reúne internet, laboratório, formação docente e renda; `PC2` (`24,9%`; acum. `64,0%`) destaca tempo integral e menor abandono. | Média `2020–2024` resume o perfil estrutural, mas suaviza trajetórias de expansão recentes. |
| **9. Tipologia territorial e estabilidade por consenso** | `K = 3` maximiza Silhueta (Ward `0,237`; K-Means `0,234`; `ARI = 0,760`), com consenso intra `0,763` vs. inter `0,191` (`B = 200`). | Silhueta moderada e `PAC = 0,672` mostram gradiente contínuo entre UFs, não clusters isolados. |
| **10. Blocos A (Edu+Infra), B (Renda) e C (Integrado)** | B isola DF e falha em RED (`η² = 0,033`); A reduz objetivas (`η² = 0,298`); C (`1/3` por bloco) equilibra tamanhos (`8, 9, 10`), estabilidade (`0,802`) e `η² = 0,592`. | `η²` pós-hoc é puramente descritivo da separação das notas entre grupos e não prova causalidade. |
| **11. Desempenho pós-hoc no ENEM por perfil contextual** | Perfil 1 (`13` UFs) lidera nas 4 objetivas (média `512,7`), mas Perfil 2 (`6` UFs do NE com `40,6%` integral) lidera em Redação (`595,3`). | Média/mediana de medianas estaduais dá peso igual a cada UF (não ponderada pelo número de estudantes). |
| **12. Sensibilidade (`2020–2023`, `LORO` e Todas as redes)** | `2020–2024` acompanha/supera `2020–2023` no recorte comum; `LORO` degrada (MT `-0,099`); Todas as redes reduz `R²` em RED (`0,435`). | Quebra metodológica de identificação escolar em 2024 e heterogeneidade entre redes impedem extrapolação irrestrita. |
