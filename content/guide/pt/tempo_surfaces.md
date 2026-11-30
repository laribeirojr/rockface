# RockFace Tempo: superfícies, mapas e a seção de poços

## Para que serve

Um modelo de bacia é feito de **superfícies**: a profundidade de cada horizonte na área. Na aba **Superfícies** do
Tempo você as traz, as faz a partir de pontos ou dos topos dos poços, as combina, as amarra aos poços e as grava; a
aba **Mapa** desenha qualquer uma com as suas curvas de nível e os poços, e a aba **Seção de poços** correlaciona os
topos de vários poços.

## Antes de começar

* O sistema de coordenadas do projeto definido e horizontes com topos em poços que têm posição (*RockFace Tempo: o
  modelo da terra, os poços e a estratigrafia*) — ou a **Bacia ILUSTRATIVA**.
* Grids de outros programas em arquivos de texto **ZMAP+**, **IRAP clássico ASCII** ou **XYZ**.

## Passo a passo

1. **Importar um grid ou pontos…** lê um arquivo ZMAP+ ou IRAP como grid do projeto; um arquivo XYZ de pontos
   esparsos vira um objeto de *pontos*, pronto para ser interpolado.
2. **Interpolação em grid**: escolha os dados (*topos de* um horizonte, ou um objeto de pontos), o **método**, a
   geometria (um grid novo em torno dos dados, com a sua **célula** e **margem**, ou os mesmos nós de um grid
   existente), a **tensão** (só na curvatura mínima), um nome e o horizonte a que pertence, e clique em **Fazer o
   grid**. O relatório dá o desajuste nos pontos; a krigagem grava também o mapa do seu erro-padrão.
3. **Calculadora de mapas**: grid A, uma operação (+, −, ×, ÷, mínimo, máximo, isócora) e grid B ou um número. A
   isócora de dois grids de profundidade é a espessura entre eles (nunca negativa).
4. **Amarrar aos topos dos poços**: uma superfície ligada a um horizonte é corrigida para passar pelos topos desse
   horizonte — o desajuste em cada topo é interpolado e somado, sumindo longe dos poços, e a forma entre os poços se
   mantém. Um grid novo é gravado; o original fica.
5. **Exportar o grid…** grava ZMAP+ (.zmap), IRAP clássico ASCII (.irap) ou XYZ (.xyz), pela extensão.
6. Aba **Mapa**: escolha um grid; **Curvas de nível** e **Intervalo** (automático ou digitado); **Salvar o mapa…**
   grava PDF, DXF, SVG ou PNG, com a barra de cores, os poços, a barra de escala, o norte e o sistema de coordenadas.
7. Aba **Seção de poços**: marque os poços (arraste para reordenar), escolha **Horizontalizar em** um horizonte ou
   deixe em profundidade, **Desenhar a seção** e **Salvar a seção…**. Os intervalos são coloridos por horizonte e os
   topos, ligados de um poço a outro.

## Como funciona

* **Grids.** Um grid é regular — nós em *x0 + i·dx*, *y0 + j·dy*, com rotação opcional — com nós indefinidos onde não
  há dados. Os grids do projeto ficam comprimidos dentro do arquivo do projeto.
* A **curvatura mínima** acha a superfície mais suave que passa pelos pontos (Briggs, 1974), resolvida como um
  problema de mínimos quadrados esparso; a **tensão**, entre 0 e 1, relaxa a curvatura em direção a uma membrana, o
  que evita oscilações entre dados íngremes (Smith & Wessel, 1990). A **triangulação** é linear dentro da envoltória
  dos dados; o **inverso da distância** pondera os pontos mais próximos por uma potência da distância; o **ponto mais
  próximo** copia o valor do ponto mais perto; a **krigagem** usa o variograma ajustado aos pontos (como no modelo 3D
  do RockFace Terra) e dá o seu erro.
* **Amarração**: kriga os desajustes nos topos com média conhecida igual a zero (krigagem simples, covariância
  gaussiana com alcance igual à mediana da distância entre topos vizinhos) e os soma: os topos são honrados e a
  correção some longe dos poços. Com um ou dois topos, a superfície inteira é deslocada pelo desajuste médio.
* **Formatos.** O ZMAP+ é gravado coluna por coluna, da linha de cima para baixo, com o seu valor nulo; o IRAP
  clássico ASCII, linha por linha a partir da origem; os dois são lidos de volta iguais. O XYZ são três colunas
  separadas por espaços, vírgulas ou tabulações.

## O que foi conferido

* Na bacia ILUSTRATIVA, com 80 pontos de uma superfície suave conhecida: curvatura mínima com 1,9 m de RMS e krigagem
  com 3,2 m dentro da envoltória dos dados.
* Amarrar as oito superfícies interpretadas (feitas com um erro suave de até 25 m) aos topos dos seis poços baixou o
  erro de sete delas; o RMS médio na área foi de 7,2 para 6,1 m. Interpolar os desajustes por curvatura mínima piorou
  seis das oito — por isso não é o padrão.
* Grids gravados em ZMAP+ e IRAP e lidos de volta dão os mesmos valores e a mesma geometria; a disposição dos dois
  foi conferida com o código-fonte de um leitor aberto independente.

## Por script

```python
e = prj.earth()
rep = e.grid_points("Topo do Sal", "Topo do Sal (krigado)", method="kriging", cell_m=500, margin_m=2000)
print(rep["n"], rep["misfit_rms"])
e.tie_grid("Top Salt (ILLUSTRATIVE interpretation)")
e.write_grid("Topo do Sal (krigado)", "topo_sal.zmap")
e.import_grid("base.irap", horizon="Base do Sal")
e.write_map("topo_sal.pdf", "Topo do Sal (krigado)")
e.write_section("secao.pdf", ["W-1", "W-2", "W-3"], flatten_on="Topo do Sal")
```

`rf.Grid`, `rf.read_grid`, `rf.write_grid` e `rf.grid_points` funcionam sem projeto.

## Limites e problemas comuns

* A krigagem precisa de um grid sem rotação.
* O CPS-3 ASCII ainda não é lido; exporte-o como ZMAP+ ou IRAP clássico ASCII no outro programa.
* Interpolar fora da envoltória dos dados extrapola (a triangulação deixa indefinido): mantenha a margem modesta.
* Uma superfície sem horizonte não pode ser amarrada: dê o horizonte dela ao fazê-la ou importá-la.

## Cobertura

COVERAGE PMA5 (mapas como entrada do modelo: carregados, criados, editados, reamostrados) — RockFace Tempo 2.1.0.
