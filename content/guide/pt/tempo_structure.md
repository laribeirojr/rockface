# RockFace Tempo: sal, cavalgamentos, seções restauradas, intrusões ígneas e refinamento da malha

## Para que serve

Algumas bacias não são uma pilha de camadas que só afunda: o sal flui para muralhas e deixa soldas, lâminas de
cavalgamento soterram uma coluna num instante, soleiras cozinham as rochas ao redor e alguns detalhes pedem células
mais finas que o resto. A aba **Módulos especiais** acrescenta a um modelo:

* **Sal no tempo** — a espessura de uma camada de sal em idades passadas, de uma tabela ou restaurada à camada uniforme
  em que se depositou; o soterramento, a temperatura e a pressão a acompanham.
* **Lâminas de cavalgamento** — uma lâmina de rocha colocada sobre a coluna de uma vez e erodida depois, com a
  geoterma em dente de serra que ela traz.
* **Seções restauradas** — uma seção em qualquer idade, um horizonte aplainado sobre um datum, com o comprimento de
  linha e o encurtamento de cada horizonte.
* **Intrusões ígneas** — soleiras numa idade, numa camada, seu calor e a **auréola de contato** de maturação que
  deixam.
* **Refinamento local da malha** — células mais finas nas camadas que precisam, e uma **janela refinada** de um
  modelo 3D.

## Antes de começar

* Um **modelo 1D**, uma **seção** ou um **modelo 3D** (*RockFace Tempo: litologias e o modelo de bacia*, *o modelo
  2D numa seção*, *o modelo 3D a partir de mapas*); **Bacia ILUSTRATIVA**, na barra, grava modelos inventados, com
  uma camada de halita, Top Salt.
* A litologia da camada de sal não pode se compactar (halita, ou um sal do projeto).
* Para uma restauração, uma seção (modelo 2D).

## Passo a passo

1. Aba **Módulos especiais**, **Modelo**: o modelo a mudar.
2. **Sal**: a camada de sal e como sua espessura muda — **tabela de espessuras** (linhas de idade e espessura; a
   espessura atual fecha a tabela) ou **restaurada a uma camada uniforme** (uma seção ou um modelo 3D: a idade em que
   o movimento começa e a em que termina). **Aplicar e calcular as temperaturas** grava no modelo e mostra a nova
   história; **Remover o movimento do sal** o retira.
3. **Cavalgamentos e restauração**: o horizonte no topo da coluna quando a lâmina chega, a idade, a espessura e a
   litologia da lâmina, quando a erosão começa e quando ela some; **Adicionar a lâmina e calcular**. Numa seção: a
   idade e o datum (*a superfície dos sedimentos dessa idade* ou um horizonte), depois **Restaurar a seção**: o painel
   a desenha aplainada e o resumo lista o comprimento de linha e o encurtamento de cada horizonte.
4. **Intrusões** (modelo 1D): **+** adiciona uma soleira — sua camada, idade (Ma), espessura (m) e temperatura do
   magma (°C); **Calcular as auréolas de contato** desenha, contra a distância à soleira, a refletância de hoje com e
   sem a soleira e a temperatura máxima, e dá a extensão de cada auréola acima e abaixo.
5. **Refinamento**: **+** adiciona uma camada e o tamanho de sua célula (m); **Aplicar o refinamento vertical**. Num
   modelo 3D, o retângulo da janela e seu fator (2 a 10), depois **Criar a janela refinada**: um modelo 3D próprio
   aparece na lista, suas colunas tantas vezes mais próximas.

## Como funciona

* **Sal.** Um evento de sal dá a espessura da camada em idades; a história de soterramento multiplica as células do
  sal pela espessura da época sobre a de hoje (o sal não se compacta, então sua espessura sólida é sua espessura). Numa
  seção ou num modelo 3D a tabela é a espessura média, escalada em cada coluna por sua espessura atual; uma
  **restauração** dá a cada coluna a média das espessuras de hoje antes do movimento e a muda linearmente até a de hoje
  depois — as colunas representam áreas iguais, então o volume de sal é o mesmo em toda idade (o primeiro passo dos
  mapas de paleossal, Hudec & Jackson 2007). Uma coluna sem sal hoje mantém uma solda de 1 m. O sal conduz calor
  cerca de três vezes melhor que o folhelho: um sal mais espesso esfria o que está abaixo dele (Mello et al. 1995).
* **Lâminas de cavalgamento.** A lâmina é uma seção erodida que chega em 10 mil anos: a história de soterramento a põe
  sobre a coluna, ela se compacta sob o próprio peso e é erodida a partir da idade dada. As rochas abaixo são
  soterradas de uma vez mas só esquentam à medida que o calor se difunde, num tempo da ordem de H²/κ: a geoterma em
  dente de serra dos terrenos cavalgados (Oxburgh & Turcotte 1974; Deming & Chapman 1989).
* **Restauração.** A história da seção tem a geometria descompactada de cada coluna em cada passo de tempo. Um
  horizonte dessa idade é aplainado sobre um datum por **cisalhamento simples vertical**: cada coluna movida pela
  profundidade do datum nela, o que mantém as espessuras verticais (Gibbs 1983). **Balanceamento por comprimento de
  linha** (Dahlstrom 1969): no dobramento por deslizamento flexural uma camada mantém seu comprimento, então o
  encurtamento de um horizonte é (L0 − W)/L0, L0 seu comprimento ao longo da seção e W sua largura.
* **Intrusões.** Uma soleira de espessura h a Tm (1100 °C) com seu calor latente (320 kJ/kg sobre 1100 J/kg/K,
  somado como temperatura mais alta) esfria por condução em rochas de difusividade 10⁻⁶ m²/s: a temperatura sobe
  acima do fundo de (T0 − Tb)/2·[erf((h/2 − x)/(2√(κτ))) + erf((h/2 + x)/(2√(κτ)))] a uma distância x de seu meio e
  um tempo τ depois da intrusão (Jaeger 1964). O fundo é a história térmica do modelo na profundidade da soleira mais
  x, então o soterramento e o fluxo de calor seguem como antes. O EASY%Ro é integrado com o pulso num eixo de tempo
  refinado de um ano a cem tempos térmicos depois da intrusão, em pontos a 2 % da espessura da soleira uns dos
  outros, até quatro espessuras de cada lado. A auréola é onde a refletância de hoje passa a do fundo em mais de
  0,1 %Ro.
* **Refinamento vertical.** Uma camada da tabela de refinamento é cortada em células de tamanho próprio (no máximo
  200 por camada), em modelos 1D, de seção e 3D; os sólidos são ajustados às espessuras atuais como sempre.
* **Janela refinada.** Uma cópia do modelo 3D pai — camadas, eventos, fácies, mapas e configurações — sobre um
  retângulo dentro dele, com as profundidades lidas de novo das superfícies no espaçamento mais fino, ligada ao pai.
  Seus lados são fechados como os de todo modelo, então faça-a mais larga que o detalhe que ela resolve; ``compare``
  põe os valores da janela ao lado dos do pai nas colunas do pai dentro dela.

## O que foi verificado

* **Sal em 1D**: linhas de três e de duas vezes a espessura de hoje são reproduzidas em suas idades e interpoladas
  entre elas; no sal o gradiente de temperatura é o do calcário cretáceo acima vezes a razão de suas condutividades
  (dentro de 15 %, a do sal mais que o dobro da do calcário). Uma camada de folhelho é recusada (ela se compacta), e
  uma restauração de modelo 1D também.
* **Restauração do sal** da seção ILLUSTRATIVE de 100 a 20 Ma: o volume de sal é o mesmo a 100 Ma, a 60 Ma e hoje
  (dentro de 0,1 %), uniforme nas colunas antes do movimento e igual à média de hoje.
* **Lâmina de cavalgamento**: 3000 m de folhelho colocados a 22 Ma sobre a coluna ILLUSTRATIVE soterram o horizonte
  Base Tertiary em mais de 2400 m de uma vez enquanto ele esquenta menos de 10 °C (28,8 a 32,9 °C); 2 Ma depois está
  mais de 50 °C mais quente (133 °C).
* **Comprimento de linha**: uma dobra senoidal de 500 m de amplitude e 10 km de comprimento de onda sobre 20 km tem o
  comprimento de sua integral elíptica (10⁻⁵) e o encurtamento que segue; a seção ILLUSTRATIVE restaurada a 50 Ma
  sobre Top Albian fica plana no datum e mantém toda espessura vertical.
* **Intrusões**: no contato a temperatura salta para (T0 + Tb)/2 e no meio fica em T0; um milhão de anos depois o
  pulso sumiu. Uma soleira de 30 m a 40 Ma no Top Oligocene ILLUSTRATIVE (encaixante a 13 °C, contato a 702 °C)
  deixa uma auréola de 58 m acima e 60 m abaixo (1,97 vez sua espessura); soleiras de 20 e 40 m deixam auréolas na
  razão 2,2 — a auréola acompanha a soleira — e toda auréola fica dentro dos 30–200 % da espessura de cada lado
  encontrados por Galushkin (1997).
* **Refinamento**: células de 10 m na rocha geradora ILLUSTRATIVE (mais de quatro vezes mais células) com sua
  espessura atual mantida a 1 cm; uma janela duas vezes mais fina sobre um quarto do modelo 3D ILLUSTRATIVE dá,
  coluna a coluna, as mesmas temperaturas nas colunas do pai.

## Por script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
m.set_salt("Top Salt", rows=[[113.0, 1900.0], [50.0, 1300.0]])
print(m.thermal().horizon("Base Salt"))
m.remove_salt("Top Salt")
m.set_intrusions([{"layer": "Top Oligocene", "age_ma": 40.0, "thickness_m": 30.0}])
a = m.aureoles().aureoles[0]
print(a.contact_t, a.above_m, a.below_m, a.ratio)
m.set_refinement({"Base Salt": 10.0})
s = prj.tempo_section_example()
s.set_salt("Top Salt", mode="restore", from_ma=100.0, to_ma=20.0)
r = s.restore(age=50.0, datum="Top Albian")
print([(x["horizon"], x["shortening"]) for x in r.lengths])
b = prj.tempo_model3d_example()
w = b.refined_window([400000, 7600000, 420000, 7620000], factor=2)
```

## Limites e problemas comuns

* O sal se move como foi dado (uma tabela ou uma restauração); seu fluxo não é calculado, e a geometria das camadas de
  cima vem das superfícies de hoje.
* Uma lâmina de cavalgamento é um evento da coluna: a história da própria lâmina antes de chegar e a geometria da
  falha não são modeladas; a lâmina chega com a compactação do próprio peso.
* A restauração é cisalhamento vertical sobre a seção descompactada: sem deslizamento flexural dos horizontes, sem
  restaurar o rejeito horizontal das falhas.
* A intrusão é condutiva, instantânea e em rochas de difusividade uniforme; fluidos, o calor das reações e da água de
  poro fervendo e muitas soleiras interagindo não são modelados. A auréola aparece à parte, sem somar à maturação do
  modelo.
* Uma janela refinada é um modelo separado de lados fechados; ela não devolve seus resultados ao pai.

## Cobertura

COVERAGE PMH1 (sal: mapas de paleossal, movimento do sal), PMH2 (intrusões ígneas), PMH3 (paleosseções e
reconstruções estruturais, cinturões de cavalgamento) e PMC9 (refinamento local da malha) — RockFace Tempo 2.10.0.
