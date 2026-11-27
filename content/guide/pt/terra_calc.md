# RockFace Terra: a folha de campo e as calculadoras da sondagem

## Para que serve

Imprimir a **folha de campo do SPT** para o sondador e a sua **planilha**, ler a planilha preenchida de volta na
sondagem e calcular na hora o que uma sondagem pede: o **número mínimo de sondagens** da NBR 8036, a **compacidade ou
consistência** de um N_SPT, as **cotas** de camadas e níveis d'água a partir da boca e o **ensaio de avanço por
lavagem**.

## Antes de começar

Nada para as calculadoras. Para uma folha com o nome e a profundidade do furo, escolha antes a sondagem.

## Passo a passo

1. **SPT e boletim → Folha de campo em branco…** grava um PDF A4 com o cabeçalho (obra, cliente, furo, coordenadas,
   cota, datas, sondador, método), uma linha por metro com os três segmentos (golpes e centímetros), a penetração com
   o peso próprio, o revestimento, o material e as observações, e a tabela do nível d'água.
2. **Planilha de campo…** grava as mesmas linhas em Excel (XLSX) ou CSV com as colunas `depth_m`, `b1`, `p1`, `b2`,
   `p2`, `b3`, `p3`, `self_weight_cm`, `casing_m`, `material`, `remarks`.
3. Depois do campo, **Ler uma planilha preenchida…** lança cada linha com golpes como o SPT da sua profundidade.
   Linhas sem golpes são ignoradas; uma linha fora das regras é ignorada com o número da linha e o motivo.
4. Abra a aba **Calculadoras** e preencha a caixa que precisar; **Calcular** escreve a resposta embaixo.

## Opções

| Calculadora | Campos |
|---|---|
| Número mínimo de sondagens (NBR 8036) | A projeção construída em m²; ou, ainda sem planta, o comprimento e a largura do lote |
| Compacidade e consistência | N_SPT; areias e siltes arenosos, ou argilas e siltes argilosos |
| Cotas | A cota da boca, as profundidades, a inclinação do furo em relação à vertical |
| Ensaio de avanço por lavagem | O avanço em cada 10 minutos, em cm |

## Como funciona

* **NBR 8036**: uma sondagem para cada 200 m² de projeção construída até 1.200 m²; mais uma para cada 400 m² que
  excederem, até 2.400 m²; no mínimo duas até 200 m² e três até 400 m²; acima de 2.400 m² aparece a contagem de
  2.400 m² e pede-se o plano particular da norma. Sem planta, uma malha com no máximo 100 m entre furos sobre o lote,
  no mínimo três.
* **Estados**: as classes da NBR 6484:2020, anexo A — fofa até 4, pouco compacta 5–8, medianamente compacta 9–18,
  compacta 19–40, muito compacta acima de 40; muito mole até 2, mole 3–5, média 6–10, rija 11–19, muito rija 20–30,
  dura acima de 30.
* **Cotas**: boca − profundidade × cos(inclinação).
* **Lavagem**: impenetrável quando o avanço fica abaixo de 5 cm em cada um de três períodos seguidos de 10 minutos;
  classes L1 (menos de 2 cm), L2 (2–10 cm) e L3 (mais de 10 cm) por período (ABGE 103 e 109).

## Por script

```python
rf.min_borings(900)                    # {"n": 5, "rule": "…", "plan_needed": False}
rf.min_borings(length_m=250, width_m=120)
rf.spt_state(12, "clay")               # "Rija" com a interface em português
rf.terra.spt.elevations(24.5, [1.25, 7.4], inclination_deg=0)
rf.terra.spt.washing_impenetrable([6, 4, 3, 2])
s.field_sheet("folha.pdf", "SP-21", 20); s.field_sheet("folha.xlsx", "SP-21", 20)
s.read_field_sheet("SP-21", "preenchida.xlsx")   # {"spt": n, "skipped": [(linha, motivo)]}
```

## Limites e problemas comuns

* A regra de profundidade da NBR 8036 não está na calculadora: a profundidade de cada sondagem é dada pelo critério de
  paralisação da sondagem (veja *RockFace Terra: o SPT e o boletim de sondagem*).
* A planilha deve manter os nomes das colunas; vírgula ou ponto decimal funcionam.

## Cobertura

COVERAGE EF1 (número mínimo de sondagens, NBR 8036), EF3 (compacidade e consistência, NBR 6484), EF5 e E32 (a folha de
campo e a sua planilha), EF6 (cotas de camadas e nível d'água) — RockFace Terra 1.6.0.
