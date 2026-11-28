# RockFace Terra: ensaios de cone, penetração dinâmica, dilatômetro, pressiômetro e palheta

## Para que serve

Lançar, importar e interpretar os ensaios de campo além do SPT:

* o **cone** (CPT e CPTu, com os ensaios de dissipação);
* a **penetração dinâmica** (DPL, DPM, DPH, DPSH-A e DPSH-B);
* o **dilatômetro de Marchetti** (DMT);
* o **pressiômetro de Ménard** (PMT);
* a **palheta** (VT).

De cada ensaio você vê os parâmetros, a folha (PDF, DXF ou Word), o perfil de solo que ele dá, e a documentação e os
anexos. Arquivos GEF e AGS e as tabelas de texto ou planilha dos equipamentos são lidos diretamente.

## Antes de começar

Uma obra com um ponto de ensaio. Os tipos CPT, DPT, DMT, PMT e VT ficam em **Novo furo**. Uma sondagem (SP, SM)
também pode ter qualquer desses ensaios. Para as tensões, informe a profundidade da água ou leia um nível d'água no
furo. Dê pesos específicos aos solos da obra (aba **Solos**); sem eles, o cone estima o seu.

## Passo a passo

1. Escolha o ponto na lista e abra **Ensaios de campo → Leituras e interpretação**. Aparece o ensaio do tipo do
   ponto; **Ensaio** troca por outro.
2. Digite as leituras ou traga um arquivo com **Importar arquivo…**:
   * um **GEF** de cone (ou de sondagem: as camadas);
   * uma tabela **CSV**, **TXT**, **.cpt**, **.dat** ou **XLSX**. As colunas são reconhecidas pelos títulos em seis
     línguas, e as unidades pelo título ("qc (kPa)", "fs [kg/cm2]").
3. **Salvar**. A interpretação é refeita, as conferências aparecem embaixo e a folha é desenhada à direita. Mude a
   **Classificação**, a **Profundidade da água** ou o **Nkt** e os resultados acompanham.
4. **Folha (PDF)…**, **Folha (DXF)…**, **Folha (Word)…** e **GEF…** gravam as saídas.
5. Abra **Perfil de solo**. Escolha de onde vem o perfil e a camada mais fina, e clique **Ler o perfil**. **Usar
   como camadas** grava o perfil como as camadas do furo, marcadas *interpretado*. Onde ele sobrepõe uma camada
   existente, a descrição dela é mantida.
6. Abra **Documentação e anexos**. Preencha o geólogo, a data, o equipamento, o operador, o tempo, a documentação
   geológica e as observações, e anexe fotografias e documentos. Depois clique **Salvar documentação**.
7. Vários GEF de uma vez entram na obra por **Arquivos e cópias → GEF (cones e sondagens)…**.
8. Um banco de sondagens SEP3 (o formato dos serviços geológicos alemães, um arquivo do Microsoft Access `.mdb` ou
   `.accdb`) entra na obra por **Arquivos e cópias → Banco SEP3 (.mdb, .accdb)…**: cada sondagem com posição, cota,
   profundidade final e datas, suas camadas (o código de petrografia como material, com as texturas, e a estratigrafia
   como unidade; os outros códigos e as subcamadas guardados com cada camada) e as leituras de água subterrânea. O que
   não pôde ser lido (um sistema de coordenadas desconhecido, coordenadas Gauss-Krüger) é listado.

## Opções

| Campo | O que muda |
|---|---|
| Classificação | Normalizada (Robertson 1990/2009, pelo Ic), não normalizada (Robertson 1986 nas nove zonas de 2010) ou nenhuma (o perfil pelas mudanças de qt) |
| Profundidade da água | A profundidade da água abaixo do terreno para u₀; negativa quando a água fica acima do terreno (artesiano) |
| Nkt | O fator de cone de su = (qt − σv0)/Nkt (14 por padrão) |
| Razão de áreas a | O a do cone em qt = qc + u₂(1 − a) |
| Categoria DPT | DPL, DPM, DPH, DPSH-A ou DPSH-B: o martelo, a queda, o cone e as hastes e a cabeça padrão |
| Camada mais fina | Camadas mais finas que isso se juntam à vizinha no perfil |

## Como funciona

* **CPTu**: qt, Rf, Qt1, Fr, Bq, e Ic com o expoente n por iteração (Robertson & Wride 1998; Robertson 2009). As
  zonas normalizadas são 1–9, com os limites das zonas 1, 8 e 9 marcados A CONFERIR. Também são dados:
  * γ estimado por Rf e qt (Robertson & Cabal 2010) quando não há peso específico;
  * su = qn/Nkt, OCR = 0,33 Qt1;
  * Dr = √(Qtn/350) e φ' = 17,6 + 11 log Qtn (Kulhawy & Mayne 1990);
  * o N60 equivalente (Robertson 2012).

  A **dissipação** dá t50 e ch = 0,245 r²√Ir/t50 (Teh & Houlsby 1991).
* **DMT** (Marchetti 1980; TC16 2001): p0 e p1 a partir de A e B corrigidos por ZM, ΔA e ΔB; ID, KD, ED e o material
  pelo ID. K0, OCR e cu para ID < 1,2; φ' para ID > 1,8; M = RM·ED.
* **PMT**: o trecho pseudoelástico onde o volume cresce menos por kPa, e EM = 2,66 (Vs + Vm) Δp/ΔV. A pressão limite
  é onde a cavidade dobra, pela reta de 1/V; a pressão de fluência fica no fim do trecho. Leituras brutas são
  corrigidas pela membrana e pela compressibilidade do sistema.
* **DPT**: rd = M·g·h/(A·e) e a fórmula holandesa qd = rd·M/(M + M'), com M' a cabeça e as hastes até o intervalo.
* **Palheta**: su = T/(πD²(H/2 + D/6)), su amolgado e a sensibilidade. O μ de Bjerrum é aplicado quando o índice de
  plasticidade é dado.
* **Perfis**: o cone pelas zonas, o dilatômetro pelo material, e o SPT, o DPT ou o PMT por segmentação binária do
  logaritmo dos valores.

## Por script

```python
s = prj.terra_site("ILLUSTRATIVE Terra site")
res = s.field_results("CPT-08", water_m=-0.3)            # linhas de qt, Rf, Ic, zona, su, Dr, φ', N60…
s.soil_profile("CPT-08", water_m=-0.3, apply=True)        # as camadas pelo cone
s.set_dmt("DMT-X", depth=[1.0, 1.2], A=[150, 170], B=[420, 460])
s.import_gef("CPT-11.gef"); s.export_gef("CPT-01", "CPT-01.gef")
s.import_table("DPT-02", "dpt.xlsx", "dpt", category="DPSH-B")
s.field_sheets("CPT-08", "CPT-08.pdf", scale=100)
rf.insitu.dissipation(tempos_s, u_kpa, u0=40.0)
```

## Limites e problemas comuns

* As zonas 1, 8 e 9 e os valores de PMT e DPT das normas pagas (ISO 22476-2 e -4, NF P94-110) estão marcados
  A CONFERIR.
* Um ponto sem nível d'água calcula u₀ = 0. Digite a profundidade da água ou leia o nível.
* Sistemas de GEF que não são códigos EPSG (o RD holandês, 31000) deixam o ponto sem coordenadas. Ponha-o no mapa ou
  informe o EPSG.
* Arquivos UNI e GeProDo não são lidos, porque as especificações não são públicas.
* SEP3: coordenadas ETRS89 / UTM são posicionadas; coordenadas Gauss-Krüger (DHDN) precisam de mudança de datum e
  ficam de fora — converta-as antes para ETRS89 / UTM. Nomes de campo diferentes dos da documentação SEP3 são
  informados na correspondência de `import_sep3` (script). A leitura foi conferida em tabelas no leiaute SEP3, ainda
  não num banco de um serviço geológico.

## Cobertura

COVERAGE G6 (ensaios de campo com dados adicionais), G7 (anexos e documentação geológica), G9 (GEF, tabelas .cpt,
bancos SEP3 a partir da 1.12.1; UNI e GeProDo não lidos), G11 (perfis de solo a partir de sondagem, CPT, SPT, DPT, PMT ou
DMT) — RockFace Terra 1.9.0 e 1.12.1.
