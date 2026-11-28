# RockFace Terra: tabelas de dados

## Para que serve

Perfis, mapas e seções são desenhados a partir de dados. Muitas vezes os dados chegam como planilhas, arquivos de
texto, arquivos LAS de uma empresa de perfilagem ou o banco de dados de um laboratório. A aba **Tabelas** guarda
esses dados na obra como tabelas de qualquer número de furos, distinguidos pelo **ID do furo**:

* **Colares**: ID do furo, leste, norte, cota, profundidades inicial e final, e a inclinação e o azimute de um
  furo reto inclinado.
* **Profundidade**: valores em profundidades (umidade, um perfil de raios gama, a resistência de um cone).
* **Intervalo**: valores de–até (uma análise química, uma unidade geotécnica).
* **Litologia**: uma palavra-chave de–até, sua descrição e o **recuo** de um perfil granulométrico (uma
  porcentagem, uma palavra-chave ou um valor numa escala).
* **Levantamento**: profundidade, inclinação (ou mergulho) e azimute de um furo desviado.
* **Textos**: notas em profundidades. **Construção de poço**: itens de–até com seus diâmetros externo e interno.
  **Faixa**: linhas de pixels de um perfil escaneado contra profundidades. **Dados do projeto**: nome, empresa,
  local, responsável, data da sondagem, comentários.

Cada tipo tem suas **colunas obrigatórias** (marcadas com \*), que não podem ser renomeadas nem excluídas. Cada
tabela aceita qualquer número de colunas suas, cada uma com nome, descrição e unidade.

## Antes de começar

* Escolha a obra no alto da janela do Terra.
* Arquivos do Excel, do OpenDocument e do Access não precisam de mais nada. Um servidor de banco de dados precisa
  do seu driver (para ODBC, o `pyodbc`).

## Passo a passo

1. **Abrir…** um arquivo: texto (CSV, TXT, DAT, PRN), planilha (XLSX, XLS, ODS), arquivo LAS (1.2, 2.0 ou 3.0) ou
   banco de dados (Access, SQLite). Escolha o **tipo de tabela**. Depois ajuste as opções:
   * texto: o delimitador, o qualificador de texto, a linha dos títulos, as linhas a ignorar, o símbolo decimal,
     larguras fixas, a codificação;
   * planilha: a aba;
   * banco de dados: a tabela, ou uma consulta em SQL;
   * arquivo LAS: profundidades em pés convertidas em metros. O nome do poço vira o ID do furo.
2. Confira o **mapeamento**: cada coluna da tabela e a coluna da origem de onde ela vem. Nomes que correspondem
   (em inglês, português ou espanhol) já vêm mapeados. **Criar as demais colunas da origem** guarda o resto. A
   pré-visualização mostra as primeiras linhas.
3. **Abrir vários…** abre muitos arquivos de uma vez, por exemplo um LAS por furo numa só tabela de profundidade.
   Com uma tabela selecionada, **Abrir…** também pode acrescentar a ela as linhas de um arquivo.
4. Edite na grade. Digite numa célula. Digitar na última linha acrescenta uma linha. **Ctrl+V** cola células
   copiadas de uma planilha. Clique duas vezes no título de uma coluna para nome, descrição e unidade. Os menus
   **Linhas** e **Colunas** inserem, excluem e limpam.
5. Menu **Dados**:
   * **Ordenar** por até três colunas;
   * **Transformar**: uma fórmula das colunas, por exemplo `to - {from}`, `if(N >= 10, 1, 0)`, `log10(C5)`;
   * **Estatística** das colunas selecionadas: média, mediana, quartis, desvio-padrão da amostra ou da população,
     intervalo de confiança da média, assimetria, curtose e um teste de normalidade. Um valor nulo pode ser
     excluído;
   * **Transpor**;
   * **Recarregar da origem**.

   **Localizar e substituir** aceita `*` e `?`.
6. **Converter** uma tabela de profundidade em tabela de intervalos (cada valor até a profundidade seguinte), uma
   tabela de intervalos em tabela de litologia, texto em números e números em texto (com zeros à esquerda).
7. **Furos**:
   * **Gravar nos furos** transforma uma tabela de colares nos furos da obra (os novos são criados, os outros
     movidos), uma tabela de litologia nas suas camadas e uma tabela de levantamento nos seus levantamentos;
   * **Dos furos** faz essas tabelas a partir da obra;
   * os IDs dos furos podem ser renomeados, dados às linhas vazias ou removidos;
   * **Inclinação ⇄ mergulho** define como os ângulos de um levantamento são lidos.
8. **TVD**:
   * **Criar TVD, X, Y, Z** acrescenta a profundidade vertical verdadeira e a posição de cada linha;
   * **Exportar XYZ** grava o ID do furo, X, Y e Z de cada linha, para programas de malhas ou 3-D.

   Os dois usam um de cinco métodos: mínima curvatura, raio de curvatura, tangencial balanceado, ângulo médio ou
   tangencial.
9. **Exportar** a tabela (CSV, TXT, DAT com seu delimitador e símbolo decimal, XLSX, SYLK, BLN, BNA), ou **todas as
   tabelas numa planilha**, uma por aba.

## Como funciona

* Um furo com levantamento é desenhado ao longo dele. Onde o Terra precisa da cota de uma profundidade (perfis,
  seções, o modelo 3-D), ela vem da trajetória do furo. Um furo sem levantamento segue reto na sua inclinação, como
  antes.
* A **mínima curvatura** liga as estações por arcos de círculo. O **raio de curvatura** faz a inclinação e o
  azimute variarem por igual. O **tangencial balanceado** e o **ângulo médio** fazem a média das direções das duas
  estações. O **tangencial** usa a direção da estação de baixo e é o mais grosseiro.
* Uma profundidade entre duas estações fica no mesmo arco ou reta das estações. Assim, uma amostra entre elas é
  posicionada de forma coerente.
* A estatística testa a normalidade por Kolmogorov–Smirnov, com o valor crítico de Lilliefors. Esse valor é o
  correto quando a média e o desvio vêm dos próprios dados.

## Por script

```python
s = prj.terra_example()
t = s.open_table("logs/SP-01.las", "depth")                 # LAS 1.2, 2.0 ou 3.0
s.import_into_table(t.name, "logs/SP-02.las")
s.new_table("survey", "Levantamento", rows=[["SP-03", 0, 0, 0], ["SP-03", 20, 12, 135]])
s.apply_table("Levantamento")                               # o SP-03 agora segue o levantamento
s.positions("SP-03", [10, 20], method="minimum_curvature")
s.transform_table(t.name, "GR_API", "GR * 1.0")
s.table_statistics(t.name, "GR", exclude=-999.25)
s.write_xyz(t.name, "perfis_xyz.csv")
rf.terra_tables.read_las("a.las")["rows"]
```

## Limites e problemas comuns

* Uma tabela pertence a uma obra. Para usá-la em outra, exporte e abra lá.
* Gravar uma tabela de litologia nos furos substitui as camadas deles. Faça antes uma tabela **Dos furos** para
  guardar uma cópia.
* Datas são guardadas como texto.
* A profundidade de um arquivo LAS é convertida de pés quando a unidade diz isso (F, FT). As outras curvas mantêm
  suas unidades.
* Tabelas muito grandes (centenas de milhares de linhas) ficam melhor num banco de dados, lidas por uma consulta.

## Cobertura

COVERAGE ST1, ST2, ST3, ST4, ST5 — RockFace Terra 1.16.0.
