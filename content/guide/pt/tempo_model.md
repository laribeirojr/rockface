# RockFace Tempo: litologias e o modelo de bacia

## Para que serve

Um **modelo de bacia** diz do que cada camada é feita, quando foi depositada e o que aconteceu com ela depois. Na
2.1.0 você constrói o **modelo 1D** de um poço ou de um ponto — a coluna sobre a qual rodam todos os cálculos
seguintes — e a **biblioteca de litologias** que ele usa:

* a aba **Litologias** lista as litologias com a densidade de grão e a lei que transforma profundidade em
  porosidade, cada valor com a sua fonte; você acrescenta as suas litologias e **misturas**;
* a aba **Modelo de bacia** faz um modelo num poço ou num pseudopoço: uma **camada** abaixo de cada horizonte, com a
  sua litologia, o seu **papel** no sistema petrolífero (sobrecarga, selo, reservatório, rocha geradora, subjacente),
  a espessura atual e a **idade de deposição**; e os **eventos** que removeram ou interromperam o registro —
  **erosões**, com a espessura erodida, e **hiatos**.

A partir da 2.2.0 o modelo dá a história de soterramento; a 2.3.0 acrescenta temperatura e maturação.

## Antes de começar

* Horizontes com idade e, no poço, topos ou superfícies de profundidade para todos os horizontes (*RockFace Tempo: o
  modelo da terra, os poços e a estratigrafia*; *RockFace Tempo: superfícies, mapas e a seção de poços*) — ou a
  **Bacia ILUSTRATIVA**, que já tem um modelo em ILLUSTRATIVE-T1.

## Passo a passo

1. Aba **Litologias**: a tabela mostra a densidade de grão de cada litologia, a porosidade na superfície φ0, o
   coeficiente de compactação c, a porosidade a 1 e a 3 km, se ela compacta e a fonte.
2. Para acrescentar a sua: um **nome**, a **densidade de grão**, **φ0** e **c** e a **fonte dos valores**; ou uma
   **mistura** escrita como *shale 0.7; sandstone 0.3* (as frações somam 1). **Salvar a litologia**. As litologias da
   própria biblioteca não podem ser alteradas: faça uma cópia com outro nome.
3. Aba **Modelo de bacia**: **Novo modelo 1D…** pede um nome e um poço. As camadas vêm do arcabouço naquele poço —
   os topos primeiro, as superfícies de profundidade onde falta um topo —, cada uma chamada *topo – base*, com as
   idades dos seus dois horizontes como o tempo de deposição.
4. Para cada camada, escolha uma **litologia** e um **papel**, ajuste a espessura ou as idades se for preciso (por
   exemplo, uma camada cuja deposição começou depois da idade da sua base) e clique em **Salvar as camadas**.
5. Eventos: escolha **erosão** ou **hiato**, o horizonte onde aconteceu (o topo da camada de baixo), o início e o fim
   em Ma e, numa erosão, a espessura erodida; **Adicionar o evento**. A tabela de eventos lista tudo a partir do mais
   antigo: a deposição de cada camada, a deposição da seção erodida depois, a erosão, o hiato.
6. **Verificar** lista os problemas que um revisor apontaria: uma camada sem litologia ou sem idades, uma camada que
   começa depois de terminar, duas deposições que se sobrepõem, um evento fora do tempo entre as camadas em volta
   dele, dois eventos que se sobrepõem.

## Como funciona

* A **porosidade com a profundidade** segue a lei de Athy, φ = φ0·e^(−c·z), com z a profundidade abaixo da
  superfície do sedimento em km. Os valores de folhelho, arenito, calcário cretáceo (*chalk*) e arenito argiloso são
  os de Sclater & Christie (1980); a halita e o embasamento não compactam.
* As **misturas** tomam a média aritmética dos parâmetros dos componentes, ponderada pelas frações.
* **Erosão.** Numa discordância, a seção erodida foi depositada entre o fim da camada de baixo e o início da erosão,
  e removida durante a erosão; a tabela mostra as duas coisas, para que a história de soterramento da 2.2.0 possa
  reconstruí-la.

## O que foi conferido

* Os valores da biblioteca com Sclater & Christie (1980): folhelho com φ0 0,63 e c 0,51 /km dá 38 % de porosidade a
  1 km e 14 % a 3 km; arenito (0,49; 0,27 /km), 37 % e 22 %.
* O modelo da bacia ILUSTRATIVA passa em todas as verificações; uma camada deixada sem litologia, ou uma erosão posta
  dentro da deposição da camada de cima, é apontada.

## Por script

```python
m = prj.tempo_example()                      # ILUSTRATIVO
for ly in m.layers():
    print(ly["name"], ly["lithology"], ly["role"], ly["from_ma"], ly["to_ma"], ly["thickness_m"])
m.set_layer("Top Albian", lithology="sandstone", role="reservoir")
m.add_event("hiatus", "Base Tertiary", 70.0, 66.0)
print(m.check(lang="pt"))
e = prj.earth()
e.save_lithology("Marga (própria)", source="medidas do laboratório", mixture=[("shale", 0.6), ("chalk", 0.4)])
m2 = prj.new_tempo_model("Em W-7", well="W-7", lithologies={"Topo do Sal": "halite"})
print(rf.lithology.porosity(rf.lithology.get(None, "shale"), 2000.0))
```

## Limites e problemas comuns

* Nesta versão o modelo é 1D; o 2D (ao longo de uma seção) vem na 2.6.0 e o 3D (a partir de mapas) na 2.7.0.
* A biblioteca guarda as propriedades mecânicas (densidade e compactação); as térmicas vêm na 2.3.0 e a
  permeabilidade na 2.4.0.
* Um horizonte sem profundidade no poço do modelo fica fora da coluna e é apontado pelo arcabouço.

## Cobertura

COVERAGE PMA1 (camadas com litologia, papel e idade), PMA2 (erosão e hiato), PMA4 (o modelo 1D num poço ou num
pseudopoço), PMB1 (a biblioteca de litologias, o seu editor e as misturas) — RockFace Tempo 2.1.0.
