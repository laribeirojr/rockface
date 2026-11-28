# RockFace Terra: seções geológicas e correlação

## Para que serve

Desenhar o subsolo entre os furos de um local. Uma seção:

* passa **furo a furo** ou ao longo de um **eixo A–A'** com os furos projetados nele;
* **correlaciona as unidades** das camadas de furo a furo, com acunhamentos e lentes;
* desenha o **terreno**, os **contatos**, o **limite da investigação** e **vários níveis d’água**;
* acrescenta **falhas**, **interfaces**, **linhas de projeto**, **estruturas** e **textos**;
* vai para uma **folha A3 ou A4** com carimbo, revisões, faixa de estacas, planta e legenda;
* é gravada em PDF, DXF, Word ou DWG, e em CAD no tamanho real, em metros.

A seção é desenhada a partir dos furos a cada vez. Mudar uma camada, uma leitura de nível ou a tabela de unidades a
redesenha.


## Antes de começar

Um local com 2 a 20 furos, cada um com a cota do terreno e as camadas. Dê às camadas uma **unidade** (AT, AL,
SR…): as unidades são o que a seção correlaciona. Uma camada sem unidade é correlacionada pelo código do solo.

Furos de cone, dilatômetro, pressiômetro, penetração dinâmica ou palheta sem camadas são desenhados com o perfil do
ensaio. Eles não entram na correlação, a não ser que você peça.

O local de exemplo tem duas seções de verdade conhecida:

* **A–A'**, de oeste para leste, cruzando a lente de argila e a falha;
* **B–B'**, de sul para norte, cruzando o canal de areia, com um cone.

## Passo a passo

1. Abra a aba **Seções**. Clique em **Nova seção…** e dê um nome.
2. Em **Furos e eixo**:
   * marque de 2 a 20 furos e ponha-os em ordem com **Subir** e **Descer**;
   * escolha **Furo a furo** (o eixo passa pelos furos nessa ordem) ou **Projetados no eixo**;
   * numa seção projetada, digite o eixo como `x y; x y; …` nas coordenadas do local (dois pontos para uma reta,
     mais para uma poligonal). Deixe vazio para ajustar um eixo reto aos furos;
   * um furo sem coordenadas recebe uma **distância digitada** (`SP-07 85,0; …`).
3. Em **Unidades**, a tabela lista as unidades na ordem estratigráfica. Mude a ordem com **Subir** e **Descer** e dê
   a cada unidade um nome, um **grupo** geotécnico, um **solo** do catálogo e uma cor. **Dos furos** recomeça a
   tabela.
4. Em **Água, linhas e estruturas**:
   * deixe **Níveis d’água (automático)** marcado para os níveis das sondagens e uma linha por campanha de
     monitoramento, ou digite as suas linhas;
   * acrescente **interfaces**: um nível horizontal, o topo de uma unidade **da seção** para editar, ou
     **Importar…** uma tabela;
   * acrescente **falhas** com distância, mergulho e rejeito (um valor, ou `SAP 1; RO 2` por unidade);
   * acrescente até 10 **linhas de projeto**, **estruturas** (uma lente quando você dá uma unidade) e **textos**.
5. Em **Folha**, escolha o papel, as escalas (ou o exagero), o espaçamento das estacas, a situação, o título e o
   que mostrar.
6. Clique em **Aplicar e redesenhar**. Leia os **alertas** abaixo das abas.
7. Quando a seção for emitida, clique em **Nova revisão…**. Escreva o que mudou. Uma revisão **final** tira o
   carimbo PRELIMINAR.
8. Grave a folha em **PDF**, **DXF**, **Word** ou **DWG**, ou a seção no tamanho real com **CAD em tamanho real
   (m)**.

## Opções

| Campo | O que muda |
|---|---|
| Furos | Furo a furo: as distâncias são os comprimentos entre os furos. Projetados: a distância é o pé da perpendicular do furo no eixo |
| Alertar além de | Um furo projetado mais longe do eixo do que isso é apontado |
| Desenhar | Por unidade; por grupo geotécnico (as unidades de um grupo juntas); por solo (tipo geotécnico) |
| Acunhamento a | Onde termina uma unidade que falta no furo seguinte: 0,5 = no meio do caminho (uma lente); 1 = naquele furo (uma cunha) |
| Escalas horizontal e vertical | Escolhidas à parte. "Ajustar à folha" escolhe a maior escala padrão que cabe. O exagero é a razão entre elas |
| Exagero | Dá a escala vertical a partir da horizontal |
| Estaca a cada | O espaçamento das estacas na faixa (20 m por padrão) |
| Situação | Preliminar (com o carimbo) ou final |
| Mostrar | Hachuras, cores, níveis d’água, N do SPT, qc do cone, planta, faixa de estacas, legenda, contatos inferidos tracejados, afastamentos |

Estilos de linha: **contínua**, **inferida** (tracejada), **limite** (traço e ponto) e **projeto** (grossa).

## Como funciona

* **A ordem das unidades.** Uma unidade acima de outra num furo vem primeiro. Quando os furos discordam, vem antes a
  de menor profundidade média, e um alerta avisa. A tabela de unidades, quando você a definiu, vem primeiro.
* **A correlação.** Cada furo vira uma coluna de cotas de contato. Uma unidade que falta num furo não tem espessura
  ali. Entre dois furos os contatos são interpolados linearmente, de modo que a ordem das unidades se mantém em toda
  parte.
  * Uma unidade presente num furo e ausente no seguinte acunha na fração do caminho escolhida.
  * A unidade do topo afina até o terreno.
* **Furos que pararam antes.** Uma unidade abaixo do fim de um furo recebe a espessura do furo mais próximo que a
  atravessou. Ela só é desenhada acima do **limite da investigação**, a linha que passa pelos finais dos furos.
* **Falhas.** Os contatos abaixo da unidade falhada são interpolados de cada lado em direção ao outro furo
  devolvido pelo rejeito, de modo que o degrau fica na falha. Uma falha inclinada se desloca com a profundidade.
* **Interfaces com unidade** viram o topo dessa unidade entre as suas pontas. Elas ficam entre os contatos de cima e
  de baixo, e um alerta diz quanto foram movidas.
* **A folha.**
  * O desenho à esquerda, com as cotas dos dois lados.
  * A faixa abaixo: estaca, distância e cota do terreno em cada furo.
  * A coluna à direita: a planta com o eixo e o norte, a legenda (cada unidade com γ, φ', c' e su do catálogo), as
    revisões e o carimbo.
* **CAD em tamanho real.** A seção em metros: x é a distância ao longo do eixo e y a cota. Cada elemento fica na sua
  camada.

## Por script

```python
s = prj.terra_example()
s.set_section("C-C'", holes=["SP-01", "SP-02", "SP-03"], mode="projected", axis=[[x0, y0], [x1, y1]],
              units=[{"code": "AT", "group": "Aterro"}, {"code": "AL", "group": "Solos moles"}],
              faults=[{"name": "F1", "d": 120.0, "throws": {"SAP": 1.0, "RO": 2.0}}])
m = s.section_model("C-C'")              # ordem, contatos, regiões, níveis, alertas
s.section_table("C-C'")                  # por furo: distância, afastamento, terreno, fim, topo de cada unidade
itf = s.section_interface("C-C'", "SAP") # o topo do SAP, para editar e devolver em interfaces=[…]
s.section_revision("C-C'", "Primeira emissão", final=True)
s.section_sheet("C-C'", "c.pdf")         # .pdf, .dxf, .docx ou .dwg
s.section_cad("C-C'", "c_cad.dxf")       # tamanho real, metros
rf.sections.interface_level(15.0, 0, 300)
```

## Limites e problemas comuns

* A correlação é uma sugestão a partir das camadas. Confira-a e edite a tabela de unidades, as interfaces e as
  falhas: quem decide é o geólogo.
* Dois furos na mesma distância se sobrepõem. Uma escala horizontal maior ou uma distância digitada os separa.
* Um exagero grande faz as inclinações parecerem íngremes. A folha diz o exagero ao lado das escalas.
* O DWG precisa do ODA File Converter gratuito, como nos boletins.

## Cobertura

COVERAGE E20, E21, E22, G12, G13, G14, GX1, GX2, GX3, GX4, GX5 — RockFace Terra 1.10.0.
