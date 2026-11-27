# MC → Aquisição: o perfil espectral (segmentação multienergia e de dupla energia)

## Para que serve

Distinguir minerais pela **maneira como a atenuação dos raios X muda com a energia**. Dois minerais podem parecer
iguais numa tensão do tubo, mas a parte fotoelétrica da atenuação, que cresce depressa com o número atômico, cai
rápido quando a energia sobe, enquanto o espalhamento Compton, que acompanha a densidade eletrônica, quase não muda.
Uma **varredura multienergia** de uma seção (uma fatia por tensão) descobre que classes a amostra tem; dois
**volumes de dupla energia** da amostra inteira dão a segmentação 3D. Cada classe recebe sua densidade eletrônica,
número atômico efetivo (Zeff), densidade e um mineral sugerido.

## Antes de começar

* **Parte 1:** a varredura multienergia importada como um volume cujas fatias são as tensões (MC → Importar) e, se
  houver, uma segmentação da região da amostra (SOI) nessa fatia. Padrões de fórmula e densidade conhecidas,
  escaneados ao lado da amostra (por padrão teflon, quartzo e alumínio, os copos de referência de MC → Mais),
  calibram as propriedades.
* **Parte 2:** dois volumes do mesmo tamanho, um por tensão (de preferência alinhados), uma segmentação da região de
  interesse e uma segmentação das referências (um segmento chamado *Air* e um por padrão, com o nome da tabela) ou
  nada — elas podem ser encontradas fora da região.

## Passo a passo

**Parte 1 — varredura multienergia**

1. Abra o volume multienergia; **MC → Aquisição → Perfil espectral — varredura multienergia**.
2. Digite a **Energia da primeira e da última fatia (kV)**; as fatias intermediárias são igualmente espaçadas.
   **Fatias usadas** deixa de fora pontas ruidosas ou saturadas (três, no mínimo).
3. Escolha o **Expoente b** (−3,5 por padrão; −3 a −3,5 é o usual) ou marque **Estimar pelos padrões**.
4. Escolha a **Região de interesse** e deixe **Calibrar com os padrões** marcado; edite a tabela de padrões (nome,
   fórmula, densidade). Os padrões são **procurados fora da região**, ou tomados dos segmentos da **Segmentação dos
   padrões** que tiverem os seus nomes.
5. Escolha o **Método**, o número de **Grupos** e a **Confiança mínima**; **Agrupar e segmentar**. Uma segmentação da
   fatia é criada; as classes, sua proporção, densidade e Zeff e o mineral sugerido são listados; o gráfico mostra o
   plano (c, a) com uma elipse de 2σ por classe.
6. **Nomear os segmentos pelos minerais** renomeia os segmentos (nomes repetidos são numerados). **Verificar
   estabilidade** repete o agrupamento com pequenas mudanças e cria um mapa da concordância.

**Parte 2 — dupla energia 3D**

1. Em **Perfil espectral — dupla energia 3D** escolha o **Volume da primeira** e **da segunda energia**, a **Região de
   interesse** e as **Referências** (uma segmentação, ou *Procurar fora da região*).
2. Escolha o **Método**: *Agrupar os volumes 3D* (informe o número de **Grupos**; conte os poros também), ou
   *Classes da varredura multienergia* (escolha as **Classes da segmentação** feita na Parte 1 e a **Varredura
   multienergia**).
3. **Segmentar os volumes 3D**. O relatório informa onde a fatia da varredura foi encontrada e sua correlação, quão
   bem as referências se ajustam, e as propriedades de cada classe; **Exportar as propriedades (CSV)** salva a tabela.

## Opções

| Campo | O que muda |
|---|---|
| Energia da primeira e da última fatia | A tensão de cada fatia do volume multienergia |
| Fatias usadas | As energias usadas no ajuste |
| Expoente b | O expoente de energia da parte fotoelétrica; mudá-lo redesenha o plano (c, a) |
| Região de interesse | Só seus pixels são agrupados; os padrões são procurados fora dela |
| Padrões | Nome, fórmula (p. ex. `CaMg(CO3)2`, `CaSO4·2H2O`) e densidade (g/cm³) |
| Método | Mistura de gaussianas, k-médias ou hierárquico (Ward, média, completo — numa amostra de 4000 pixels); todo método termina como uma gaussiana por grupo |
| Grupos | 2–16 (Parte 1), 2–12 (Parte 2) |
| Confiança mínima | Pixels cuja classe mais provável fica abaixo dela ficam sem classe (90 % por padrão na Parte 1, 0 % na Parte 2) |
| Referências | Ar e padrões nos volumes de dupla energia |

## Como funciona

* **O ajuste** (Alvarez & Macovski 1976): em cada pixel, a atenuação acima do ar é ajustada por `a·(E/E₀)^b + c`,
  E₀ a menor energia usada. `c` acompanha a densidade eletrônica ρe; `a` cresce com ρe e depressa com Zeff. O ar é o
  décimo mais escuro dos pixels fora da região.
* **A calibração** (Rutherford, Pullan & Isherwood 1976): com os padrões, `c = β·ρe` e `a/c = K·Zeff^n`. O ρe de uma
  fórmula é densidade × Σ nZ / Σ nA (mol e⁻/cm³); Zeff é (Σ fᵢ Zᵢ^2,94)^(1/2,94), fᵢ a fração de elétrons de cada
  elemento (Spiers 1946); a densidade é ρe / 0,4995. Um padrão a mais de 8 % da calibração é assinalado. Quando os
  padrões são procurados fora da região, os grupos dos espectros de fora são atribuídos aos padrões na ordem que
  melhor calibra.
* **Os minerais**: o mineral de referência mais próximo em Zeff e densidade (quartzo, calcita, aragonita, dolomita,
  anquerita, siderita, anidrita, gipsita, pirita, barita; Deer, Howie & Zussman 2013), ou *Poros* abaixo de
  0,8 g/cm³.
* **Dupla energia**: o valor de cinza na tensão k é `ar_k + S_k·ρe + T_k·ρe·Zeff^n`, linear em S_k e T_k, então o ar
  e os padrões o ajustam sem as energias (n é procurado com três padrões ou mais); o ρe e o Zeff de cada voxel saem
  do sistema 2×2. Encontradas automaticamente, o ar é a metade mais escura dos voxels de fora e os padrões são as suas
  regiões conexas (erodidas de um voxel), atribuídas na ordem que melhor ajusta.
* **Classes da varredura em 3D**: a média das energias mais altas da varredura, na escala da razão entre os tamanhos
  de pixel, é localizada no primeiro volume por correlação cruzada normalizada (Lewis 1995), a cada 0,4 mm e depois
  fatia a fatia; cada classe, erodida de três pixels, dá uma gaussiana dos dois valores de cinza (valores além de
  3,5σ fora), e cada voxel vai para a sua gaussiana mais provável.
* **Estabilidade**: outro início aleatório, b ± 0,2 e um décimo das energias deixado de fora; as classes casadas com
  a primeira execução pela melhor atribuição.
* Verificado num plugue ILUSTRATIVO feito com este modelo: as cinco classes (poros, quartzo, calcita, dolomita,
  pirita) encontradas com todos os métodos, mais de 99 % dos pixels certos, Zeff e densidade da calcita dentro de
  3 %.

## Por script

```python
scan = prj.volume("multi-energy")
lab, res = scan.spectral_scan((40, 160), n=5, soi="scan region", standards=rf.spectral.STANDARDS)
[(c.name, c.mineral, c.density, c.zeff) for c in res.classes]
lab.name_after_minerals()
st = rf.spectral.stability(scan.array(), np.linspace(40, 160, scan.shape[0]), 5)
seg, report = prj.volume("80 kV").dual_energy("140 kV", roi="region", references="auto", method="cluster", n=5)
seg.spectral_properties("properties.csv")
```

## Limites e problemas comuns

* **Zeff e densidade são estimativas**: a energia efetiva de um feixe real depende do material (endurecimento do
  feixe), então a densidade pode errar alguns por cento e o Zeff de uma classe com grande dispersão é ruidoso (veja
  a dispersão na tabela).
* Os poros recebem densidade mas não Zeff: sua parte fotoelétrica é pequena demais para ser medida.
* Grãos de poucos voxels (pontos de pirita) não ganham classe própria na segmentação 3D pelas classes da varredura.
* Uma correlação abaixo de cerca de 0,4 indica que a fatia da varredura provavelmente não está nos volumes: use
  *Agrupar os volumes 3D*.
* As referências encontradas automaticamente são um palpite: confira o relatório e os segmentos na imagem.

## Cobertura

GV32 (perfil espectral) — a função do GeoSlicer 2.10.0.
