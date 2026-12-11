# Automatic Image Segmentation in CT and MRI Using Deep Learning: Applications, Benefits and Limitations

**Felipe Dias Angelo · 2026 · Postgraduate thesis (narrative literature review)**

[Download full thesis (PDF · Portuguese)](TCC_Felipe_Angelo_PT.pdf){ .md-button .md-button--primary }

## English abstract

Automatic segmentation of CT and MRI images enables delineation of structures and quantitative measurements. This narrative review selected 15 priority references from 30 candidates, mainly from 2020 to September 2026, including the original 2015 U-Net paper. Six sources were available in full text and nine were examined through metadata and abstracts. Geometric metrics alone do not capture all clinically relevant errors. External validation, acquisition conditions, reference annotations, observer variability and professional review affect applicability.

## Original thesis (Portuguese)

Text transcription; pagination and layout may differ from the original. Academic coursework, not a peer-reviewed journal publication.

SEGMENTAÇÃO AUTOMÁTICA DE IMAGENS EM TOMOGRAFIA
 COMPUTADORIZADA E RESSONÂNCIA MAGNÉTICA POR DEEP LEARNING:
                     APLICAÇÕES, BENEFÍCIOS E LIMITAÇÕES


                                     Felipe Dias Angelo



RESUMO


A segmentação automática de imagens de tomografia computadorizada (TC) e ressonância
magnética (RM) permite delimitar estruturas e produzir medidas quantitativas. Sua avaliação
exige considerar, além da concordância geométrica, a qualidade das máscaras de referência, a
transferência do desempenho para outros exames e a utilização dos contornos no fluxo de
trabalho. Este estudo teve como objetivo analisar aplicações da segmentação automática
baseada em aprendizado profundo (deep learning) em TC e RM, com atenção a benefícios,
limitações e desafios para o diagnóstico por imagem. Realizou-se revisão bibliográfica de
caráter narrativo: entre 30 fontes candidatas, foram selecionadas 15 referências prioritárias,
concentradas entre 2020 e setembro de 2026, com inclusão do trabalho original da U-Net, de
2015, por sua contribuição metodológica. O texto integral esteve acessível para seis fontes;
nove foram examinadas por metadados e resumo. A literatura analisada descreve aplicações
em órgãos, tecidos e lesões, incluindo quantificação por métodos como U-Net e nnU-Net. Os
resultados dependem da tarefa e das condições de aquisição. A variabilidade entre
observadores e a construção das referências afetam sua interpretação; métricas geométricas
isoladas não caracterizam todos os erros clinicamente relevantes. Validação externa,
mudanças no domínio das imagens e revisão profissional também condicionam a aplicação.
Conclui-se que a segmentação automática pode apoiar quantificação e fluxos específicos,
desde que seus resultados sejam examinados à luz das referências, dos erros e do contexto de
uso.

Palavras-chave: Segmentação de imagens; Aprendizado profundo; Tomografia
computadorizada; Ressonância magnética; Diagnóstico por imagem.

1 INTRODUÇÃO


A tomografia computadorizada (TC) e a ressonância magnética (RM) fornecem imagens nas
quais órgãos, tecidos e lesões podem ser delimitados para análise quantitativa. A delimitação
dessas estruturas ao longo dos cortes permite obter medidas quantitativas que complementam
a avaliação visual das imagens. Estudos de segmentação automática em TC de corpo e em
RM de múltiplas regiões ilustram essa possibilidade, embora as estruturas avaliadas e as
condições de teste sejam diferentes entre os trabalhos (WASSERTHAL et al., 2023;
D’ANTONOLI et al., 2025).
Para obter uma medida, é necessário definir quais elementos da imagem pertencem à região
de interesse. A segmentação produz essa delimitação sob a forma de uma máscara, que pode
servir à estimativa de volumes ou à análise da composição corporal, conforme a estrutura
examinada. Em TC, por exemplo, foram investigadas tanto a identificação de numerosos
órgãos e tecidos quanto a combinação de máscaras anatômicas e corporais em uma ferramenta
de análise. Essas aplicações demonstram a viabilidade de extrair informações quantitativas,
mas não estabelecem, por si, melhora no diagnóstico ou nos desfechos dos pacientes
(WASSERTHAL et al., 2023; HAUBOLD et al., 2024).
A máscara pode ser delineada manualmente por um profissional ou produzida por um
algoritmo de segmentação automática. No primeiro caso, o contorno depende de decisões
sobre os limites da estrutura; no segundo, o modelo gera uma predição que precisa ser
confrontada com a tarefa para a qual foi desenvolvido e com a qualidade da referência
utilizada. Em um estudo de segmentação pulmonar por TC, as máscaras empregadas no
desenvolvimento do modelo partiram de ferramentas de delimitação e foram revisadas e
ajustadas por um radiologista, inclusive ao longo dos cortes da imagem (DWIVEDI et al.,
2024). Por esse motivo, o desempenho do modelo deve ser interpretado também à luz da
forma como a referência utilizada para comparação foi construída.
O contorno manual também pode variar entre observadores. Em exames de RM da próstata, a
delimitação realizada por diferentes radiologistas foi objeto de comparação, inclusive com a
construção de referências por voto majoritário e pelo método STAPLE (MOLIÈRE et al.,
2024). Outro trabalho examinou como rótulos fornecidos por múltiplos anotadores podem
apresentar diferenças que influenciam o treinamento de modelos de segmentação (ZHANG et
al., 2023). Assim, a máscara denominada referência não constitui necessariamente uma

fronteira anatômica inequívoca: sua procedência e o modo como divergências foram
resolvidas interferem na interpretação do desempenho de um algoritmo.
Entre os métodos de aprendizado profundo empregados para produzir máscaras, a U-Net
introduziu uma arquitetura que combina informação de contexto e localização espacial; seu
trabalho original avaliou imagens biomédicas de microscopia, e não comprovou desempenho
clínico em TC ou RM (RONNEBERGER; FISCHER; BROX, 2015). Posteriormente, o nnU-
Net reuniu etapas de pré-processamento, configuração da rede, treinamento e pós-
processamento em um procedimento adaptável a diferentes tarefas de segmentação (ISENSEE
et al., 2021). Revisões também descrevem modelos baseados em transformers. Para o
diagnóstico por imagem, a distinção entre essas abordagens interessa sobretudo pelas
condições em que geram contornos avaliáveis e úteis, e não pela complexidade da arquitetura
em si (YAO et al., 2024).
O desempenho de uma máscara costuma ser expresso por métricas de concordância
geométrica, como o coeficiente de Dice, mas a interpretação clínica exige examinar os erros
concretos. Na segmentação pulmonar em TC, a avaliação por radiologistas identificou um
erro clinicamente significativo em um exame externo, apesar do bom desempenho geométrico
no teste técnico (DWIVEDI et al., 2024). Em RM de linfoma dos anexos oculares, um modelo
treinado sem determinada sequência de realce falhou na detecção das lesões nos casos
correspondentes daquela sequência no conjunto externo (WANG, G. et al., 2024). Além disso,
a literatura reúne resultados heterogêneos para tumores pulmonares em TC, e mudanças de
contraste, resolução ou dose constituem condições específicas de avaliação da robustez, sem
que uma delas represente todas as situações clínicas (WANG, T.-W. et al., 2024; BILLOT et
al., 2023; TSANDA et al., 2024).
Essas diferenças justificam examinar as aplicações da segmentação automática junto com a
origem das máscaras de referência, as métricas escolhidas e a avaliação fora do conjunto de
desenvolvimento. A questão que orienta o estudo é: quais aplicações, benefícios e limitações
da segmentação automática por deep learning têm sido descritos na literatura para
imagens de tomografia computadorizada e ressonância magnética? O objetivo é analisar,
por meio de revisão bibliográfica, as aplicações da segmentação automática baseada em deep
learning em imagens de TC e RM, discutindo benefícios, limitações e desafios para sua
utilização no contexto do diagnóstico por imagem.

2 METODOLOGIA


Trata-se de uma revisão bibliográfica de caráter narrativo, voltada à síntese temática e à
análise crítica de estudos sobre segmentação automática por deep learning em imagens de TC
e RM. A busca e a conferência bibliográfica foram realizadas principalmente por meio de
registros do PubMed/MEDLINE. O DOI e o registro Crossref foram usados para conferir os
dados do artigo original da U-Net, publicado em anais de congresso. Quando acessíveis, os
textos integrais foram consultados para examinar métodos, resultados e limitações; nos
demais casos, a análise ficou restrita aos metadados e resumos disponíveis.
Foram empregadas combinações de termos em inglês relacionados ao objeto e aos aspectos
metodológicos da revisão, entre eles medical image segmentation, deep learning, computed
tomography, CT, magnetic resonance imaging, MRI, U-Net, nnU-Net, transformer, external
validation, domain shift, annotation variability e clinical workflow. A seleção priorizou
publicações de 2020 a setembro de 2026. Trabalhos anteriores puderam ser mantidos quando
necessários à apresentação de métodos fundamentais, como o artigo que introduziu a U-Net,
publicado em 2015. Os estudos selecionados para análise foram examinados em inglês.
Foram considerados artigos originais e revisões pertinentes à segmentação por deep learning
em TC ou RM, bem como estudos metodológicos fundamentais e trabalhos sobre
variabilidade das máscaras de referência, validação e generalização com relação direta à
questão de pesquisa. Na triagem, não foram priorizados estudos sem componente pertinente
de segmentação, publicações centradas apenas em detecção ou classificação, duplicatas,
fontes sem confirmação bibliográfica e trabalhos de outras modalidades sem contribuição
metodológica para o recorte. A escolha levou em conta a relação com a pergunta, a
distribuição entre TC e RM e a possibilidade de examinar tanto aplicações quanto limites.
Não houve seleção independente por dois revisores nem pretensão de recuperar
exaustivamente a literatura.
O registro de trabalho reuniu 30 fontes candidatas, das quais 15 foram definidas como
prioritárias para esta revisão. Entre estas, seis tiveram texto integral acessível e nove foram
analisadas a partir dos metadados e do resumo. Uma matriz de evidências organizou, quando
disponíveis, modalidade, população ou conjunto de dados, estrutura segmentada, método e
arquitetura, construção das máscaras de referência, métricas, resultados, limitações, validação
externa e aplicabilidade. Campos não confirmados permaneceram identificados como não
verificados; inferências da revisão foram diferenciadas de limitações expressamente descritas

pelos autores. Os trabalhos foram agrupados por temas para comparação e discussão crítica,
sem análise estatística combinada. A consulta limitada ao resumo de nove fontes restringe o
detalhe com que seus métodos e resultados podem ser apresentados.


3 RESULTADOS E DISCUSSÕES


3.1 Segmentação de imagens médicas e métodos automáticos

A segmentação delimita uma estrutura ou região de interesse por meio de uma máscara
associada à imagem. O contorno pode ser desenhado por um observador ou estimado
automaticamente a partir dos padrões aprendidos por um modelo. A máscara permite
identificar quais partes da imagem participarão, por exemplo, de uma medida de volume. A
utilidade dessa medida depende, porém, da definição do alvo e da adequação do contorno ao
exame analisado. Na avaliação de algoritmos, a máscara manual costuma funcionar como
referência para comparação, embora também resulte de escolhas dos profissionais que a
produziram (MOLIÈRE et al., 2024; ZHANG et al., 2023).
O aprendizado profundo ampliou as possibilidades de gerar essas máscaras. A U-Net,
apresentada originalmente para imagens biomédicas de microscopia, combina um caminho de
extração de características com outro voltado à localização das regiões segmentadas
(RONNEBERGER; FISCHER; BROX, 2015). O estudo que introduziu a arquitetura é uma
referência metodológica, mas seus resultados não constituem validação clínica em TC ou RM.
A família de redes derivada dessa proposta passou a integrar o conjunto de métodos
discutidos na literatura sobre segmentação médica, ao lado de abordagens mais recentes
baseadas em transformers (YAO et al., 2024). Essa evolução não estabelece que uma
arquitetura seja a melhor escolha para todas as estruturas ou modalidades.
Uma dificuldade prática é adaptar o processamento e o treinamento às características de cada
conjunto de imagens. O nnU-Net foi proposto para configurar automaticamente etapas como
pré-processamento, arquitetura, treinamento e pós-processamento de acordo com a tarefa
apresentada. Sua avaliação em diferentes conjuntos públicos de segmentação sustenta o
interesse pelo método como referência de desenvolvimento, sem dispensar testes na
população e no protocolo de interesse antes de seu uso em outro cenário (ISENSEE et al.,
2021). Para o diagnóstico por imagem, interessa sobretudo saber o que foi segmentado, com
que referência a predição foi comparada e em quais condições ela foi testada.

A qualidade dessa referência também impõe um limite à leitura dos resultados. Rótulos
provenientes de múltiplos anotadores podem apresentar diferenças, e a maneira de reuni-los
interfere na avaliação de um modelo (ZHANG et al., 2023). Em RM da próstata, contornos
independentes de diferentes radiologistas foram comparados, com referências construídas por
voto majoritário e pelo método STAPLE (MOLIÈRE et al., 2024). Portanto, a concordância
entre algoritmo e máscara de referência informa sobre aquela comparação específica; a
discussão de variabilidade entre observadores e de validação será aprofundada adiante.


3.2 Aplicações em tomografia computadorizada

Em TC, a segmentação automática abrange tarefas com alvos e finalidades distintos. O
TotalSegmentator, baseado em nnU-Net, utilizou 1.204 exames para segmentar 104 estruturas
anatômicas, entre órgãos, ossos, músculos e vasos (WASSERTHAL et al., 2023). A
amplitude anatômica oferece possibilidades para extração de medidas e outras análises
posteriores. Entretanto, o número de estruturas contempladas não significa que todos os
contornos tenham desempenho semelhante, nem autoriza seu uso sem verificação no contexto
em que serão empregados.
Quando o alvo é o pulmão, a avaliação pode incluir mais do que a concordância da máscara
com um contorno de referência. Em um estudo com angiotomografias de pacientes com
hipertensão pulmonar, a segmentação foi avaliada tecnicamente por Dice e distância de
superfície normalizada, com valores médios de 0,990 e 0,983 no teste técnico,
respectivamente (DWIVEDI et al., 2024). Os autores também submeteram as saídas à revisão
de radiologistas e utilizaram uma coorte externa de 28 exames de pacientes avaliados por
doença pulmonar intersticial. Nessa avaliação externa, um contorno incluiu um esôfago
dilatado na região pulmonar, configurando erro clinicamente significativo. A leitura conjunta
das métricas e da imagem revelou, assim, uma falha cuja natureza não seria descrita apenas
pelo valor médio de sobreposição.
O caso pulmonar não representa todos os problemas de segmentação torácica. Em uma
revisão com metanálise de 37 estudos de tumores pulmonares em TC, o Dice agrupado foi de
79%, com intervalo de confiança de 95% de 76% a 83%; os resultados variaram entre
cenários e estágios examinados (WANG, T.-W. et al., 2024). Esse valor pertence aos estudos
e à tarefa reunidos naquela análise. Compará-lo diretamente com a métrica obtida para
pulmões completos ou com o desempenho de um modelo multiestruturas ignoraria diferenças

no alvo, nas imagens e nas formas de avaliação. A heterogeneidade observada recomenda
interpretar resultados de segmentação de tumores dentro das condições de cada investigação.
Outra finalidade da segmentação em TC é definir compartimentos corporais para análise
quantitativa. A ferramenta BOA combina um método de análise da composição corporal com
o TotalSegmentator para reunir regiões do corpo e órgãos em um mesmo processamento
(HAUBOLD et al., 2024). Trata-se de um exemplo de integração de segmentadores para
organizar medidas que podem ser examinadas pelo profissional. Os dados disponíveis nesta
revisão não permitem atribuir à ferramenta uma redução comprovada do tempo clínico ou
melhora de desfechos. O benefício potencial deve ser distinguido do efeito efetivamente
mensurado.
Mesmo dentro de uma tarefa anatômica, a aquisição pode alterar as condições de entrada do
modelo. A robustez de segmentadores de estruturas em TC foi examinada diante de mudanças
de dose simuladas a partir de dados brutos; o resumo desse estudo descreve comportamentos
diferentes entre modelos e relativa estabilidade do TotalSegmentator nas condições avaliadas
(TSANDA et al., 2024). O achado introduz a necessidade de testar alterações do protocolo,
sem demonstrar invariância a qualquer dose, reconstrução ou equipamento. A discussão sobre
transferência entre domínios será retomada junto aos demais limites de validação.


3.3 Aplicações em ressonância magnética

A RM reúne exames com sequências e contrastes diferentes, de modo que o domínio de
entrada precisa ser considerado ao interpretar uma máscara automática. Uma aplicação
anatômica ampla é o TotalSegmentator MRI, desenvolvido para segmentar 80 estruturas em
imagens de RM. Seu treinamento combinou exames de RM e TC, enquanto a avaliação de
interesse para esta revisão incluiu um teste interno de RM e dois conjuntos externos de 20
exames de RM cada (D’ANTONOLI et al., 2025). O resultado ilustra a possibilidade de
segmentar numerosas estruturas em RM, sem indicar desempenho uniforme em todas elas ou
justificar que o estudo seja descrito simplesmente como uma aplicação clínica conjunta das
duas modalidades.
A passagem da anatomia geral para a delimitação de uma lesão modifica tanto o alvo quanto a
exigência de interpretação. Em RM de linfoma dos anexos oculares, imagens de 147 pacientes
de um centro foram usadas no desenvolvimento de modelos nnU-Net, com teste em 33
pacientes de outros três centros (WANG, G. et al., 2024). As máscaras de referência foram
delineadas inicialmente por um radiologista com quatro anos de experiência, revisadas por

outro com oito anos e resolvidas por discussão ou consulta adicional quando houve
divergência. Essa descrição importa porque os resultados do modelo são calculados em
relação aos contornos construídos por esse processo, não a uma fronteira independente dos
observadores.
Nesse estudo, o desempenho variou conforme a sequência e as imagens incluídas no
treinamento. Em T2 com supressão de gordura, os valores de Dice relatados para os modelos
ficaram aproximadamente entre 0,80 e 0,82, com avaliação adicional da concordância
volumétrica. O modelo treinado sem imagens T1 com contraste e supressão de gordura,
entretanto, não detectou as lesões nos 19 exames externos correspondentes a essa sequência
(WANG, G. et al., 2024). A falha não invalida os resultados obtidos nas outras sequências;
mostra que um resultado agregado satisfatório pode coexistir com ausência de detecção em
uma condição específica de aquisição.
Lesões de outra natureza apresentam perguntas próprias. Na segmentação de infarto cerebral
agudo, foram comparados modelos e combinações de DWI, mapas de coeficiente aparente de
difusão e FLAIR, com avaliação em um conjunto clínico externo descrita no resumo do
estudo (KAMEL et al., 2025). Como os detalhes do texto integral não estavam disponíveis
nesta revisão, esse trabalho serve para ilustrar a investigação de sequências e da validação
externa, sem permitir concluir que uma sequência isolada seja suficiente para todos os
pacientes ou protocolos.
Mudanças de contraste e resolução também foram examinadas em uma abordagem voltada
principalmente à segmentação cerebral. O SynthSeg utiliza treinamento com imagens
sintéticas de contrastes e resoluções variados para reduzir a dependência de uma apresentação
única dos exames; foi avaliado em oito conjuntos que somavam 5.000 imagens de diferentes
modalidades e resoluções (BILLOT et al., 2023). Esses testes fornecem um exemplo de
estratégia para lidar com mudanças no domínio da imagem. A robustez descrita para tais
variações não se estende automaticamente a todas as patologias, populações, sequências ou
condições de aquisição. Em TC e em RM, portanto, o desempenho precisa ser relacionado ao
alvo segmentado e às condições concretas em que o modelo foi desenvolvido e avaliado.


3.4 Quantificação, eficiência e avaliação do resultado

Produzir automaticamente uma máscara e demonstrar seu benefício são etapas distintas. Uma
delimitação de órgãos e tecidos em TC ou RM pode servir ao cálculo de volumes, desde que
os limites da região segmentada sejam adequados à medida pretendida. A abrangência

anatômica do TotalSegmentator e do TotalSegmentator MRI abre possibilidades de analisar
múltiplas estruturas; a quantidade de alvos, porém, não comprova que todas as medidas
obtidas terão a mesma precisão ou utilidade (WASSERTHAL et al., 2023; D’ANTONOLI et
al., 2025). No caso de uma lesão, a relação entre contorno e medida se torna ainda mais
evidente: o estudo de linfoma dos anexos oculares comparou os volumes derivados do nnU-
Net com aqueles das máscaras estabelecidas por radiologistas, utilizando também medidas de
concordância volumétrica (WANG, G. et al., 2024).
O interesse quantitativo pode assumir outra forma na análise da composição corporal. Ao
reunir um método de segmentação corporal e um segmentador de órgãos, a ferramenta BOA
permite examinar, em um mesmo processamento de TC, regiões anatômicas e
compartimentos corporais (HAUBOLD et al., 2024). Esse exemplo mostra uma organização
possível da informação extraída das imagens. Não há, nos dados disponíveis para esta revisão,
demonstração de que tal organização, por si, reduza o tempo de atendimento ou altere um
desfecho clínico. A diferença entre obter uma medida e comprovar seu efeito na assistência
deve permanecer explícita.
A avaliação das máscaras também reúne perguntas diferentes. O coeficiente de Dice descreve
a sobreposição espacial em relação à máscara de referência; a distância de superfície
acrescenta informação sobre a posição das bordas, enquanto a concordância volumétrica
examina a proximidade entre medidas derivadas dos contornos. No estudo de pulmão em TC,
Dice e distância de superfície normalizada foram acompanhados por leitura das saídas por
radiologistas, que identificaram um erro clinicamente significativo em um exame externo
(DWIVEDI et al., 2024). No estudo de linfoma ocular, medidas de sobreposição e de volume
coexistiram com falhas de detecção em uma sequência não representada no treinamento de
um dos modelos (WANG, G. et al., 2024). Essas métricas são informativas para a tarefa
avaliada, mas nenhuma média isolada descreve por completo a natureza de cada erro.
Eficiência, por sua vez, precisa ser medida no fluxo em que o contorno será usado. Em 15
pacientes submetidos à radioterapia adaptativa de próstata guiada por RM em MR-Linac, o
tempo mediano de delineamento passou de 9,8 para 5,3 minutos com o fluxo assistido por IA,
redução de 46% nesse componente do procedimento. O tempo total da sessão passou de
27,3 para 25,0 minutos, redução de aproximadamente 8% (KONRAD et al., 2025). A
diferença entre os percentuais impede tratar tempo de contorno e tempo de tratamento como
equivalentes. Esses resultados pertencem à radioterapia adaptativa prostática estudada e não
estimam a economia de tempo na rotina de diagnóstico por imagem.

No mesmo fluxo, os contornos automáticos foram submetidos à edição e aprovação por
profissionais; ocorreram falhas do servidor e um caso cuja anatomia exigiu adaptação do
modelo (KONRAD et al., 2025). Assim, o tempo de inferência de uma rede, quando
informado, não corresponde necessariamente ao trabalho de conferir e corrigir sua saída nem
ao tempo total de uma atividade clínica. A combinação de medidas geométricas, análise de
erros, quantificação e observação do processo de trabalho oferece uma interpretação mais
específica dos benefícios do que a simples disponibilidade de uma máscara automática.


3.5 Qualidade das máscaras, validação e generalização

O desempenho de um modelo é calculado em relação a uma referência cuja construção
precisa ser conhecida. A delimitação manual pode variar entre profissionais, e essa
variabilidade altera tanto os exemplos usados no treinamento quanto a comparação com as
predições. Em RM de próstata, sete radiologistas delinearam independentemente os contornos
de 40 exames; o estudo examinou a concordância entre eles e referências produzidas por voto
majoritário e STAPLE (MOLIÈRE et al., 2024). Tais procedimentos reúnem interpretações,
mas não convertem a máscara resultante em uma verdade anatômica independente dos
observadores.
A influência dos anotadores também foi investigada em conjuntos com contornos múltiplos,
incluindo lesões de esclerose múltipla e imagens de TC com avaliações de diferentes
radiologistas. Ao modelar diferenças entre anotações e compará-las com métodos de fusão, o
estudo de Zhang et al. (2023) evidencia que a qualidade dos rótulos e a concordância entre
especialistas fazem parte do problema de segmentação. Não se pode, portanto, interpretar toda
discordância entre rede e máscara de referência como erro exclusivo da rede. Isso tampouco
significa que uma divergência automática seja aceitável: requer examinar qual fronteira foi
adotada e como se chegou a ela.
Os estudos de aplicação ilustram maneiras distintas de construir a referência. Na segmentação
pulmonar, uma máscara inicial obtida com ferramentas de delimitação foi revista e ajustada
por um radiologista ao longo das fatias usadas no desenvolvimento (DWIVEDI et al., 2024).
No linfoma dos anexos oculares, o delineamento inicial de um radiologista foi revisado por
outro; as divergências foram discutidas, com consulta adicional quando necessária, até
alcançar consenso (WANG, G. et al., 2024). O segundo procedimento documenta
explicitamente revisão por profissionais com diferentes tempos de experiência. Nenhum

desses arranjos autoriza considerar que outro serviço, com leitores ou critérios de contorno
distintos, produziria necessariamente máscaras idênticas.
Uma métrica de concordância continua útil para comparar predições e referências, mas não
informa sozinha a consequência de um erro. No teste técnico do modelo pulmonar, Dice e
distância de superfície normalizada tiveram valores elevados. Na revisão externa, porém, um
esôfago dilatado foi incluído no contorno pulmonar e classificado como erro clinicamente
significativo (DWIVEDI et al., 2024). O exemplo não invalida as métricas; mostra que sua
média pode conviver com um caso que requer inspeção da imagem. A avaliação por
especialista respondeu a uma pergunta diferente daquela respondida pelo valor médio de
sobreposição.
O mesmo cuidado se aplica à agregação de resultados entre sequências de RM. O nnU-Net
para linfoma ocular apresentou medidas de sobreposição e volume favoráveis em
determinadas imagens, mas o modelo que não incluiu T1 com contraste e supressão de
gordura no treinamento deixou de detectar as lesões nos 19 exames externos dessa sequência
(WANG, G. et al., 2024). Há diferença entre uma borda ligeiramente deslocada e a ausência
completa da lesão prevista. A interpretação deve considerar a sequência, o tipo de falha e a
finalidade da máscara; o resultado obtido em T2 com supressão de gordura não corrige a falha
observada na outra condição.
Testes com dados externos ajudam a verificar se um resultado depende excessivamente do
conjunto usado para desenvolver o modelo. A avaliação pulmonar incluiu 28 exames de outra
instituição, com pacientes e aquisições diferentes dos dados de treinamento; a aplicação em
linfoma ocular foi testada em 33 pacientes provenientes de três centros externos (DWIVEDI
et al., 2024; WANG, G. et al., 2024). O TotalSegmentator MRI foi avaliado em dois
conjuntos externos com 20 exames de RM cada (D’ANTONOLI et al., 2025). Já o trabalho de
segmentação de infarto cerebral descreve uma avaliação clínica externa no resumo disponível,
sem informações suficientes nesta revisão para detalhar seu tamanho e a composição do
conjunto (KAMEL et al., 2025). A existência de um teste externo fortalece a avaliação da
transferência, mas o tamanho, a diversidade e a proximidade entre a amostra de teste e a
população de uso continuam relevantes.
O termo domain shift designa a diferença entre as características das imagens usadas no
desenvolvimento e as encontradas quando o modelo é aplicado. A falha por sequência no
linfoma ocular oferece um exemplo diretamente ligado ao contraste de RM (WANG, G. et al.,
2024). Para lidar com variações de contraste e resolução, o SynthSeg foi treinado com
imagens sintéticas produzidas sob condições variadas e avaliado em conjuntos de

modalidades e resoluções distintas (BILLOT et al., 2023). A estratégia aborda essas mudanças
específicas; os próprios autores indicam que sua resposta diante de diferentes lesões, tumores
e patologias ainda precisa ser melhor examinada. Resistência a uma mudança de contraste ou
resolução não equivale a robustez diante de qualquer doença ou protocolo.
Na TC, a dose constitui outro exemplo de alteração das condições de entrada. A comparação
de segmentadores em exames de dose reduzida simulada a partir de dados brutos apontou
diferenças de robustez entre modelos e relativa estabilidade do TotalSegmentator nas
condições avaliadas (TSANDA et al., 2024). Essa investigação não reproduz, por si, toda a
diversidade de equipamentos e reconstruções de um serviço. Também não é possível tomar
uma média de desempenho de tumores pulmonares como parâmetro de transferência para
outras tarefas: a revisão com metanálise de Wang, T.-W. et al. (2024) encontrou
heterogeneidade entre cenários e estágios do câncer, dentro de seu próprio recorte de TC.
Em conjunto, essas evidências indicam que a interpretação de um segmentador depende da
tarefa, da procedência das máscaras de referência, do tipo de erro e das características dos
exames em que foi testado. Arquitetura e média global de Dice descrevem apenas parte desse
quadro. Testes externos, medidas complementares e exame dos contornos por profissionais
podem esclarecer aspectos diferentes do desempenho, sobretudo quando sequência, dose,
população ou patologia não reproduzem as condições do desenvolvimento. Essa é uma síntese
crítica dos estudos analisados, não um protocolo único de validação para todas as aplicações.


3.6 Integração ao fluxo e perspectivas

A passagem de um resultado experimental ao fluxo de trabalho exige definir onde a máscara
será recebida, como poderá ser conferida e o que ocorrerá quando a saída for inadequada. A
combinação de segmentação corporal e anatômica na ferramenta BOA exemplifica uma forma
de reunir análises de TC no ponto de cuidado, mas os dados disponíveis não comprovam
redução do tempo de leitura ou melhoria de resultados clínicos (HAUBOLD et al., 2024). A
integração técnica cria a possibilidade de usar medidas derivadas de imagens; seu valor no
processo de atendimento precisa de avaliação própria.
A revisão humana dos contornos já foi parte explícita de aplicações examinadas. No estudo de
pulmão, radiologistas classificaram a importância dos erros de segmentação, o que permitiu
identificar um caso externo clinicamente significativo que uma média geométrica não
descreveria adequadamente (DWIVEDI et al., 2024). Na radioterapia adaptativa prostática
guiada por RM, os contornos produzidos pela IA entraram em um processo de edição e

aprovação por profissionais. Houve três frações com falha do servidor, nas quais se recorreu
ao fluxo padrão, e um paciente com próstata maior que a observada na população de
treinamento exigiu adaptação específica do modelo (KONRAD et al., 2025). Esses
acontecimentos mostram por que a possibilidade de corrigir contornos e de responder a falhas
compõe a avaliação operacional naquele cenário.
O trabalho clínico não é descrito apenas pelo tempo necessário para gerar a máscara. No
estudo do MR-Linac, a redução de 46% referiu-se ao delineamento, enquanto a redução do
tempo total da sessão foi de aproximadamente 8% (KONRAD et al., 2025). A diferença
resulta do fato de que outras etapas permaneceram no fluxo. Em aplicações de diagnóstico por
imagem, essa observação serve como motivo para medir o processo completo em cada
serviço, sem transportar os percentuais obtidos na radioterapia para outra atividade. A
literatura selecionada também não foi desenhada para decidir se sistemas automáticos
substituem profissionais; nos cenários clínicos descritos, suas saídas foram examinadas ou
utilizadas em processos com participação humana.
Quanto ao desenvolvimento de métodos, revisões descrevem CNNs e transformers como
alternativas em evolução, sem estabelecer uma arquitetura universalmente superior (YAO et
al., 2024). O treinamento sintético do SynthSeg apresenta uma estratégia para enfrentar
variações de contraste e resolução, com limites já reconhecidos para outras patologias
(BILLOT et al., 2023). Por sua vez, a heterogeneidade dos estudos de tumores pulmonares em
TC aponta a necessidade de resultados mais comparáveis e de descrição cuidadosa das
condições de avaliação (WANG, T.-W. et al., 2024). Nenhuma dessas linhas de trabalho,
isoladamente, demonstra impacto clínico generalizado.
Permanecem pertinentes avaliações em centros, equipamentos e protocolos diversos, com
caracterização das máscaras de referência e atenção aos erros que importam para cada tarefa.
Estudos do fluxo real poderão distinguir precisão geométrica, tempo de revisão, falhas
operacionais e possíveis efeitos sobre a atividade clínica. Trata-se de necessidades inferidas
da comparação entre os estudos: a avaliação externa e radiológica em TC, a dependência de
sequência em RM, a diferença entre tempo de contorno e tempo total e a variação de
desempenho entre cenários (DWIVEDI et al., 2024; WANG, G. et al., 2024; KONRAD et al.,
2025; WANG, T.-W. et al., 2024). A integração da segmentação automática ao diagnóstico
por imagem requer, assim, evidência produzida nas condições em que suas máscaras serão
efetivamente usadas.

4 CONCLUSÃO


A literatura analisada descreve aplicações da segmentação automática por deep learning em
TC e RM que abrangem estruturas anatômicas, tecidos e lesões. Os trabalhos examinados
incluem delimitação de múltiplos órgãos, segmentação pulmonar e tumoral, análise de
composição corporal e contornos de lesões em diferentes sequências de RM. Essas aplicações
respondem a tarefas distintas; por isso, seus resultados devem ser interpretados de acordo com
o alvo e as condições de aquisição estudadas.
A produção automática de máscaras permite organizar medidas como volume e composição
corporal e examinar várias estruturas em um mesmo processamento. Há também possibilidade
de incorporar contornos a fluxos de trabalho específicos. O ganho de tempo documentado na
radioterapia adaptativa de próstata guiada por RM em MR-Linac referiu-se ao delineamento
naquele procedimento e não pode ser estendido à rotina do diagnóstico por imagem. A
disponibilidade de uma medida ou de um contorno automático, por si só, não demonstra
melhora dos desfechos clínicos.
A avaliação do desempenho depende da maneira como as máscaras de referência são
construídas. Contornos manuais variam entre observadores, e processos de revisão, consenso
ou combinação de anotações influenciam a referência usada na comparação. Métricas
geométricas, como Dice e distância de superfície, informam sobre a concordância com essa
referência, mas não caracterizam isoladamente a relevância clínica de todos os erros. A
inspeção dos contornos e a identificação de falhas específicas complementam a interpretação
das médias.
A transferência dos resultados para outros cenários permanece condicionada à tarefa e às
características das imagens. Os estudos discutidos examinaram, em situações distintas,
diferenças de sequência, contraste, resolução e dose; também mostraram por que protocolo,
população e composição dos conjuntos de teste devem ser considerados. A validação externa
e a avaliação das falhas em condições próximas às de uso ajudam a esclarecer esses limites,
sem constituírem garantia de desempenho em qualquer serviço.
Assim, a segmentação automática pode apoiar a quantificação e determinados processos de
imagem quando seu desempenho é examinado para a finalidade pretendida. A integração
desses métodos requer atenção à qualidade das referências, às condições locais de aquisição, à
revisão dos contornos e à resposta a saídas inadequadas ou falhas operacionais. Nos contextos
clínicos analisados, as máscaras automáticas foram avaliadas ou utilizadas em processos que

incluíam participação profissional. Investigações multicêntricas com maior diversidade de
equipamentos e protocolos, referências melhor caracterizadas e avaliação dos erros e do
tempo no fluxo real poderão ajudar a definir com maior precisão em quais condições essas
aplicações oferecem benefício clínico.


REFERÊNCIAS


BILLOT, B.; GREVE, D. N.; PUONTI, O.; THIELSCHER, A.; VAN LEEMPUT, K.;
FISCHL, B.; DALCA, A. V.; IGLESIAS, J. E.; ADNI. SynthSeg: Segmentation of brain MRI
scans of any contrast and resolution without retraining. Medical Image Analysis, v. 86, art.
102789, 2023. DOI: 10.1016/j.media.2023.102789.

D'ANTONOLI, T. A.; BERGER, L. K.; INDRAKANTI, A. K.; VISHWANATHAN, N.;
WEISS, J.; JUNG, M.; BERKARDA, Z.; RAU, A.; REISERT, M.; KÜSTNER, T.;
WALTER, A.; MERKLE, E. M.; BOLL, D. T.; BREIT, H.-C.; NICOLI, A. P.; SEGEROTH,
M.; CYRIAC, J.; YANG, S.; WASSERTHAL, J. TotalSegmentator MRI: Robust Sequence-
independent Segmentation of Multiple Anatomic Structures in MRI. Radiology, v. 314, n. 2,
art. e241613, 2025. DOI: 10.1148/radiol.241613.

DWIVEDI, K.; SHARKEY, M.; ALABED, S.; LANGLOTZ, C. P.; SWIFT, A. J.;
BLUETHGEN, C. External validation, radiological evaluation, and development of deep
learning automatic lung segmentation in contrast-enhanced chest CT. European Radiology, v.
34, n. 4, p. 2727-2737, 2024. DOI: 10.1007/s00330-023-10235-9.

HAUBOLD, J.; BALDINI, G.; PARMAR, V.; SCHAARSCHMIDT, B. M.; KOITKA, S.;
KROLL, L.; VAN LANDEGHEM, N.; UMUTLU, L.; FORSTING, M.; NENSA, F.;
HOSCH, R. BOA: A CT-Based Body and Organ Analysis for Radiologists at the Point of
Care. Investigative Radiology, v. 59, n. 6, p. 433-441, 2024. DOI:
10.1097/RLI.0000000000001040.

ISENSEE, F.; JAEGER, P. F.; KOHL, S. A. A.; PETERSEN, J.; MAIER-HEIN, K. H. nnU-
Net: a self-configuring method for deep learning-based biomedical image segmentation.
Nature Methods, v. 18, n. 2, p. 203-211, 2021. DOI: 10.1038/s41592-020-01008-z.

KAMEL, P.; KANHERE, A.; KULKARNI, P.; KHALID, M.; STEGER, R.;
BODANAPALLY, U.; GANDHI, D.; PAREKH, V.; YI, P. H. Optimizing Acute Stroke
Segmentation on MRI Using Deep Learning: Self-Configuring Neural Networks Provide
High Performance Using Only DWI Sequences. Journal of Imaging Informatics in Medicine,
v. 38, n. 2, p. 717-726, 2025. DOI: 10.1007/s10278-024-00994-2.

KONRAD, M. L.; BRINK, C.; BERTELSEN, A. S.; LORENZEN, E. L.; CELIK, B.;
NYBORG, C. J.; DYSAGER, L.; SCHYTTE, T.; BERNCHOU, U. Feasibility and time gain
of implementing artificial intelligence-based delineation tools in daily magnetic resonance
image-guided adaptive prostate cancer radiotherapy. Physics and Imaging in Radiation
Oncology, v. 33, art. 100694, 2025. DOI: 10.1016/j.phro.2024.100694.

MOLIÈRE, S.; HAMZAOUI, D.; GRANGER, B.; MONTAGNE, S.; ALLERA, A.;
EZZIANE, M.; LUZURIER, A.; QUINT, R.; KALAI, M.; AYACHE, N.; DELINGETTE, H.;
RENARD-PENNA, R. Reference standard for the evaluation of automatic segmentation
algorithms: Quantification of inter observer variability of manual delineation of prostate
contour on MRI. Diagnostic and Interventional Imaging, v. 105, n. 2, p. 65-73, 2024. DOI:
10.1016/j.diii.2023.08.001.

RONNEBERGER, O.; FISCHER, P.; BROX, T. U-Net: Convolutional Networks for
Biomedical Image Segmentation. In: MEDICAL IMAGE COMPUTING AND COMPUTER-
ASSISTED INTERVENTION (MICCAI), 2015. Medical Image Computing and Computer-
Assisted Intervention – MICCAI 2015. Lecture Notes in Computer Science, p. 234-241, 2015.
DOI: 10.1007/978-3-319-24574-4_28.

TSANDA, A.; NICKISCH, H.; WISSEL, T.; KLINDER, T.; KNOPP, T.; GRASS, M. Dose
robustness of deep learning models for anatomic segmentation of computed tomography
images. Journal of Medical Imaging, v. 11, n. 4, art. 044005, 2024. DOI:
10.1117/1.JMI.11.4.044005.

WANG, G.; YANG, B.; QU, X.; GUO, J.; LUO, Y.; XU, X.; WU, F.; FAN, X.; HOU, Y.;
TIAN, S.; HUANG, S.; XIAN, J. Fully automated segmentation and volumetric measurement
of ocular adnexal lymphoma by deep learning-based self-configuring nnU-net on multi-
sequence MRI: a multi-center study. Neuroradiology, v. 66, n. 10, p. 1781-1791, 2024. DOI:
10.1007/s00234-024-03429-5.

WANG, T.-W.; HONG, J.-S.; HUANG, J.-W.; LIAO, C.-Y.; LU, C.-F.; WU, Y.-T.
Systematic review and meta-analysis of deep learning applications in computed tomography
lung cancer segmentation. Radiotherapy and Oncology, v. 197, art. 110344, 2024. DOI:
10.1016/j.radonc.2024.110344.

WASSERTHAL, J.; BREIT, H.-C.; MEYER, M. T.; PRADELLA, M.; HINCK, D.;
SAUTER, A. W.; HEYE, T.; BOLL, D. T.; CYRIAC, J.; YANG, S.; BACH, M.;
SEGEROTH, M. TotalSegmentator: Robust Segmentation of 104 Anatomic Structures in CT
Images. Radiology: Artificial Intelligence, v. 5, n. 5, art. e230024, 2023. DOI:
10.1148/ryai.230024.

YAO, W.; BAI, J.; LIAO, W.; CHEN, Y.; LIU, M.; XIE, Y. From CNN to Transformer: A
Review of Medical Image Segmentation Models. Journal of Imaging Informatics in Medicine,
v. 37, n. 4, p. 1529-1547, 2024. DOI: 10.1007/s10278-024-00981-7.

ZHANG, L.; TANNO, R.; XU, M.; HUANG, Y.; BRONIK, K.; JIN, C.; JACOB, J.; ZHENG,
Y.; SHAO, L.; CICCARELLI, O.; BARKHOF, F.; ALEXANDER, D. C. Learning from
multiple annotators for medical image segmentation. Pattern Recognition, v. 138, art. 109400,
2023. DOI: 10.1016/j.patcog.2023.109400.