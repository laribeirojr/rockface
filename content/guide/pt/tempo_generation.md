# RockFace Tempo: geração e expulsão

## Para que serve

Uma **rocha geradora** contém matéria orgânica (querogênio) que, soterrada e aquecida, se transforma em óleo e gás. A
aba **Geração e expulsão** acompanha essa transformação em cada rocha geradora de um modelo 1D, da deposição até
hoje, e diz **quando** a rocha começou a liberar petróleo, **quanto** gerou e **quanto saiu** dela. Ela oferece:

* as **rochas geradoras** do modelo com o seu conteúdo orgânico (**COT**), a sua qualidade (**índice de hidrogênio,
  IH**) e a sua **cinética** — a velocidade com que o querogênio reage com a temperatura;
* uma **biblioteca de cinéticas** com a fonte de cada valor e um **editor** para as suas;
* a **taxa de transformação** (a parcela do querogênio já convertida) ao longo do tempo;
* o óleo e o gás **gerados**, **retidos** na rocha geradora, **expulsos** dela e, para o óleo que fica, **craqueados**
  em gás e coque;
* o **início da expulsão** (idade e temperatura), a sua taxa máxima e o seu fim, o COT e o IH de hoje;
* o **diagrama de eventos** do sistema petrolífero e os gráficos da geração e da cinética.

## Antes de começar

* Um modelo 1D com a história de soterramento e a história térmica (*RockFace Tempo: a história de soterramento*,
  *RockFace Tempo: temperatura e maturação*) — as temperaturas comandam as reações.
* As camadas do modelo têm os seus **papéis** (geradora, reservatório, selo, sobrecarga) na aba **Modelo de bacia**;
  o diagrama de eventos os desenha.
* A **bacia ILLUSTRATIVE** já tem uma rocha geradora ILLUSTRATIVE: o folhelho abaixo do sal com COT de 4 % e IH de
  500 mg HC/g COT, com a cinética tipo II do LLNL. A riqueza é inventada; a cinética é publicada.

## Passo a passo

1. Aba **Geração e expulsão**: escolha o **modelo**; a história é calculada na hora.
2. **Rochas geradoras**: uma linha por rocha geradora — a **camada** (pelo horizonte do topo), o **COT** em %, o
   **IH** em mg HC/g COT (os valores na deposição, antes de qualquer conversão) e a **cinética**. **+** acrescenta uma
   linha, **−** remove a selecionada.
3. **Expulsão e craqueamento**: o **óleo retido** e o **gás retido** por grama de carbono orgânico (0,1 e 0,02 por
   padrão), o **carbono no petróleo** (0,85 por padrão) e se o óleo retido se **craqueia** em gás e coque.
4. **Biblioteca de cinéticas**: escolha um modelo para ver os seus componentes, o craqueamento e a fonte. **Editar…**
   o abre no editor (um modelo da biblioteca é salvo como cópia com um nome novo), **Nova…** começa um vazio,
   **Excluir** remove um modelo seu que nenhuma rocha geradora use, **Importar…** e **Exportar…** leem e gravam um
   modelo em JSON.
5. No **editor**: o **nome** e a **fonte** (a publicação); uma linha por **componente** com o nome, a **fase** (óleo
   ou gás), a **fração do potencial**, o fator de frequência **A** (1/s), as **energias** (kcal/mol) e os seus
   **pesos**, separados por vírgulas. **Gaussiana (média, σ)** preenche a linha selecionada com uma distribuição
   normal de energias. Marque **Craqueamento do óleo retido** para dar o rendimento em gás (o resto vira coque), A,
   energias e pesos. **Salvar** verifica e guarda o modelo.
6. **Salvar e calcular**. O resumo traz, para cada rocha geradora, o COT e o IH na deposição e hoje, a taxa de
   transformação de hoje, o óleo e o gás gerados, expulsos e retidos (kg por m² da camada), o início da expulsão com
   idade e temperatura, a idade da taxa máxima e a idade em que 99 % da expulsão de hoje já tinha ocorrido; depois vêm
   os avisos.
7. Escolha os **gráficos** nos dois painéis — **geração e expulsão ao longo do tempo**, o **diagrama de eventos**, a
   **cinética**, a história de soterramento com as janelas de maturação, a história de soterramento — e **Salvar o
   gráfico…** (PDF, DXF, SVG ou PNG). **Exportar a geração (CSV)…** grava a taxa de transformação e as massas de cada
   rocha geradora em cada passo de tempo.

## Como funciona

* **Cinética.** O querogênio é um conjunto de **componentes**, cada um um conjunto de reações paralelas de primeira
  ordem com a taxa k = A·exp(−E/RT) para cada energia de ativação E da sua distribuição (Tissot & Espitalié 1975;
  Burnham & Sweeney 1989). A parcela que resta de uma reação é exp(−I), com I a soma da taxa ao longo da história de
  temperatura; a taxa de transformação do componente é a soma ponderada das parcelas convertidas. Dentro de um passo
  de tempo a temperatura varia linearmente, e o passo é dividido em subpassos curtos o bastante para que a taxa mais
  rápida mude pouco.
* **Potencial.** O petróleo que uma célula pode gerar é a sua massa de rocha × COT × IH; a fração de cada componente
  vira óleo ou gás conforme se converte. Um modelo de **dois componentes** tem um componente de óleo e um de gás; um
  modelo **global**, um componente tomado como óleo; um modelo **multicomponente**, quantos se queira.
* **Craqueamento.** O óleo retido na rocha geradora se craqueia pelas suas próprias reações de primeira ordem; uma
  parcela (o rendimento) vira gás e o resto coque, que fica na rocha como carbono.
* **Retenção e expulsão.** A rocha geradora retém petróleo até uma capacidade proporcional ao seu carbono orgânico
  residual (Pepper & Corvi 1995, parte III: cerca de 0,1 g de óleo e 0,02 g de gás por grama de carbono); o que passa
  disso é expulso naquele passo. O carbono residual é o carbono inicial menos o carbono do petróleo gerado (a sua
  fração de carbono) mais o coque; ele diminui conforme a rocha matura, e a rocha retém menos.
* **COT e IH de hoje.** O COT é o carbono residual (com o do petróleo retido) sobre a massa de rocha; o IH é o
  potencial ainda não convertido sobre esse carbono.
* **O diagrama de eventos** (Magoon & Dow 1994) mostra quando se depositaram as camadas de cada papel, o período de
  expulsão de cada rocha geradora e o **momento crítico**, tomado aqui como a época da maior taxa de expulsão.
* **As cinéticas da biblioteca**, com as fontes: **Tipo II (LLNL), óleo e gás** — A = 3,012·10¹³ 1/s, 5, 20, 50, 20 e
  5 % do potencial a 49–53 kcal/mol, potenciais de óleo e gás de 350 e 65 mg/g COT, craqueamento do óleo com
  A = 1,015·10¹² 1/s e 54 kcal/mol, metade para gás (Lawrence Livermore National Laboratory, Burnham & Sweeney 1989,
  conforme a tabela 3 do artigo 98004 do AAPG Search and Discovery); **Tipo II-S, Monterey** e **Tipo II-S, Kirkuk** —
  A = 1,5·10¹⁴ 1/s com distribuições discretas de 40 a 60 kcal/mol (Tissot, Pelet & Ungerer 1987, na mesma tabela);
  **Tipo I, genérico** e **Tipo II, genérico** (Burnham, Lawrence Livermore National Laboratory, OSTI 10185623); e
  as **organofácies de Pepper & Corvi** (1995, parte I, Marine and Petroleum Geology 12(3): 291–319, tabelas 3, 4 e
  6), cada uma com um componente de óleo e um de gás como uma distribuição gaussiana de energias com um só A, e a
  fração de gás G° típica da organofácies: **A** (marinha, silicosa ou carbonática; óleo A = 2,13·10¹³ 1/s, média
  206,4 kJ/mol, σ 8,2; gás 0,17), **B** (marinha, siliciclástica; 8,14·10¹³, 215,2, 8,3; gás 0,17), **C**
  (lacustre; 2,44·10¹⁴, 221,4, 3,9; gás 0,13), **D/E** (terrígena, cerosa; 4,97·10¹⁴, 228,2, 7,9; gás 0,23) e **F**
  (terrígena, pobre em ceras; 1,23·10¹⁷, 259,1, 6,6; gás 0,44). Os autores consideram a cinética de gás da D/E pouco
  confiável, então a D/E usa a cinética de gás da F, como eles recomendam. Outros conjuntos publicados entram pelo
  editor com a sua fonte.

## O que foi verificado

* A **conversão isotérmica** é igual à forma fechada 1 − exp(−k·t) até 10⁻⁹.
* O **aquecimento constante** concorda com um integrador adaptativo de EDO (LSODA) dentro de 4·10⁻⁶ na taxa de
  transformação.
* As **distribuições gaussianas** mantêm a média e o desvio padrão; uma dada em kJ/mol é convertida.
* **Balanço de massa**: o óleo gerado é igual ao óleo retido, expulso e craqueado, e o óleo craqueado é igual ao gás e
  ao coque que formou, até 10⁻⁹ das quantidades. Sem retenção, tudo é expulso; com uma retenção muito grande, nada é.
* O **craqueamento em sistema fechado** a temperatura constante segue exp(−k·t), com metade do óleo craqueado em gás.
* **Ordem das cinéticas** a uma taxa de aquecimento geológica de 2 °C/Ma: os querogênios tipo II-S, ricos em enxofre,
  convertem primeiro (metade a cerca de 110 °C), o tipo II perto de 130 °C e o tipo I por último (cerca de 142 °C),
  como descreve a literatura.
* **As organofácies de Pepper & Corvi** contra as janelas da sua tabela 5 (de 10 a 90 % convertido a 2 °C/Ma): óleo
  A 95–135 °C, B 105–145, C 120–140, D/E 120–160, F 145–175; gás A 105–155, B 140–210, C 135–170, D/E e F 175–220.
  Todos os limites são atingidos a menos de 5 °C, exceto o fim do gás da C (178 °C contra 170).
* **A bacia ILLUSTRATIVE**: a sua rocha geradora, depositada sobre um rifte quente, começa a expulsar a 122 Ma perto de
  86 °C, tem a maior taxa de expulsão a 120 Ma e está cerca de 40 % convertida hoje, com cerca de 72 % do seu óleo
  expulso; o COT cai de 4 para 3,5 % e o IH de 500 para cerca de 340.

## Por script

```python
m = prj.tempo_example()                                    # ILLUSTRATIVE
gh = m.generation()
s = gh.source("Base Salt")
print(s.tr[-1], s.onset, s.peak, s.toc_now, s.hi_now)
print({k: v[-1] for k, v in s.masses.items()})             # kg/m² hoje
print(prj.kinetics())                                      # a biblioteca com as fontes
print(prj.kinetics_model("pepper_corvi_b")["components"][0]["A"])   # organofácies B, óleo
prj.save_kinetics({"name": "ILLUSTRATIVE gaussian", "source": "ILLUSTRATIVE",
                   "components": [{"phase": "oil", "A": 1e14, "mean": 52.0, "sigma": 2.0}]})
m.set_generation(sources={"Base Salt": {"toc": 4.0, "hi": 500.0, "kinetics": "ILLUSTRATIVE gaussian"}},
                 oil_sorption=0.15)
m.write_plot("eventos.pdf", kind="events", lang="pt")
m.write_plot("cinetica.svg", kind="kinetics", lang="pt")
m.write_generation_csv("geracao.csv")
```

## Limites e problemas comuns

* A história é a de um ponto (1D); para onde vai o petróleo expulso — migração e acumulação — vem na 2.8.0–2.9.0, e os
  modelos 2D e 3D na 2.6.0 e na 2.7.0.
* A expulsão segue apenas uma capacidade de retenção; a pressão do petróleo gerado e o seu efeito na pressão de poros
  não são modelados.
* O gás gerado e expulso é uma fase só; a sua composição e a do óleo (componentes como C1, C2–C5, C6+) não são
  acompanhadas.
* O COT e o IH são os da deposição; valores medidos em amostras maturas precisam antes ser restaurados.
* Um modelo cinético vale o que vale a sua fonte: um modelo sem craqueamento deixa o óleo retido sem craquear, com um
  aviso.

## Cobertura

COVERAGE PME1 (rochas geradoras: conteúdo orgânico, qualidade e cinética), PME2 (um banco de cinéticas de reação;
cinéticas de dois componentes), PME3 (cinéticas multicomponentes), PME4 (taxa de transformação, geração e início da
expulsão), PME5 (adsorção na rocha geradora e expulsão), PME6 (editor de cinéticas e componentes) — RockFace Tempo
2.5.0; as organofácies de Pepper & Corvi na 2.14.1.
