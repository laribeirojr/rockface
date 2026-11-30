# RockFace Terra: arquivos, coordenadas e cópias

## Para que serve

Esta aba faz quatro coisas:

- **Traz furos para uma obra e os envia para fora** em quatro formatos:
  - **CSV** de uma planilha ou de outro programa;
  - **AGS4 / AGS4_BR**, o formato brasileiro de dados geotécnicos da ABGE 301/2024;
  - o formato aberto **geo-exchange** (`.geo.json`);
  - os pontos em **KML**, para o Google Earth ou um SIG.
- **Converte coordenadas** entre UTM SIRGAS 2000 e latitude–longitude, de um ponto ou de uma lista colada.
- **Faz cópias de segurança datadas** do projeto.

## Antes de começar

É preciso uma obra no RockFace Terra (veja *RockFace Terra: obras, furos, camadas e níveis d'água*). A aba **Arquivos e
cópias** trabalha na obra escolhida na barra. A aba **Coordenadas** não precisa de obra.

## Passo a passo

1. **Importar para a obra**:
   * **CSV…**: aceita dois tipos de arquivo.
     - Uma linha por furo: código, E e N com o fuso ou o código EPSG (ou latitude e longitude), cota do terreno,
       profundidade, tipo e, se houver, um nível d'água com a data.
     - Uma linha por camada: furo, topo, base, descrição, origem, textura, cor, estado e unidade.

     Os nomes das colunas podem estar em português, inglês ou espanhol, com ou sem acentos. O separador pode ser
     vírgula, ponto e vírgula ou tabulação; o decimal, ponto ou vírgula; a codificação, UTF-8 ou Windows-1252. Um furo
     que já existe é atualizado.
   * **AGS4 / AGS4_BR…**: lê os grupos PROJ, LOCA, HORN, GEOL, ISPT, WSTG, MONG/MOND e SAMP.
   * **geo-exchange (.geo.json)…**: lê furos e poços com camadas, construção e níveis, e as leituras de nível d'água
     por campanha. Um arquivo importado de novo atualiza os registros, sem duplicar.

   O relatório abaixo dos botões diz o que foi criado, atualizado e lido, e cada aviso: uma linha ignorada e o
   motivo, uma regra do arquivo não atendida, dados pessoais num arquivo geo-exchange.
2. **Exportar a obra**: **AGS4_BR (ABGE 301)…**, **geo-exchange…**, **Pontos em KML…** e **Pontos em CSV…**. Para que
   o arquivo AGS atenda à regra do formato (só ASCII), deixe marcado *AGS: texto sem acentos*.
3. **Coordenadas**:
   - Para ir de UTM a geográficas, digite E, N e o fuso e clique em *UTM → latitude, longitude*.
   - Para o caminho inverso, digite a latitude e a longitude (decimal ou graus:minutos:segundos, como 23°33'00"S) e
     clique em *Latitude, longitude → UTM*. O fuso vem da longitude.
   - Para muitos pontos, cole um por linha ("E N fuso" ou "latitude longitude") e clique em *Converter a lista*.
     Depois, copie o resultado de volta para a planilha.
4. **Cópias**: *Fazer cópia agora* copia o projeto inteiro, com data, para a pasta `backups` ao lado dele. As dez
   cópias mais recentes ficam guardadas. Uma cópia se abre como qualquer projeto.

## Opções

| Campo | O que muda |
|---|---|
| AGS: texto sem acentos | Marcado: só ASCII (regra 1 do AGS4); desmarcado: UTF-8, para programas que o aceitam |
| Fuso | 18S–25S e 18N–22N (SIRGAS 2000 / UTM; EPSG 31972–31985) |

## Como funciona

* **CSV**:
  - As colunas são reconhecidas pelo nome: código, E/N, fuso e hemisfério, EPSG, latitude/longitude, cota,
    profundidade, tipo, nível d'água e data; ou furo, topo, base e os campos da camada.
  - Pontos em outro fuso são convertidos para o fuso da obra.
  - Uma linha sem código, ou com E/N fora do UTM, é ignorada com o número da linha.
* **AGS4_BR**: o arquivo segue as regras do formato.
  - Cada valor fica entre aspas duplas e as linhas terminam em CR LF.
  - Há as linhas GROUP, HEADING, UNIT e TYPE, e PROJ e TRAN têm uma linha cada.
  - Cada unidade, tipo e abreviação é declarado em UNIT, TYPE e ABBR.
  - Os cabeçalhos que o RockFace acrescenta são declarados em DICT: a cor e o estado da camada e a campanha da
    leitura.
  - O SPT segue os três segmentos de 15 cm da prática brasileira: golpes em ISPT_GTR1–3, penetrações em
    ISPT_PTR1–3 e a penetração com o peso do martelo em ISPT_SWP.
  - Os arquivos lidos são conferidos pelas mesmas regras.
* **geo-exchange** (esquema 1.1):
  - Os furos viram pontos GeoJSON (longitude, latitude), com as coordenadas digitadas e o código EPSG delas, as
    camadas, a construção e os níveis na perfuração.
  - As leituras vão por campanha, com a situação de cada uma.
  - Na leitura, o RockFace faz as conferências que o JSON Schema do formato não consegue fazer: profundidades em
    ordem, pontos dentro do Brasil, coordenadas digitadas a até 1 m do ponto e nenhum dado pessoal.
  - O esquema do formato lista como gravadores só os três programas do seu ecossistema. Os arquivos que o RockFace
    grava, com `"app": "rockface"`, o RockFace lê de volta, mas o validador do próprio formato recusa enquanto ele
    não admitir outro gravador.
* **KML**: uma pasta por tipo de furo; cada ponto leva o código, o tipo, a profundidade, a cota e as coordenadas.
* **Coordenadas**: projeção transversa de Mercator no SIRGAS 2000 (GRS80), pela série de Krüger (Karney 2011),
  conferida com o PROJ.
* **Cópias**: feitas com a cópia online do SQLite, consistente com o projeto aberto. Um banco de servidor é copiado
  inteiro para um arquivo de projeto.

## Por script

```python
s = prj.terra_site("ILLUSTRATIVE site")
s.import_csv("pontos.csv"); s.last_report.warnings
s.write_ags("obra.ags")                       # AGS4_BR, ASCII
t = prj.read_ags("outra.ags")                 # uma obra nova com o nome do grupo PROJ
s.read_geo_json("rede.geo.json"); s.write_geo_json("obra.geo.json")
s.export_kml("obra.kml"); s.export_points_csv("pontos.csv")
rf.utm_to_geo(333624.18, 7394647.52, 23)      # (-23.55, -46.63)
rf.geo_to_utm(-23.55, -46.63)                 # (333624.18…, 7394647.52…, "23S", 31983)
rf.terra.make_backup(prj.raw, keep=10)
```

## Limites e problemas comuns

* Os arquivos dos ensaios de campo (GEF, tabelas .cpt, .dat, CSV) são lidos na aba **Ensaios de campo** (*RockFace
  Terra: ensaios de cone, penetração dinâmica, dilatômetro, pressiômetro e palheta*); UNI e GeProDo não são lidos,
  porque as suas especificações não são públicas.
* Datums que não sejam SIRGAS 2000, WGS 84 ou (a partir da 1.12.1) ETRS89 (SAD 69, Córrego Alegre, DHDN) são
  recusados: converta antes.
* O AGS4 sem acentos perde os acentos das descrições. Desmarque a opção quando o programa que vai receber o arquivo
  ler UTF-8.

## Cobertura

COVERAGE E30 (CSV e cópia de segurança), E31 (geo-exchange), EF9 (conversor UTM SIRGAS 2000), G8 (importação de AGS)
— RockFace Terra 1.5.0.
