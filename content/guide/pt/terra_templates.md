# RockFace Terra: modelos e saída em escala (PDF, DXF, Word, DWG)

## Para que serve

Definir uma vez o que a empresa usa em toda obra, e imprimir numa escala exata.

**Modelos**:

* os dados de entrada de furos e ensaios novos;
* a saída (o leiaute, a escala e o formato do boletim);
* as correspondências de colunas das tabelas importadas;
* as colunas exportadas.

Eles ficam reunidos em **conjuntos de modelos**. Só o **administrador** altera um conjunto bloqueado.

**Saída em escala**: os boletins e as folhas de ensaio em 1:50, 1:100 ou 1:200 exatos. Além de PDF e DXF, saem em
**Word** e em **DWG**.

## Antes de começar

Nada para os modelos. O DWG precisa do ODA File Converter, gratuito, da Open Design Alliance, instalado por você.

## Passo a passo

1. Em **SPT e boletim**, escolha **Metros por folha**: 20 m, 18 m ou uma escala exata 1:50, 1:100 ou 1:200.
2. **Boletim em PDF…**, **Boletim em DXF…**, **Boletim em Word…** e **Boletim em DWG…** gravam o boletim. A folha de
   um ensaio de campo tem as mesmas opções.
3. **Modelos…** abre os conjuntos de modelos:
   * **RockFace** é o conjunto embutido, só de leitura. Ele traz os leiautes da ABGE, as escalas, os padrões de cone,
     DPT, DMT, pressiômetro e palheta, e duas correspondências de importação.
   * **Novo conjunto (cópia)…** copia o conjunto mostrado com outro nome.
   * Escolha o **Tipo**. Selecione um modelo para vê-lo como texto, edite o texto e clique **Salvar modelo…**.
   * **Administrador e bloqueio…** define o administrador e bloqueia ou desbloqueia o conjunto.
   * **Exportar conjunto…** e **Importar conjunto…** levam um conjunto a outros projetos e colegas como arquivo JSON.
   * **Usar**, com um modelo de saída selecionado, põe as opções dele no formulário do boletim.

## Opções

| Tipo de modelo | Valores |
|---|---|
| Dados de entrada | `hole`: campos de um furo novo (method, diameter_mm, casing_m…); `cpt`, `dpt`, `dmt`, `pmt`, `vt`: os parâmetros do ensaio |
| Saída | `scale` ou `metres_per_sheet`, `curves` (abge ou nspt), `n_max`, `lang`, `criterion`, `title`, `notes`, `format` (pdf, dxf, docx, dwg) |
| Correspondência de importação | `kind` (cpt, dpt, dmt, pmt, vt, layers), `mapping` {campo: coluna}, `units` {campo: unidade} |
| Exportação | `columns` da tabela de pontos |

## Como funciona

* **Escala**: o eixo de profundidade de uma folha tem 182 mm, então 1:escala cabe 0,182 × escala metros (18,2 m em
  1:100). Um metro tem exatamente 1000/escala mm no papel.
* **Word**: uma página por folha, no tamanho da própria folha, cada folha uma imagem de 200 dpi.
* **DWG**: o formato é fechado, e as bibliotecas livres que o escrevem são GPL. Por isso o RockFace grava o DXF, e o
  ODA File Converter, executado como programa à parte, o converte em DWG. O RockFace procura o conversor na variável
  `ROCKFACE_ODA`, no PATH e nas pastas usuais.
* **Páginas do PDF** têm o tamanho de cada folha: boletins A4 retrato, e o mapa A4 ou A3 paisagem da 1.8.0.
* **Conjuntos bloqueados**: só o administrador, pelo nome de usuário do projeto, altera ou desbloqueia o conjunto. O
  conjunto próprio do RockFace nunca muda.

## Por script

```python
s.write_log("SP-14", "SP-14.docx", scale=100)
s.write_log("SP-14", "SP-14.dwg", scale=100)                # com o ODA File Converter
prj.new_terra_template_set("ILLUSTRATIVE firma", admin="ana", copy_of="RockFace")
prj.put_terra_template("ILLUSTRATIVE firma", "output", "Nosso", {"scale": 100, "format": "docx"})
prj.lock_terra_templates("ILLUSTRATIVE firma", "ana", user="ana")
prj.export_terra_templates("ILLUSTRATIVE firma", "modelos.json")
```

## Limites e problemas comuns

* "O DWG precisa do ODA File Converter…": instale-o ou informe o caminho em `ROCKFACE_ODA`. O DXF funciona sem ele.
* Um conjunto bloqueado recusa mudanças de quem não é o administrador: peça a ele ou faça uma cópia.

## Cobertura

COVERAGE GL1 (modelos de entrada, saída, importação e exportação, conjuntos com administrador), GL4 (saída em escala:
PDF, DXF, Word; DWG pelo ODA File Converter do usuário) — RockFace Terra 1.9.0.
