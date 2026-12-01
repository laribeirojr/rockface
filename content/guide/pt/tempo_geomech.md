# RockFace Tempo: geomecânica, hidratos de gás e armazenamento de CO₂

## Para que serve

Um modelo de bacia já conhece o soterramento, a porosidade, a tensão vertical e a pressão de poros de cada rocha ao
longo do tempo. A aba **Módulos especiais** transforma isso em três respostas:

* **Geomecânica** — as propriedades elásticas de cada célula (módulo de Young, coeficiente de Poisson, coeficiente de
  Biot, Vp, Vs e impedância), sua resistência (resistência à compressão simples e ângulo de atrito), as tensões
  horizontais com deformações tectônicas ajustadas a testes de absorção, onde a rocha rompe por cisalhamento ou por
  tração, sua deformação por compactação e a **janela de peso de lama** de um poço vertical no lugar do modelo; a
  pressão de poros de um perfil sônico ou de resistividade pelo método de Eaton, por script.
* **Hidratos de gás** — a zona abaixo do fundo do mar onde o hidrato de metano é estável, em cada passo de tempo de um
  modelo 1D, de uma seção ou de um modelo 3D.
* **Armazenamento de CO₂** — o diagrama de fases do CO₂ e sua densidade com a profundidade, o recurso de
  armazenamento de uma formação salina e o CO₂ injetado num ponto de um mapa de profundidade, que sobe, enche as
  trapas e derrama.

## Antes de começar

* Um **modelo 1D** com sua história de pressão (*RockFace Tempo: pressão e compactação*): as tensões
  vêm dela. **Bacia ILUSTRATIVA**, na barra, grava uma inventada.
* Para os hidratos, um modelo sob o mar (a lâmina d’água vem da paleobatimetria da história de soterramento); uma
  seção ou um modelo 3D dão a zona em cada uma de suas colunas.
* Para a injeção de CO₂, um **mapa de profundidade** do topo da formação de armazenamento no projeto (a estrutura
  ILLUSTRATIVE de *RockFace Tempo: migração, acumulações e as fases do petróleo* serve).

## Passo a passo

1. Aba **Módulos especiais**, **Modelo**: o modelo 1D (uma seção ou um modelo 3D para os hidratos).
2. **Geomecânica**: as deformações tectônicas εh e εH (‰, compressão positiva; 0 numa bacia relaxada), a altura da
   mesa rotativa acima do mar, o coeficiente de Biot nas tensões (*1*, a escolha usual, ou *da física de rochas*).
   Digite testes de absorção em **Tensões mínimas medidas** (TVDSS, MPa) e clique em **Ajustar as deformações
   tectônicas às tensões medidas**, ou em **Calcular as tensões e a janela de lama**. Os painéis mostram as tensões e
   o índice de ruptura, a **janela de peso de lama** (pressão de poros, colapso da parede, tensão mínima, quebra, a
   janela segura sombreada) e as propriedades elásticas com a profundidade; o resumo dá as médias de cada camada.
3. **Hidratos**: a água de poro (*água do mar* ou *água doce*) e se a sobrepressão entra; **Calcular a zona de
   estabilidade de hidratos no tempo**. Os painéis mostram a espessura da zona no tempo (ao longo da seção, numa
   seção) e a temperatura de hoje ao lado da temperatura de dissociação.
4. **Armazenamento de CO₂**: a lâmina d’água, a temperatura do fundo do mar, o gradiente e uma profundidade; **Fase e
   densidade do CO₂ com a profundidade** desenha o diagrama de fases com o caminho da coluna e a densidade. Para o
   **Recurso de armazenamento**, área, espessura bruta, porosidade, profundidade e litologia da formação (e sua
   própria eficiência, se tiver). Para uma **injeção**, o mapa de profundidade, o ponto, a massa em Mt e a pressão de
   entrada do selo; **Injetar e deixar o CO₂ migrar** lista as trapas que ele enche, sua fase e densidade, e desenha o
   mapa.
5. **Exportar a tabela (CSV)…** grava o último resultado: a coluna de tensões e pesos de lama, a zona no tempo, o
   perfil de densidade.

## Como funciona

* **Propriedades elásticas.** Cada litologia é um mineral ou uma mistura de minerais: quartzo (K 36,8 GPa, G 44,0
  GPa) no arenito, calcita (76,8 e 32,0) no calcário cretáceo, um mineral efetivo de folhelho (25,0 e 12,0) no
  folhelho, halita (24,8 e 14,9), um granito (53 e 33, valor redondo) no embasamento; misturas pela média de Hill
  (Mavko, Mukerji & Dvorkin, *The Rock Physics Handbook*). O arcabouço seco amolece linearmente com a porosidade até
  nada na porosidade crítica φc (Nur et al. 1998: 0,40 no arenito, 0,60 no calcário cretáceo, 0,05 na rocha
  cristalina; o folhelho usa sua porosidade deposicional), de modo que K_seco = Km·(1 − φ/φc) e G_seco do mesmo modo;
  o coeficiente de Biot é 1 − K_seco/Km; a rocha cheia de água segue Gassmann (1951). Daí E, ν, Vp, Vs e a impedância.
* **Tensões.** Sv e a pressão de poros vêm da história de pressão. As tensões horizontais seguem o modelo poroelástico
  de uma camada confinada lateralmente com deformações tectônicas (Thiercelin & Plumb 1994):
  Shmin = ν/(1 − ν)·(Sv − α·Pp) + α·Pp + E/(1 − ν²)·(εh + ν·εH), e SHmax com as deformações trocadas; α = 1 por padrão
  (a forma de Eaton 1969). O sal flui: na halita a tensão é Sv em todas as direções. Shmin é linear nas deformações,
  então o ajuste aos testes de absorção é exato num passo.
* **Resistência e ruptura.** UCS a partir da porosidade por Chang, Zoback & Khaksar (2006): arenito 277·exp(−10φ) MPa,
  folhelho 2,922·φ^−0,96, calcário cretáceo 135,9·exp(−4,8φ); halita 25 MPa e embasamento 150 MPa são valores
  redondos. Ângulo de atrito 57,8 − 105φ graus no arenito, 31° (μ = 0,6, Byerlee 1978) nos demais; resistência à
  tração UCS/10. O índice de ruptura é (σ1 − q·σ3)/UCS, em tensões efetivas, com q = (1 + sen φf)/(1 − sen φf): 1 ou mais é ruptura por
  cisalhamento; Pp acima de Shmin mais a resistência à tração é fraturamento por tração.
* **Janela de peso de lama** de um poço vertical: o limite inferior é o maior entre a pressão de poros e a pressão que
  impede a parede de romper por cisalhamento, (3·SHmax − Shmin − UCS + (q − 1)·Pp)/(1 + q) (tensões de Kirsch na
  parede e Mohr–Coulomb; Zoback, *Reservoir Geomechanics*, 2007); o limite superior é a tensão mínima (perdas), com a
  pressão de quebra 3·Shmin − SHmax − Pp + T0 ao lado. Pesos de lama são pressões divididas pela profundidade abaixo da
  mesa rotativa.
* **Deformação**: a deformação de compactação de cada célula desde sua deposição, 1 − (1 − φ0)/(1 − φ).
* **Pressão de poros por perfis** (Eaton 1975): Pp = Sv − (Sv − Ph)·(Δtn/Δt)³ no sônico, (R/Rn)^1,2 na
  resistividade; a tendência normal é uma exponencial ajustada num intervalo que você escolhe como normalmente
  pressurizado.
* **Estabilidade dos hidratos.** O hidrato de metano em água do mar dissocia em 1/T = 3,79·10⁻³ − 2,83·10⁻⁴·log10 P
  (T em K, P em MPa; Dickens & Quinby-Hunt 1994, medido entre 2,5 e 10 MPa), cerca de 1,1 K mais quente em água doce.
  Em cada passo de tempo a temperatura da coluna (a história térmica) é comparada a essa curva na pressão da coluna
  (hidrostática mais a atmosfera, ou a pressão de poros com sua sobrepressão): a zona vai do fundo do mar até onde a
  temperatura alcança a curva. Um aviso diz quando a base fica além dos 10 MPa medidos.
* **CO₂.** O diagrama de fases usa as equações auxiliares de Span & Wagner (1996): ponto triplo 216,592 K e
  0,51795 MPa, ponto crítico 304,1282 K e 7,3773 MPa, as curvas de pressão de vapor, de sublimação e de fusão. A
  densidade vem da equação de Peng–Robinson do módulo de PVT com o CO₂ como componente e uma translação de volume
  ajustada pelo RockFace às densidades tabeladas por Span & Wagner.
* **Recurso de armazenamento** pelo método volumétrico do US-DOE (Goodman et al. 2011): G = A·h·φ·ρ·E com a
  eficiência E do seu estudo de Monte Carlo — clásticas 0,51 % (P10) a 5,4 % (P90), dolomito 0,64 a 5,5 %, calcário
  0,40 a 4,1 %.
* **Injeção**: o CO₂ é um componente flutuante no mapa de profundidade, movido como o petróleo na migração em mapa
  único (trajetórias, trapas que enchem e derramam, um selo de pressão de entrada dada), com sua fase e densidade na
  crista de cada trapa.

## O que foi verificado

* **Física de rochas**: o Vp do arenito saturado de água nas porosidades 0,10, 0,20 e 0,25 dentro de 6 % dos
  arenitos limpos de Han (1986) a 40 MPa (4,65 km/s contra 4,47 em 0,20); halita a 4,55 km/s; sem poros, Gassmann
  devolve o mineral; o coeficiente de Biot é igual a φ/φc.
* **Resistência e ruptura**: as leis de Chang reproduzidas; na parede de um poço sob tensão isotrópica a pressão de
  colapso satisfaz Kirsch e Mohr–Coulomb exatamente; a pressão de quebra é 3·Shmin − SHmax − Pp + T0.
* **Tensões**: sem deformação tectônica, Shmin − Pp = ν/(1 − ν)·(Sv − Pp) em toda rocha e Shmin = Sv no sal; um teste
  de absorção 4 MPa acima da tensão relaxada é ajustado exatamente pelas deformações; o limite inferior da janela
  nunca fica abaixo da pressão de poros.
* **Eaton**: um sônico feito a partir de uma pressão de poros conhecida (sobrepressurizada abaixo de 2500 m) a devolve
  com 10⁻⁶ MPa.
* **Hidratos**: a curva reproduz as medidas em água do mar de Dickens & Quinby-Hunt (2,76 MPa, 272,4 K; 3,45 MPa,
  275,0 K) dentro de 0,5 K. Uma margem como a Blake Ridge (2770 m de água, 3 °C, 40 °C/km) tem a base a 541 m abaixo
  do fundo do mar, onde a geoterma encontra a curva; com o fundo do mar 20 °C mais quente não há zona. A bacia
  ILLUSTRATIVE (1800 m de água, 4 °C no fundo do mar) tem hoje uma zona de 262 m de espessura, 252–277 m ao longo de
  sua seção.
* **CO₂**: pressão de vapor a 0 °C 3,485 MPa (tabela de Span & Wagner: 3,4851); o gelo seco sublima a 1 atm perto de
  −78,5 °C; contra a tabela 35 de Span & Wagner a 10 e 20 MPa, de 300 a 400 K, a densidade fica dentro de 3 % em média
  quadrática e de 7 % no pior caso (a 10 MPa e 310 K, ao lado do ponto crítico). 5 Mt injetadas na estrutura
  ILLUSTRATIVE enchem uma trapa (crista a 2547 m, 7 km²) como fluido supercrítico de cerca de 700 kg/m³, com a massa
  balanceada a 10⁻¹⁵. Uma formação de 100 km², 50 m e 20 % de porosidade guarda 3,6 a 37,8 Mt a 700 kg/m³.

## Por script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
g = m.geomech()
for r in g.layers():
    print(r["layer"], round(r["e"], 1), round(r["nu"], 2), round(r["ucs"]), round(r["failure"], 2))
w = m.mud_window()
print(w["z"][:5], w["emw_pp"][:5], w["emw_upper"][:5])
m.set_geomech(calibration=[[3500.0, 45.0]])
print(m.calibrate_geomech())
m.write_geomech_csv("tensoes.csv")
m.special_plot(g, "janela.pdf", "geomech_window")
hz = m.hydrate_zone()
print(hz.thickness[0, -1], hz.base[0, -1])
print(prj.co2_phase(40, 10), prj.co2_density(50, 20))
print(prj.co2_capacity(100, 50, 0.2, 700))
mr, resumo = prj.co2_inject(prj.migration_example_map(), [(20000, 20000, 5.0)])
print(resumo)
```

## Limites e problemas comuns

* As propriedades elásticas são as de um arcabouço seco pela porosidade crítica de Nur, um limite superior de
  rigidez: arenitos limpos ficam com coeficiente de Poisson baixo (cerca de 0,07), e sua tensão de deformação uniaxial
  fica perto da pressão de poros. Dê o coeficiente de Poisson de uma litologia (``set_geomech(poisson={...})``) ou
  ajuste as deformações tectônicas a tensões medidas.
* As tensões são vertical e horizontais (uma tensão principal vertical); a janela é a de um poço vertical, sem a
  orientação das tensões horizontais e sem a química dos folhelhos.
* As leis de resistência são correlações globais; a calibração local com ensaios em testemunho é sempre melhor.
* A curva de hidrato é a do metano em água do mar; outros gases, a salinidade alterada pela formação do hidrato e o
  suprimento de metano não são modelados — a zona é onde o hidrato pode existir.
* A densidade do CO₂ vem de uma equação de estado, não da equação de referência; a dissolução na salmoura, o
  aprisionamento residual e a mineralização não são modelados na injeção.

## Cobertura

COVERAGE PMB5 (propriedades elásticas para geomecânica), PMH5 (geomecânica: tensão e deformação, ruptura da rocha,
pressão de poros, peso de lama), PMH4 (estabilidade de hidratos de gás no tempo) e PMH6 (armazenamento de CO₂:
injeção de componente, diagrama de fases) — RockFace Tempo 2.10.0.
