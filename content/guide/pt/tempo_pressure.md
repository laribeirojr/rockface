# RockFace Tempo: pressão e compactação

## Para que serve

A **história de pressão** acompanha a pressão de poros de cada camada de um modelo 1D desde a deposição até hoje.
Quando a lama é soterrada mais depressa do que a sua água consegue sair, a água passa a sustentar parte do peso das
rochas acima, a pressão sobe acima da hidrostática (**sobrepressão**) e a rocha fica mais porosa do que ficaria
(**subcompactação**). É o **desequilíbrio de compactação**, a causa mais comum de sobrepressão em bacias jovens. A
aba **Pressão** oferece:

* a **compactação por tensão efetiva**: a porosidade segue a maior tensão efetiva que a rocha já suportou, e não a
  sua profundidade;
* a **sobrepressão** ao longo do tempo, com a água escoando pela **permeabilidade** de cada litologia;
* a **cimentação de quartzo** dos arenitos com a temperatura, que reduz a porosidade e a permeabilidade;
* um **limite de fratura** acima do qual a rocha é considerada fraturada e libera água;
* as **pressões e porosidades medidas**, o desajuste, a **calibração da permeabilidade** e a **pressão de poros
  prevista a partir da porosidade**;
* os gráficos: a história de soterramento com **linhas de igual sobrepressão**, as pressões e a tensão efetiva de
  hoje em profundidade, a porosidade e a permeabilidade de hoje, e a pressão de um horizonte ao longo do tempo.

## Antes de começar

* Um modelo 1D com a sua história de soterramento e a sua história térmica (*RockFace Tempo: a história de
  soterramento*, *RockFace Tempo: temperatura e maturação*) — as temperaturas determinam a viscosidade da água e a
  cimentação. A **bacia ILLUSTRATIVE** já tem testes de pressão e porosidades de perfil ILLUSTRATIVE no
  ILLUSTRATIVE-T1.
* A aba **Litologias** mostra a **lei de permeabilidade** de cada litologia, a sua permeabilidade a uma porosidade de
  0,2 (em milidarcy) e a sua fração de quartzo detrítico. As suas litologias recebem uma lei e os seus valores; uma
  litologia sem eles é tratada como um lamito com 50 % de argila, com um aviso.

## Passo a passo

1. Aba **Pressão**: escolha o **modelo**; a sua história de pressão é calculada na hora.
2. **Compactação e sobrepressão**: marque **Cimentação de quartzo** para que os arenitos cimentem acima da
   **temperatura de início** (80 °C por padrão); defina o **limite de fratura** como uma fração (0,9 por padrão) — a
   pressão de poros fica abaixo da hidrostática mais essa fração da diferença entre a litostática e a hidrostática.
3. **Fatores de permeabilidade**: uma linha por litologia (ou **todas as litologias**) com um fator que multiplica a
   sua permeabilidade; 1 a deixa como está.
4. **Pressões e porosidades medidas**: uma linha por medida — o **tipo** (pressão de poros em MPa ou porosidade como
   fração), a **TVDSS** em metros, o **valor** e a sua **incerteza** (vazia: 1 MPa ou 0,03). **Importar CSV…** lê um
   arquivo com as colunas kind, depth_m, value e, opcionalmente, sigma e note. Essas linhas ficam na mesma tabela das
   temperaturas e reflectâncias da aba térmica; cada aba mostra e salva os seus próprios tipos.
5. **Salvar e calcular**. O resumo dá as pressões na base hoje, a pressão, a sobrepressão e a porosidade em cada
   horizonte e, para cada tipo de medida, o número de pontos, a diferença média (modelo menos medido) e a sua raiz
   quadrática média; um aviso diz quando o limite de fratura foi atingido.
6. **Calibrar a permeabilidade** de uma litologia ou de todas: o fator que torna o desajuste mínimo é encontrado
   (entre 0,001 e 1000) e salvo; o resumo o mostra antes e depois.
7. **Pressão a partir das porosidades medidas** transforma cada porosidade medida numa pressão de poros pela relação
   de profundidade equivalente da sua litologia e a compara com o modelo.
8. Escolha os **gráficos** nos dois painéis e **Salvar o gráfico…** (PDF, DXF, SVG ou PNG). **Exportar as pressões
   (CSV)…** grava a pressão de poros, a sobrepressão e a pressão litostática de cada horizonte em cada passo de
   tempo.

## Como funciona

* **Tensões.** A pressão hidrostática é a de uma coluna de água desde a superfície do mar da época; a litostática
  soma o peso dos grãos acima menos o seu empuxo, que não depende da porosidade; a tensão efetiva é a litostática
  menos a pressão de poros (Terzaghi). As pressões são manométricas, em MPa.
* **A tendência de compactação normal.** A lei porosidade–profundidade da litologia (Athy; Sclater & Christie 1980)
  é transformada numa lei porosidade–tensão efetiva: sob pressão hidrostática, uma coluna da litologia tem em cada
  profundidade uma tensão efetiva conhecida, e uma rocha com essa tensão efetiva recebe essa porosidade — a relação
  de **profundidade equivalente** (Magara 1978). Com pressão hidrostática a coluna compacta exatamente como na
  história de soterramento; com sobrepressão compacta menos. O descarregamento não faz a rocha inchar.
* **A sobrepressão.** Em cada célula a água perdida pela compactação precisa escoar pelas células acima (lei de
  Darcy; Gibson 1958; Bethke & Corbet 1988). A equação é resolvida implicitamente a cada passo de tempo, com
  sobrepressão nula no fundo do mar e sem fluxo pela base; a compressibilidade da rocha vem da tendência, a da água é
  4,5·10⁻¹⁰ 1/Pa (Fine & Millero 1973), e a viscosidade da água muda com a temperatura da história térmica. As
  espessuras de sólido são ajustadas de novo para que as espessuras de hoje sejam respeitadas com essa compactação.
* **Leis de permeabilidade**, cada uma com a sua fonte: **Kozeny–Carman** (Carman 1937), k = 0,2·φ³/((1 − φ)²·Sg²),
  com Sg a superfície dos grãos por volume — a partir do tamanho de grão (arenito: 0,25 mm, Wentworth 1922) ou da
  superfície específica (calcário cretáceo (chalk): 2 m²/g, Røgen & Fabricius 2002); **lamitos** por Yang & Aplin
  (2010), a partir do índice de vazios e da fração argila (folhelho: 0,6); **constante** (halita 10⁻²² m², Beauheim &
  Roberts 2002; embasamento 10⁻²⁰ m², um valor redondo); **misturas** pela média geométrica dos componentes à mesma
  porosidade (Warren & Price 1961), como o arenito argiloso (metade arenito, metade folhelho).
* **Cimentação de quartzo** (Walderhaug 1996): acima da temperatura de início o quartzo precipita sobre os grãos de
  quartzo detrítico a uma taxa que cresce dez vezes a cada 45 °C, numa superfície que diminui à medida que os poros
  se fecham; a porosidade é a porosidade mecânica menos o cimento, e a permeabilidade a acompanha. O arenito da
  biblioteca tem 65 % de grãos de quartzo, o arenito argiloso a metade.
* **Pressão a partir da porosidade.** Uma porosidade medida dá, pela tendência da sua litologia, a tensão efetiva
  que a rocha suportou; a pressão de poros é a litostática do modelo menos essa tensão. Onde a rocha está em
  descarregamento ou cimentada isso dá pressão de menos; o sal e as outras rochas sem tendência não dão nenhuma.

## O que foi verificado

* **Adensamento** de uma camada carregada, drenada no topo e fechada na base, contra a solução em série de
  Terzaghi: dentro de 1 % da carga; uma carga sem fluxo é sustentada inteiramente pela água.
* **O limite hidrostático**: um arenito permeável depositado devagar mantém a pressão hidrostática, e cada célula tem
  a porosidade da história de soterramento na sua profundidade (dentro de 0,003).
* **O limite não drenado**: uma lama impermeável depositada depressa sustenta mais de 95 % da carga na sua água e
  mantém porosidade acima de 0,55; com um limite de fratura de 0,8 a sobrepressão para em 0,8 da carga.
* **Cimentação de quartzo**: a integração passo a passo é igual à forma fechada de Walderhaug para aquecimento
  constante.
* **Viscosidade da água** dentro de 1,5 % dos valores de referência a 20 e 100 °C; **Kozeny–Carman** e **Yang &
  Aplin** iguais às suas fórmulas.
* **A bacia ILLUSTRATIVE**: os arenitos e o calcário ficam perto da hidrostática; o folhelho abaixo do sal, selado
  por ele, chega a cerca de 30 MPa de sobrepressão e mantém porosidades perto de 0,3–0,5. As suas medidas foram
  tiradas do modelo com as permeabilidades padrão e erros de 0,5 MPa e 0,02. Com todas as permeabilidades
  deslocadas dez vezes (fator 0,1), a calibração traz o fator de volta para cerca de 1,4 e o desajuste cai cerca de
  oito vezes.
* **O que os dados não dizem**: na bacia ILLUSTRATIVE a sobrepressão abaixo do sal é controlada pelo selo de sal,
  de modo que a permeabilidade do folhelho sozinha fica mal resolvida — calibrar só o folhelho deixa o seu fator em
  quase qualquer valor entre 1 e 10 com o mesmo desajuste. Um desajuste plano diz que os dados não restringem esse
  fator.

## Por script

```python
m = prj.tempo_example()                       # ILLUSTRATIVE
ph = m.pressure()
print(ph.horizon("Base Salt")["u"][-1])       # sobrepressão hoje, MPa
print(ph.misfit()["by_kind"])                 # n, viés e RMS das pressões e porosidades
m.set_pressure(perm_factor={"*": 0.1})
print(m.calibrate_permeability("*"))          # o fator antes e depois, os desajustes
print(m.predict_pressure([(5500.0, 0.35)]))   # pressão de poros a partir de uma porosidade
print(prj.earth().permeability("sandstone", [0.1, 0.2]))      # m²
m.write_plot("pressao.pdf", kind="pressure", lang="pt")
m.write_plot("sobrepressao.svg", kind="burial_pressure", lang="pt")
m.write_pressure_csv("pressao.csv")
```

## Limites e problemas comuns

* A história é a de um ponto (1D): a água escoa só na vertical; a drenagem lateral ao longo de um arenito inclinado
  vem com o modelo 2D (2.6.0).
* Só o desequilíbrio de compactação é modelado; a sobrepressão pela expansão da água com o calor, pela geração de
  hidrocarbonetos (2.5.0) ou pela transformação dos argilominerais não é.
* O descarregamento é rígido: a rocha não incha nem libera água armazenada.
* As temperaturas vêm da história térmica calculada com a história de soterramento hidrostática; a pequena mudança
  de geometria causada pela sobrepressão não volta para elas.
* O limite de fratura é uma fração simples da sobrecarga efetiva, não um modelo de tensões.
* Um ponto de calibração abaixo da célula mais funda ou acima do fundo do mar fica de fora e é contado num aviso.

## Cobertura

COVERAGE PMB3 (permeabilidade e compactação por tensão efetiva), PMB6 (porosidade reduzida pela cimentação de
quartzo), PMC7 (pressão de poros por desequilíbrio de compactação e a sua história), PMD5 (calibração por pressão e
porosidade; previsão da pressão de poros) — RockFace Tempo 2.4.0.
