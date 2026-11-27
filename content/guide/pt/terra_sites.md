# RockFace Terra: obras, furos, camadas e níveis d'água

## Para que serve

O RockFace Terra guarda a investigação do subsolo raso de uma obra de um cliente:

- sondagens à percussão (SPT), mistas e rotativas;
- furos a trado e poços de inspeção;
- poços de monitoramento, piezômetros e poços de vapor;
- os pontos de ensaios de campo.

Para cada furo, ficam a posição, as camadas descritas, os níveis d'água na perfuração e em cada campanha de
monitoramento, as amostras e os ensaios. O **mapa dos pontos** mostra a obra inteira de uma vez. Cada **furo** abre com
o seu registro e com as perguntas que um revisor faria. Os furos podem entrar no cadastro de poços do RockFace Petro;
assim, amostras, lâminas, perfis e trajetórias do resto do suite ficam ligados a eles.

## Antes de começar

É preciso um projeto (Arquivo → Novo projeto no Petro, ou qualquer arquivo `.rockface`). Abra o Terra pelo Petro
(Início → Terra, Ctrl+Shift+T) ou sozinho (`rockface terra projeto.rockface`).

Para aprender, o botão **Obra ILUSTRATIVA** da barra acrescenta uma obra inventada, de verdade conhecida:

- 20 sondagens SPT e 6 mistas;
- 8 poços de monitoramento e 2 piezômetros;
- quatro campanhas de nível d'água.

## Passo a passo

1. **Nova obra…**: informe o nome, o cliente, o local, as coordenadas e a referência de nível (local, Imbituba ou
   arbitrária). As coordenadas são SIRGAS 2000 / fuso UTM: EPSG 31978–31985 para os fusos 18S–25S e 31972–31976 para
   18N–22N. **Obra…** edita a obra.
2. **Novo furo**: cria uma sondagem SPT com o próximo código livre (SP-01, SP-02…).
   - Na aba *Furo*, troque o tipo (SP, SM, SR, ST, PI, PM, PZ, PMV, PP, CPT, DPT, DMT, PMT, VT) e, se quiser, o código.
   - Informe E e N (ou importe-os; veja *RockFace Terra: arquivos, coordenadas e cópias*), a cota do terreno e a
     profundidade final.
   - Num furo inclinado, informe a inclinação a partir da vertical e o rumo.
   - Informe as datas e a situação (previsto, em execução, concluído, revisado).
   - A latitude e a longitude, abaixo dos campos, são calculadas.
3. **Camadas**: uma linha por camada, com:
   - topo e base (m abaixo do terreno, ao longo do furo);
   - o material e a descrição;
   - a origem (AT aterro, AL aluvião, TF terraço fluvial, CO coluvião, SR solo residual, SAP saprolito e os outros
     códigos da prática brasileira);
   - a textura predominante e a subordinada;
   - a cor, a compacidade ou consistência e a unidade da seção.
4. **Níveis d'água**: uma linha por leitura, com:
   - a data (e a hora);
   - o tipo (inicial na perfuração, final no fim da sondagem, estabilizado, monitoramento);
   - a profundidade, ou *Seco*;
   - a referência da medida: o terreno ou a boca de um tubo (com a altura do tubo acima do terreno);
   - a campanha;
   - se o furo é artesiano (não jorrante ou jorrante).
5. **Salvar o furo**. A linha ao lado do botão lista o que um revisor perguntaria:
   - falta a posição ou a cota;
   - há lacunas ou sobreposições entre as camadas;
   - uma camada ou um nível d'água está abaixo do fim do furo.
6. **Mapa dos pontos**: cada furo aparece na sua posição, com o código ao lado, sobre o limite da obra, a escala e o
   norte.
   - Cada tipo tem símbolo e cor próprios: círculos para as sondagens, losangos para as mistas e rotativas, círculo
     cortado para os poços.
   - As caixas acima do mapa mostram ou escondem cada tipo.
   - A roda do mouse aproxima, arrastar desloca e um clique abre o furo.
7. **Para o cadastro de poços** transforma o furo em um poço do RockFace Petro, chamado "obra furo", com a sua latitude
   e longitude.

## Opções

| Campo | O que significa |
|---|---|
| Tipo | SP percussão (SPT), SM mista, SR rotativa, ST trado, PI poço de inspeção, PM poço de monitoramento, PZ piezômetro, PMV poço de monitoramento de vapor, PP poço de produção; ensaios de campo CPT, DPT, DMT, PMT, VT |
| Situação | previsto, em execução, concluído, revisado |
| Inclinação | Graus a partir da vertical (0 = vertical); a cota de uma profundidade é terreno − profundidade·cos(inclinação) |
| Compacidade / consistência | As classes da NBR 6484:2020, anexo A. Areias: fofa ≤ 4, pouco compacta 5–8, medianamente compacta 9–18, compacta 19–40, muito compacta > 40. Argilas: muito mole ≤ 2, mole 3–5, média 6–10, rija 11–19, muito rija 20–30, dura > 30 |
| A partir de | O terreno, ou a boca do tubo com a sua altura acima do terreno |
| Artesiano | Não jorrante (o nível fica acima do usual) ou jorrante (a água sai: sem profundidade) |

## Como funciona

* **Formato dos registros.** Os registros seguem os grupos do formato brasileiro de dados geotécnicos AGS4_BR (ABGE
  301/2024):
  - a obra é PROJ;
  - um furo é LOCA (e HORN para a inclinação);
  - uma camada é GEOL;
  - um nível na perfuração é WSTG e uma leitura de monitoramento é MOND;
  - uma amostra é SAMP e um SPT é ISPT.

  Assim, o que é digitado sai e volta sem perda.
* **Coordenadas.** As posições ficam como foram digitadas (E, N e o código EPSG). Latitude e longitude vêm da projeção
  transversa de Mercator no elipsoide GRS80 do SIRGAS 2000, pela série de Krüger (Karney 2011). O resultado coincide
  com o da biblioteca PROJ a poucos nanômetros.
* **Carga hidráulica.** A carga de uma leitura é a cota da água: a cota do terreno menos a profundidade, ao longo do
  furo. Numa leitura pela boca do tubo, soma-se a altura do tubo acima do terreno.
* **Auditoria.** Cada alteração vai para a auditoria do projeto (quem, quando, o quê), como no resto do RockFace. No
  modo servidor, os furos têm versão, para que uma alteração feita em outra estação não seja sobrescrita.
* **A obra ILUSTRATIVA** (`rockface.synthetic.SyntheticSite`) é inventada.
  - Fica num terreno no mar, onde nada pode ser perfurado.
  - Tem aterro, uma lente de argila orgânica mole, um canal de areia, solo residual, saprolito e gnaisse com uma
    falha.
  - A carga hidráulica sobe acima do terreno no vale.
  - Os golpes do SPT vêm de correlações publicadas (Stroud 1974; Skempton 1986; Liao & Whitman 1986; Décourt 1989).
  - As sondagens param pelos critérios de paralisação da NBR 6484:2020 (5.2.4.2): 10 m com N ≥ 25, 8 m com N ≥ 30,
    6 m com N ≥ 35.
  - A mesma semente dá a mesma obra.

## Por script

```python
s = prj.new_terra_site("ILLUSTRATIVE site", client="ILLUSTRATIVE", epsg=31983)
s.add_hole("SP-01", "SP", lat=-23.55, lon=-46.63, ground_elevation_m=760.0, final_depth_m=8.45)
s.set_layers("SP-01", [{"top_m": 0, "base_m": 2.5, "material": "Argila", "origin": "AL", "texture": "clay"},
                       {"top_m": 2.5, "base_m": 8.45, "material": "Silte arenoso", "origin": "SR"}])
s.add_reading("SP-01", "2026-03-11", 2.2, kind="final")
s.add_reading("SP-01", "2026-04-15", 3.1, campaign="C1", reference="top_of_casing", reference_height_m=0.6)
s.check(), s.readings("SP-01"), s.position("SP-01"), s.summary()
s.link_well("SP-01")
ex = prj.terra_example(seed=11)            # a obra ILUSTRATIVA de verdade conhecida
```

## Limites e problemas comuns

* As conferências são perguntas, não recusas: o registro de campo é do engenheiro.
* Vários recursos chegam nas próximas versões do Terra (1.6.0–1.11.0):
  - o boletim SPT;
  - as manobras da rotativa, as caixas e o imageamento de furo;
  - o desenho construtivo dos poços e o mapa potenciométrico;
  - as seções e o modelo 3D.

  Esta versão já guarda os dados deles (ensaios, construção) e os lê e grava nos arquivos de troca.
* Coordenadas em SAD 69 ou Córrego Alegre exigem uma transformação de datum: converta-as antes para SIRGAS 2000.

## Cobertura

COVERAGE E1 (obras e tipos de furo), E12 (níveis d'água com revestimento, seco, artesiano), E27 (mapa dos pontos), G1
(projeto e sistema de coordenadas), G2 (obra por coordenadas), G5 (sondagens e poços) — RockFace Terra 1.5.0.
