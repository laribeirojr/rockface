# RockFace Terra: poços de monitoramento, níveis d'água e o mapa potenciométrico

## Para que serve

Registrar como foi construído um **poço de monitoramento**, **piezômetro**, **poço de vapor** ou **poço de produção**,
conferir a construção com o furo e seus níveis d'água, desenhar o **perfil construtivo** ao lado das camadas da
sondagem (PDF e DXF) e fazer o **relatório** do poço com o mapa de localização e as fotografias. Com as leituras de
todas as campanhas, ver os **níveis d'água** numa tabela e em **hidrogramas**, e desenhar o **mapa potenciométrico** de
uma campanha — as linhas equipotenciais e a direção do fluxo — em PDF (A4 ou A3) ou em DXF com coordenadas UTM.

## Antes de começar

Uma obra com poços (tipo PM, PZ, PMV ou PP) e suas camadas. Para os níveis e o mapa, leituras de nível d'água com
**campanha** (aba Furo ou importação AGS/CSV); o mapa precisa de pelo menos três poços lidos na campanha.

## Passo a passo

1. Escolha o poço na lista e abra a aba **Poços → Perfil construtivo**.
2. Preencha os diâmetros da perfuração e do tubo, a ranhura, o grão do pré-filtro, a altura acima do terreno, a
   profundidade do selo superficial e o método de perfuração.
3. Na tabela, informe o topo e a base (m abaixo do terreno) de cada parte construída: tubo liso (topo negativo é a
   parte acima do terreno), filtro, decantador, pré-filtro, bentonita, calda, a ponteira de um poço de vapor, um
   pré-filtro fino ou uma areia de transição. Deixe a linha vazia quando a parte não existe.
4. **Salvar**. A caixa abaixo lista as conferências; o desenho à direita é refeito.
5. **Desenho (PDF)…** ou **Desenho (DXF)…** grava o perfil construtivo; **Fotografias…** guarda fotos do poço;
   **Relatório (PDF)…** grava o desenho e uma folha com o mapa de localização, as coordenadas, as conferências e até
   quatro fotografias.
6. **Níveis d'água**: uma linha por poço, uma coluna por campanha com a carga (m) e, entre parênteses, a profundidade
   da água abaixo do terreno. **Hidrogramas (PDF)…** desenha as cargas no tempo com a tabela.
7. **Mapa potenciométrico**: escolha a campanha, a equidistância (vazia para automática), a interpolação e o papel, e
   clique **Desenhar**; **Mapa (PDF)…** ou **Mapa (DXF)…** grava o mapa. A **Krigagem** (1.22.0) ajusta um
   variograma às cargas, com tendência linear onde elas mostram uma, e **Mostrar → O mapa de erro** desenha o
   desvio-padrão da krigagem no lugar das cargas (veja *RockFace Terra: o modelo 3D com incerteza*).

## Opções

| Campo | O que muda |
|---|---|
| Equidistância | O espaçamento das linhas equipotenciais (m de carga); vazia: cerca de oito linhas na faixa, arredondada para 1, 2, 2,5 ou 5 × 10ⁿ |
| Interpolação | Linear nos triângulos entre os poços, ou inverso da distância (potência 2); as duas só dentro da envoltória dos poços |
| Papel | A4 ou A3 paisagem |

## Como funciona

* **Conferências**: o filtro dentro do furo e alcançando os níveis lidos (num poço de monitoramento), o pré-filtro em
  volta de todo o filtro, a bentonita acima do pré-filtro sem sobrepô-lo, o selo superficial, o decantador abaixo do
  filtro, o tubo mais estreito que a perfuração, a ponteira de um poço de vapor. Tubo diferente de 50 mm ou ranhura
  diferente de 0,50 mm aparece como informação: a NBR 15495-1 (2007) indica esse material-padrão, mas o desenho segue o
  que foi construído.
* **Desenho**: a moldura, o cabeçalho, a escala de profundidade e as camadas do boletim de sondagem, com o poço em
  escala na coluna do meio (parte acima do terreno, selo, calda, bentonita, pré-filtro, tubo, filtro ranhurado,
  decantador) e os níveis d'água das campanhas. O DXF guarda cada elemento na sua camada (WELL, WELL_FILL, SCREEN,
  WATER…).
* **Carga** = cota do terreno − profundidade da água abaixo do terreno; uma leitura a partir da boca do tubo é
  convertida em profundidade abaixo do terreno com a altura do tubo.
* **Mapa**: as cargas são interpoladas numa grade de 120 × 120; as linhas vêm da grade (marching squares) e são
  cortadas onde sairiam da envoltória dos poços; as setas apontam no sentido do gradiente (−∇h). O DXF está nos metros
  UTM da obra e se sobrepõe à planta.

## Por script

```python
s = prj.terra_site("ILLUSTRATIVE Terra site 11")
s.set_well_construction("PM-03", screen={"top_m": 0.8, "bottom_m": 5.5}, slot_mm=0.5)
print(s.well_checks("PM-03"))
s.well_drawing("PM-03", "PM-03.dxf"); s.well_report("PM-03", "PM-03.pdf")
tab = s.monitoring(); s.hydrographs("niveis.pdf")
pm = s.potentiometric(tab["campaigns"][0], interval=0.5)
s.potentiometric_map(tab["campaigns"][0], "mapa.pdf", paper="A3"); s.potentiometric_map(tab["campaigns"][0], "mapa.dxf")
```

## Limites e problemas comuns

* "Um mapa potenciométrico precisa de pelo menos três poços lidos na campanha": leia mais poços ou escolha outra
  campanha.
* O mapa não extrapola: fora da envoltória dos poços não há linhas. Ponha poços nas bordas da área a mapear.
* Um poço jorrante (artesiano) lido sem pressão não tem carga e fica fora do mapa.
* Poços com filtro em aquíferos diferentes não devem ir no mesmo mapa: escolha os poços por tipo (PM, PZ) e campanha.

## Cobertura

COVERAGE E23 (construção de poços de monitoramento e piezômetros), E24 (poços de vapor), E25 (o perfil construtivo,
PDF e DXF), E26 (o relatório do poço com fotografias e mapa de localização), GL3 (níveis d'água por campanha,
hidrogramas e o mapa potenciométrico) — RockFace Terra 1.8.0.
