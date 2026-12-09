# Histórico do projeto ENEM 2020 a 2024

**Registro do desenvolvimento das Etapas 1, 2 e 3**

Este documento reúne as decisões, revisões metodológicas, análises exploratórias, integrações de bases, modelagens multivariadas, testes de robustez e agrupamentos territoriais realizados ao longo do projeto, cobrindo o ENEM de 2020 a 2024.

> **Estado atual:** Etapas 1, 2 e 3 concluídas — análises exploratórias, integração auditada de bases externas, modelagem multivariada fora da amostra, análise em painel, estudo de resíduos, agrupamentos territoriais sem circularidade, análises de sensibilidade e síntese científica final concluídos.

## Navegação

- [Registro do desenvolvimento das Etapas 1 e 2](#registro-do-desenvolvimento-das-etapas-1-e-2)
- [Desenvolvimento da Etapa 2](#desenvolvimento-da-etapa-2)
- [Integração das bases na Etapa 2](#integração-das-bases-na-etapa-2)
- [Fechamento da Etapa 2: desigualdade interna, rankings e granularidade](#fechamento-da-etapa-2-desigualdade-interna-rankings-e-granularidade)
- [Desenvolvimento da Etapa 3: modelagem multivariada e agrupamentos](#desenvolvimento-da-etapa-3-modelagem-multivariada-e-agrupamentos)
- [Síntese científica final e conclusões](#síntese-científica-final-e-conclusões)
- [Onde chegamos ao final do projeto](#onde-chegamos-ao-final-do-projeto)

---

## Registro do desenvolvimento das Etapas 1 e 2

### Como surgiu a ideia

Nosso trabalho começou com uma pergunta: quais características socioeconômicas e educacionais estão relacionadas ao desempenho dos participantes do ENEM?

Queríamos investigar por que existem diferenças nas notas entre estados e regiões do Brasil e se informações como renda, infraestrutura escolar, formação dos professores e localização das escolas poderiam ajudar a entender essas diferenças.

No início, tínhamos várias ideias, mas ainda não sabíamos quais seriam possíveis de investigar com os dados disponíveis. Por isso, decidimos começar pelos microdados do ENEM, conhecer melhor as notas e observar os padrões antes de procurar explicações.

O projeto foi dividido em três etapas. Na primeira, trabalhamos com a preparação dos dados, amostragem e análises descritivas. Na segunda, ampliamos as análises, estudamos melhor quem estava representado nos dados e integramos informações de outras fontes. Na terceira, avançamos para a modelagem multivariada, a validação fora da amostra, a análise em painel, o estudo de resíduos, os agrupamentos territoriais sem circularidade e os testes de sensibilidade.

Ao longo do trabalho, algumas escolhas foram modificadas. Também surgiram perguntas que não estavam previstas inicialmente, principalmente depois das discussões com o professor e da observação dos primeiros resultados.

## 6 de agosto. Primeiras discussões

Na primeira reunião, pensamos em utilizar os dados do ENEM para investigar diferenças de desempenho entre regiões brasileiras.

Levantamos algumas hipóteses sobre possíveis relações entre as notas e a renda dos participantes, as condições socioeconômicas, a infraestrutura das escolas, a formação dos professores, o porte das instituições e a localização urbana ou rural.

Uma questão que também nos interessava era identificar resultados que fugissem do esperado. Por exemplo, seria interessante encontrar escolas em regiões de menor nível socioeconômico que apresentassem notas elevadas e investigar o que poderia diferenciá-las das demais.

O professor sugeriu que começássemos pela estratificação e pela observação dos padrões presentes nos dados. Também levantou questões sobre quem participa do ENEM e quais são os objetivos dos inscritos, como o ingresso no ensino superior ou a busca por outras formas de formação.

Discutimos ainda a possibilidade de encontrar agrupamentos de participantes ou regiões com características semelhantes.

Como fontes de dados, pensamos inicialmente nos microdados do ENEM, Censo Escolar, Censo Demográfico, ENEM por Escola e indicadores de desenvolvimento humano.

Naquele momento, essas bases eram possibilidades. Ainda não tínhamos realizado nenhuma integração.

## 13 de agosto. Definição do período e das primeiras análises

Na semana seguinte, começamos a definir como investigar o problema.

O professor orientou que observássemos primeiro onde estavam as maiores e menores notas, quais regiões concentravam mais participantes e se essas diferenças se repetiam ao longo dos anos.

Também discutimos o caso de São Paulo. Queríamos verificar se o estado concentrava mais participantes e se isso estava relacionado apenas ao tamanho da população.

Percebemos que olhar somente para números absolutos não seria suficiente para responder a essa pergunta, pois seria necessário considerar também alguma população de referência.

Chegamos a discutir a possibilidade de trabalhar apenas com São Paulo, mas decidimos manter uma análise nacional para comparar as diferentes regiões.

Definimos o período de 2020 a 2024, totalizando cinco edições do ENEM, com as 27 unidades federativas e as cinco áreas de conhecimento: Linguagens, Ciências Humanas, Ciências da Natureza, Matemática e Redação.

Também começamos a pensar em gráficos com filtros por ano, área e estado.

Na divisão inicial das tarefas, André ficou responsável pela amostragem e pelos boxplots, Camila pelos quartis e Vinicius pelos agrupamentos das notas. A tarefa de Guilherme ainda não estava definida naquele registro.

Nossa primeira preocupação era entender como as notas estavam distribuídas antes de investigar possíveis relações com outras características.

## 20 de agosto. Preparação dos microdados e amostragem

Os microdados do ENEM possuem milhões de registros. Como trabalharíamos com cinco anos, precisávamos organizar os arquivos e reduzir o volume utilizado nas análises.

Selecionamos inicialmente as colunas necessárias para identificar as notas, a presença nas provas, a situação da Redação, o ano e a UF.

Também organizamos a leitura dos arquivos em blocos de 250 mil linhas para facilitar o processamento.

### Critérios de seleção

Decidimos trabalhar com notas válidas dos participantes que compareceram à respectiva prova.

Para a Redação, também consideramos a situação de correção.

Essa escolha permitiu aproveitar as informações disponíveis em cada área, mesmo quando o participante não tinha comparecido a todas as provas.

Por exemplo, uma pessoa poderia possuir uma nota válida em Linguagens e não possuir uma nota de Matemática.

Por isso, a seleção foi feita separadamente por área.

### Construção da amostra

Adotamos uma amostragem estratificada para reduzir o volume de dados.

Na versão consolidada, os grupos utilizados no sorteio foram definidos por ano, UF da escola e área.

Dentro de cada combinação, selecionamos aproximadamente 10% dos registros elegíveis, sem reposição e com uma semente fixa para permitir a reprodução do procedimento.

No total, obtivemos 675 estratos e 1.910.983 registros de notas amostradas.

É importante destacar que essa quantidade corresponde a registros de notas, não necessariamente a participantes diferentes, pois uma mesma pessoa pode contribuir com notas em várias áreas.

Também guardamos as quantidades completas de elegíveis antes do sorteio, permitindo comparar a amostra com o universo de referência.

A escolha dos 10% foi feita principalmente para facilitar o processamento. Posteriormente, passamos a verificar se o sorteio preservava as características observáveis dos grupos.

## 27 de agosto. Análise das distribuições

Depois de construir a amostra, começamos a analisar as notas.

Inicialmente, utilizávamos bastante a média para representar os resultados de cada estado, mas percebemos que um único valor poderia esconder características importantes da distribuição.

Dois estados podem ter medianas semelhantes e, mesmo assim, apresentar diferenças na concentração das notas, nos valores extremos e na dispersão.

Por isso, incluímos histogramas, boxplots, quartis, percentis, desvio-padrão e assimetria.

O professor também questionou o comportamento das distribuições, principalmente quando os histogramas apresentavam mais de um pico.

### Escolha entre média e mediana

Nas primeiras versões do trabalho, utilizamos o teste de Shapiro-Wilk como um critério automático para escolher entre média e mediana.

Depois, revisamos esse procedimento.

O teste ajuda a avaliar a normalidade dos dados, mas não determina sozinho qual medida deve ser utilizada.

Decidimos adotar a mediana como medida principal para comparar os grupos, mantendo a média e outras estatísticas para complementar a análise.

A mediana foi escolhida por ser menos sensível a valores extremos. Entretanto, ela não descreve sozinha toda a distribuição.

Por isso, mantivemos os gráficos de distribuição e os diagnósticos de normalidade como análises complementares.

## 3 de setembro. Revisão da UF utilizada

Outra mudança importante aconteceu quando revisamos a informação territorial utilizada no projeto.

Nas primeiras versões, agrupávamos os participantes pela UF de realização da prova, utilizando `SG_UF_PROVA`.

Como nosso objetivo era investigar características educacionais e escolares, percebemos que seria mais adequado utilizar a UF da escola, representada por `SG_UF_ESC`.

Uma pessoa pode estudar em determinado estado e fazer o exame em outro. Por isso, a UF de realização da prova não necessariamente representa seu contexto escolar.

Refizemos a seleção territorial utilizando a UF da escola.

### Participantes sem UF escolar

Essa decisão trouxe uma limitação importante.

Nem todos os participantes possuem a UF da escola informada nos microdados.

Os registros sem essa informação não poderiam ser distribuídos corretamente entre os estados em uma análise territorial escolar.

Por isso, passaram a ficar fora desse recorte, embora continuassem sendo considerados nas análises nacionais de cobertura.

Também começamos a contabilizar quantos registros possuíam UF conhecida e quantos não possuíam.

Isso foi importante para deixar claro que nossas comparações por estado não representavam necessariamente todos os participantes do ENEM.

## 17 de setembro. Consolidação e apresentação da Etapa 1

Organizamos os gráficos de distribuição, mapas das medianas, evolução regional, rankings e comparações entre áreas, concluindo e apresentando a primeira etapa do projeto.

Também calculamos resumos por UF, região e Brasil.

Para obter a mediana regional, utilizamos as notas dos participantes das UFs pertencentes àquela região, em vez de calcular simplesmente a mediana das medianas estaduais.

Na auditoria entre a amostra de 10% e o universo completo, verificamos que o erro mediano da mediana foi de 0,00 ponto, com intervalo interquartil de -1,25 a +1,60 ponto. Mesmo com essa boa aderência, decidimos adotar uma postura conservadora: rankings e trajetórias territoriais passaram a usar exclusivamente os resumos completos, enquanto a amostra ficou dedicada a histogramas, densidades e quantis não pré-agregados.

Ao final dessa etapa, já conseguíamos observar onde estavam as maiores e menores medianas, como as notas se distribuíam e como variavam entre regiões e edições — por exemplo, em 2024, o Sudeste liderava em Linguagens, Ciências Humanas e Matemática (além de empatar na liderança em Redação), o Sul liderava em Ciências da Natureza e o Norte ocupava a quinta posição em todas as áreas.

Entretanto, ainda não havíamos integrado as bases externas previstas no trabalho.

---

# Desenvolvimento da Etapa 2

## Primeiras revisões. Quem realmente estamos analisando?

Na Etapa 2, iniciada em outubro, nosso foco passou a ser a interpretação visual, a integração das informações e a representatividade dos dados.

Antes de acrescentar novas bases, voltamos a algumas decisões da Etapa 1 e passamos a explicitar quatro populações analíticas distintas para não misturar denominadores: o conjunto nacional abrangente, o recorte territorial com UF escolar, a amostra individual conjunta das quatro provas objetivas e o recorte específico da rede estadual.

Uma das principais preocupações era verificar se os participantes com UF escolar conhecida possuíam características diferentes daqueles sem essa informação.

Para isso, utilizamos resumos completos das notas elegíveis e comparamos a cobertura, as médias e a composição dos grupos.

Em Matemática, observamos que a cobertura da UF escolar passou de 20,8% em 2020 para 39,9% em 2024.

Também encontramos diferenças nas médias entre participantes com e sem UF escolar.

Em 2020, o grupo com UF conhecida apresentava média aproximadamente 25,1 pontos maior. Em 2024, a diferença passou a ser de aproximadamente 10,8 pontos a menos.

Esse resultado mostrou que os grupos não deveriam ser tratados como equivalentes.

Além disso, a proporção de participantes com UF escolar informada mudou bastante entre as edições.

Assim, percebemos que precisávamos considerar a cobertura e a composição dos participantes antes de interpretar diferenças nas notas como mudanças gerais no desempenho do ENEM.

## Situação escolar dos participantes

Outra análise acrescentada foi a situação escolar declarada no momento da inscrição.

Passamos a distinguir participantes que já haviam concluído o Ensino Médio, aqueles que declaravam concluir naquele ano, os que concluiriam posteriormente e aqueles que estavam fora do Ensino Médio sem tê-lo concluído.

Isso nos ajudou a compreender melhor quem participava do exame.

No conjunto nacional de inscritos, a proporção que declarou concluir o Ensino Médio no ano passou de 24,1% em 2020 para 37,3% em 2024.

Também analisamos a situação escolar conforme a presença ou ausência da UF da escola.

Em Matemática, no ano de 2023, todos os registros elegíveis com UF escolar conhecida pertenciam a participantes que declaravam concluir o Ensino Médio naquele ano. Entre os registros sem UF, essa proporção foi de 16,8%.

Esse resultado ajudou a explicar por que a população utilizada nas análises territoriais possuía um perfil específico.

Também encontramos uma limitação estrutural nos dados de 2024. Nessa edição, em razão da adequação à LGPD, as informações de inscrição e de resultados foram disponibilizadas em arquivos separados, sem uma chave pública comum que permitisse relacionar diretamente situação escolar, renda e nota, enquanto UF e escola passaram a ser preenchidas via Censo Escolar 2024.

Por isso, mantivemos as análises nacionais de inscritos em 2024, mas não realizamos o mesmo cruzamento individual entre situação escolar, renda e desempenho para essa edição.

## Verificação da amostragem

Também voltamos à amostra da Etapa 1 para verificar se o sorteio preservava características dos participantes.

Reexecutamos a seleção a partir dos arquivos oficiais e conferimos as contagens, os estratos e os registros selecionados.

Além disso, comparamos a composição por rede de ensino e localização urbana ou rural entre a amostra e o conjunto completo de elegíveis.

Essas características não definiam os estratos do sorteio inicial, por isso era importante verificar como ficaram representadas.

A diferença absoluta mediana nas proporções de rede e localização ficou entre 0,14 e 0,19 ponto percentual, dependendo da edição.

Entretanto, encontramos diferenças maiores em alguns grupos pequenos, chegando a 6,40 pontos percentuais.

Isso mostrou que a amostra preservava relativamente bem a composição observável na maior parte dos recortes, mas que grupos menores exigiam cuidado.

Mantivemos as contagens e os denominadores nos gráficos para ajudar a interpretar os resultados.

## Aprofundamento das distribuições

Também ampliamos a análise dos histogramas.

Uma das perguntas era se determinadas distribuições apresentavam dois picos e se a mediana escondia grupos diferentes de participantes.

Passamos a comparar os histogramas com curvas suavizadas, alterando a largura das faixas e observando como os picos se comportavam.

Percebemos que a quantidade de picos identificados pode mudar conforme a suavização utilizada.

Por isso, não tratamos cada pico como um grupo real de estudantes.

Também acrescentamos gráficos de distribuição acumulada e comparações de percentis.

Essas visualizações permitiram comparar não apenas a posição central das notas, mas também as regiões inferiores e superiores das distribuições.

Um exemplo foi a comparação da Redação de 2023 entre Distrito Federal e Goiás.

Na amostra analisada, ambos apresentavam mediana de 660 pontos. Entretanto, o percentil 10 era de 480 no Distrito Federal e 400 em Goiás. Já o percentil 90 era de 900 no Distrito Federal e 920 em Goiás.

Isso mostrou que duas distribuições podem apresentar a mesma mediana e, mesmo assim, ter comportamentos diferentes nas extremidades.

Passamos também a utilizar os percentis 20 e 80 como referências para estudar a participação de notas nas partes inferior e superior das distribuições.

Esses limites foram utilizados para comparar os grupos, sem tratá-los como critérios oficiais de desempenho.

## Comparações entre estados, regiões e edições

Depois de aprofundar as distribuições, voltamos às diferenças territoriais e temporais.

Construímos visualizações para comparar medianas, quartis e percentis entre anos consecutivos.

Também utilizamos mapas de calor e gráficos com filtros por estado, região, área e período.

Uma das questões que mais chamou atenção foi a redução das notas em 2024.

Na comparação entre 2023 e 2024, encontramos queda na mediana em 19 das 25 combinações de região e área.

A maior redução observada nesse levantamento foi em Matemática no Sudeste, com aproximadamente 55,2 pontos.

Entretanto, a queda não teve a mesma intensidade em todas as regiões e áreas.

Também verificamos que ela não aparecia apenas na amostra de 10%, pois os resumos completos dos elegíveis apresentavam mudanças semelhantes.

A partir disso, começamos a investigar se parte dessas diferenças poderia estar associada à mudança na composição dos participantes.

## Comparações por rede e localização

Acrescentamos filtros para comparar resultados de diferentes redes de ensino e localizações urbanas ou rurais.

Queríamos verificar se as diferenças gerais entre estados permaneciam quando analisávamos grupos escolares mais próximos.

Uma das comparações envolveu o Ceará e estados do Sudeste, conforme uma questão levantada pelo professor.

Observamos que os resultados podiam mudar dependendo da área, da rede e da localização selecionadas.

Em Matemática de 2024, por exemplo, a amostra da rede estadual do Ceará apresentou mediana de 468,6 pontos entre participantes de localização urbana e 450,4 entre os de localização rural.

Entretanto, essas diferenças não demonstram que a localização seja a causa do desempenho, pois os grupos podem apresentar outras características diferentes.

Também discutimos a possibilidade de investigar a influência de cursinhos e escolas preparatórias.

Como os dados utilizados não identificavam essa informação de maneira comparável, não utilizamos a frequência em cursinhos como explicação para os resultados.

## Mudanças na composição dos participantes

Para investigar melhor as alterações nas notas entre edições, realizamos uma decomposição descritiva da média baseada no método simétrico de Kitagawa.

A ideia era verificar como a mudança na participação relativa dos grupos de UF, rede de ensino e localização se relacionava com a mudança observada nas notas — especialmente porque, em Matemática com UF escolar informada, a participação da rede estadual saltou de 63,4% em 2023 para 73,7% em 2024.

Na comparação de Matemática entre 2023 e 2024, considerando os 153 grupos comparáveis de UF, rede e localização com pelo menos 30 participantes, encontramos uma redução média total de aproximadamente 26,52 pontos (de 547,03 para 520,51).

Na decomposição simétrica, essa queda dividiu-se em aproximadamente -12,77 pontos associados ao desempenho interno dos grupos e -13,75 pontos associados à alteração na composição de redes e localizações.

Esse procedimento ajudou a perceber que mais da metade da mudança observada estava relacionada à composição da população analisada.

Entretanto, a análise é descritiva. Não conseguimos afirmar o que provocou essas mudanças nem separar todos os fatores que poderiam estar envolvidos.

## Perfis de desempenho nas diferentes áreas e gradiente de renda

Outra investigação que desenvolvemos foi comparar o desempenho da mesma pessoa nas quatro provas objetivas.

Queríamos saber se participantes que apresentavam boas posições relativas em Matemática e Ciências da Natureza também apresentavam resultados semelhantes em Linguagens e Ciências Humanas.

Para isso, construímos uma amostra conjunta, diferente dos sorteios independentes realizados na Etapa 1.

Essa amostra reuniu 374.809 inscrições com quatro notas objetivas válidas e UF escolar conhecida, distribuídas entre as cinco edições.

Primeiro, calculamos a posição percentual dos participantes em cada prova, considerando a distribuição nacional de referência da respectiva edição.

Depois, comparamos a média das posições em Matemática e Ciências da Natureza com a média das posições em Linguagens e Ciências Humanas.

Inicialmente, a análise separava os participantes entre aqueles com maior posição relativa em Exatas, aqueles com maior posição em Linguagens e Humanas e aqueles com posições próximas nos dois conjuntos.

Entretanto, percebemos uma limitação nessa classificação.

Uma pessoa poderia ter posições próximas porque apresentava desempenho relativamente alto nos dois conjuntos ou porque apresentava desempenho baixo em ambos.

Por isso, acrescentamos uma análise complementar com quatro perfis:

1. Alto nos dois conjuntos de áreas.
2. Baixo nos dois conjuntos.
3. Alto em Matemática e Natureza e baixo em Linguagens e Humanas.
4. Alto em Linguagens e Humanas e baixo em Matemática e Natureza.

Também criamos uma classificação alternativa com uma faixa intermediária, utilizando limites de 40 e 60 pontos percentuais para verificar se as proporções mudavam conforme o critério adotado.

Na amostra conjunta da rede estadual de 2023, com 45.867 participantes e utilizando o corte 50, encontramos:

- 24,6% com posição relativamente alta nos dois conjuntos.
- 54,6% com posição relativamente baixa nos dois.
- 9,0% com posição alta em Matemática e Natureza.
- 11,8% com posição alta em Linguagens e Humanas.

Também investigamos como esses perfis estavam distribuídos entre UFs e regiões.

Entre as UFs com pelo menos 30 participantes na comparação, a proporção classificada como alta nos dois conjuntos variou de 12,4% no Piauí a 35,5% no Rio Grande do Sul.

Para o período homogêneo de 2020 a 2023, em que era possível vincular a renda familiar declarada às notas (254.976 inscrições com renda válida), observamos um gradiente socioeconômico muito forte. Em Matemática, a mediana do percentil saltou de 33,37 na faixa de até 1,5 salário mínimo para 75,9 na faixa acima de 4 salários mínimos — uma diferença de 42,5 pontos percentis, com comportamento semelhante nas demais provas objetivas.

Mesmo dentro de uma mesma faixa de renda, as diferenças entre redes de ensino permaneceram marcantes. Em Matemática, na faixa de até 1,5 salário mínimo, o percentil mediano foi de 30,67 na rede estadual e 29,71 na municipal, contra 53,82 na rede privada e 56,72 na federal.

Da mesma forma, na amostra estadual de 2023, a proporção de participantes classificados como altos nos dois conjuntos foi de 16,9% na faixa de até 1,5 salário mínimo, 33,8% na faixa acima de 1,5 até 4 salários mínimos e 45,6% na faixa superior a 4 salários mínimos.

Esses resultados mostram diferenças expressivas entre os grupos observados, mas não permitem concluir que a renda seja a causa isolada dessas diferenças.

Também é importante lembrar que as classificações utilizam posições relativas dentro da distribuição de referência, e não limites oficiais de proficiência.

## Investigação da TRI

Outra pergunta levantada durante o desenvolvimento foi se mudanças nas notas poderiam estar relacionadas à Teoria de Resposta ao Item.

Para investigar essa questão, preparamos uma comparação entre a quantidade de acertos e as notas das provas objetivas de 2023 e 2024.

O objetivo era observar como as notas variavam para participantes com números semelhantes de acertos.

Essa análise foi realizada em nível nacional, incluindo registros com e sem UF escolar conhecida.

Observamos grande dispersão de notas para uma mesma quantidade de acertos. Em Matemática, por exemplo, entre participantes com exatamente 20 acertos, a média foi de 644,5 pontos em 2023 (amplitude de 293,6 pontos, indo de 408,0 a 701,6) e de 667,2 pontos em 2024 (amplitude de 248,4 pontos, indo de 460,5 a 708,9).

Apesar dessas diferenças na relação entre acertos e notas, isso não foi suficiente para afirmar que houve mudança no método de correção ou que essa seria a causa da queda de 2024.

Mantivemos essa análise como um complemento para compreender melhor as notas do exame.

Também consideramos acontecimentos do período, como a interrupção das aulas presenciais em 2020 e 2021, a criação do Programa Escola em Tempo Integral em julho de 2023 e ações locais de apoio ao acesso à prova em 2024.

Entretanto, esses acontecimentos foram utilizados apenas como contexto. Não possuímos informações suficientes para medir seus efeitos individuais sobre os participantes nem para atribuir causalmente a queda de 2024 a um "lag da pandemia".

---

# Integração das bases na Etapa 2

## Ampliação das fontes de informação

Depois das análises iniciais do ENEM, passamos a incorporar outras bases para investigar o contexto dos estados.

Trabalhamos com quatro fontes principais.

**Microdados do ENEM:** utilizados para calcular notas, medianas, médias, percentis, contagens e características dos participantes.

**Censo Escolar:** utilizado para obter informações sobre infraestrutura, redes de ensino, matrículas e oferta de tempo integral.

**PNAD Contínua:** utilizada para representar a renda domiciliar média por pessoa nos estados.

**Indicadores educacionais do Inep:** utilizados para acrescentar informações sobre formação docente, horas-aula e rendimento escolar, incluindo abandono.

Também utilizamos o IPCA para comparar valores de renda em preços de uma mesma referência (reais de 2024 e base 2020).

A integração foi organizada para os anos de 2020 a 2024.

## Como fizemos a integração

Nossa unidade principal de análise territorial passou a ser a combinação de UF da escola, ano e área do conhecimento.

Assim, uma linha poderia representar, por exemplo, Matemática no Ceará em 2022.

As bases externas foram organizadas por UF e ano, permitindo acrescentar os indicadores territoriais aos resultados do ENEM.

Antes das junções, verificamos se existiam chaves duplicadas e se todas as combinações encontravam correspondência.

Também conferimos se as junções preservavam a quantidade de linhas e as contagens originais do ENEM.

Ao final, obtivemos uma base geral (`base_territorial_2020_2024.csv`) e uma base específica da rede estadual (`base_rede_estadual_2020_2024.csv`), cada uma com 675 linhas e 58 colunas.

As 675 linhas correspondem a 27 UFs, cinco anos e cinco áreas.

No recorte da rede estadual, utilizamos os resultados completos dos elegíveis dessa rede e os indicadores escolares correspondentes.

A renda permaneceu como uma característica da UF, e não especificamente dos estudantes da rede estadual.

Também fizemos verificações de valores ausentes e conferimos indicadores calculados a partir dos dados do Censo Escolar.

## Indicadores que não utilizamos

Durante a preparação, consideramos acrescentar informações do FUNDEB.

Entretanto, os dados que tínhamos disponíveis correspondiam apenas ao mês de dezembro.

Como queríamos investigar condições educacionais anuais, decidimos não utilizar esse valor como se representasse o investimento anual por estudante.

Mantivemos o registro da fonte e a justificativa para sua exclusão.

Essa decisão também mostrou que nem toda informação disponível necessariamente melhora a análise. Precisávamos considerar se o indicador era compatível com a pergunta, o período e a unidade territorial utilizada.

## Infraestrutura escolar

Com os dados integrados, passamos a explorar a disponibilidade de recursos nas escolas de Ensino Médio.

Construímos gráficos com filtros de ano, rede, localização e território, permitindo comparar a proporção de escolas com diferentes recursos.

Também analisamos a evolução desses indicadores ao longo do período.

Em 2024, por exemplo, no recorte estadual, a proporção de escolas com internet disponível aos alunos variou de 3,1% no Pará a 97,6% no Espírito Santo.

Para laboratórios de ciências, os valores variaram de 19,1% em Roraima a 88,2% no Ceará.

Já a proporção de matrículas em tempo integral variou de 4,0% em Roraima a 71,2% em Pernambuco.

Esses resultados mostram diferenças importantes entre os estados quanto às condições e à oferta escolar.

Entretanto, a existência de um recurso não significa necessariamente que ele seja utilizado ou que todos os estudantes tenham acesso a ele nas mesmas condições.

Também não temos, nessa integração territorial, uma ligação individual que identifique quais recursos estavam disponíveis na escola frequentada por cada participante.

Por isso, utilizamos esses indicadores para descrever os estados e investigar associações territoriais.

## Relação entre renda, indicadores escolares e notas

Depois de integrar as bases, começamos a comparar os indicadores de contexto com as medianas do ENEM.

Construímos gráficos de dispersão e correlação, permitindo selecionar ano, área e indicador.

Uma das relações observadas foi entre renda domiciliar por pessoa e mediana de Matemática na rede estadual.

Em 2024, encontramos uma correlação de Spearman de aproximadamente 0,75 entre as UFs (variando entre 0,73 e 0,82 ao remover uma UF por vez).

Isso significa que, naquele recorte, estados com renda mais elevada tendiam a ocupar posições mais altas também nas medianas de Matemática.

Entretanto, esse resultado não demonstra que a renda tenha causado o desempenho observado.

Também investigamos se as associações permaneciam semelhantes em outras edições e áreas.

Além disso, passamos a comparar as mudanças anuais dentro das próprias UFs.

Nessa análise, a relação entre a variação da renda e a variação das notas foi bem menos consistente, com correlações entre aproximadamente -0,27 e +0,26 nas transições observadas.

Isso mostrou que comparar estados em um mesmo ano é diferente de comparar como esses estados mudaram ao longo do tempo — um sinal importante que voltaria a aparecer de forma central na modelagem da Etapa 3.

Também analisamos outros indicadores, como tempo integral, formação docente, abandono e infraestrutura.

## Verificações das associações

Na parte final das análises exploratórias da Etapa 2, passamos a investigar melhor a estabilidade das relações encontradas.

Utilizamos diferentes medidas, incluindo as correlações de Pearson e Spearman, uma análise complementar baseada em correlação de distâncias, testes de permutação intrarregionais com correção para múltiplos testes (FDR) e correlações parciais nos postos.

Também verificamos se determinados resultados dependiam muito de uma única UF ou se mudavam ao considerar outras características dos estados.

Outro ponto foi a relação entre os próprios indicadores.

Por exemplo, tempo integral e horas-aula apresentaram correlação de Spearman de aproximadamente 0,82 no recorte examinado.

Isso mostrou que algumas variáveis carregavam informações muito parecidas, o que foi fundamental para evitar redundância quando passamos a selecionar os preditores da etapa seguinte.

---

# Fechamento da Etapa 2: desigualdade interna, rankings e granularidade

## 5 de novembro. Consolidação e apresentação da Etapa 2

Para encerrar a Etapa 2 e preparar a transição para a modelagem, consolidamos três análises de síntese.

### Desigualdade interna das notas por UF

Medimos a dispersão interna das notas dentro de cada estado ao longo de 2020 a 2024, usando a amplitude interquartil (`IQR`) e a dispersão interdecílica (`D90-10`).

As maiores amplitudes internas apareceram em Redação (`IQR` médio de 249,0 pontos e `D90-10` de 453,4) e Matemática (`IQR` de 166,5 e `D90-10` de 287,4), seguidas por Ciências Humanas (`IQR` de 122,5), Ciências da Natureza (`IQR` de 109,2) e Linguagens (`IQR` de 98,8).

Entre as 27 UFs, a associação entre nível mediano e dispersão interna foi moderada e limítrofe (Spearman de 0,339, `p = 0,083`), reforçando que estados com medianas elevadas não são necessariamente mais homogêneos por dentro.

### Ranking multidimensional e análise de sensibilidade

Construímos um índice de desempenho relativo de 0 a 100 reunindo as 25 combinações de cinco áreas e cinco edições, usando postos médios para evitar desempates artificiais.

No ranking geral (todas as redes), lideraram Minas Gerais (95,15), São Paulo (88,23), Rio de Janeiro (85,92), Santa Catarina (85,85) e Rio Grande do Sul (81,15), enquanto Ceará (14,31), Maranhão (7,77) e Amazonas (4,23) ocuparam as últimas posições.

Quando restringimos a comparação à rede estadual, o Rio Grande do Sul passou à primeira posição (89,92), seguido por São Paulo (88,92), Santa Catarina (88,77) e Minas Gerais (85,38). A concordância entre o ranking geral e o da rede estadual foi alta (Spearman de 0,899 e erro absoluto médio de 2,78 posições), mas ainda revelou mudanças relevantes para alguns estados.

Testamos a robustez desse índice em 13 cenários de sensibilidade — comparando com um escore padronizado robusto (`ρ = 0,998`), removendo uma área por vez (`ρ` entre 0,983 e 0,999) e removendo um ano por vez (`ρ` entre 0,992 e 0,998). O ordenamento se manteve muito estável.

Na síntese regional calculada diretamente sobre os participantes, a sequência de 2020 a 2024 foi Sudeste (índice 97,00; mediana média de 563,14), Sul (70,00; 553,90), Centro-Oeste (51,50; 538,68), Nordeste (31,50; 518,98) e Norte (0,00; 504,65).

### Auditoria de granularidade

Antes de iniciar a modelagem, construímos uma matriz programática verificando a disponibilidade oficial de 11 variáveis nos níveis estadual, municipal e escolar entre 2020 e 2024.

Essa auditoria confirmou que descer para o nível escolar ou municipal introduziria lacunas severas e quebras de comparabilidade em 2024. Por isso, consolidamos a decisão metodológica de conduzir a Etapa 3 em um painel estadual balanceado com as 27 UFs, registrando recortes municipais, escolares e escolaridade dos pais (`Q001/Q002`) como agenda futura.

---

# Desenvolvimento da Etapa 3: modelagem multivariada e agrupamentos

## 12 de novembro. Definição da base, seleção de atributos e diagnóstico multivariado

Com a base integrada auditada, iniciamos a Etapa 3 para responder de forma sistemática o quanto as características socioeconômicas, educacionais e de infraestrutura ajudam a explicar e estimar as medianas estaduais do ENEM.

Definimos a **rede estadual** (`base_estadual`, com 675 linhas — 135 UF-anos por área — sem duplicatas nem valores ausentes) como foco principal, mantendo o universo de todas as redes (`base_integrada`) como referência complementar.

A variável-alvo escolhida foi a **mediana** estadual, modelada separadamente para cada uma das cinco áreas do conhecimento, uma vez que Redação e as provas objetivas apresentaram comportamentos distintos desde as etapas anteriores.

### Seleção dos seis preditores estruturais

Para evitar redundâncias como a observada entre tempo integral e horas-aula, selecionamos seis indicadores organizados em três blocos conceituais:

- **Bloco Socioeconômico:** renda domiciliar per capita em reais de 2024 pelo IPCA (média de R$ 1.592,60).
- **Bloco Educacional:** proporção de matrículas em tempo integral (média de 18,21%), percentual de docentes com formação adequada (67,95%) e taxa de abandono no Ensino Médio (4,63%).
- **Bloco de Infraestrutura:** percentual de escolas estaduais com internet disponível aos alunos (66,82%) e percentual de escolas com laboratório de ciências (41,70%).

### Diagnóstico de colinearidade e estrutura de variância

Antes de ajustar qualquer modelo, avaliamos a multicolinearidade e a decomposição da variância desses seis indicadores.

Todos apresentaram fatores de inflação da variância (`VIF`) baixos, variando de 1,17 (abandono) a 1,65 (renda), indicando ausência de colinearidade problemática entre os atributos escolhidos.

Ao separar a variância total em componente **entre estados** e componente **dentro de cada estado ao longo do tempo**, apareceu um padrão decisivo: exceto pela taxa de abandono (39,0% entre-UF e 61,0% intra-UF), entre **79% e 92%** da variância dos demais indicadores é estrutural, concentrada nas diferenças entre UFs (91,7% em renda e laboratório de ciências, 88,7% em tempo integral, 84,8% em formação docente e 79,1% em internet).

## 19 de novembro. Validação fora da amostra (LOGO), experimento M0–M5 e comparação de algoritmos

Um dos principais cuidados da Etapa 3 foi evitar qualquer vazamento de dados (*data leakage*) e testar se os modelos realmente generalizavam para estados não vistos durante o treinamento.

### Protocolo Leave-One-Group-Out (LOGO)

Em vez de sortear observações aleatoriamente — o que misturaria anos diferentes do mesmo estado entre treino e teste —, adotamos validação cruzada **Leave-One-Group-Out (LOGO)** agrupada por `UF_ESCOLA`, formando 27 dobras.

Em cada dobra, um estado inteiro fica fora do treinamento para ser avaliado como teste, e toda a preparação (padronização das variáveis, criação de dummies de edição e escolha interna de hiperparâmetros via `GroupKFold`) ocorre estritamente dentro das 26 UFs de treino.

### Experimento progressivo M0 a M5

Para medir o papel de cada conjunto de variáveis, comparamos seis especificações crescentes usando Regressão Ridge sob o protocolo LOGO: apenas dummies de ano (`M0`), bloco socioeconômico (`M1`), bloco educacional (`M2`), infraestrutura (`M3`), educacional + infraestrutura (`M4`) e modelo completo com todos os blocos (`M5`).

O modelo completo regularizado (`M5 Ridge`) superou o baseline temporal (`M0`) em todas as cinco áreas, atingindo `R²` fora da amostra de `0,675` em Linguagens (`MAE = 10,00` pts), `0,556` em Ciências Humanas (`11,78`), `0,490` em Ciências da Natureza (`7,94`), `0,373` em Matemática (`15,38`) e `0,661` em Redação (`12,50`).

Ao mesmo tempo, a comparação entre blocos revelou uma divisão clara entre as provas objetivas e a Redação:

- Nas **quatro provas objetivas**, o modelo baseado apenas no bloco socioeconômico (`M1`) já alcança `R²` entre `0,439` e `0,735`, superando o modelo completo (`M5`) em todas elas: Linguagens (`0,735` vs. `0,675`), Ciências Humanas (`0,636` vs. `0,556`), Ciências da Natureza (`0,547` vs. `0,490`) e Matemática (`0,439` vs. `0,373`).
- Em **Redação**, o comportamento inverteu-se: o bloco educacional (`M2`) liderou entre os blocos isolados com `R² = 0,663`, seguido de perto por `M5` (`0,661`), enquanto a combinação **Socioeconômico + Educacional** alcançou o melhor resultado geral da área (`R² = 0,682`, `MAE = 12,05` pts), bem acima do modelo socioeconômico isolado (`M1 = 0,591`).

### Comparação entre famílias de algoritmos

Na especificação completa (`M5`), comparamos quatro algoritmos sob o mesmo protocolo LOGO: regressão linear (`OLS`), `Ridge`, `ElasticNet` e `Random Forest`.

O **Random Forest** alcançou os melhores resultados fora da amostra em Ciências Humanas (`R² = 0,662`), Ciências da Natureza (`0,569`) e Matemática (`0,499`), empatando virtualmente em Linguagens (`0,665` contra `0,675–0,676` dos lineares), o que sugere não linearidades moderadas nas provas objetivas, mas com menor interpretabilidade e maior sensibilidade ao tamanho amostral reduzido (135 UF-anos).

Já os modelos lineares (`OLS` e `Ridge`) lideraram em Linguagens (`0,676` / `0,675`) e superaram a Floresta Aleatória com ampla folga em Redação (`0,661` contra `0,457`).

Para ilustrar o funcionamento prático da predição fora da amostra, inspecionamos o caso de São Paulo em Matemática de 2024 no modelo `M5 OLS` treinado exclusivamente nas outras 26 UFs: a mediana observada foi de 491,10 pontos e a estimada foi de 487,64 pontos, resultando em um resíduo de +3,46 pontos.

## 26 de novembro. Contribuição incremental, efeitos fixos em painel e análise de resíduos

Com os modelos validados fora da amostra, passamos a investigar o peso individual dos blocos, a diferença entre efeitos estruturais e temporais e os estados que se afastavam sistematicamente das previsões.

### Contribuição incremental e coeficientes padronizados

Para testar se cada bloco realmente adicionava poder preditivo sobre os demais, comparamos `M5` com modelos reduzidos na Regressão Ridge, estimando incerteza por bootstrap clusterizado por UF (1.000 reamostragens).

O bloco **Socioeconômico** concentrou os maiores ganhos reais fora da amostra nas quatro provas objetivas: a comparação `M5` contra `M4` (sem renda) produziu ganhos de `ΔR²` entre `+0,223` (Matemática) e `+0,383` (Linguagens), com reduções no `MAE` entre 18,8% e 35,5%. Em contraste, adicionar o bloco educacional ou de infraestrutura sobre a renda gerou ganhos nulos ou negativos nas objetivas (penalização por variância amostral com 27 UFs e colinearidade parcial).

Em **Redação**, o padrão foi oposto: o bloco educacional — puxado pelo tempo integral — entregou ganho líquido positivo de `ΔR² = +0,070` sobre `Socio + Infraestrutura`.

Nos coeficientes padronizados de `M5` (variação esperada em pontos para cada aumento de um desvio-padrão no indicador):

- A **renda domiciliar per capita** liderou nas quatro provas objetivas: `+16,12` em Linguagens, `+15,57` em Matemática, `+15,12` em Ciências Humanas e `+8,93` em Ciências da Natureza.
- O **tempo integral** assumiu o protagonismo em **Redação** (`+8,85` pontos por desvio-padrão, acima dos `+4,46` da renda).
- A **internet para alunos** manteve sinal positivo em todas as áreas (`+5,60` em Matemática), enquanto a **taxa de abandono** tendeu a associar-se negativamente ao desempenho.

### Painel Pooled vs. Efeitos Fixos Bidirecionais (TWFE)

Na Etapa 2, já havíamos percebido que correlacionar estados no mesmo ano produzia resultados muito diferentes de correlacionar variações anuais dentro de cada estado. Na Etapa 3, formalizamos essa investigação comparando regressões agrupadas (*Pooled*) com modelos em painel de efeitos fixos bidirecionais (*Two-Way Fixed Effects*, controlando simultaneamente características fixas de cada UF e choques de cada ano).

Enquanto o modelo empilhado (*Pooled*) explicou entre `65,8%` (Matemática) e `81,6%` (Linguagens) da variância total — com renda significativa a `p < 0,001` nas quatro objetivas e tempo integral significativo a `p < 0,001` em Redação —, o modelo com efeitos fixos bidirecionais reduziu o **`R² Within` para `0,039` a `0,093`**, sem nenhum coeficiente significativo a 5%.

Esse contraste consolidou um dos principais achados do projeto: na janela de cinco anos (2020 a 2024), a associação dos seis indicadores com a mediana estadual do ENEM é **primordialmente estrutural (entre estados)** e não reflete choques anuais de curto prazo dentro da mesma UF.

### Análise de resíduos fora da amostra

Retomando uma curiosidade registrada desde a primeira reunião de 6 de agosto — identificar resultados que fugissem do esperado pelo contexto —, analisamos sistematicamente os resíduos fora da amostra (`e = observado − estimado`) no modelo `M5 Ridge`, considerando a média nas cinco áreas e a persistência do sinal ao longo do período.

Entre os **maiores resíduos positivos persistentes**, destacaram-se Minas Gerais (`+21,26` pontos, persistência de 96%), Pernambuco (`+20,16`, 96%), Espírito Santo (`+14,59`, 100%), Santa Catarina (`+13,42`, 100%) e São Paulo (`+12,49`, 92%, recuando para `+1,88` em 2024), com desempenhos notadamente acima do previsto em redes estaduais específicas do Nordeste em Redação.

Na ponta oposta, entre os **maiores resíduos negativos**, apareceram Distrito Federal (`-29,43` pontos, persistência de 92%), Tocantins (`-15,51`, 100%), Ceará (`-13,98`, 92%, passando a `+0,43` em 2024), Alagoas (`-13,52`, 96%) e Piauí (`-12,15`, 88%), sinalizando também subdesempenhos relativos em estados de renda mais alta com maior desigualdade interna.

Mantivemos, porém, o rigor interpretativo adotado desde o início do projeto: resíduos fora da amostra misturam fatores institucionais e pedagógicos não capturados pelos seis agregados estaduais com seletividade de inscrição e composição do público da rede estadual, não constituindo medida causal de "eficiência".

## 3 de dezembro. Agrupamentos territoriais sem circularidade, caracterização pós-hoc e sensibilidade

Outro objetivo levantado ainda em agosto era verificar se os estados brasileiros se organizavam em grupos com perfis semelhantes.

Para construir esses agrupamentos de maneira metodologicamente correta, estabelecemos uma **regra estrita de anti-circularidade**: nenhuma nota, mediana, ranking ou resíduo do ENEM participou da padronização, da redução dimensional ou da formação dos clusters.

Trabalhamos exclusivamente com as médias de 2020 a 2024 dos seis indicadores contextuais para as 27 UFs — após verificar que essas médias eram altamente estáveis em relação ao recorte 2020–2023 (correlações entre `0,985` e `0,999`).

### Redução dimensional com PCA

Aplicando a Análise de Componentes Principais (`PCA`) sobre o espaço contextual padronizado, os dois primeiros componentes explicaram **64,0%** da variância total:

- **`PC1` (39,1%, autovalor 2,44):** sintetizou o eixo estrutural de infraestrutura escolar, formação docente e renda — com cargas positivas para internet (`+0,523`), laboratório de ciências (`+0,518`), formação docente (`+0,442`) e renda (`+0,438`), e carga negativa para abandono (`-0,268`).
- **`PC2` (24,9%, autovalor 1,55):** opôs tempo integral (`+0,725`) e menor abandono (`-0,464`) à renda (`-0,389`), evidenciando a expansão do ensino em tempo integral em estados do Nordeste.

### Escolha do número de grupos e estabilidade por consenso

Avaliamos partições para `K` de 2 a 5 usando agrupamento hierárquico de Ward e K-Means.

Os dois métodos convergiram para **`K = 3`**, maximizando o índice de Silhueta tanto em Ward (`0,237`) quanto em K-Means (`0,234`), maximizando o índice de Calinski-Harabasz (`8,91`), gerando grupos equilibrados (`6`, `8` e `13` UFs no Ward), com alta concordância entre os algoritmos (`ARI = 0,760`) e forte estabilidade temporal frente a 2020–2023 (`ARI = 0,875`), com corte no dendrograma de Ward em distância aproximada de `6,57`.

Na sensibilidade à remoção de estados extremos (Ward com `K = 3`), retirar Pernambuco, Ceará ou Rio Grande do Sul manteve a partição idêntica (`ARI = 1,000`), enquanto retirar Distrito Federal (`ARI = 0,511`) ou Acre (`ARI = 0,536`) deslocou fronteiras intermediárias.

Para quantificar formalmente essa estabilidade, executamos o **agrupamento por consenso** (Monti et al., 2003) com `B = 200` subamostragens de 80% das UFs (22 estados por iteração, com no mínimo 113 co-amostragens por par). O consenso intra-cluster atingiu **`0,763`** frente a **`0,191`** inter-cluster. Ainda assim, a silhueta moderada e a proporção de agrupamentos ambíguos (`PAC(0,1; 0,9) = 0,672`) deixaram claro que as 27 UFs formam um **gradiente socioeducacional contínuo em torno de três polos**, e não blocos completamente isolados.

### Comparação entre blocos contextuais no agrupamento (Experimentos A, B e C)

Testamos também como a formação dos grupos respondia à escolha dos blocos de indicadores:

- **Experimento A (apenas educação e infraestrutura):** reduziu a separação pós-hoc nas provas objetivas (`η²` médio nas cinco áreas de `0,298`).
- **Experimento B (apenas renda):** isolou o Distrito Federal em um grupo unitário e praticamente não separou o desempenho em Redação (`η² = 0,033`).
- **Experimento C (esquema integrado balanceado, com peso 1/3 por bloco):** produziu os grupos mais equilibrados (`8`, `9` e `10` UFs), a maior estabilidade (`0,802`) e separação pós-hoc consistente tanto nas provas objetivas (`η²` entre `0,584` e `0,624`) quanto em Redação (`0,373`, com `η²` geral de `0,592`).

### Caracterização pós-hoc das notas nos perfis contextuais

Somente após congelar os clusters contextuais, cruzamos os grupos com os resultados do ENEM de forma descritiva (pós-hoc).

Na partição Ward `K = 3`, emergiu um contraste muito revelador:

- O **Perfil 1** (13 UFs com maior renda e infraestrutura consolidada) liderou nas quatro provas objetivas, alcançando média de **512,7 pontos** nas cinco áreas e **586,8 pontos** em Redação.
- O **Perfil 2** (6 UFs do Nordeste — AL, CE, PB, PE, PI e SE — com menor renda média, mas 40,6% de matrículas em tempo integral e 79,1% de escolas com internet) obteve a **maior média pós-hoc em Redação (595,3 pontos)**, superando tanto o Perfil 1 (`586,8`) quanto o Perfil 3 (`576,5`).

### Análise de sensibilidade: quebra de 2024, generalização regional (LORO) e todas as redes

Por fim, submetemos o modelo `M5 Ridge` a três testes rigorosos de robustez:

- **Impacto da quebra estrutural de 2024:** treinar em `2020–2024` e avaliar no recorte comum `2020–2023` (`R²` entre `0,342` e `0,670`) acompanhou ou superou o treino restrito a `2020–2023` (`0,277` a `0,645`), mostrando que a inclusão de 2024 não degradou o ajuste estrutural.
- **Generalização para macrorregiões não vistas (`Leave-One-Region-Out` — LORO):** retirar uma macrorregião inteira do treino reduziu o desempenho em todas as áreas, chegando a `R² = -0,099` em Matemática, evidenciando os limites de extrapolação geográfica quando regiões inteiras ficam fora do treinamento.
- **Universo complementar de todas as redes:** ao substituir a rede estadual pelo conjunto completo de todas as redes, o padrão manteve-se nas provas objetivas (`R² = 0,442` em Matemática), mas o poder explicativo caiu em Redação (`0,435`), reforçando o papel específico da oferta estadual — especialmente do tempo integral — nessa prova.

## 10 de dezembro. Consolidação e apresentação da Etapa 3

Na apresentação final, reunimos os resultados integrados das três etapas no notebook consolidado (`ENEM_2020_2024_Etapa3.ipynb`), respondendo sistematicamente às doze questões científicas norteadoras da Etapa 3 e arquivando todas as tabelas de auditoria, modelagem, resíduos e agrupamentos nas pastas `dados/` e `resultados_etapa3/`.

---

# Síntese científica final e conclusões

A tabela abaixo consolida as doze perguntas científicas investigadas na Etapa 3, as respectivas evidências empíricas obtidas no painel nacional das 27 UFs (2020–2024) e as principais limitações metodológicas reconhecidas:

| Pergunta científica | Evidência encontrada | Limitação |
| :--- | :--- | :--- |
| **1. Poder preditivo OOS do modelo completo (`M5 Ridge`)** | Supera `M0` nas 5 áreas (LOGO por UF): `R²` de `0,373` (MT) a `0,675` (LC) e `0,661` (RED); `MAE` de `7,94` (CN) a `15,38` (MT). | Painel agregado em 27 UFs; não estima notas individuais nem capta dispersão intraestadual. |
| **2. Peso do bloco socioeconômico (renda per capita)** | Concentra o ganho OOS nas 4 objetivas (`M5` vs. `M4`: `ΔR²` entre `+0,223` e `+0,383`; `M1` já alcança `0,439–0,735`). | Renda estadual (PNAD) é média territorial e não mede a renda familiar dos participantes do ENEM. |
| **3. Contribuição incremental de educação e infraestrutura** | Ganho OOS nulo/negativo sobre renda nas objetivas; em Redação, bloco educacional agrega `ΔR² = +0,070` (`Socio+Educ` `R² = 0,682`, `MAE = 12,05`). | Colinearidade parcial e `N = 27` UFs aumentam variância OOS; indicadores medem oferta, não qualidade pedagógica. |
| **4. Modelos lineares vs. Random Forest (`M5`)** | Random Forest supera lineares em CH (`0,662`), CN (`0,569`) e MT (`0,499`), empata em LC (`0,665`) e cai em RED (`0,457` vs. `0,661`). | Amostra pequena (135 UF×ano) eleva risco de sobreajuste e reduz interpretabilidade de árvores. |
| **5. Associação estrutural entre-UFs vs. intra-UF (`TWFE`)** | `R²` pooled entre `0,658` e `0,816` (renda `p < 0,001` nas objetivas; integral `p < 0,001` em RED), mas `R² within` cai para `0,039–0,093` (sem `p < 0,05`). | Janela curta de 5 anos (com pandemia e quebra de 2024) oferece baixa variância temporal dentro das UFs. |
| **6. Direção dos coeficientes padronizados (`M5`)** | Renda domina positivamente nas 4 objetivas; tempo integral lidera em Redação; abandono tende a sinal negativo. | Coeficientes refletem associações condicionais observacionais, sem identificação causal. |
| **7. Resíduos fora da amostra (desempenho além do contexto)** | Estados específicos superam consistentemente o esperado em Redação, enquanto outros ficam abaixo do previsto pela renda. | Resíduos misturam práticas de gestão/currículo com fatores não observados e seletividade de inscrição. |
| **8. Estrutura latente contextual (`PCA` sem ENEM)** | `PC1` (39,1%) reúne internet, laboratório, formação docente e renda; `PC2` (24,9%; acum. 64,0%) destaca tempo integral e menor abandono. | Média 2020–2024 resume o perfil estrutural, mas suaviza trajetórias de expansão recentes. |
| **9. Tipologia territorial e estabilidade por consenso** | `K = 3` maximiza Silhueta (Ward `0,237`; K-Means `0,234`; `ARI = 0,760`), com consenso intra `0,763` vs. inter `0,191` (`B = 200`). | Silhueta moderada e `PAC = 0,672` mostram gradiente contínuo entre UFs, não clusters isolados. |
| **10. Blocos A (Edu+Infra), B (Renda) e C (Integrado)** | B isola DF e falha em RED (`η² = 0,033`); A reduz objetivas (`η² = 0,298`); C (1/3 por bloco) equilibra tamanhos (`8, 9, 10`), estabilidade (`0,802`) e `η² = 0,592`. | `η²` pós-hoc é puramente descritivo da separação das notas entre grupos e não prova causalidade. |
| **11. Desempenho pós-hoc no ENEM por perfil contextual** | Perfil 1 (13 UFs) lidera nas 4 objetivas (média `512,7`), mas Perfil 2 (6 UFs do NE com 40,6% integral) lidera em Redação (`595,3`). | Média/mediana de medianas estaduais dá peso igual a cada UF (não ponderada pelo número de estudantes). |
| **12. Sensibilidade (`2020–2023`, `LORO` e Todas as redes)** | `2020–2024` acompanha/supera `2020–2023` no recorte comum; `LORO` degrada (MT `-0,099`); Todas as redes reduz `R²` em RED (`0,435`). | Quebra metodológica de identificação escolar em 2024 e heterogeneidade entre redes impedem extrapolação irrestrita. |

---

# Onde chegamos ao final do projeto

Ao longo das três etapas, saímos de uma pergunta ampla sobre desigualdades educacionais no Brasil e construímos um fluxo completo, auditável e reproduzível — indo dos microdados brutos do ENEM até modelos multivariados validados fora da amostra, análises de sensibilidade e agrupamentos territoriais sem circularidade.

Na **Etapa 1**, estabelecemos critérios transparentes de elegibilidade, padronizamos a amostra estratificada de 10% (validada contra o universo completo), substituímos o foco exclusivo na média por medidas robustas e mapeamos a distribuição estadual e regional de 2020 a 2024.

Na **Etapa 2**, aprofundamos o olhar sobre quem está realmente representado nos dados. Diagnosticamos a quebra estrutural de 2024 associada à LGPD e ao preenchimento via Censo Escolar, mostramos com a decomposição de Kitagawa que mais da metade da queda aparente em Matemática de 2023 para 2024 veio de mudança na composição das redes, quantificamos o gradiente individual de renda de 2020 a 2023, investigamos a TRI e construímos o painel integrado com Censo Escolar, PNAD Contínua e Indicadores Educacionais do Inep.

Na **Etapa 3**, confirmamos sob validação rigorosa fora da amostra (`LOGO`) que a renda domiciliar per capita concentra o maior ganho preditivo nas quatro provas objetivas, enquanto o bloco educacional — puxado pelo tempo integral — assume papel decisivo em Redação. Mostramos pelo contraste entre regressões agrupadas e efeitos fixos bidirecionais (`TWFE`) que essas relações operam primordialmente no nível estrutural entre estados. Mapeamos desvios persistentes via resíduos fora da amostra, demonstramos que as 27 UFs formam um gradiente socioeducacional contínuo em torno de três perfis contextuais — no qual o polo nordestino com forte expansão de tempo integral lidera pós-hoc em Redação — e verificamos os limites de generalização do modelo frente à quebra de 2024, à exclusão de macrorregiões (`LORO`) e à mudança para todas as redes.

## Limitações reconhecidas e agenda futura

Uma das aprendizagens mais importantes do projeto foi reconhecer com clareza até onde os dados permitem ir.

- **Associação não é causalidade:** nem as correlações da Etapa 2, nem os coeficientes padronizados, os resíduos ou as diferenças pós-hoc entre clusters da Etapa 3 provam efeito causal isolado de renda, infraestrutura ou gestão estadual.
- **Limites de agregação e cobertura:** os modelos operam no nível agregado das 27 UFs em uma janela curta de cinco anos e dependem da população com UF escolar informada, cuja cobertura e regra de preenchimento mudaram substancialmente em 2024.
- **Próximos passos naturais:** incorporar a escolaridade dos pais (`Q001` e `Q002`) nos microdados individuais de 2020 a 2023, explorar recortes municipais e escolares nos períodos em que houver comparabilidade oficial e acompanhar edições futuras do ENEM sob o novo padrão pós-2024 para ampliar o horizonte temporal da análise em painel.

---

*Nota sobre as datas: os registros de 6 e 13 de agosto correspondem às primeiras anotações do grupo. Os demais marcos acompanham o calendário de aulas e apresentações da disciplina (`17/09` para a Etapa 1, `05/11` para a Etapa 2 e `10/12` para a Etapa 3), organizando retrospectivamente a consolidação metodológica de cada fase no notebook final.*
