# RockFace Tempo: o modelo 2D numa seção

## Para que serve

Um modelo 1D conta a história de um ponto. Um **modelo de seção** conta a história de uma linha inteira através da
bacia: camadas que afinam, se acunham ou mudam de fácies, um almofadão de sal, uma erosão mais profunda de um lado,
um fluxo de calor que muda ao longo da linha. O calor e a água não se movem só para cima e para baixo: movem-se
também para o lado, de uma coluna quente para uma fria, de um folhelho sobrepressurizado para um que drena. A aba
**Seção (2D)** monta o modelo ao longo de uma linha e roda o soterramento, a temperatura, a maturação, a pressão e a
geração de toda a seção ao longo do tempo. Ela oferece:

* a **linha** por poços (as profundidades amarradas aos topos deles) ou por pontos, cortada em **colunas** a um
  espaçamento regular;
* as profundidades dos horizontes pelas **superfícies** do projeto ou por **marcações de profundidade** lidas de um
  CSV (de uma interpretação sísmica ou de outra fonte);
* **fácies por região** (a litologia de uma camada muda ao longo da linha), uma **erosão** cuja espessura muda ao
  longo da linha e **condições de contorno ao longo da linha**: o fator de estiramento de um rifte, o fluxo de calor e
  a paleobatimetria;
* calor e sobrepressão **acoplados entre as colunas** (2D), ou cada coluna separada (multi-1D), para comparar;
* a seção em qualquer idade colorida por camada, litologia, temperatura, refletância da vitrinita, sobrepressão,
  porosidade ou taxa de transformação, e qualquer desses valores ao longo dos horizontes.

## Antes de começar

* Os horizontes com as idades, as superfícies de profundidade e os poços com os topos (*RockFace Tempo: o modelo da
  terra, os poços e a estratigrafia*), e um modelo 1D com litologias, papéis, eventos e ajustes (*RockFace Tempo: litologias e o modelo de
  bacia* e as páginas seguintes): uma seção parte de um modelo 1D e herda as camadas e os ajustes dele.
* A **bacia ILLUSTRATIVE** já tem uma seção ILLUSTRATIVE pelos poços T2, T1 e T5 (32 km, uma coluna a cada 2 km), com
  mudanças laterais inventadas: o arenito argiloso do Mioceno vira folhelho depois de 22 km, o folhelho oligocênico
  erodido tem 450 m no noroeste e 150 m no sudeste, e o rifte é estirado por 2,2 no noroeste e 1,8 no sudeste.

## Passo a passo

1. Aba **Seção (2D)**: escolha o **modelo de seção**, ou **Nova seção…**: um nome, o modelo 1D de onde vêm as camadas
   e os ajustes, o **espaçamento das colunas** e a linha — marque os poços na ordem da lista, ou digite pontos como
   `x, y; x, y` no sistema de coordenadas do projeto.
2. A linha é descrita acima das tabelas: o comprimento, o número de colunas, o espaçamento, os poços nela e o número
   de marcações de profundidade. Mude o **espaçamento das colunas** para amostrar a linha de novo.
3. **Calor e pressão**: *acoplados entre as colunas (2D)* ou *cada coluna separada (multi-1D)*.
4. **Marcações de profundidade (CSV)…** lê um arquivo com as colunas `horizon`, `distance_m` e `depth_m` (TVDSS); os
   horizontes com marcações seguem-nas, os outros ficam com as superfícies. **Voltar às superfícies** remove as
   marcações.
5. **Fácies por região**: uma linha por região — a camada, de e até (km ao longo da linha) e a litologia ali.
6. **Erosão ao longo da linha**: linhas com o horizonte erodido, a distância (km) e a espessura erodida ali (m),
   interpoladas entre as linhas; onde ela é zero a erosão não acontece.
7. **Condições de contorno ao longo da linha**: linhas com a condição, a distância (km) e o valor — o fator de
   estiramento β (um número, para um rifte), ou uma tabela `idade: valor; idade: valor` para o fluxo de calor (Ma:
   mW/m²) ou a paleobatimetria (Ma: m). Entre duas linhas os valores são interpolados; antes da primeira e depois da
   última, mantidos.
8. **Salvar e calcular**. A seção roda coluna por coluna (alguns segundos por coluna); o resumo traz a faixa de
   temperatura no topo de cada camada e da taxa de transformação das rochas geradoras ao longo da linha hoje, e os
   avisos com o número de colunas em que valem.
9. Nos dois painéis escolha a **figura** — a seção colorida por uma grandeza, ou uma grandeza ao longo dos horizontes
   — e mova o controle de **idade** para ver a seção em qualquer passo de tempo; **Salvar o gráfico…** grava em PDF,
   DXF, SVG ou PNG. **Exportar a seção hoje (CSV)…** grava, por coluna, a profundidade, a temperatura, o %Ro e a
   sobrepressão de cada horizonte.

## Como funciona

* **A linha e as colunas.** A linha é cortada em colunas igualmente espaçadas ao longo dela, cada uma na sua posição
  no mapa. Em cada coluna a profundidade de cada horizonte vem da superfície dele; nos poços da linha, a diferença
  entre o topo e a superfície é espalhada ao longo da linha por interpolação linear entre os poços e mantida antes do
  primeiro e depois do último, de modo que a seção respeita os topos. As marcações de um horizonte, interpoladas ao
  longo da linha, tomam o lugar da superfície dele. Um horizonte acima do que está sobre ele dá ali uma camada sem
  espessura (um aviso).
* **Cada coluna** é um modelo 1D: as camadas com as espessuras e as litologias da coluna, as erosões com a espessura
  ali, a lâmina d'água da coluna (a tabela do modelo 1D escalada para terminar na lâmina d'água atual da coluna, ou os
  controles ao longo da linha), o fluxo de calor dela (os controles, o β ao longo da linha, ou o mapa de fluxo de calor
  do projeto lido na coluna). A compactação é vertical, como no 1D; todas as colunas compartilham os passos de tempo.
* **Calor em 2D.** Cada passo de tempo resolve, de forma implícita, a condução da 2.3.0 em cada coluna e entre as
  células de colunas vizinhas. Duas células de colunas vizinhas trocam calor pela parte dos lados que se sobrepõe em
  profundidade: por unidade de área da coluna, a condutância é a sobreposição × a média harmônica das duas
  condutividades ÷ o quadrado do espaçamento das colunas. É o fluxo de dois pontos dos volumes finitos numa malha cujas
  colunas não se alinham em profundidade (Hantschel & Kauerauf 2009). As pontas da seção são fechadas: nem
  calor nem água as atravessam. A condutividade é a mesma em todas as direções.
* **Sobrepressão em 2D.** O fluxo de compactação da 2.4.0 em cada coluna e, do mesmo modo, o fluxo entre as células
  sobrepostas de colunas vizinhas com a condutância hidráulica k/μ. O fluxo lateral é movido só pela sobrepressão, já
  que a pressão hidrostática depende apenas da profundidade. As espessuras de sólido de todas as colunas são corrigidas
  juntas até a rodada acoplada reproduzir cada espessura atual (e cada espessura erodida no início da erosão) a 1 m.
* **Maturação e geração** da 2.3.0 e da 2.5.0 em cada coluna, sobre as temperaturas em 2D.
* **Multi-1D.** Com cada coluna separada, cada coluna roda exatamente como um modelo 1D: a olhada rápida, e a
  referência que mostra o que o acoplamento muda.

## O que foi verificado

* **Condução 2D estacionária** contra a forma fechada de um bloco aquecido por baixo por um fluxo de calor que muda ao
  longo dele como um cosseno (topo a temperatura fixa, lados fechados): a parte lateral da temperatura concorda dentro
  de 1·10⁻⁵ do seu tamanho.
* **Colunas idênticas dão a resposta 1D**: uma seção cujas colunas são todas iguais tem, em cada coluna, as
  temperaturas do modelo 1D até 10⁻⁷ °C e a sobrepressão dele até 1 Pa.
* **O acoplamento espalha as mudanças laterais**: na seção ILLUSTRATIVE, a mudança de fácies do Mioceno a 22 km faz um
  degrau de 10,4 °C entre duas colunas no topo da rocha geradora quando cada coluna roda separada, e de 2,5 °C quando o
  calor passa entre elas; a sobrepressão abaixo do sal varia menos ao longo da linha (28,0–29,6 MPa contra
  27,8–30,8 MPa).
* **A seção**: as profundidades nos poços T2 e T5 são iguais aos topos deles; a erosão, as fácies e o fator de
  estiramento de cada coluna seguem os valores ao longo da linha; a taxa de transformação da rocha geradora vai de 42 a
  54 % ao longo da linha hoje.

## Por script

```python
s = prj.tempo_section_example()                            # ILLUSTRATIVE
sh = s.section()                                           # acoplado (2D)
print(sh.horizon_values("Base Salt", "temperature"))      # °C por coluna hoje
one = s.section(coupling="1d")                             # cada coluna separada
s.write_plot("secao.pdf", kind="section_temperature", age=66, lang="pt")
s.write_plot("ao_longo.svg", kind="along_tr", lang="pt")
n = prj.new_section("ILLUSTRATIVE linha", points=[(405000, 7615000), (435000, 7615000)], spacing_m=2000,
                    like=prj.tempo_example())
n.set_picks("marcacoes.csv")
n.set_facies("Top Miocene", [(15000, 30000, "shale")])
n.set_lateral(heat_flow=[{"distance_m": 0, "table": [(0, 55)]}, {"distance_m": 30000, "table": [(0, 70)]}])
n.write_section_csv("secao_hoje.csv")
```

## Limites e problemas comuns

* Uma seção leva alguns segundos por coluna; um espaçamento fino numa linha longa multiplica o tempo.
* As colunas são verticais e ficam nas suas posições no mapa: falhas que deslocam a rocha para o lado, sal que flui e
  restauração estrutural vêm com os módulos especiais (2.10.0).
* A condutividade e a permeabilidade são as mesmas em todas as direções (ainda sem anisotropia), e o fluxo lateral usa
  a sobreposição das células, uma aproximação onde as camadas mergulham muito.
* As pontas da seção são fechadas; o calor ou a água que sairiam por elas ficam dentro.
* Os dados medidos de um poço não são comparados com a seção (as colunas dos poços vêm com o modelo 3D e os poços
  extraídos dele, 2.7.0).
* A migração do petróleo expulso ao longo da seção vem na 2.8.0–2.9.0.

## Cobertura

COVERAGE PMA6 (o modelo 2D numa seção: geometria, fácies por região, condições de contorno) e PMC8 em parte (multi-1D
e a simulação completa em 2D; 3D na 2.7.0) — RockFace Tempo 2.6.0.
