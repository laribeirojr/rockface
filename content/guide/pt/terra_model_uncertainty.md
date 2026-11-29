# RockFace Terra: o modelo 3D com incerteza

## Para que serve

O modelo geológico (*RockFace Terra: terreno, modelo 3D e terraplenagem*) dá uma resposta só: um conjunto de
superfícies pelos furos. Entre os furos ninguém conhece o terreno tão bem, e esta página diz o quanto. O Terra faz
muitos modelos igualmente prováveis, todos fiéis aos furos, e deles tira:

* a **probabilidade** de cada unidade em cada ponto, a **unidade mais provável** e o quanto ela é segura;
* o **P10, o P50 e o P90** de cada contato, do volume de cada unidade e do corte de cada unidade na terraplenagem;
* **mapas** de probabilidade numa profundidade, **seções** de probabilidade ao longo de uma linha, um **furo
  virtual** com a probabilidade de cada unidade com a profundidade;
* o volume de probabilidade para visualizadores 3D (**VTK**) e os **modelos P10, P50 e P90** em DXF, IFC, LandXML ou
  OBJ.

O P10 é o valor com uma chance em dez de ser menor; o P90, o valor com uma chance em dez de ser maior.

## Antes de começar

* Um modelo geológico que se possa construir (**Modelo 3D → Modelo geológico → Construir o modelo**): furos com
  camadas e unidades, o terreno, as falhas se houver. A simulação usa os mesmos ajustes (camadas que seguem o terreno
  ou horizontais, limites, fundo, falhas, erosão, escorregamentos).
* Ou uma **seção de perfis** (*RockFace Terra: seções de perfis*): a litologia, as zonas, os topos com nome ou a
  correlação explicada viram as unidades. Cada contato fica na sua posição verdadeira: um furo desviado põe os
  contatos ao longo da trajetória, não sob a boca.
* Quanto mais furos, melhores os variogramas: com menos de doze furos, a unidade recebe um variograma padrão (o
  alcance a metade do tamanho da obra).

## Passo a passo

1. **Modelo 3D → Incerteza**.
2. Escolha o **Método**:
   * **Superfícies (gaussianas)**, o padrão para terreno em camadas: a espessura de cada unidade (ou a cota de cada
     contato, quando as camadas do modelo são horizontais) varia entre os furos como um campo aleatório; a ordem das
     unidades é mantida em todos os modelos.
   * **Indicadores (SIS)**: terreno sem uma ordem clara de unidades, como aterros ou solos misturados.
   * **Multiponto (MPS)**: as unidades copiadas dos padrões de uma imagem de treinamento, aqui o modelo determinístico.
3. Escolha os **Dados**: as camadas dos furos, ou uma das seções de perfis da obra.
4. **Realizações** (40 é um bom começo; mais dão probabilidades mais suaves), **Semente** (a mesma semente dá os
   mesmos modelos), **Erro dos contatos** (o quanto um contato descrito pode estar longe do verdadeiro, 5 cm por
   padrão), **Tendência** (automática, constante ou um plano) e, para os métodos de voxels, a **Altura do voxel**.
5. **Simular**. A tabela de cima lista as variáveis: quantos furos dão um valor, quantos dizem "no máximo" (a
   unidade não existe ali) ou "no mínimo" (o furo terminou dentro dela), a tendência e o variograma ajustado —
   modelo, alcance, patamar, pepita e, quando os dados mostram, a direção e a razão da anisotropia. A segunda tabela
   dá o P10, o P50 e o P90 do volume de cada unidade, ao lado do volume do modelo determinístico.
6. **Mapa**: a unidade mais provável numa profundidade abaixo do terreno (mais clara onde é menos segura), a
   probabilidade de uma unidade, ou o quanto o topo de uma unidade é incerto (P90 − P10, em metros).
7. **Seção de probabilidade**: uma linha nas coordenadas da obra (x y; x y …). Cada célula fica na cor da unidade
   mais provável, mais clara onde é menos segura; o P50 de cada contato é uma linha entre o P10 e o P90 tracejados.
   Escolha *A probabilidade de uma unidade* na lista do mapa para desenhar só essa unidade.
8. **Furo virtual**: x e y; a tabela lista, a cada meio metro, a probabilidade de cada unidade.
9. **Terraplenagem P10/P50/P90**: as etapas da aba *Terraplenagem*; o corte de cada unidade em cada etapa. O corte e
   o aterro totais não mudam entre os modelos (o terreno é conhecido); muda só o quanto de cada unidade é escavado.
10. Arquivos: **Salvar a folha…** (PDF, DXF, SVG, PNG), **Volume de probabilidade (VTK)…**, **Modelo…** (P10, P50
    ou P90 em IFC, DXF, LandXML ou OBJ) e **Tabela (CSV)…**.

**O mapa potenciométrico por krigagem**: em **Poços → Mapa potenciométrico**, escolha **Krigagem** como
interpolação; **Mostrar → O mapa de erro** desenha o desvio-padrão da krigagem no lugar das cargas. A legenda dá o
variograma, a tendência e a validação cruzada.

**Seções de perfis**: **Propor (correlação)…** roda a correlação explicada nos furos da seção e mostra a unidade e a
confiança de cada camada; **Ligar por estas unidades** liga a seção por elas, as ligações menos seguras tracejadas e
com o valor. As unidades da seção podem então alimentar o modelo 3D.

## Como funciona

* **Superfícies**: cada variável é um campo aleatório gaussiano com um variograma ajustado aos furos por mínimos
  quadrados ponderados (Cressie 1985), a anisotropia escolhida pela validação cruzada deixando um de fora. Os campos
  não condicionados saem do método espectral sobre um mergulho circulante da covariância (Dietrich & Newsam 1997) e
  são condicionados aos furos pela krigagem dos resíduos (Journel & Huijbregts 1978). A espessura é a parte positiva
  do campo, então uma unidade ausente num furo é o dado "campo ≤ 0" e um furo que terminou dentro de uma unidade diz
  "no mínimo o que foi perfurado"; esses limites são sorteados pela amostragem de Gibbs da gaussiana truncada
  (Freulon & de Fouquet 1993), e a tendência e o variograma são ajustados de novo com eles. Cada modelo respeita os
  furos dentro do erro dos contatos.
* **Indicadores**: simulação sequencial de indicadores (Journel & Alabert 1989; Deutsch & Journel 1998) numa grade de
  voxels que segue o terreno, krigagem simples em torno da proporção de cada unidade em cada profundidade nos furos (a
  curva de proporção vertical), um variograma com o alcance vertical ajustado ao longo dos furos e o horizontal entre
  eles.
* **MPS**: amostragem direta (Mariethoz, Renard & Straubhaar 2010), o método da geração de imagens do RockFace MC,
  com o modelo determinístico como imagem de treinamento e os furos mantidos.
* Os métodos de voxels percorrem a grade da mais grossa para a mais fina (Tran 1994) e em pequenos lotes sorteados
  juntos, então um modelo de algumas centenas de milhares de voxels leva segundos.
* **Krigagem das cargas**: krigagem ordinária ou com deriva linear (Matheron 1969), escolhida por um teste F; o
  patamar ajustado para que os erros da validação cruzada batam com a variância da krigagem.
* **Correlação explicada** para as seções de perfis: o alinhamento de sequências da 1.14.0 (*RockFace Terra:
  correlação explicada*).

## O que foi conferido

Na obra sintética ILUSTRATIVA, cujo terreno verdadeiro é conhecido, em 3.000 pontos sorteados:

| Conferência | Superfícies | Indicadores | MPS | Modelo determinístico |
|---|---|---|---|---|
| A unidade mais provável é a verdadeira | 94 % | 86 % | 88 % | 90 % |
| Escore de Brier (0 é perfeito) | 0,08 | 0,20 | 0,19 | 0,20 |
| Pontos dados como 70–90 % seguros estão certos | 86 % | 74 % | 62 % | — |

* **Contatos**: o P10–P90 do topo de cada unidade conteve a verdade em 88 a 95 % dos pontos (80 % esperados); o P50
  ficou a 2 a 8 cm da verdade onde o modelo determinístico ficou a 4 a 36 cm.
* **Volumes**: os volumes verdadeiros de quatro dos cinco solos caíram entre o P10 e o P90; o quinto, o mais espesso,
  ficou 0,3 % acima do P90.
* **Terraplenagem**: em 24 plataformas cortadas em duas obras sintéticas, o P10–P90 do corte de cada unidade conteve
  a verdade em 71 a 74 % dos casos, e a menos de 3 % dela em 96 %; o P50 errou o corte verdadeiro em 7 a 11 %, o
  modelo determinístico em 17 a 23 %.
* **Cargas**: em 5 obras × 4 campanhas, a krigagem ficou tão perto das cargas verdadeiras quanto a interpolação
  linear (RMSE de 0,18 m) e mais perto que o inverso da distância (0,32 m); a carga verdadeira ficou a menos de 1,645
  desvio-padrão da krigagem em 86 % dos pontos (90 % esperados).
* Em todos os modelos os furos são respeitados: sem o erro dos contatos, a falha mediana num furo é de menos de 1 cm.

## Por script

```python
s = prj.terra_example()
s.set_geostat(method="surfaces", realizations=40, seed=1)
R = s.simulate_model()
for v in s.model_uncertainty(R)["volumes"]:
    print(v["unit"], round(v["p10"]), round(v["p50"]), round(v["p90"]), "model", round(v["model"]))
x, y = R.ctx["used"][0]["x"] + 40, R.ctx["used"][0]["y"] + 25
for row in s.probability_hole(x, y, dz=1.0, realizations=R)[:6]:
    print(row["depth"], row["unit"], row["p"])
e = s.earthwork_quantiles(R)
s.write_probability_vtk("probability.vtk", realizations=R)
s.export_quantile_model("model_P90.ifc", 0.9, realizations=R)
b = s.geomodel()["bounds"]
axis = [(b[0], (b[1] + b[3]) / 2), (b[2], (b[1] + b[3]) / 2)]
s.uncertainty_sheet("section.pdf", axis=axis, realizations=R)
s.uncertainty_sheet("AL.pdf", kind="plan", what="probability", unit="AL", depth=2.0, realizations=R)
pm = s.potentiometric("ILL C1 2026-01", method="kriging")
print(pm["vario"]["model"], pm["drift"], round(pm["cv"]["msse"], 2))
s.potentiometric_map("ILL C1 2026-01", "error.pdf", method="kriging", what="error")
s.new_log_section("ILLUSTRATIVE A–A'", ["SP-01", "SP-02", "SP-03", "SP-04", "SP-05"])
res = s.propose_log_connections("ILLUSTRATIVE A–A'")
s.accept_log_connections("ILLUSTRATIVE A–A'", res)
R2 = s.simulate_model(source="section:ILLUSTRATIVE A–A'", realizations=20)
```

`rf.terra_geostat` tem as peças (`fit`, `krige`, `cross_validate`, `FieldMaker`, `Realizations`), e `rf.krige` e
`rf.fit_variogram` funcionam com quaisquer pontos (x, y, valor).

## Limites e problemas comuns

* Os modelos conhecem o terreno só pelos furos: uma lente ou um canal entre furos ganha alguma chance em cada vão,
  mais do que um geólogo que conhece o depósito daria. Leia o P10–P90 como a dispersão que os furos permitem, não como
  garantia.
* Com o modelo determinístico como imagem de treinamento, o MPS fica perto desse modelo e seguro demais; use-o para
  ver os padrões do modelo respeitando os furos, e as superfícies para a incerteza.
* Os indicadores borram camadas finas nas vizinhas; use-os onde as unidades não têm uma ordem clara.
* O terreno é tomado como conhecido: a incerteza dele não é simulada.
* Os métodos de voxels não têm contatos, então não dão os modelos P10/P50/P90 nem a dispersão de um contato.
* A krigagem das cargas precisa de pelo menos três poços; com menos de doze, o variograma é o padrão, ajustado pela
  validação cruzada.

## Cobertura

Inovação TI5 do Terra — RockFace Terra 1.22.0.
