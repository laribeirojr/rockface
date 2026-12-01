# RockFace Tempo: o modelo 3D a partir de mapas

## Para que serve

Uma seção conta a história ao longo de uma linha. Um **modelo 3D** conta a história de uma área inteira da bacia: a
geradora está madura no sudeste profundo e imatura no alto a noroeste, uma mudança de fácies atravessa o bloco, a
erosão é mais profunda num flanco, o rifte foi mais estirado de um lado. O calor e a água se movem em todas as
direções, não só ao longo de uma linha. A aba **Modelo 3D** monta o modelo a partir dos mapas do projeto e roda o
soterramento, a temperatura, a maturação, a pressão e a geração de todo o bloco ao longo do tempo. Ela oferece:

* uma **malha de colunas** sobre um retângulo do mapa, com as profundidades dos horizontes lidas das **superfícies de
  profundidade do projeto amarradas aos topos dos poços**;
* **fácies por polígono** e **mapas de fácies** (uma malha de códigos e uma legenda de código para litologia);
* **condições de contorno a partir de mapas**: a paleobatimetria e o fluxo de calor como mapas em idades, o fator de
  estiramento de um rifte e a espessura de uma erosão como mapas;
* calor e sobrepressão **trocados com as colunas vizinhas** (3D), ou cada coluna separada (multi-1D);
* o trabalho que cada coluna faz sozinha rodando em **vários núcleos**;
* a **calibração de um modelo 1D adotada** pelos modelos 2D e 3D, e os **poços extraídos** do bloco e comparados com
  as medições deles;
* em qualquer idade, **mapas** de uma grandeza num horizonte com contornos e os poços, um **bloco-diagrama**
  oblíquo e **cortes** oeste–leste ou sul–norte; o bloco em **VTK** para visualizadores 3D e um CSV dos mapas hoje.

## Antes de começar

* Os horizontes com as idades, uma **superfície de profundidade para cada horizonte** e os poços com os topos
  (*RockFace Tempo: o modelo da terra, os poços e a estratigrafia*), e um modelo 1D com litologias, papéis, eventos e
  ajustes (*RockFace Tempo: litologias e o modelo de bacia* e as páginas seguintes): um modelo 3D parte de um modelo
  1D e herda as camadas e os ajustes dele.
* Os mapas que você quer usar, como malhas do projeto (*Superfícies*): os códigos de fácies, a lâmina d’água ou o
  fluxo de calor em algumas idades, o fator de estiramento, a espessura erodida.
* A **bacia ILLUSTRATIVE** já tem um modelo 3D ILLUSTRATIVE sobre todo o bloco de 40 × 40 km, uma coluna a cada 8 km
  (6 × 6), com mapas inventados: o fator de estiramento do rifte de 2,2 no noroeste a 1,8 no sudeste, o folhelho
  oligocênico erodido de 450 m a 150 m no mesmo sentido, e o arenito argiloso do Mioceno virando folhelho dentro de
  um polígono a leste.

## Passo a passo

1. Aba **Modelo 3D**: escolha o **modelo 3D**, ou **Novo modelo 3D…**: um nome, o modelo 1D de onde vêm as camadas e
   os ajustes, o **espaçamento das colunas** e o retângulo (bordas oeste, sul, leste e norte; de início onde todos os
   horizontes têm superfície).
2. A malha é descrita acima das tabelas: o número de colunas em cada direção, o espaçamento e o tamanho do bloco.
   Mude o **espaçamento das colunas** para amostrar o bloco de novo; **Ler de novo as superfícies** depois de mudar as
   superfícies ou os topos.
3. **Calor e pressão**: *trocados com as colunas vizinhas (3D)* ou *cada coluna separada (multi-1D)*. **Processos**:
   quantos processos fazem o trabalho que cada coluna faz sozinha (1, ou *um por núcleo*).
4. **Fácies por polígono**: uma linha por polígono — a camada, os vértices como `x y; x y; x y` no sistema de
   coordenadas do projeto, e a litologia dentro dele.
5. **Mapas de fácies**: uma linha por camada — a malha de códigos e a legenda `1: sandstone; 2: shale`.
6. **Condições de contorno a partir de mapas**: uma linha por mapa — o que ele é, a idade (Ma) para a lâmina d’água e
   o fluxo de calor ou o horizonte de uma erosão (vazio para β), e a malha.
7. **Adotar a calibração**: escolha um modelo 1D calibrado; o fator de fluxo de calor, o rifte e os fatores de
   permeabilidade dele passam a ser os do modelo 3D.
8. **Salvar e calcular**. O resumo traz, sobre o bloco hoje, a faixa de temperatura no topo de cada camada e da taxa
   de transformação das geradoras; depois, em cada poço dentro do bloco, o desajuste da coluna mais próxima frente às
   medições guardadas nos modelos 1D do poço (número, rms e viés das temperaturas, %Ro, pressões e porosidades); e os
   avisos com o número de colunas em que valem.
9. Nos dois painéis escolha a **figura** — um mapa num horizonte (escolha o horizonte), o bloco, ou um corte
   (oeste–leste ou sul–norte, e qual linha ou coluna) — e mova o controle de **idade**; **Salvar o gráfico…** grava em
   PDF, DXF, SVG ou PNG. **Exportar o bloco (VTK)…** grava o bloco na idade do painel de baixo; **Exportar os mapas
   hoje (CSV)…** grava, por coluna, a profundidade, a temperatura, o %Ro e a sobrepressão de cada horizonte.

## Como funciona

* **A malha.** O retângulo é dividido em nx × ny colunas, a primeira e a última nas bordas. A profundidade de cada
  horizonte em cada coluna é lida da superfície de profundidade dele depois de amarrada aos topos dos poços: os
  desajustes nos topos são krigados e somados, de modo que o modelo honra os topos e mantém a forma da superfície
  entre os poços (como nas superfícies de *RockFace Tempo: o modelo da terra*). Um horizonte acima do que está sobre
  ele deixa ali uma camada de espessura nula (um aviso).
* **Cada coluna** é um modelo 1D: as camadas com as espessuras da coluna; a litologia do primeiro polígono que contém
  a coluna, senão a do mapa de fácies (o código do nó mais próximo), senão a da própria camada; as erosões com a
  espessura lida do mapa delas (nenhuma onde é zero); a lâmina d’água e o fluxo de calor lidos dos mapas em cada idade
  (uma tabela por coluna), ou a lâmina d’água do modelo 1D escalada à lâmina d’água atual da coluna; o fator de
  estiramento de um rifte lido do mapa dele. A compactação é vertical; todas as colunas compartilham os passos de
  tempo.
* **Calor e sobrepressão em 3D.** Cada passo de tempo resolve, de forma implícita e num só sistema, a condução (e o
  fluxo de compactação) de cada coluna e entre as células de cada coluna e das quatro vizinhas, leste–oeste e
  norte–sul. Duas células trocam pela parte dos lados que se sobrepõe em profundidade: por unidade de área da coluna,
  a condutância é a sobreposição × a média harmônica das duas condutividades (ou k/μ para a água) ÷ o quadrado do
  espaçamento naquela direção — o fluxo de dois pontos dos volumes finitos em colunas não alinhadas em profundidade
  (Hantschel & Kauerauf 2009). Os lados do bloco são fechados. As espessuras de sólidos de todas as colunas são
  corrigidas juntas até a rodada acoplada reproduzir cada espessura atual a 1 m.
* **Maturação e geração** da 2.3.0 e da 2.5.0 em cada coluna, sobre as temperaturas 3D.
* **Vários núcleos.** A compactação, a geração e, em multi-1D, toda a rodada de cada coluna são independentes; são
  repartidas entre processos, cada um lendo o arquivo do projeto. O calor e a pressão acoplados são um sistema por
  passo de tempo e rodam num processo. A resposta é a mesma com um processo ou com vários.
* **Poços e calibração.** A coluna mais próxima de um poço o representa. As medições dos modelos 1D do poço
  (temperaturas, refletâncias, pressões, porosidades) são comparadas com essa coluna nas profundidades delas. *Adotar
  a calibração* copia o fator de fluxo de calor, o rifte e os fatores de permeabilidade do modelo 1D: as tendências
  calibradas em 1D passam aos modelos 2D e 3D.
* **O bloco em VTK.** Cada célula presente na idade é um hexaedro (o quadrado da coluna, o topo e a base, z para cima
  em metros) com a camada, a temperatura, o %Ro, a sobrepressão, a porosidade e a taxa de transformação, no formato
  VTK clássico que o ParaView e outros visualizadores 3D leem.

## O que foi verificado

* **A condução 3D estacionária** frente à forma fechada para um bloco aquecido por baixo por um fluxo de calor que
  varia como um cosseno nas duas direções (topo a temperatura fixa, lados fechados), em 24 × 16 colunas de 50
  células: a parte lateral da temperatura concorda a 2,4·10⁻⁴ do seu tamanho.
* **Colunas idênticas dão a resposta 1D**: quatro colunas iguais trocando calor e água têm as temperaturas da rodada
  1D a 10⁻¹⁰ °C e a sobrepressão dela a 0,001 MPa (os sólidos ajustados na rodada acoplada).
* **Vários processos dão a mesma resposta** que um, valor a valor.
* **Os mapas chegam às colunas**: no bloco ILLUSTRATIVE o canto noroeste tem 450 m de Oligoceno erodido e fator de
  estiramento 2,2, o canto sudeste 150 m e 1,8; o Mioceno é folhelho dentro do polígono a leste; um mapa de fácies e
  mapas de fluxo de calor em duas idades dão a cada coluna a sua litologia e a sua tabela.
* **A troca suaviza as mudanças laterais**: no bloco ILLUSTRATIVE (36 colunas a 8 km) o maior degrau de temperatura
  entre colunas vizinhas no topo da geradora é de 16,4 °C com cada coluna separada e de 12,7 °C com o calor trocado;
  hoje ali a temperatura vai de 80 a 132 °C e a taxa de transformação de 27 a 94 %.
* **Os poços**: em T1, a 5,7 km da coluna mais próxima dessa malha, a coluna frente às medições ILLUSTRATIVE dá rms
  de 4,1 °C, 0,05 %Ro, 2,1 MPa e 0,05 de porosidade.
* Todo o bloco ILLUSTRATIVE leva cerca de 45 s em dois núcleos.

## Por script

```python
import rockface.api as rf


def main():
    prj = rf.create("basin.rockface")
    m = prj.tempo_example()                                # ILLUSTRATIVE
    b = prj.tempo_model3d_example()                        # 6 × 6 colunas
    b.set_block(workers=0)                                 # um processo por núcleo
    bh = b.model3d()                                       # calor e sobrepressão trocados (3D)
    print(bh.horizon_map("Base Salt", "tr"))               # (ny, nx) hoje
    print(b.well_misfits())
    b.write_plot("tr.pdf", kind="map_tr", horizon="Base Salt", lang="pt")
    b.write_plot("bloco.svg", kind="block_temperature", age=66, lang="pt")
    b.write_plot("corte.png", kind="cut_ro", line="y", lang="pt")
    b.write_vtk("bloco.vtk")
    n = prj.new_model3d("ILLUSTRATIVE area", box=[405000, 7605000, 435000, 7635000], spacing_m=5000, like=m)
    n.set_facies_polygons("Top Miocene", [{"polygon": [(425000, 7600000), (440000, 7600000), (440000, 7640000)],
                                           "lithology": "shale"}])
    n.set_maps(beta="Rift stretching factor (ILLUSTRATIVE)")
    n.adopt_calibration(m)


if __name__ == "__main__":                                  # necessário quando se pedem vários processos
    main()
```

## Limites e problemas comuns

* Cada coluna leva cerca de um segundo; um espaçamento fino multiplica o tempo (no máximo 2500 colunas). O calor e a
  pressão acoplados rodam num processo, então mais núcleos encurtam só parte da rodada.
* As colunas são verticais e ficam nas posições do mapa; as falhas estão presentes pelos rejeitos das superfícies,
  não como corpos com propriedades próprias (falhas que deixam ou não passar fluidos vêm com a migração, 2.9.0); sal
  que flui e restauração estrutural vêm com os módulos especiais (2.10.0).
* A condutividade e a permeabilidade são iguais em todas as direções, e os lados do bloco são fechados.
* A fácies é dada por camada, por polígono ou mapa: uma malha 3D de células com fácies própria (um modelo
  geocelular) ainda não é lida.
* O RockFace não tem sísmica: os resultados são mostrados com os poços e os mapas do projeto.
* Os resultados são calculados de novo quando pedidos, não ficam guardados no projeto; o bloco e os mapas podem ser
  exportados.
* A migração do petróleo expulso vem na 2.8.0–2.9.0.

## Cobertura

COVERAGE PMA7 (o modelo 3D a partir de mapas e os mapas de fácies; propriedades de falhas com a migração), PMC8
(multi-1D e a simulação 3D completa), PMC10 (vários núcleos), PMJ4 (poços extraídos, calibração passada do 1D), PMJ3,
PMJ5 e PMJ6 em parte — RockFace Tempo 2.7.0.
