# RockFace Terra: terraplenagem e volumes

## Para que serve

Planejar a terraplenagem de um local em etapas de construção e medi-la:

* **plataformas**: um contorno numa cota, com os taludes de corte e de aterro;
* **terraplenagens lineares**: uma estrada, um canal ou uma vala ao longo de um eixo, com greide, largura e taludes;
* **objetos externos**: uma superfície de projeto lida de DXF, LandXML ou tabela;
* o **corte e o aterro** de cada objeto e etapa, e o **corte de cada unidade geológica** — quanto de argila, areia ou
  rocha sai.

## Antes de começar

Um local com terreno (pontos de levantamento, ou ao menos as bocas dos furos). Para o corte por unidade, um modelo
geológico (veja [RockFace Terra: o terreno e o modelo geológico 3D](terra_model.md)).

O local de exemplo tem duas etapas: uma plataforma a oeste e um canal de drenagem ao longo do vale.

## Passo a passo

1. Abra a aba **Modelo 3D** e depois **Terraplenagem**.
2. **Nova etapa** acrescenta uma etapa; dê um nome. As etapas rodam em ordem: cada uma parte do terreno que a anterior
   deixou.
3. Acrescente os objetos da etapa na tabela:
   * **Tipo**: platform, line ou surface;
   * **Modo**: corte e aterro (`cut_fill`), só corte (`cut`) ou só aterro (`fill`);
   * **Cota**, **Largura**, **Talude de corte** e **Talude de aterro** (horizontal por 1 vertical);
   * **Geometria**:
     * uma plataforma: o contorno, `x y; x y; …`;
     * uma linha: o eixo, depois `|`, depois o greide como `distância cota; …` (por exemplo
       `0 0; 100 0 | grade: 0 9,5; 100 8,5`);
     * uma superfície: `points: x y z; …`.
4. **Importar um objeto…** lê uma superfície de projeto de DXF, LandXML ou tabela para a etapa.
5. Clique em **Calcular os volumes**. A tabela mostra cada etapa e objeto com o corte e o aterro, e o corte de cada
   unidade.
6. **Folha de terraplenagem…** grava a planta de todas as etapas, com o corte em vermelho e o aterro em verde, e a
   tabela de volumes. **Terreno depois (LandXML, DXF)…** grava o terreno depois da última etapa.

## Opções

| Campo | O que muda |
|---|---|
| Modo | Corte e aterro faz do terreno o projeto; só corte o rebaixa; só aterro o eleva |
| Talude de corte, talude de aterro | Os taludes em volta de uma plataforma ou linha, horizontal por 1 vertical (1,5 = 1,5 : 1) |
| Largura | A largura da base de uma terraplenagem linear |
| Greide | As cotas ao longo do eixo de uma linha, interpoladas entre os pontos |

## Como funciona

* **Uma plataforma**: dentro do contorno, o terreno vira a cota dela. Fora, o talude de corte sobe e o de aterro desce
  com a distância ao contorno, até encontrarem o terreno.
* **Uma linha**: em cada ponto, a distância ao longo do eixo dá o greide e a distância transversal dá o talude. As
  pontas da linha são cortadas em esquadro.
* **Uma superfície**: a superfície de projeto substitui o terreno dentro do contorno (ou da envoltória).
* **Volumes**: numa malha, a diferença entre o terreno antes e depois, pela regra do trapézio. O corte de uma unidade
  é a parte do corte entre o topo e a base da unidade no modelo geológico.

## Por script

```python
s.set_earthwork_stages([
    {"name": "Etapa 1", "objects": [{"kind": "platform", "outline": [[x0, y0], [x1, y0], [x1, y1], [x0, y1]],
                                     "z": 20.0, "cut_slope": 1.0, "fill_slope": 1.5}]},
    {"name": "Etapa 2", "objects": [{"kind": "line", "axis": [[xa, ya], [xb, yb]], "grade": [[0, 19.0], [300, 15.0]],
                                     "width": 3.0, "cut_slope": 1.5, "mode": "cut"}]}])
r = s.earthworks()                 # {"stages": [{name, cut, fill, objects, units}], "total": {cut, fill, net}}
s.earthworks_sheet("terraplenagem.pdf")
rf.earthworks.read_object("projeto.xml")     # um objeto externo
```

## Limites e problemas comuns

* Os volumes são tão finos quanto a malha. A célula é cerca de 1/300 do tamanho do terreno; num script, use uma menor
  para obras pequenas.
* Os taludes são planos simples a partir da borda do objeto: bermas e drenagem são desenhadas como objetos ou etapas
  à parte.

## Cobertura

COVERAGE GE1, GE2, GE3, GE4 — RockFace Terra 1.11.0.
