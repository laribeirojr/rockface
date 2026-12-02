# RockFace Tempo: da lâmina à bacia

## Para que serve

Um modelo de bacia prevê como as rochas deveriam estar hoje: quão compactadas, quão cimentadas, quão quentes foram e
quando. O petrógrafo tem a resposta nas lâminas. A aba **Lâminas delgadas** põe as duas lado a lado e deixa as
lâminas calibrarem o modelo:

* **Compactação e cimentação** — o volume intergranular (IGV) e o cimento de quartzo das descrições do RockFace
  Petro, e as porosidades de plugue, ao lado da porosidade mecânica, do cimento e da porosidade do modelo nas
  profundidades das amostras; a compactação e a cimentação de quartzo do arenito ajustadas a eles.
* **Cimentos datados como paleotemperaturas** — um cimento datado por U-Pb no RockFace Atlas, com sua temperatura de
  inclusões fluidas ou de isótopos agrupados, é um ponto de temperatura numa idade; sem temperatura, o regime da fase
  na sequência paragenética o limita. Os pontos entram na calibração térmica.
* **A amostra no tempo** — sua temperatura, sua porosidade e seu cimento desde a deposição, as fases datadas nesse
  caminho e a sequência paragenética da amostra posta no tempo da sua história de soterramento.

## Antes de começar

* Um **modelo 1D num poço** que rode (*RockFace Tempo: a história de soterramento* e as páginas seguintes).
* **Amostras desse poço com profundidade** (topo, base, profundidade corrigida ou ajustada) e suas descrições no
  RockFace Petro: a composição com a porosidade intergranular e os cimentos (contados ou estimados), o tamanho de grão
  na descrição microscópica, as relações e os regimes paragenéticos (*Diagênese: ambientes, sequência paragenética e
  grafo de conhecimento*).
* Opcional: a porosidade de plugue (**Análises → Petrofísica convencional**); as inclusões fluidas dos cimentos,
  análises pontuais no RockFace Atlas com sua Th e o mineral hospedeiro (*Análises pontuais: geoquímica, datação e
  inclusões fluidas*); **Isótopos agrupados** (Δ47) com a **Fase medida** (*Análises e solicitações de análise*) ou
  como ponto com um valor Δ47; as idades U-Pb dos cimentos salvas no RockFace Atlas (*Datação U-Pb no diagrama de
  Tera-Wasserburg*).
* Ainda sem amostras? **Bacia ILUSTRATIVA** na barra de ferramentas e depois **Lâminas ILUSTRATIVAS** nesta aba: oito
  amostras inventadas do poço ILLUSTRATIVE-T1, tiradas de uma verdade conhecida, com dois cimentos datados.

## Passo a passo

1. Aba **Lâminas delgadas**, **Modelo**: um modelo 1D num poço. A tabela lista as amostras do poço por profundidade:
   MD e TVDSS, a camada, o IGV, o cimento de quartzo e a porosidade das lâminas (% da rocha) ao lado dos do modelo.
2. **Fases datadas** lista cada idade salva de uma fase dessas amostras: a idade com seu 1σ, a temperatura com seu 1σ
   (ou um limite, ≤ 70 ou ≥ 70 °C), de onde vem a temperatura e a temperatura da amostra no modelo nessa idade.
3. **Usar na calibração** grava as linhas das lâminas — IGV, cimento de quartzo e porosidade das amostras em arenito,
   as paleotemperaturas — na tabela de calibração do modelo. Gravadas de novo, substituem as anteriores; as linhas
   digitadas à mão ficam. **Temperatura e maturação → Calibrar o fluxo de calor** e **Incerteza e risco →
   Calibração** passam a usá-las.
4. **Ajustar compactação**, **Ajustar cimentação** ou **Ajustar ambas**: o coeficiente de Athy do arenito ajustado aos
   IGV; sua fração recoberta e a temperatura em que começa o cimento de quartzo ajustadas aos cimentos, com a fração
   de quartzo e o tamanho de grão medidos nas lâminas. A tabela e os gráficos mostram o modelo ajustado; nada é salvo.
5. **Adotar no modelo** grava o ajuste no modelo (a litologia da biblioteca não muda); **Remover o ajuste** volta à
   biblioteca.
6. Os gráficos: **Lâminas segundo a profundidade**, **Compactação e cimentação (COPL–CEPL)**, **Uma amostra no tempo**
   e **Sequência paragenética no tempo** (escolha a amostra ao lado). **CSV…** grava a tabela.

## Como funciona

* **O que uma lâmina dá.** As médias das descrições de cada amostra: IGV = porosidade intergranular + cimento
  intergranular + matriz deposicional (Paxton et al. 2002); COPL e CEPL, a porosidade perdida por compactação e por
  cimentação com porosidade inicial de 40 % (Lundegard 1992); o cimento de quartzo (crescimentos e quartzo que
  preenche poros); a fração de quartzo do arcabouço; o tamanho de grão (a primeira moda, senão o meio da sua classe).
* **O que o modelo dá.** A porosidade mecânica da célula que contém a amostra (o espaço poroso antes do cimento: o
  IGV do modelo), seu cimento de quartzo (Walderhaug 1996: precipitação sobre o quartzo detrítico acima de uma
  temperatura de início, a uma taxa que cresce dez vezes a cada 45 °C) e sua porosidade.
* **Ajustes.** Compactação: um fator sobre o coeficiente de Athy c da litologia (φ = φ0·exp(−c·z), Sclater & Christie
  1980) que torna mínimo o desajuste quadrático aos IGV. Cimentação: a fração recoberta da superfície do quartzo e a
  temperatura de início (70–80 °C em Walderhaug) que tornam mínimo o desajuste aos cimentos de quartzo, com a fração
  de quartzo e o tamanho de grão das lâminas. O resultado é o ajuste próprio do modelo para a litologia, aplicado onde
  o modelo a usa.
* **Paleotermômetros.** Inclusões fluidas: a média da temperatura de homogeneização Th das inclusões num mineral
  hospedeiro (as secundárias ficam de fora: são posteriores ao hospedeiro), um mínimo da temperatura de
  aprisionamento e próxima dela para as águas saturadas em gás da maioria dos cimentos diagenéticos (Goldstein &
  Reynolds 1994); sua incerteza é a dispersão das inclusões, no mínimo 5 °C. Isótopos agrupados: a temperatura
  informada, ou a de Δ47 por Δ47 = 0,0391·10⁶/T² + 0,154 (T em K, I-CDES; Anderson et al. 2021), 8 °C. Uma medida
  se liga a uma fase datada quando está nesse mineral (ou não nomeia nenhum).
* **Uma temperatura numa idade.** O modelo segue para trás, pelo soterramento, a célula que contém a amostra hoje e
  toma sua temperatura na idade; a incerteza da idade passa pela taxa de aquecimento dessa célula
  (σ² = σT² + (dT/dt·σidade)²). Sem temperatura, uma fase marcada eodiagenética deve ter se formado abaixo de cerca de
  70 °C e uma mesodiagenética acima (Morad, Ketzer & De Ros 2000) — um limite com folga de 10 °C.
* **Conferências.** Uma fase datada mais antiga que sua rocha, uma fase formada fora das temperaturas do seu regime
  além da folga, uma paleotemperatura a mais de 2σ do modelo, duas fases datadas na ordem oposta à da sequência.

## O que foi verificado

* **O termômetro**: Δ47 = 0,5939 ‰ a 25 °C, e temperatura → Δ47 → temperatura exatamente.
* **Os pontos de paleotemperatura**: um ponto na temperatura da própria célula no modelo não tem resíduo; 10 °C fora
  com σ = 5 °C dá um resíduo normalizado de 2; um limite cumprido não tem resíduo; uma idade com incerteza alarga σ
  pela taxa de aquecimento; uma célula ainda não depositada na idade não dá valor.
* **O ajuste**: um coeficiente de Athy maior baixa a porosidade mecânica do arenito e deixa igual o folhelho acima;
  uma temperatura de início menor põe cimento de quartzo onde não havia; a biblioteca não muda.
* **Lâminas ILUSTRATIVAS** (a verdade: c do arenito × 1,35, quartzo sem revestimento de 0,10 mm, cimento a partir de
  65 °C; dois cimentos datados em 85 e 4 Ma): os IGV lidos de volta dentro de meio por cento e os cimentos dentro
  de um ponto contado (0,33 %); fração de quartzo 0,78 e tamanho de grão 0,105 mm; as idades U-Pb 86,0 ± 2,0 Ma e
  3,98 ± 0,10 Ma (2σ); antes de qualquer ajuste o modelo fica 4,3 % acima dos IGV e não tem cimento. **Ajustar
  ambas** (69 execuções, menos de um minuto): c 0,27 → 0,369 1/km (× 1,37), início 62,7 °C, fração recoberta 0,0; os
  IGV então com RMS de 1,2 % e os cimentos de 0,1 %.
* **O fluxo de calor só pelos cimentos datados**: com o fluxo de calor posto em 0,8 do modelo, as cinco
  paleotemperaturas o trazem de volta a 0,998.
* **A sequência**: a calcita precoce antes do quartzo, a calcita datada em cerca de 85 Ma, a amostra mais profunda
  entrando nas temperaturas mesodiagenéticas a 3,0 Ma; nenhuma conferência acusada; uma fase movida para antes da sua rocha é
  acusada.

## Por script

```python
m = prj.tempo_example()                                    # ILUSTRATIVO
m.example_thin_sections()                                  # amostras ILUSTRATIVAS do seu poço
for s in m.thin_sections():
    print(s["name"], s["tvdss"], s["igv"], s["quartz_cement"], s["plug_porosity"])
print(m.dated_phases())
f = m.fit_thin_sections("both")
print(f["c_factor"], f["t_cement_after"], f["before"], f["after"])
m.adopt_lithology_adjust(f["adjust"])
m.use_thin_sections()                                      # as linhas na tabela de calibração
print(m.calibrate_heat_flow())
c = m.compare_thin_sections()
print(c.misfit(), c.checks())
m.thin_section_plot(c, "sequencia.pdf", "petro_sequence", sample="ILL-T1-08")
```

## Limites e problemas comuns

* O IGV se compara com a porosidade mecânica do modelo só em arenitos de grãos rígidos: grãos dúcteis, pseudomatriz e
  cimentos precoces que afastaram os grãos o tornam maior do que a compactação sozinha faria; deixe essas amostras
  fora do ajuste (ou ajuste uma litologia própria para elas).
* O modelo conhece só o cimento de quartzo: os cimentos carbonáticos, de argila e outros entram no CEPL das lâminas,
  mas não no do modelo.
* Um arenito de cada vez: amostras em várias litologias são ajustadas num modelo por litologia.
* O início da cimentação e a fração recoberta mal se distinguem quando há pouco cimento; olhe os cimentos segundo a
  profundidade antes de confiar neles.
* Th é um mínimo da temperatura de aprisionamento; com pouco gás na água pode ser preciso corrigir pela pressão. Os
  70 °C entre eo- e mesodiagênese são um limite aproximado, usado como limite com folga.

## Cobertura

COVERAGE TMI1 (da lâmina à bacia: a petrografia e os cimentos datados das amostras calibrando o modelo de bacia) — a
primeira das inovações do RockFace Tempo, 2.12.0.
