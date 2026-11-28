# RockFace Terra: o catálogo de solos, hachuras e cores

## Para que serve

Guardar os solos de uma obra num catálogo. Cada solo tem:

* um código e um nome;
* as texturas, que escolhem a hachura;
* uma cor de preenchimento;
* os pesos específicos e os parâmetros de resistência.

O catálogo **cresce sozinho** à medida que as camadas das sondagens são lançadas. Ele **tira os parâmetros dos
ensaios** que estão dentro das camadas do solo. Ele **desenha** cada boletim, folha de ensaio e seção com a hachura e
a cor do solo.

## Antes de começar

Uma obra com camadas. A obra de exemplo tem os seis solos com os pesos específicos.

## Passo a passo

1. Abra a aba **Solos**. Todo solo encontrado nas camadas aparece, com a origem: *layers* (camadas), *tests*
   (ensaios) ou *user* (usuário).
2. Edite uma célula: o nome, as texturas, a cor em #rrggbb, γ, γsat, φ', c', su, E ou observações. Depois clique
   **Salvar**. **Inserir** e **Remover** mudam a lista.
3. Selecione um solo e clique **Parâmetros dos ensaios**. A caixa mostra as medianas do que os ensaios dão dentro das
   camadas dele, com quantas leituras cada uma:
   * γ, su, Dr, φ' e N60 dos cones;
   * ID, KD, ED e M dos dilatômetros;
   * EM e pL dos pressiômetros;
   * su da palheta;
   * N do SPT.
4. **Adotar** grava γ, φ' e su no solo (su da palheta quando houver). A origem do solo passa a ser *tests*.
5. **Das camadas** confere no catálogo uma obra feita antes da 1.9.0.
6. **Hachuras e cores** grava o catálogo de hachuras (PDF ou DXF): a hachura de cada textura e a amostra de cada
   solo, com os parâmetros.

## Opções

| Campo | O que muda |
|---|---|
| Código | A identidade do solo. Uma camada pertence a um solo pelo código dela (``site.assign_soil``) ou pelo material: "Argila orgânica" → ARGILA-ORGANICA |
| Textura, subordinada | A hachura: a predominante cheia, a subordinada espaçada |
| Cor | O preenchimento do solo nos boletins e folhas. Vazia, a cor da textura |
| γ | O peso específico usado nas tensões dos ensaios de campo |

## Como funciona

* **Durante o lançamento** (GL5): salvar as camadas de um furo acrescenta o solo de cada camada que o catálogo ainda
  não tem.
* **Pelos ensaios** (G10): todo ensaio de todo furo cuja camada é aquele solo, dentro da camada. Medianas, para que
  poucas leituras estranhas não as desloquem.
* **Hachuras** (GL2): o RockFace desenha hachuras próprias, uma por textura (pontos para areia, traços para argila,
  traços e pontos para silte, círculos para pedregulho…). Nenhum catálogo de outro programa e nenhum desenho de norma
  é copiado. As cores são do usuário.

## Por script

```python
s.soils()                                         # o catálogo
s.set_soil(code="ARGILA-ORGANICA", name="Argila orgânica", texture="clay", texture2="organic",
           colour="#8a9a7a", gamma=14.5)
p = s.soil_parameters("ARGILA-ORGANICA")          # {"su": {"value", "count"}, …}
s.adopt_soil_parameters("ARGILA-ORGANICA", keys=("gamma", "su"))
s.assign_soil("SP-03", 1.2, "ARGILA-ORGANICA")    # a camada que começa em 1,2 m
s.pattern_sheet("hachuras.pdf")
```

## Limites e problemas comuns

* Dois solos com o mesmo material são um solo só. Dê à camada um código próprio para separá-la.
* Os parâmetros são estatísticas dos ensaios. O engenheiro adota ou não: nada muda um solo sozinho.

## Cobertura

COVERAGE G10 (solos adotados dos ensaios), GL2 (hachuras e cores próprias do RockFace), GL5 (o catálogo feito durante
o lançamento das sondagens) — RockFace Terra 1.9.0.
