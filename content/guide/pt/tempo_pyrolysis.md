# RockFace Tempo: cinética por pirólise

## Para que serve

A geração de petróleo num modelo de bacia depende da cinética da rocha geradora: a rapidez com que o seu querogênio
se decompõe a cada temperatura. A biblioteca do RockFace Tempo tem cinéticas publicadas para os tipos de querogênio
usuais, mas uma rocha geradora é mais bem descrita pela sua própria. A aba **Cinética por pirólise** ajusta-a a
pirólises de laboratório da amostra a várias taxas de aquecimento:

* **A reta de Kissinger** — o deslocamento da temperatura da taxa máxima de geração com a taxa de aquecimento dá uma
  energia de ativação central e um primeiro fator de frequência (Kissinger 1957).
* **Dois modelos** — reações paralelas de primeira ordem com um fator de frequência A e uma distribuição **discreta**
  de energias de ativação (uma a cada 1 kcal/mol) ou **gaussiana** (uma média e um desvio padrão), os dois modelos de
  Burnham & Braun (1999), ajustados a todas as curvas de uma vez.
* **A bacia** — os modelos ajustados lidos numa taxa de aquecimento geológica (2 °C/Ma por padrão) ao lado de um modelo
  da biblioteca: as temperaturas de 10, 50 e 90 % de transformação.
* **As cinéticas do projeto** — o ajuste escolhido é guardado entre as cinéticas do projeto, onde a aba **Geração** e
  os modelos 2D e 3D o oferecem como os da biblioteca.

## Antes de começar

* **Pirólises programadas de uma amostra** a três ou mais taxas de aquecimento constantes, num fator de dez ou mais
  (por exemplo 1, 3, 10 e 30 K/min), cada uma uma curva da taxa de geração (o sinal S2) contra a **temperatura da
  amostra**, completa de antes do início até depois do fim do pico.
* Um **arquivo CSV** com uma linha por ponto e três colunas: `heating_rate_k_min`, `temperature_c` e `signal` (vírgula,
  ponto e vírgula ou tabulação; outros nomes usuais como "Heating rate (K/min)", "Temperature (°C)" e "S2" são
  entendidos; as linhas que começam com # são notas).
* Ainda sem dados? **Conjunto ILUSTRATIVO** nesta aba: quatro curvas a 1, 3, 10 e 30 K/min calculadas com a cinética
  genérica de tipo II da biblioteca (Burnham), com uma linha de base inclinada e um ruído de 1 % do pico. O ajuste deve
  devolver esse modelo.

## Passo a passo

1. Aba **Cinética por pirólise**, **Importar CSV…** (ou **Conjunto ILUSTRATIVO**). O conjunto fica no projeto e é
   escolhido em **Conjunto de pirólise**; é ajustado logo que escolhido.
2. A tabela **Corridas** lista cada taxa de aquecimento com os seus pontos, a sua faixa de temperatura, o Tmax medido
   (a temperatura da taxa máxima) e o Tmax e o desajuste de cada ajuste.
3. **Ajuste**: o **Passo de energia** da distribuição discreta (1 kcal/mol por padrão); o **Fator de frequência A** —
   vazio para o A de menor desajuste, ou um valor a impor; uma **Correção de temperatura** somada a todas as
   temperaturas (a diferença entre o forno e a amostra, se o laboratório a deu); a **Taxa de aquecimento geológica**;
   o modelo da biblioteca com que **Comparar com**. **Ajustar**.
4. O texto dá a energia e o A de Kissinger, o A, a energia média e a dispersão de cada ajuste, o seu desajuste (raiz
   da média dos quadrados das diferenças, em % do pico médio) e o R², as temperaturas de 10, 50 e 90 % de
   transformação na taxa geológica, a diferença entre os dois ajustes ali, o ajuste de menor desajuste e os avisos.
5. Os gráficos: **Curvas de pirólise e ajuste** (escolha a distribuição ao lado), **Energias de ativação**, **Gráfico
   de Kissinger** e **Na taxa de aquecimento geológica**. **Salvar o gráfico…** grava-os em PDF, SVG, DXF ou PNG.
6. **Guardar como cinética do projeto**: um **Nome**, a **Distribuição** (é proposta a de menor desajuste) e a **Fase**
   do que ela gera (óleo, ou gás para uma rocha propensa a gás). **Salvar cinética**. A fonte da nova cinética diz que
   conjunto, taxas e método a deram (ILUSTRATIVA quando o conjunto o é). **CSV das curvas…** grava as curvas medidas e
   ajustadas.

## Como funciona

* **As curvas.** De cada curva é subtraída a reta entre as médias dos seus três primeiros e três últimos pontos, os
  valores negativos são zerados, e a curva é dividida pela sua área: torna-se dα/dT, a fração do potencial convertida
  por grau. As curvas são comparadas a cada 2 °C. O Tmax é o topo de uma parábola ajustada aos pontos acima de 80 % do
  pico.
* **As reações.** Cada energia E é uma reação de primeira ordem k = A·e^(−E/RT). Aquecida à taxa β desde 100 °C, a sua
  fração convertida é α = 1 − e^(−I), onde I é a soma de k·ΔT/β em passos de 0,5 °C (trapézios), e a sua taxa é
  dα/dT = (k/β)·e^(−I). A taxa de um modelo é a soma ponderada das das suas reações.
* **Kissinger.** Na taxa máxima de uma reação de primeira ordem ln(β/Tm²) = ln(AR/E) − E/(R·Tm) (β em K/s, Tm em K): a
  inclinação da reta pelas corridas dá E, o seu intercepto A. Para uma distribuição de energias isto é uma energia
  central e um valor inicial de A, não o modelo.
* **Distribuição discreta.** Para um dado A as energias são as cujas reações têm o pico dentro das curvas (dois passos
  a mais de cada lado), e os seus pesos são achados por mínimos quadrados não negativos em todas as curvas de uma vez
  (Lawson & Hanson 1974). Pesos abaixo de 0,5 % são tomados como ruído, retirados, e os outros ajustados de novo. O A é
  o de menor desajuste: log A a cada 0,25 dentro de ±3 do de Kissinger, depois refinado.
* **Distribuição gaussiana.** A, a média e o desvio padrão ajustados por mínimos quadrados não lineares a partir do
  ajuste discreto; a distribuição é cortada a cada σ/8 em ±3,5σ. Guardada no projeto como uma média e um desvio padrão.
* **A bacia.** Cada modelo é aquecido à taxa geológica desde 0 °C com a integração da biblioteca de cinéticas, e são
  lidas as temperaturas de 10, 50 e 90 % de transformação (Ungerer & Pelet 1987). O laboratório aquece umas dez ordens
  de grandeza mais depressa, de modo que pequenas diferenças de A e E no laboratório viram grandes na bacia.
* **Avisos.** Menos de três taxas de aquecimento; taxas num fator menor que dez; uma curva com mais de 5 % do seu pico
  numa ponta (cortada, ou linha de base errada); pontos de Kissinger fora de uma reta (r² abaixo de 0,99); um desajuste
  acima de 5 %; os dois ajustes a mais de 5 °C um do outro a 50 % na bacia.

## O que foi verificado

* **A integração** concorda com a da biblioteca (usada pelos modelos de bacia) dentro de 0,0001 de conversão de 100 a
  600 °C a 10 K/min, e a taxa integra-se na conversão.
* **Uma reação única** (A = 10¹⁴ s⁻¹, 52 kcal/mol) a 2, 5, 15 e 50 K/min: Kissinger dá 52,01 kcal/mol e
  log A = 14,02; o ajuste discreto log A = 14,00 e 52,01 kcal/mol com dispersão de 0,07; o gaussiano um σ de 0,05.
* **O conjunto ILUSTRATIVO sem ruído** devolve a cinética genérica de tipo II: A = 3,004·10¹³ s⁻¹ (3·10¹³), pesos 0,05,
  0,15, 0,45, 0,20, 0,10 e 0,05 a 49–54 kcal/mol, desajuste 0,005 %; 50 % de transformação a 2 °C/Ma a 131,6 °C, como o
  modelo.
* **Com 1 % de ruído**: Kissinger 50,7 kcal/mol e 2,4·10¹³ s⁻¹; discreta A = 3,1·10¹³ s⁻¹, 51,4 ± 1,1 kcal/mol,
  desajuste 1,0 %; gaussiana A = 3,5·10¹³ s⁻¹, 51,5 ± 1,1 kcal/mol, desajuste 1,3 %; o Tmax de cada corrida dentro de
  0,6 °C; a 2 °C/Ma 117 / 132 / 147 °C (discreta) e 117 / 132 / 147 °C (o modelo), os dois ajustes a 0,5 °C um do
  outro a 50 %.
* **Por que várias taxas**: a curva de 10 K/min sozinha é ajustada quase igualmente bem (desajuste 0,8–1,2 %) com
  A = 10¹¹, 10¹³ ou 10¹⁶ s⁻¹, que põem os 50 % de transformação a 103, 126 e 156 °C na bacia. Só com as corridas de 3 e
  10 K/min o ajuste discreto fica 1 °C e o gaussiano 3 °C fora a 50 %, e os dois avisos são dados.

## Por script

```python
import rockface.api as rf
prj = rf.create("kinetics.rockface")
prj.example_pyrolysis()                                    # ILUSTRATIVO
s = prj.read_pyrolysis("my_sample.csv", sample="Shale A")  # ou: as suas corridas
r = prj.fit_pyrolysis(s["name"], reference="llnl_type2")   # A=…, step=1.0, t_offset=0.0, geo_rate=2.0
print(r.kissinger["E"], r.kissinger["A"])
for name, f in r.fits.items():
    print(name, f.A, f.mean_e, f.sd_e, f.rms_pct)
print(r.geo["models"], r.issues, r.run_rows())
prj.save_pyrolysis_kinetics(r, "Shale A", method="discrete", phase="oil")
prj.pyrolysis_plot(r, "curves.pdf", "py_curves", method="gaussian")
prj.write_pyrolysis_fit_csv(r, "fit.csv")

print(rf.tempo.pyrolysis.extrapolate({"a": prj.kinetics_model("Shale A")}, rate_c_per_ma=5.0)["models"])
```

## Limites e problemas comuns

* **A temperatura da amostra.** O ajuste usa as temperaturas dadas. O forno de um instrumento pode diferir da amostra
  em vários graus, e diferentemente a cada taxa de aquecimento; uma **Correção de temperatura** constante só ajuda
  quando a diferença é a mesma em todas as corridas. Pontos de Kissinger fora de uma reta são o sinal habitual.
* **Um fator de frequência.** Os dois modelos partilham um A para todas as energias, como na biblioteca. Modelos com A
  variando com E (ln A = a + b·E) e modelos de vários componentes (óleo e gás, ou com o craqueamento do óleo) são
  entrados à mão no editor de cinéticas da aba Geração.
* **Geração global.** O ajuste descreve a geração total do sinal S2, guardada como um componente da fase escolhida; a
  partição entre óleo e gás precisa de outros experimentos (pirólise em sistema fechado).
* **A distribuição discreta** segue os dados de perto e pode mostrar pesos isolados; a gaussiana é mais suave. Quando
  diferem muito na bacia, os dados não fixam a cinética: acrescente taxas de aquecimento.
* **Matriz mineral e sistemas fechados.** Pirólises em sistema aberto da rocha total são ajustadas como estão; efeitos
  da matriz, da retenção ou da pressão não são modelados.

## Cobertura

COVERAGE TMI3 (cinética por pirólise: energias de ativação ajustadas a pirólises de laboratório a várias taxas de
aquecimento) — a terceira das inovações do RockFace Tempo, 2.14.0.
