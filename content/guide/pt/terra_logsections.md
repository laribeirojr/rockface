# RockFace Terra: seções de perfis, 3D e arquivos de projeto

## Para que serve

Uma seção de perfis põe lado a lado os perfis de alguns furos ao longo de uma linha e liga as suas camadas de furo a
furo: o jeito mais rápido de ver como uma areia se afina, onde acaba uma lente de argila ou como mergulha uma camada
guia. O RockFace a desenha a partir das tabelas da obra, com as camadas já ligadas, e grava os contatos e os furos
para programas 3D.

## Antes de começar

* Os furos precisam de coordenadas; para uma seção pendurada na cota, também das cotas.
* As camadas vêm de uma tabela de litologia ou de intervalos (veja *Tabelas de dados*), das camadas dos próprios
  furos, ou de topos com nome — uma tabela de profundidade com uma coluna de nome, como as marcas de camada tiradas de
  um perfil escaneado (veja *Compositor de perfis*) ou um arquivo de topos aberto em **Tabelas**.
* Abra as seções em **Tabelas → Seções de perfis…**, ou escolha os furos no mapa: **Tabelas → Mapa de furos…**,
  **Escolher furos**, clique nos furos em ordem ao longo da seção (outro clique tira um) e depois **Fazer uma seção
  de perfis…**.

## Passo a passo

1. **Nova…**: um nome e os furos, em ordem. **Furos, em ordem** pode ser mudado depois.
2. O que se desenha em cada furo:
   * um **modelo de perfil** (veja *Compositor de perfis*): as suas colunas — curvas, litologia, zonas, textos — lado
     a lado em cada furo;
   * sem modelo, uma faixa preenchida pelas camadas.
3. **Ligar**: a litologia (uma tabela de litologia e a sua coluna de palavra-chave, ou as camadas dos furos), uma
   coluna de zonas de uma tabela de intervalos, ou os topos de uma tabela de topos.
   * Furos vizinhos são ligados pelas camadas que têm em comum, em ordem. Uma camada que só aparece num dos dois
     termina no meio do caminho, em cunha.
   * **Ligar à mão…**: uma linha entre duas profundidades de dois furos, tracejada.
   * **Cortar uma ligação…**: tira uma ligação automática.
   * **Propor (correlação)…** (1.22.0): a correlação explicada liga as camadas dos furos em unidades, cada uma com a
     sua confiança; **Ligar por estas unidades** põe **Ligar** na correlação explicada, as ligações abaixo de 0,7
     tracejadas e cada ligação abaixo de 0,95 com o valor da confiança.
4. **Preenchimento** entre as linhas, por um **esquema** (veja *Compositor de perfis*) ou com uma cor e uma hachura
   próprias de cada camada; **Linhas de ligação** ligadas ou não.
5. **Espaçamento**: as **distâncias reais** numa escala horizontal 1:N, ou **espaçamento igual** com um espaço em
   milímetros. A **escala vertical** 1:N dá as profundidades.
6. **Pendurada em**:
   * **cota**: cada furo na cota da sua boca, com um eixo de cotas;
   * **profundidade**: todas as bocas no alto, com um eixo de profundidades;
   * **um marcador (achatada)**: o marcador — o nome de um topo ou uma camada — na mesma altura em todos os furos. Os
     furos sem ele ficam pendurados na boca e são listados abaixo do desenho.
7. **Furos desviados**: **verticais na boca**, ou **ao longo da trajetória**: as camadas desenhadas como uma faixa
   sobre a trajetória projetada na seção, e as ligações chegam à trajetória.
8. **Cabeçalhos com distâncias**: o furo, a sua cota e a distância até o anterior.
9. **Exportar**:
   * a seção em PDF, DXF, DWG, Word, SVG, EPS, EMF ou imagem;
   * **Contatos como XYZ…**: cada contato com o furo, o nome, a profundidade medida, a TVD, x, y e a cota, para
     programas de malhas e de 3D;
   * **Furos em 3D (VTK)…**: as trajetórias como polilinhas, com a profundidade medida, a litologia e as colunas de
     uma tabela de profundidade como dados dos pontos (ParaView e outros programas 3D); **(OBJ)…**: as trajetórias
     como polilinhas.
10. **Vista 3D…**: os furos numa vista oblíqua, girada e inclinada, com exagero vertical, coloridos pela litologia ou
    por uma curva de uma tabela de profundidade; exportada em PDF, PNG ou SVG.
11. **Arquivos de projeto**: **Tabelas → Exportar → Salvar como arquivo de projeto (.rfterra)…** guarda num só
    arquivo as tabelas da obra, os modelos de perfil, os esquemas, os mapas de base, o mapa de furos, o sistema de
    coordenadas e as seções de perfis; **Abrir um arquivo de projeto (.rfterra)…** os traz para esta ou outra obra
    (itens de mesmo nome são substituídos).

## Como funciona

* As camadas de dois furos vizinhos são casadas pela maior sequência comum dos seus nomes: o maior número de camadas
  ligadas em ordem, sem que duas linhas de ligação se cruzem. Uma camada que aparece duas vezes num furo guarda a sua
  ocorrência (`sand#2`).
* A profundidade desce na escala vertical: 1:200 dá 5 mm por metro. Na cota, a boca mais alta fica no alto; achatada
  num marcador, cada furo é deslocado para que o seu marcador caia na mesma linha.
* No espaçamento real, o lugar de um furo é a distância ao longo da linha de furo a furo, na escala horizontal.
* Ao longo da trajetória, um ponto do furo é posto pela sua TVD e pelo seu afastamento horizontal na direção da seção
  naquele furo.

## Por script

```python
s = prj.terra_example()
s.new_log_section("A-A", ["SP-01", "SP-02", "SP-03"], hscale=1000, vscale=200)
s.write_log_section("A-A", "A-A.pdf")
s.write_log_section_contacts("A-A", "contatos.csv")
print(s.holes_along([(583000, 7277000), (583400, 7277150)], 20.0))
s.write_holes_vtk("furos.vtk")
s.write_project("obra.rfterra")
```

## Limites e problemas comuns

* Só furos vizinhos são ligados; uma camada não é seguida além de um furo que não a tem.
* O preenchimento entre duas linhas tem a cor da camada de cima do furo da esquerda.
* Uma seção é uma folha do tamanho que precisar; ajuste as escalas para caber numa página.
* A vista 3D é um desenho, não uma cena interativa; os arquivos VTK abrem em programas 3D.

## Cobertura

COVERAGE ST25, ST26, ST27, ST28 — RockFace Terra 1.20.0.
