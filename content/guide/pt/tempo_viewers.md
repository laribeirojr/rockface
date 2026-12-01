# RockFace Tempo: a vista 3D interativa, os resultados sobre a sísmica e modelos geocelulares

## Para que serve

Os resultados de um modelo de bacia são lidos junto com o que o projeto já tem. O RockFace Tempo:

* gira um **modelo 3D numa vista interativa** — em qualquer idade, de qualquer direção, cortado por fatias, colorido
  por camada ou por um resultado;
* desenha os resultados de uma seção sobre a sua **sísmica** (um arquivo SEG-Y): os horizontes do modelo, os contornos
  de temperatura, refletância, sobrepressão ou transformação, e os poços perto da linha;
* leva um **modelo geocelular** (uma malha de pontos de canto com suas fácies e propriedades, como gravam os programas
  de modelagem de reservatório) para um modelo 3D, para que o modelo direto rode com as suas fácies.

## Antes de começar

* Um **modelo 3D** para a vista e a malha geocelular, uma **seção** (ou um corte de um modelo 3D) para a sísmica (*o
  modelo 2D numa seção*, *o modelo 3D a partir de mapas*).
* Um arquivo SEG-Y: em profundidade (m), ou em tempo duplo (ms) com uma tabela tempo–profundidade.
* Um arquivo GRDECL (SPECGRID, COORD, ZCORN, ACTNUM e propriedades como FACIES, PORO, NTG) nas coordenadas e
  profundidades do projeto.

## Passo a passo

1. Aba **Modelo 3D**, **Salvar e calcular** (ou a história já calculada), depois **Vista 3D interativa…**: arraste sobre o bloco
   para girá-lo, a roda para ampliar; à direita a grandeza, o passo de tempo, o exagero vertical (automático ou
   digitado) e as quatro fatias (oeste, leste, sul, norte) que cortam o bloco para mostrar o seu interior; **Restaurar a
   vista**; **Salvar o gráfico…** grava a vista em PDF, SVG ou PNG.
2. Aba **Seção (2D)**, **Sobre a sísmica…**: o arquivo SEG-Y, o seu eixo vertical (profundidade, ou tempo com a tabela
   como `0 1800; 2000 3500; 4000 7000` — pares de milissegundos e metros), o resultado cujos contornos são desenhados;
   **Mostrar**. **Guardá-la com a seção** grava o lugar do arquivo e o eixo no modelo. Na aba do modelo 3D, **Corte
   sobre a sísmica…** faz o mesmo ao longo do corte do gráfico de baixo.
3. Aba **Modelo 3D**, **Modelo geocelular…**: a malha; **Ler a malha** lista o seu tamanho, as células ativas e as
   propriedades; a propriedade de fácies e, com **+**, a litologia de cada código de fácies (os códigos não listados
   mantêm a litologia da camada); as propriedades a guardar como mapas (`PORO, NTG`); opcionalmente a razão net/gross e
   a porosidade do carreador a partir de NTG e PORO; **Levar ao modelo**. Calcule o modelo de novo para usá-las.

## Como funciona

* **Vista 3D.** Uma projeção ortográfica com o azimute do observador (0° a partir do sul, no sentido horário) e a
  elevação; só as faces voltadas para o observador são desenhadas, da mais distante para a mais próxima (o algoritmo do
  pintor: Newell, Newell & Sancha 1972). As fatias mantêm uma faixa de colunas em x e em y, e as faces cortadas mostram
  o interior.
* **SEG-Y.** O RockFace lê e grava os arquivos com código próprio segundo o padrão da SEG (SEG Y rev 1, 2002): o
  cabeçalho textual (EBCDIC ou ASCII), o cabeçalho binário (intervalo de amostragem, amostras por traço, formato das
  amostras: ponto flutuante IBM ou IEEE, inteiros de 4, 2 ou 1 byte), e de cada cabeçalho de traço o escalar das
  coordenadas, a posição do CDP (ou a da fonte), os números de inline e crossline e o atraso. Os traços perto da linha
  (a menos de duas vezes o seu espaçamento, pelo menos 100 m) são postos na sua distância ao longo dela; uma seção em
  tempo é convertida em profundidade pela tabela (estendida nas pontas com a velocidade do último intervalo).
* **Contornos.** Em cada coluna da seção, a profundidade em que o resultado de hoje cruza cada nível; os horizontes são
  os do modelo hoje.
* **Sísmica ILUSTRATIVA.** `example_seismic` (por script) grava uma seção sintética em profundidade do próprio modelo: a
  impedância acústica de cada camada pela sua litologia e porosidade (Gassmann sobre o arcabouço de porosidade
  crítica, como na geomecânica), interpolada entre as colunas, os coeficientes de reflexão (Z2 − Z1)/(Z2 + Z1)
  convolvidos com uma ondaleta de Ricker de 120 m (Ricker 1953). É um sismograma sintético, não uma linha registrada.
* **Malhas geocelulares.** O arranjo de pontos de canto do OPM Flow Reference Manual (2023): os pilares de COORD, as
  oito profundidades de canto de ZCORN, um valor por célula nas propriedades (repetições como `n*v`). Em cada coluna do
  modelo 3D é tomada a coluna de células ativas mais próxima; em cada camada, as células cujo centro fica entre o topo
  e a base dela dão a fácies (o código mais frequente) e cada propriedade (a média). As fácies viram um mapa de fácies
  da camada — uma malha de códigos com a litologia de cada um — e as propriedades viram malhas do projeto.

## O que foi verificado

* **Vista 3D**: os eixos da tela são ortonormais; do sul só a face sul dos lados é desenhada (leste e oeste ficam de
  perfil, o norte fica atrás), toda célula do topo aparece vista de cima, as faces vêm da mais distante para a mais
  próxima, e fatias de 3 × 4 colunas deixam 12 células de topo e faces cortadas.
* **SEG-Y**: o número IBM do exemplo clássico, C276A000 em hexadecimal, é −118,625 nos dois sentidos; arquivos IEEE e
  IBM gravados e lidos de volta dão os traços, as coordenadas (com escalar −100), o intervalo de amostragem, o atraso e
  o cabeçalho textual; os traços são postos na sua distância ao longo de uma linha e um traço fora dela fica de fora;
  uma tabela tempo–profundidade de 2000 m/s converte as amostras exatamente.
* **Sísmica ILUSTRATIVA**: na seção ILUSTRATIVA a reflexão mais forte perto do Top Salt (halita contra creta) fica a
  menos de 12 m do horizonte do modelo em traços do início, do meio e do fim da linha; o contorno de 80 °C fica onde a
  temperatura da coluna é 80 °C (dentro de 0,5 °C).
* **Malhas geocelulares**: uma coluna de duas células sobre pilares inclinados dá os centros da geometria de pontos de
  canto, a célula inativa e o valor padrão (`1*`); uma malha gravada e lida de volta é a mesma; uma malha com COORD
  curto é recusada. Sobre o modelo 3D ILUSTRATIVO, uma malha com folhelho (código 2) a leste do meio no Mioceno torna o
  Mioceno folhelho exatamente nas colunas a leste do meio e deixa as outras como estavam; PORO e NTG viram malhas, e o
  carreador toma a razão net/gross e a porosidade médias.

## Por script

```python
b = prj.tempo_model3d_example()                            # ILUSTRATIVO
b.view3d_plot("bloco.pdf", key="temperature", az=140, el=28, slices=(0, 3, 1, None))
g = b.example_geocellular("modelo.grdecl", codes={"Top Miocene": (2, 420000.0)})
a = b.geocellular(g, legend={2: "shale"}, props=("PORO",), carrier=True)
print(a.facies_maps, a.carrier)
s = prj.tempo_section_example()
f = s.example_seismic("linha.sgy")
s.set_seismic(str(f), "depth")
v = s.seismic_view(key="ro")
s.special_plot(v, "na_sismica.pdf", "seismic_section")
seis = prj.read_segy(f, "depth")
print(seis.summary())
```

## Limites e problemas comuns

* A vista 3D desenha as faces externas e cortadas do bloco com cores chapadas; serve para olhar e salvar imagens, não
  para interpretar dentro do programa. Para renderização de volume, o VTK do bloco vai para o ParaView.
* O RockFace não interpreta sísmica: os horizontes são os do modelo. Uma linha SEG-Y precisa estar nas coordenadas do
  projeto; traços a mais de duas vezes o seu espaçamento da linha não aparecem. Uma seção em tempo precisa de uma
  tabela tempo–profundidade.
* A malha geocelular é amostrada nas colunas e camadas do modelo (o modelo não toma as suas células uma a uma); uma
  camada só ganha um mapa de fácies onde aparece um código da legenda. A malha precisa estar nas coordenadas e nas
  profundidades TVDSS do projeto; MAPAXES girados não são aplicados.

## Cobertura

COVERAGE PMJ3 (visualizadores 2D e 3D com sobreposições no tempo: a vista 3D interativa), PMJ5 (resultados mostrados
com a sísmica e os dados de poço) e PMJ6 (modelos geocelulares levados à modelagem direta) — RockFace Tempo 2.11.0.
