# RockFace Tempo: o modelo da terra, os poços e a estratigrafia

## Para que serve

O **RockFace Tempo** modela a história de uma bacia sedimentar: como as camadas foram soterradas, aquecidas e
pressurizadas, e quando as rochas geradoras geraram óleo e gás. Ele trabalha sobre o **modelo da terra** do projeto —
um modelo único da subsuperfície, compartilhado pelo Tempo e pelos aplicativos que vierem depois dele:

* o **sistema de coordenadas** do projeto (um código EPSG);
* os **poços** do projeto, com posição, referência (*datum*), lâmina d'água e profundidade final, e os
  **pseudopoços** (pontos de interesse sem dados);
* o **arcabouço estratigráfico**: os horizontes com a sua **idade** e o seu tipo (concordante, discordância,
  embasamento), cada um situado na carta cronoestratigráfica internacional;
* os **topos de poço**, cada um com a profundidade medida, a profundidade abaixo do nível do mar (TVDSS) e a posição ao
  longo da trajetória do poço.

Esta versão (2.1.0) constrói o modelo. A história de soterramento vem na 2.2.0, temperatura e maturação na 2.3.0,
pressão na 2.4.0 e geração na 2.5.0.

## Antes de começar

* Um projeto (Arquivo → Novo projeto no Petro, ou qualquer arquivo `.rockface`). Abra o Tempo pelo Petro (Início →
  Tempo, Ctrl+Shift+B), pela janela de boas-vindas ou sozinho (`rockface tempo projeto.rockface`).
* Para aprender, use **Bacia ILUSTRATIVA** na barra de ferramentas do Tempo: uma bacia sintética de verdade
  conhecida, de 40 × 40 km, com seis poços (um desviado), oito horizontes do fundo do mar ao embasamento, os seus
  topos, mapas de profundidade interpretados e um modelo 1D. Todos os nomes dela levam a palavra ILLUSTRATIVE; não é
  uma bacia real.

## Passo a passo

1. Aba **Estratigrafia**: digite o código **EPSG** do sistema de coordenadas do projeto e clique em **Definir**; o
   nome dele aparece ao lado. Mudá-lo depois não converte as posições já guardadas — o programa pergunta antes.
2. **Novo horizonte…** acrescenta um horizonte. Na tabela, digite a **idade** em Ma, escolha o **tipo** e a cor e
   clique em **Salvar os horizontes**. A última coluna mostra a unidade da escala do tempo naquela idade (por exemplo,
   *Cretáceo Inferior (Cretáceo)*).
3. **Ordenar por idade** põe os horizontes do mais novo ao mais antigo; **Verificar** lista o que um revisor
   perguntaria: um horizonte sem idade, um mais novo que o horizonte acima dele, dois embasamentos.
4. Aba **Poços e topos**: os poços do projeto. Digite a posição (x, y no sistema do projeto), a **referência**
   (altura da referência de profundidade acima do nível do mar), a **lâmina d'água** e a **profundidade final**, e
   clique em **Salvar os poços**. **Novo pseudopoço…** pede um nome e uma posição.
5. Escolha um poço: os topos dele aparecem com MD, TVDSS, x e y. Escolha um horizonte, digite a **MD** e clique em
   **Adicionar ou alterar**; **Apagar o topo** remove o selecionado.
6. **Importar topos (CSV)…** lê uma tabela com as colunas *poço*, *horizonte* e *MD* (cabeçalhos em português, inglês
   ou espanhol); os poços que não estão no cadastro podem ser criados. **Exportar topos (CSV)…** grava todos.

## Como funciona

* **Profundidades.** As profundidades medidas (MD) são ao longo do poço, a partir da referência. A TVDSS
  (profundidade vertical abaixo do nível do mar, positiva para baixo) é a profundidade pela trajetória do poço
  (curvatura mínima, como na trajetória de poço) menos a altura da referência. Num poço vertical sem trajetória,
  TVDSS = MD − referência.
* **Escala do tempo.** As idades vêm da *Carta Cronoestratigráfica Internacional* da Comissão Internacional de
  Estratigrafia (v2024/12): éons, eras, períodos e as épocas do Cenozoico, com os nomes nos três idiomas. Um projeto
  pode guardar a sua própria tabela de unidades (por script). As cores das unidades são aproximações para a tela, não
  os códigos oficiais da carta.
* **Unidades.** Por dentro, tudo é SI (metros, segundos, kelvin, pascais); idades em Ma, tempos em milissegundos de
  tempo duplo.

## O que foi conferido

* As idades da carta (as bases dos períodos e das épocas do Cenozoico) com a carta publicada v2024/12.
* Na bacia ILUSTRATIVA, a TVDSS de cada topo do poço desviado com a profundidade analítica do horizonte na posição do
  topo (dentro do ruído de ±2 m posto de propósito).
* Os topos gravados em CSV e lidos de volta saem iguais.

## Por script

```python
import rockface.api as rf

prj = rf.open("bacia.rockface")
e = prj.earth()
e.set_crs(32725)
e.set_well("W-1", x=420000, y=7620000, datum_m=25, water_depth_m=1800)
e.set_horizon("Topo do Sal", age_ma=113.0)
e.set_top("W-1", "Topo do Sal", 4100.0)
print(e.tops("W-1"), e.check_framework())
print(rf.timescale.label(113.0, "pt"))
```

## Limites e problemas comuns

* Um topo precisa da posição do poço para ter x e y; um poço sem posição guarda os topos só pela profundidade.
* Um poço desviado precisa da sua trajetória (Petro → Poços) para a TVDSS e a posição dos topos.
* A escala do tempo vai até as épocas do Cenozoico, as séries do Cretáceo e do Permiano e os subperíodos do
  Carbonífero; os andares não estão listados.

## Cobertura

COVERAGE PMA1 (camadas como eventos datados do arcabouço), PMA3 (poços, pseudopoços e topos) — RockFace Tempo 2.1.0.
