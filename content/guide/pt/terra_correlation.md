# RockFace Terra: correlação explicada

## Para que serve

Quando as camadas dos furos ainda não têm unidades, ou quando você quer conferir as unidades que deu a elas, o
RockFace propõe quais camadas dos diferentes furos são a mesma unidade, e diz por quê:

* cada camada recebe uma **unidade proposta** com a sua **confiança** (a probabilidade de que pertença a ela);
* cada ligação tem as suas **razões**: o mesmo solo principal, a mesma origem, descrições e cores parecidas, o N do
  SPT, e o topo e a base contra o que os furos vizinhos preveem;
* as **outras possibilidades** vêm em ordem, para cada camada e para cada furo inteiro;
* você **troca** uma ligação escolhendo outra possibilidade, e a correlação é recalculada com a sua escolha;
* depois as unidades são **gravadas nas camadas**, e a seção e o modelo 3D passam a usá-las.

Num terreno inventado, descrito como um geólogo de campo descreveria (palavras diferentes para a mesma unidade,
algumas unidades divididas em duas), a proposta achou as unidades verdadeiras muito melhor do que agrupar as camadas
pelo nome do material, e a sua confiança disse com que frequência acertava.

## Antes de começar

Uma seção geológica (a aba **Seções**) com pelo menos dois furos que tenham camadas. Descrições com o solo principal
e o secundário, a origem e a cor, e ensaios SPT, ajudam a correlação. Furos sem posição ficam pela sua distância ao
longo da seção.

## Passo a passo

1. Abra **Seções**, escolha a seção e abra a aba **Unidades**.
2. Clique em **Propor a correlação…**. Abre-se uma janela com:
   * a tabela das camadas: furo, camada, profundidade, descrição, a unidade que ela tem agora, a unidade
     **Proposta**, a **Confiança** (verde quando segura, ≥ 90 %; amarela quando provável, 60–90 %; vermelha quando
     incerta) e as razões principais;
   * abaixo dela, para a camada selecionada, cada razão com o seu peso, as outras possibilidades e as melhores
     correlações do seu furo;
   * a tabela das unidades, em que **Gravar como** dá a cada uma o código que ela terá nas camadas;
   * à direita, a folha da correlação: cada furo uma coluna, as unidades em cores, as linhas de ligação cheias
     quando seguras, tracejadas quando prováveis, dobradas e pontilhadas quando incertas, cada uma com a sua
     confiança.
3. Para trocar uma ligação, escolha outra unidade na coluna **Proposta**, ou *unidade nova*. A correlação é
   calculada de novo com a sua escolha, e as escolhas feitas ficam guardadas até **Liberar as trocas**.
4. Dê os códigos às unidades em **Gravar como** (por exemplo, os códigos da sua legenda).
5. Clique em **Gravar as unidades nas camadas**. Com **Só camadas sem unidade**, a camada que já tem unidade fica
   com ela.
6. **Folha da correlação…** grava a folha (PDF, DXF ou Word); **CSV da correlação…** grava a tabela com a confiança,
   as alternativas e as razões de cada camada.

Quando as camadas já têm unidades, a janela diz quantas diferem da proposta: uma conferência rápida de uma
correlação feita à mão.

## Como funciona

* **Um furo de cada vez.** O furo com mais camadas começa a coluna das unidades. Cada furo seguinte (o mais próximo
  dos já feitos) é alinhado à coluna por programação dinâmica, mantendo a ordem das unidades: as ligações nunca se
  cruzam.
* **O que pode acontecer num alinhamento.** Uma camada é uma unidade da coluna; duas ou três camadas seguidas são uma
  unidade (quem descreveu a dividiu); uma camada atravessa duas unidades da coluna (eram uma só); uma unidade falta
  (um acunhamento, uma lente, ou abaixo do fim do furo); uma camada é uma unidade nova.
* **A nota.** Cada possibilidade recebe a soma dos pesos de cada evidência: o mesmo solo principal ou não (aterro e
  rocha nunca coincidem com um solo natural), o mesmo solo secundário, a mesma origem, as palavras e as cores das
  descrições, o N do SPT, e o topo e a base contra os furos mais próximos da unidade. A dispersão esperada cresce com
  a distância entre os furos; usa-se a distância real, para que furos projetados na seção de lados opostos não sejam
  tomados como vizinhos.
* **A confiança.** A soma sobre todos os alinhamentos possíveis dá a probabilidade de cada atribuição: a confiança da
  ligação e as outras possibilidades em ordem. Os melhores alinhamentos de um furo são as suas correlações
  alternativas.
* **Refinamento.** Com todos os furos colocados, cada um é alinhado de novo contra todos os outros, e duas unidades
  que nunca se encontram num furo mas são parecidas são juntadas quando os furos ainda lhes dão uma ordem.

## Por script

```python
s = prj.terra_example()
sec = s.sections()[0]["name"]
r = s.propose_correlation(sec)                    # unidades, camadas (label, p, alternativas, razões), furos, ligações
for x in r["layers"]:
    print(x["code"], x["index"], x["label"], round(x["p"], 2), x["alternatives"][:2])
r = s.propose_correlation(sec, fixed={"SP-08": {0: "new"}})        # uma troca: a camada 1 do SP-08 é unidade nova
s.apply_correlation(r, names={"U1": "AL"}, only_empty=True)
s.write_correlation(r, "correlacao.pdf")          # ou .dxf, .docx, .csv
rf.terra_correlation.explain(r["layers"][0]["reasons"][0], "pt")
```

## Limites e problemas comuns

* A proposta lê o que os perfis dizem. Duas unidades descritas do mesmo jeito, na mesma profundidade e com o mesmo N,
  não podem ser separadas; uma confiança baixa avisa isso.
* Uma unidade descrita do mesmo jeito e dividida no mesmo ponto em vários furos pode sair como duas unidades: junte-as
  em **Gravar como** (o mesmo código para as duas).
* Furos sem camadas (só perfis de cone ou de dilatômetro) ficam de fora, a não ser que a seção correlacione os
  ensaios.
* Gravar as unidades muda as camadas dos furos em todas as seções e no modelo 3D.

## Cobertura

Inovação TI2 do Terra — RockFace Terra 1.14.0.
