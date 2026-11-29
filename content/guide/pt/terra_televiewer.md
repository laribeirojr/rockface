# RockFace Terra: o imageamento de furo

## Para que serve

Trazer a **imagem desenrolada da parede** e a **tabela de estruturas** de um perfilador ótico ou acústico, conferir
cada linha, ver cada estrutura como a sua **senoide** na parede e no **testemunho virtual**, e imprimir as **folhas
1:50** com a **rede de Schmidt** dos polos e a **roseta** das direções de mergulho.

## Antes de começar

Uma sondagem cuja parte em rocha foi imageada: a imagem (PNG, JPEG ou TIFF, com a borda esquerda no norte, como a
empresa de perfilagem entrega) e a tabela de estruturas (CSV ou texto separado por tabulação).

## Passo a passo

1. Escolha a sondagem, abra **Rocha → Imageamento** e clique em **Imagem da parede…**. A imagem é colocada sobre o
   trecho em rotativa da sondagem.
2. Escolha **Acrescentar às estruturas do imageamento** ou **Substituir as estruturas do imageamento** e clique em
   **Tabela de estruturas…**. A mensagem lista as linhas lidas e cada linha recusada com o número e o motivo.
3. A prévia mostra a primeira folha: a parede com as senoides em vermelho, o testemunho virtual e a lista de
   estruturas com mergulho, direção, classe e tipo.
4. **Folhas 1:50 em PDF…** ou **em DXF…** grava cada folha de 8 m e uma última folha com a rede e a roseta.
5. **Propor senoides (IA)…** propõe os planos na imagem com a sua atitude verdadeira, para você aceitar (veja
   *IA nas caixas de testemunho, nas imagens de furo e nos perfis escaneados*).

## Opções

| Campo | O que muda |
|---|---|
| Acrescentar / Substituir | Manter as estruturas do imageamento já lidas, ou substituí-las; a descrição do testemunho nunca é tocada |

## Como funciona

* **A tabela**: as colunas são achadas pelo nome em português, inglês ou espanhol (profundidade, mergulho, azimute ou
  direção de mergulho, tipo, abertura); vírgula, ponto e vírgula ou tabulação; ponto ou vírgula decimal. Uma linha é
  recusada quando um número não pode ser lido, falta a profundidade ou o mergulho, a profundidade está fora do furo,
  o mergulho fora de 0–90° ou a direção fora de 0–360°.
* **Convenções** (a ABGE 105 as deixa em aberto): a borda esquerda da imagem é o norte; mergulho a partir da
  horizontal, direção a partir do norte; num furo vertical de raio r, um plano na profundidade d com mergulho δ para α
  corta a parede ao longo de d + r·tan δ·cos(θ − α).
* **A rede**: igual área (Schmidt), hemisfério inferior, polos dos planos, círculos a cada 10°. **A roseta**: as
  direções de mergulho em classes de 10°. O plano médio das estruturas vem escrito embaixo.
* **O testemunho virtual**: a imagem enrolada num cilindro e vista do sul, sombreada para as bordas.

## Por script

```python
s.televiewer_image("SM-02", "parede.png", 15.13, 21.83, diameter_mm=76)
rep = s.import_structures("SM-02", "estruturas.csv", mode="replace")   # {"added": n, "refused": [(linha, motivo)]}
s.discontinuities("SM-02", "televiewer")
s.televiewer_sheets("SM-02", "SM-02-imageamento.pdf")
rf.terra.televiewer.fit_sinusoid(azimutes, profundidades, 76.0)       # (profundidade, mergulho, direção)
rf.terra.televiewer.mean_pole(planos)
```

## Limites e problemas comuns

* A imagem não é processada (sem detecção de breakouts, sem abertura pela amplitude acústica): o RockFace lê o que a
  empresa de perfilagem entrega.
* O desvio do furo ainda não é corrigido: as estruturas são tomadas como medidas.

## Cobertura

COVERAGE E16 (imagens da parede e tabelas de estruturas, o testemunho virtual, folhas 1:50 de 8 m), E17 (linhas
conferidas, linhas com erro recusadas, acrescentando ou substituindo), E18 (senoides, a roseta e a rede de Schmidt com
classes de 10°) — RockFace Terra 1.7.0.
