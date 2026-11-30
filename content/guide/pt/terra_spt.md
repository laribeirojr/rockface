# RockFace Terra: o SPT e o boletim de sondagem

## Para que serve

Lançar o **SPT** de uma sondagem à percussão metro a metro, como o sondador anotou — os golpes de cada segmento de
15 cm, a penetração com o peso próprio do martelo, a fração de um segmento interrompido —, obter o **N_SPT** e as duas
curvas de resistência, conferir a sondagem com o **critério de paralisação**, revisá-la no escritório com a lista de
**pendências** e imprimir o **boletim de sondagem** em PDF ou DXF com a identidade da sua empresa.

## Antes de começar

Uma obra com uma sondagem à percussão (SP) ou mista (SM), suas camadas e seus níveis d'água (veja *RockFace Terra:
obras, furos, camadas e níveis d'água*). Para o boletim, informe a empresa uma vez: **SPT e boletim → Empresa…** (nome,
endereço, telefone, e-mail, o responsável técnico com o registro profissional e uma imagem do logotipo).

## Passo a passo

1. Escolha a sondagem na lista ou no mapa e abra a aba **SPT e boletim**.
2. Preencha o cabeçalho da sondagem: **Método**, **Diâmetro (mm)**, **Revestimento final (m)** e, se a sondagem não
   terminou pelo critério da norma, o **Motivo da paralisação**.
3. Clique em **Acrescentar os metros**: uma linha por metro de 1 m até a profundidade final. Em cada linha digite os
   golpes do 1º, 2º e 3º segmentos; os centímetros ficam em 15, a não ser que o segmento tenha sido menor. As colunas
   *Como se escreve* e *N_SPT* acompanham o que você digita: "9" para 2 + 4 + 5 golpes, "30/8" quando 30 golpes
   cravaram só 8 cm, "P/45" para 45 cm com o peso do martelo. Um ponto de interrogação indica um lançamento fora das
   regras; a dica diz qual.
4. **Salvar os SPT**. Cada profundidade recebe sua amostra, "Am 01 (1,00–1,45)".
5. **Revisar**: a caixa *Pendências* diz se o critério de paralisação foi atingido e lista o que falta — um metro sem
   SPT, um SPT sem camada ou sem amostra, uma camada sem material ou sem estado, um estado que o N contradiz, nenhum
   nível d'água nem "furo seco", nenhum motivo para um fim antecipado.
6. **Preencher os estados**: a compacidade ou consistência de cada camada pelo seu N, onde não houver. Corrija o que
   for preciso na aba **Furo** e depois **Marcar como revisado**.
7. Escolha o leiaute do boletim — **20 m por folha A4** ou **1:100** —, as **Curvas do SPT** e o **Idioma do
   boletim**, veja a prévia e clique em **Boletim em PDF…** ou **Boletim em DXF…**; **Boletins de todas as
   sondagens…** grava um arquivo por SP e SM da obra.

## Opções

| Campo | O que muda |
|---|---|
| Critério de paralisação | NBR 6484:2020 (5.2.4.2) por padrão; três opções de contratos: 5 m com N > 40 ou mais de 10 m com N > 30; 3 m com N > 15; 15 m e depois 5 m com N > 15 |
| Metros por folha | 20 m por folha A4, com folhas acrescentadas quando preciso; ou 1:100 (18 m por folha A4) |
| Curvas do SPT | Os 30 cm iniciais tracejados e os 30 cm finais (N_SPT) contínuos (ABGE 109), ou só o N_SPT |
| Idioma do boletim | Inglês, espanhol ou português, qualquer que seja o idioma do programa |

## Como funciona

* O **N_SPT** é a soma dos golpes do 2º e do 3º segmentos (NBR 6484:2020). A cravação é interrompida com mais de 30
  golpes num segmento ou com 5 golpes sem avanço; o boletim escreve a fração desse segmento e o ponto da curva vai
  para a borda direita. A penetração com o peso do martelo conta como segmentos sem golpe.
* **Critério de paralisação** (NBR 6484:2020, 5.2.4.2, quando o contratante não deu outro): 10 m seguidos com N ≥ 25,
  8 m com N ≥ 30 ou 6 m com N ≥ 35. Uma interrupção conta como acima de todos os limites.
* **Estados** (NBR 6484:2020, anexo A): areias e siltes arenosos pela compacidade, argilas e siltes argilosos pela
  consistência, pela mediana dos N dos SPT dentro da camada.
* **O boletim** traz o que a ABGE 103 pede do perfil individual: empresa, cliente, obra, furo, local, método e
  diâmetro, cota da boca, SIRGAS 2000 / UTM e latitude–longitude, datas, a tabela do nível d'água com o
  revestimento, os golpes por segmento, o N_SPT, as amostras, o perfil com suas hachuras, a descrição com origem, cor e
  estado, o motivo da paralisação e o responsável com o registro. As hachuras são do próprio RockFace.
* **DXF**: AutoCAD R12, em milímetros, cada elemento na sua camada (FRAME, TEXT, GRID, HATCH, PROFILE, CONTACT,
  SAMPLES, BLOWS, CURVE_N, CURVE_N0, WATER); as folhas lado a lado.

## Por script

```python
s = prj.terra_site("ILLUSTRATIVE site")
s.set_spt("SP-01", 1.0, text="2/15 4/15 5/15")     # ou blows=[2, 4, 5]
s.set_spt("SP-01", 11.0, text="12/15 30/8")        # interrompido
s.spt("SP-01")[0]["n"]                             # 9
s.stopping("SP-01")                                # {"reached": …, "depth_m": …, "rule": …}
s.pending("SP-01"); s.fill_states("SP-01")
prj.set_terra_company(name="ILLUSTRATIVE Ltda.", responsible="Eng. ILLUSTRATIVE", registry="CREA 000000/D")
s.write_log("SP-01", "SP-01.pdf", lang="pt")       # ou .dxf; metres_per_sheet=18, curves="nspt"
s.write_logs("boletins", fmt="pdf")
```

## Limites e problemas comuns

* A parte em rocha de uma sondagem mista ou rotativa (manobras, recuperação, RQD, classes da ABGE 109) é lançada na
  aba **Rocha** (*RockFace Terra: sondagens rotativas e mistas*); o boletim SM ou SR a mostra ao lado do SPT.
* As hachuras seguem as convenções usuais do desenho geológico; a NBR 13441 não é pública e não é reproduzida.
* O logotipo é desenhado só no PDF; o DXF deixa o espaço para ele.

## Cobertura

COVERAGE E3 (lançamento de campo metro a metro), E4 (revisão no escritório e pendências), E5 (N_SPT e as duas curvas),
E6 (o boletim SPT, 20 m por folha), E7 (os boletins em DXF), E29 (a identidade da empresa), G20 (relatórios com
cabeçalho próprio e em três idiomas) — RockFace Terra 1.6.0.
