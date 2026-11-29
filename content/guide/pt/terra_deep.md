# RockFace Terra: do raso ao profundo

## Para que serve

Um projeto pode reunir os furos de uma investigação geotécnica e os poços de um campo de petróleo. Esta página os
junta, para que o que a suíte faz por uns sirva aos outros:

* as sondagens e os poços da obra vão para o **cadastro de poços** com suas trajetórias, e os outros poços do projeto
  em torno da obra são listados nas coordenadas da obra;
* a **rocha** de uma sondagem rotativa ou mista é descrita no **Petro**, como uma amostra de testemunho do seu poço;
* as **fotografias das caixas** vão para o **Atlas** como fotografias do testemunho e viram uma faixa de testemunho
  no **MC**;
* as curvas do **MC** (raios gama, resistividade… de um arquivo LAS) ficam **ao lado do SPT** numa tabela do Terra e
  num desenho de perfil, e o NSPT vai para o MC ao lado dos perfis;
* os furos e os poços em torno da obra vão juntos para o **3D**;
* os furos são gravados em **DIGGS 2.6** (e arquivos DIGGS são lidos), **IFC 4.3**, **WITSML 1.4.1.1** e num manifesto
  **OSDU**.

As perguntas sobre os furos ("quais furos têm NSPT > 30 acima de 5 m?") estão em **Explorer → Furos** (*RockFace
Explorer: os furos*).

## Antes de começar

* Uma obra com furos que tenham posição (e, para as trajetórias, profundidade final, inclinação ou levantamento).
* Para a rocha no Petro: uma camada de rocha (textura *rocha* ou origem RO); as manobras e suas caixas, da aba
  **Rocha** (*RockFace Terra: sondagens rotativas e mistas*), preenchem os números de testemunho e de caixa e a
  recuperação e o IQR.
* Para as caixas: as fotografias das caixas do furo (**Rocha → Caixas**).
* Para os perfis ao lado do SPT: um arquivo LAS do furo, ou o poço do furo já com curvas no MC.
* Para os poços em torno da obra: poços do projeto com latitude e longitude (e, para o 3D, uma trajetória).

## Passo a passo

1. Abra um furo na aba **Furo** e clique em **Do raso ao profundo…**.
2. **Pôr os furos no cadastro**: cada sondagem e poço da obra vira um poço chamado "<obra> <furo>", com sua latitude e
   longitude e sua trajetória (o levantamento do furo, ou sua inclinação e azimute; o datum é a cota do terreno). A
   tabela mostra, para cada um, seus perfis, descrições, imagens e trajetória. **Tirá-los** desfaz a ligação (os
   poços e o que está neles são mantidos).
3. **Poços a menos de**: os outros poços do projeto em torno da obra, do mais próximo ao mais distante, com
   distância, profundidade e perfis.
4. **Descrever a rocha no Petro**: cada camada de rocha do furo vira uma descrição — testemunho, entre as
   profundidades da camada, as manobras e caixas que ela cobre, sua cor e descrição e, nas observações, a
   recuperação, o IQR, o fraturamento, a alteração e a coerência das manobras. Clicado de novo, a mesma descrição é
   atualizada.
5. **Caixas para o Atlas e o MC**: cada fotografia de caixa vai para o Atlas na descrição de rocha que ela mais
   sobrepõe; as caixas viram uma faixa de testemunho no MC, os canais de cada caixa encontrados e postos em
   sequência.
6. **Importar um arquivo LAS…** põe suas curvas no poço do furo no MC. **SPT para o MC** grava o NSPT ali como uma
   curva, um valor na profundidade de cada ensaio.
7. **Os perfis ao lado do SPT** faz uma tabela de profundidade com o NSPT e as curvas do MC dos poços de todos os
   furos, e um desenho de perfil com a profundidade, a litologia, o NSPT e as curvas lado a lado (abra-os em
   **Tabelas** e em **Tabelas → Compositor de perfis…**).
8. **Furos e poços em 3D (VTK)…**: os furos com sua litologia, NSPT e as curvas da tabela, e os poços em torno da
   obra ao longo de suas trajetórias com suas curvas, para o ParaView e outros programas 3D. Um arquivo ao lado diz
   que linha é cada furo ou poço.
9. **Intercâmbio**: **DIGGS 2.6…**, **Ler DIGGS…**, **IFC 4.3…**, **WITSML…** (uma pasta) e **OSDU…**.

## Como funciona

* **DIGGS 2.6** (Data Interchange for Geotechnical and Geoenvironmental Specialists): um Borehole por furo, com seu
  ponto de referência e sua linha central no SRC da obra, um sistema de referência linear ao longo dela em metros, as
  datas, a profundidade total, a finalidade e os encontros de água; as camadas como um LithologySystem
  (classificação, descrição, cor, as duas texturas como constituintes, o estado, a origem); cada SPT como um Test com
  seu N e seus segmentos (golpes e penetração de cada um). O leitor converte os comprimentos das unidades do arquivo
  (pés, polegadas) para metros, uma posição geográfica para o SRC da obra (latitude primeiro, a menos que o arquivo
  rotule seus eixos de outro modo; uma latitude além de 75° é relatada) e cria ou atualiza os furos.
* **IFC 4.3 ADD2**: um IfcSite posicionado por um IfcMapConversion no SRC projetado da obra; cada furo um IfcBorehole
  com sua trajetória como eixo, a profundidade da água em Pset_BoreholeCommon e a finalidade em
  Pset_GeotechnicalAssemblyCommon; cada camada um IfcGeotechnicalStratum (SOLID) — um tubo fino ao longo do furo,
  colorido pela textura — com sua cor e textura em Pset_GeotechnicalStratumCommon e a mediana do N de seus ensaios em
  Pset_SolidStratumCapacity, agregado ao seu furo.
* **WITSML 1.4.1.1**: para cada furo o poço, o wellbore, a trajetória (suas estações), um log com o NSPT e as curvas
  de uma tabela de profundidade, e um mud log com as camadas como intervalos geológicos.
* **OSDU**: um manifesto com um Well e um Wellbore por furo e os componentes WellboreTrajectory, WellLog (o SPT) e
  WellboreMarkerSet (os topos das camadas); os dados de cada um vão nas suas propriedades de extensão. As versões dos
  esquemas estão no programa: confira-as com a plataforma antes da ingestão.
* O norte e o leste dos poços são somados à grade da obra como estão: a convergência meridiana não é aplicada, o que
  só pesa a quilômetros de distância.

## O que foi conferido

* **DIGGS**: o arquivo da obra sintética ILUSTRATIVA (36 furos, 117 camadas, 330 SPT com seus segmentos e os
  encontros de água) validado pelo esquema DIGGS 2.6; lido de volta em outra obra, cada posição, profundidade,
  camada, SPT e leitura de água voltou igual. Um exemplo publicado com o esquema DIGGS, em pés e com a longitude
  primeiro, foi lido em metros no lugar certo.
* **IFC**: o arquivo da mesma obra conferido por um kit de IFC independente pelo esquema IFC 4.3 ADD2 e suas regras
  (nenhum problema), e a geometria das 117 camadas construída por ele.
* **WITSML e OSDU**: lidos de volta pelo RockFace (estações, intervalos, curvas); toda referência do manifesto OSDU
  aponta para um registro dele. Nenhum dos dois foi conferido pelos validadores das próprias plataformas.
* **Petro, Atlas e MC**: as descrições são atualizadas, não duplicadas, quando feitas de novo; cada fotografia de
  caixa cai na descrição que ela sobrepõe; o N no MC é o N de cada ensaio, na sua profundidade.

## Por script

```python
s = prj.terra_example()
s.link_wells()
print(s.well_links()[0])
for w in s.wells_near(10000):
    print(w["well"], round(w["distance_m"]), w["logs"])
print(s.describe_rock("SM-02"))
s.import_hole_las("SM-02", "SM-02.las")
t = s.logs_table()
s.logs_design(t.name)
s.spt_to_mc("SP-05")
s.write_deep_vtk("furos_e_pocos.vtk", table=t.name)
s.write_diggs("obra.diggs.xml")
s2 = prj.read_diggs("outra_obra.xml")
s.write_ifc("obra.ifc")
s.write_witsml("pasta_witsml")
s.write_osdu("obra.osdu.json")
```

`rf.terra_deep` tem as peças (`link`, `wells_near`, `describe_rock`, `boxes_to_atlas`, `logs_table`, `to_mc`,
`write_vtk`, `write_diggs`, `read_diggs`, `write_ifc`, `write_witsml`, `osdu_manifest`).

## Limites e problemas comuns

* Só sondagens e poços (SP, SM, SR, ST, PI, PM, PZ, PMV, PP) vão para o cadastro e para DIGGS, IFC, WITSML e OSDU; os
  ensaios de penetração e in situ (CPT, DMT…) ficam no Terra.
* O DIGGS tem muitos outros objetos (amostras, ensaios de laboratório, sondagens de CPT…): o leitor pega furos,
  litologia, SPT e encontros de água, e deixa o resto.
* As camadas do IFC seguem o furo: não são as unidades do modelo 3D (estas vão para o IFC pela página do modelo 3D).
* Um poço sem latitude e longitude não pode ser posto perto da obra; um poço sem trajetória é listado mas não é
  desenhado em 3D.

## Cobertura

Inovação TI6 do Terra — RockFace Terra 1.23.0.
