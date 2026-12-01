# RockFace Tempo: fácies a partir de perfis e da sísmica

## Para que serve

Uma camada de um modelo de bacia tem uma só litologia até você dizer o contrário. Dois tipos de dado dizem melhor: o
**perfil de raios gama** de um poço, que separa argila de rocha limpa metro a metro, e um **mapa de impedância
sísmica**, que mostra onde uma camada muda lateralmente. A aba **Módulos especiais**, **Fácies**, os transforma em
litologias:

* **Litofácies a partir de um perfil** (modelo 1D): o volume de argila de cada amostra, sua classe (arenito, arenito
  argiloso, folhelho) e, para cada camada clástica, uma litologia própria — uma **litologia de folhelho** com sua
  própria fração de argila, ou uma mistura de arenito e folhelho nas proporções do seu volume de argila — salvas no
  projeto e dadas às camadas.
* **Fácies a partir da sísmica** (seção ou modelo 3D): em cada coluna a litologia candidata cuja impedância naquela
  profundidade é a mais próxima da do mapa, gravada como regiões de fácies da camada (seção) ou como mapa de fácies
  com sua legenda (modelo 3D).

## Antes de começar

* Para perfis: um **modelo 1D no poço** e o perfil de raios gama num CSV de duas colunas, TVDSS (m) e GR (API), uma
  amostra por linha (uma linha de cabeçalho é pulada).
* Para a sísmica: uma **seção** ou um **modelo 3D** e um **mapa de impedância** da camada no projeto (uma malha de uma
  inversão sísmica, importada em *RockFace Tempo: o modelo da terra, os poços e a estratigrafia*); se não estiver em
  kg/m²/s, o fator que o converte.

## Passo a passo

1. Aba **Módulos especiais**, **Modelo**, depois **Fácies**.
2. **Abrir um perfil de raios gama…**, o método do **volume de argila** (*linear*, *Larionov, rochas terciárias*,
   *Larionov, rochas mais antigas*, *Clavier*), as linhas **limpa** e **de argila** (0: os percentis 5 e 95 do perfil)
   e se as litologias vão **para o modelo**. **Litofácies do perfil** desenha o volume de argila colorido pela classe
   ao lado das camadas e lista o volume de argila médio e a litologia de cada camada.
3. Para a sísmica: a **camada**, o **mapa de impedância**, seu **fator**, e marque as **litologias candidatas**
   (arenito e folhelho por padrão); **Fácies do mapa de impedância** lista quantas colunas foram para cada uma; com
   *dar as litologias ao modelo* marcado elas viram as fácies da camada.

## Como funciona

* **Volume de argila.** O índice de raios gama I = (GR − GRlimpo)/(GRargila − GRlimpo); Vsh = I (*linear*),
  0,083·(2^(3,7·I) − 1) para rochas terciárias e 0,33·(2^(2·I) − 1) para rochas mais antigas (Larionov 1969, como
  em Asquith & Krygowski 2004), ou 1,7 − √(3,38 − (I + 0,7)²) (Clavier, Hoyle & Meunier 1971).
* **Classes**: arenito abaixo de um volume de argila de 0,35, arenito argiloso até 0,65, folhelho acima (os cortes do
  RockFace).
* **Litologias das camadas.** Só as camadas clásticas mudam — os raios gama separam argila de rocha limpa, não um
  arenito de um carbonato ou de um sal, então o calcário cretáceo e a halita mantêm as suas. Uma camada cujo volume de
  argila médio passa de 0,65 vira uma **litologia de folhelho**: o folhelho da biblioteca com fração de argila igual ao
  seu Vsh — a fração de argila que define a permeabilidade dos lamitos (Yang & Aplin 2010) e o shale gouge das falhas;
  as outras viram uma mistura de arenito e folhelho nas proporções do Vsh. Tomar um volume de folhelho por uma fração
  em massa de argila é uma suposição a conferir com testemunho.
* **Fácies a partir da sísmica.** Para cada litologia candidata o programa calcula a impedância acústica que ela teria
  em cada coluna: sua porosidade na profundidade da camada abaixo do fundo do mar (sua lei de compactação), depois a
  física de rochas da geomecânica (a porosidade crítica de Nur e a rocha saturada de água de Gassmann). A candidata
  mais próxima da impedância do mapa, no logaritmo, dá a litologia da coluna — a classificação de fácies sísmicas pela
  física de rochas (Avseth, Mukerji & Mavko 2005). Ao longo de uma seção, trechos de uma mesma litologia viram regiões
  divididas no meio entre colunas; num modelo 3D os códigos viram uma malha do projeto e sua legenda.

## O que foi verificado

* **Volume de argila**: com índice 0,5 a lei linear dá 0,5, a de Larionov 0,216 (terciárias) e 0,33 (mais antigas), e
  a de Clavier 0,307 — suas fórmulas publicadas.
* **Litofácies de um perfil** do poço ILLUSTRATIVE (folhelho 125 API, arenito argiloso 75, arenito 25, calcário
  cretáceo 15, halita 10): a rocha geradora vira uma litologia de folhelho com fração de argila igual ao seu volume de
  argila, o arenito reservatório fica com volume de argila abaixo de 0,1, o arenito argiloso do meio vira uma mistura,
  o calcário cretáceo e a halita mantêm suas litologias.
* **Fácies a partir da sísmica**: um mapa de impedância feito de uma divisão conhecida da camada Top Miocene da seção
  ILLUSTRATIVE, cerca de 750 m abaixo do fundo do mar (arenito a oeste, folhelho a leste, 2 % de ruído), é recuperado
  em 95 % das colunas ou mais, e as regiões gravadas na seção dão folhelho na ponta leste; uma única candidata é
  recusada. Na Base Tertiary, cerca de 1,9 km abaixo, arenito e folhelho têm quase a mesma impedância nesta física de
  rochas (dentro de 2 %, o cruzamento de areias e folhelhos com a profundidade): ali a impedância não os separa.

## Por script

```python
import numpy as np
m = prj.tempo_example()                                    # ILLUSTRATIVE
z = np.arange(1800.0, 6000.0, 1.0)
gr = 70.0 + 50.0 * np.sin(z / 40.0)                          # um perfil ILLUSTRATIVE
r = m.lithofacies_from_log(z, gr, method="larionov_tertiary", apply=False)
for row in r["layers"]:
    print(row["layer"], row["vsh"], row["lithology"])
print(prj.vshale([30, 75, 120], 20, 130, "clavier"))
s = prj.tempo_section_example()
out = s.seismic_facies("Top Miocene", "meu mapa de impedância", ["sandstone", "shale"])   # um mapa seu
print(out["counts"])
```

## Limites e problemas comuns

* Os raios gama veem potássio, tório e urânio, não a argila em si: arenitos radioativos (feldspato, mica, minerais
  pesados) e geradoras ricas em urânio parecem mais argilosos do que são.
* O perfil tem de estar em TVDSS no lugar do modelo; um poço desviado precisa ter suas profundidades convertidas antes.
* A classificação sísmica só é tão boa quanto a inversão e a física de rochas: fluidos que não água, cimento e pressão
  não entram nas impedâncias das candidatas. Escolha candidatas que realmente diferem em impedância.
* Uma litologia por coluna e camada: camadas finas abaixo da resolução sísmica não são vistas.

## Cobertura

COVERAGE PMH7 (fácies refinadas a partir da sísmica) e PMH8 (litofácies a partir de dados petrofísicos; litologias de
folhelho) — RockFace Tempo 2.10.0.
