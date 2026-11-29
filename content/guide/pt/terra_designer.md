# RockFace Terra: compositor de perfis

## Para que serve

O perfil de sondagem de um furo tem leiaute fixo. Às vezes um perfil precisa mostrar outra coisa: curvas geofísicas
ao lado da litologia, uma análise química em barras, um perfil granulométrico, amostras como símbolos, zonas de uma
classificação. O **compositor de perfis** monta um perfil livremente a partir das tabelas da obra. Você escolhe as
colunas, lado a lado, sob um cabeçalho e sobre um rodapé, e o modelo é desenhado para qualquer furo, página por
página.

## Antes de começar

* Os dados ficam em **Terra → Tabelas** (veja *Tabelas de dados*). A litologia e as descrições também podem vir
  direto das camadas dos furos.
* Abra o compositor em **Tabelas → Compositor de perfis…**. Na primeira vez ele oferece um modelo padrão para
  começar:
  * o cabeçalho: a obra, o furo e as coordenadas;
  * a profundidade;
  * a litologia, com as cores e hachuras dos solos e o recuo granulométrico;
  * as descrições;
  * as curvas da primeira tabela de profundidade;
  * uma legenda e uma barra de escala.

## Passo a passo

1. Aba **Página e profundidades**:
   * a página: A4, A3, Carta, Legal ou qualquer tamanho, retrato ou paisagem, com as margens;
   * o **intervalo de profundidade**: dos dados, do colar ou digitado;
   * a **escala** 1:N;
   * para baixo na página, a profundidade medida ou a **profundidade vertical verdadeira**. Um furo desviado segue o
     seu levantamento.
   * o cabeçalho em todas as páginas ou só na primeira, e o rodapé em todas ou só na última;
   * **uma folha contínua** em vez de páginas.
2. Aba **Colunas**: **Acrescentar coluna** de um de dez tipos. **Subir** e **Descer** mudam a ordem, e cada coluna
   tem a sua largura (ou um x fixo) e título.
   * **Profundidade**: profundidade medida, cota ou TVD, marcas maiores e menores.
   * **Curvas**: várias por coluna, com linhas e símbolos, escala linear ou logarítmica e volta. Podem ser
     preenchidas à esquerda, à direita, até um valor ou entre duas curvas, com uma segunda cor onde as curvas se
     cruzam.
   * **Litologia**: cores e hachuras de um esquema. O **recuo** desenha um perfil granulométrico, por porcentagem,
     por palavra-chave (um esquema de recuo) ou por um valor numa escala. Contatos e rótulos são opcionais.
   * **Texto**: as descrições dos intervalos, com quebra de linha. Várias colunas podem ser unidas por um separador,
     com os títulos se quiser.
   * **Notas em profundidades**: textos com linha de chamada.
   * **Barra de zonas**: faixas rotuladas, coloridas por um esquema de palavra-chave ou de faixas.
   * **Barras**: desenhadas a partir de um valor-base. Com **polaridade**, os valores positivos vão para um lado do
     zero e os negativos para o outro, em duas cores.
   * **Porcentagens**: várias colunas empilhadas até 100 %.
   * **Pontos** e **pontos por classes**: símbolos em profundidades com rótulos, e classes por faixas de valor.
3. **Esquemas…** ligam valores a preenchimentos, hachuras, linhas, símbolos e rótulos. Quatro tipos:
   * **palavra-chave**: casa com o valor inteiro ou com parte dele, diferenciando maiúsculas ou não;
   * **faixa**: de–até;
   * **litologia**;
   * **recuo**.

   Faça um **de uma coluna** de uma tabela, que usa os seus valores distintos ou classes iguais. Ou faça um **dos
   solos**, o catálogo da obra com suas cores e hachuras.
4. Aba **Desenho**: acrescente os objetos de desenho:
   * texto;
   * linhas, polilinhas, polígonos, retângulos (com cantos arredondados), elipses;
   * discordâncias (uma linha ondulada);
   * imagens;
   * a **legenda** de um esquema;
   * uma **barra de escala**.

   Coloque cada objeto no cabeçalho, no rodapé ou no perfil, onde ele pode ser ancorado numa profundidade. Os
   pontos são em milímetros. O **texto** pode ser vinculado aos dados com `{hole_id}`, `{easting}`, `{northing}`,
   `{elevation}`, `{site}`, `{company}`, `{page}`, `{pages}` e `{scale}`, ou com uma coluna de uma tabela de colares
   ou de dados do projeto, como `{settings:Driller}`. **Organizar** os objetos selecionados: alinhá-los, dar a eles o
   mesmo tamanho, espaçá-los por igual, ou trazê-los para a frente ou mandá-los para trás.
5. Escolha o **furo** no alto. Passe as páginas com ◀ ▶. **Exportar** para PDF, DXF, Word, DWG ou PNG.

## Como funciona

* A profundidade desce a página na escala: 1:100 põe 10 mm por metro. Com a profundidade vertical verdadeira, cada
  profundidade passa antes pela trajetória do furo.
* O valor de uma curva vai na largura da coluna entre o mínimo e o máximo (dos dados, se vazios). A escala
  logarítmica serve para resistividades. Com a volta, um valor além do máximo volta pela esquerda em vez de ser
  cortado.
* Um recuo de litologia de 55 % desenha o intervalo em 55 % da largura da coluna. Os recuos granulométricos padrão
  são:

  | Argila | Silte | Areia | Pedregulho | Matacões | Rocha |
  |---|---|---|---|---|---|
  | 20 % | 35 % | 55 % | 75 % | 95 % | 100 % |
* Uma página leva as profundidades que cabem no espaço sob o cabeçalho, a faixa de títulos e o rodapé. A página
  seguinte começa onde a anterior terminou.

## Por script

```python
s = prj.terra_example()
d = s.new_design("Perfil gama", starter=True)               # cabeçalho, profundidade, litologia, descrições
d["columns"].append(rf.terra_designer.new_column("bar", table="Logs", column="SP", polarity=True))
s.save_design(d)
s.scheme_from_soils()
s.write_design("Perfil gama", "SP-01", "SP-01.pdf")
```

## Limites e problemas comuns

* Uma coluna sem dados para o furo escolhido sai vazia, só com a moldura e o título.
* As hachuras são as do RockFace: areia, silte, argila, pedregulho, matacões, orgânico, turfa, aterro, rocha e uma
  hachura diagonal.
* As cores de linhas e símbolos vão para o PDF e as imagens. O DXF as mantém por camada.
* As colunas de **imagens**, **perfis escaneados (raster)**, **girinos**, **gráfico cruzado** e **função**, os
  modelos aplicados a muitos furos, vários furos lado a lado e todos os furos de uma vez vêm no RockFace Terra
  1.18.0.

## Cobertura

COVERAGE ST6, ST7, ST8, ST9, ST10, ST11, ST12, ST13, ST14 — RockFace Terra 1.17.0.
