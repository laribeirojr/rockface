# RockFace Terra: IA nas caixas de testemunho, nas imagens de furo e nos perfis escaneados

## Para que serve

Ler uma caixa de testemunho, marcar os planos numa imagem de imageamento ou as camadas de um perfil antigo em papel
leva horas, e é o mesmo trabalho furo após furo. Três assistentes fazem a primeira leitura e deixam a decisão com
você: cada proposta vem com a sua confiança, as seguras já marcadas, as duvidosas mostradas mas desmarcadas. O que
você aceita é gravado; o que você marca e desmarca ensina o assistente da obra, para que ele se ajuste às suas fotos
e imagens.

## Antes de começar

* **Caixas de testemunho**: uma foto por caixa com o seu intervalo (**Rocha → Caixas**), o testemunho em canaletas,
  a linha de cima primeiro e da esquerda para a direita, numa caixa de cor diferente da do testemunho. As manobras
  registradas que as fotos cobrem são lidas; as partes de uma caixa fora de qualquer manobra registrada são lidas como
  manobras próprias.
* **Imagens de furo**: a imagem da parede do furo (**Rocha → Imageamento**), com a borda esquerda no norte. Um furo
  desviado usa o seu levantamento de desvio; um furo inclinado reto, a sua inclinação e o seu azimute.
* **Perfis escaneados**: uma coluna de perfil escaneado no *Compositor de perfis*, registrada nas suas
  profundidades.
* Tudo roda no processador do computador em segundos; não precisa de placa de vídeo nem de internet.

## Passo a passo

1. **Rocha → Caixas → Ler as fotos (IA)…**
   * A tabela de cima tem uma linha por manobra: recuperação, RQD e fraturas por metro lidos das fotos, ao lado dos
     valores registrados, e a confiança.
   * Clique numa manobra: a tabela de baixo lista as suas quebras e a foto as mostra, em verde quando usadas, em
     âmbar quando deixadas de fora. Marque ou desmarque uma quebra e os valores da manobra são recalculados.
   * Marque as manobras a manter e clique em **Aceitar os marcados**: as manobras recebem o comprimento recuperado e
     os pedaços, e as quebras viram descontinuidades da origem *photo*.
2. **Rocha → Imageamento → Propor senoides (IA)…**
   * Cada plano proposto tem a sua profundidade, o tipo (fratura: um traço escuro; acamamento ou contato: um degrau
     de brilho), o mergulho e a direção aparentes na imagem, o mergulho e a direção de mergulho **verdadeiros**, e a
     confiança.
   * A imagem mostra os marcados em verde e os outros tracejados em âmbar. **Aceitar os marcados** os acrescenta às
     descontinuidades do imageamento.
3. **Compositor de perfis → uma coluna de perfil escaneado → Marcar camadas… → Propor as marcas (IA)**: marcas com o
   nome "?" onde a coluna muda de cor ou de textura ou uma linha a cruza; clique duas vezes numa marca da lista para
   removê-la, clique na imagem para acrescentar uma, e dê nome a elas antes de **OK**.
4. **Aprender com as minhas escolhas (esta obra)**, marcado por padrão: as quebras e os planos que você manteve e
   recusou ficam guardados na obra e os pesos do assistente são ajustados de novo. Cada obra aprende sozinha.

## Como funciona

* **Quebras**: o testemunho é separado da caixa pela cor (a caixa é lida na borda da foto). Ao longo de cada
  canaleta, cada pixel é comparado com a mediana da sua linha: uma fratura é um traço escuro e fino que cruza quase
  todo o testemunho, também quando oblíqua; um poro ou um veio que cruza só uma parte não é. A parte do testemunho
  cruzada e o quanto ela é escura dão a confiança. Onde falta testemunho, a caixa aparece: é testemunho perdido.
* **RQD** é a soma dos pedaços de 10 cm ou mais sobre o comprimento da manobra (Deere 1964); os limites da manobra
  cortam os pedaços. A recuperação é o testemunho presente sobre o comprimento da manobra.
* **Planos**: o traço de um plano na parede é uma senoide, z(θ) = z0 + A·cos(θ − φ). A imagem é somada ao longo de
  cada senoide candidata; onde uma se destaca do ruído da própria imagem, um plano é proposto e depois refinado por
  mínimos quadrados sobre o pixel mais escuro (ou de maior degrau) de cada coluna. O mergulho aparente é
  atan(2A / diâmetro).
* **Atitude verdadeira**: o polo do plano é girado do referencial do furo (o seu eixo e o norte, ou o lado de cima,
  em volta dele) para o geográfico, com a inclinação e o azimute do furo naquela profundidade. Num furo vertical, as
  atitudes aparente e verdadeira são iguais.
* **Marcas**: a cor e a textura das linhas acima e abaixo de cada linha são comparadas; uma mudança, ou uma linha
  escura que cruza a coluna, gera uma marca.
* **Aprendizado**: a confiança é uma função logística das características de cada proposta. As escolhas da obra
  ajustam pesos novos, puxados para os padrões quando são poucas, para que meia dúzia de escolhas não os desfaça.

## O que foi conferido

Em fotos, imagens e perfis sintéticos cuja verdade é conhecida (no programa: `rf.terra_coreai.evaluate`):

| Assistente | Resultado |
|---|---|
| Quebras nas fotos das caixas (20 caixas) | precisão 0,99, revocação 0,99; RQD a 0,2 ponto (mediana), 2,2 pontos (90 %) |
| Fraturas fracas (contraste de 60 %, 20 caixas) | revocação 0,74 com os pesos padrão, 0,85 depois de seis caixas de escolhas; RQD a 3,5 e depois 2,4 pontos (mediana) |
| Planos nas imagens (6 imagens, 48 planos) | todos achados, nenhum falso; mergulho a 0,15° (mediana), direção a 0,6° |
| Marcas nos perfis escaneados (10 perfis, 44 contatos) | precisão e revocação 0,98 |

São dados sintéticos: em fotos e imagens reais, os assistentes partem destes pesos e melhoram com as suas escolhas.

## Por script

```python
from PIL import Image
s = prj.terra_example()
A = rf.terra_coreai
rgb, truth = A.synthetic_box(1, top=15.13)             # an ILLUSTRATIVE box photo with its truth
Image.fromarray(rgb).save("box1.png")
s.set_box_photos("SM-02", [{"box": "1", "top_m": 15.13, "base_m": 18.13, "path": "box1.png"}])
props = s.runs_from_photos("SM-02")
for p in props:
    print(p["top_m"], p["base_m"], p["recovery"], p["rqd"], p["logged"])
s.apply_runs_from_photos("SM-02", props)
img, _truth = A.synthetic_image(2, top=8.0, base=12.0)  # an ILLUSTRATIVE wall picture
Image.fromarray(img).save("wall.png")
s.televiewer_image("SM-02", "wall.png", 8.0, 12.0, 96.0)
planes = s.planes_from_image("SM-02")
s.apply_planes("SM-02", [p for p in planes if p["use"]], all_proposals=planes)
print(rf.true_attitude(40, 200, 35, 70))                # apparent → true in a hole at 35° toward 070°
```

## Limites e problemas comuns

* Quebras mecânicas (da perfuração ou do manuseio) e fraturas naturais parecem iguais numa foto: desmarque as que
  você sabe serem mecânicas. O RQD das fotos é uma primeira leitura, não substitui o boletim.
* Uma caixa de cor parecida com a do testemunho, testemunho molhado com reflexos ou sombras fortes dificultam achar o
  testemunho; fotografe as caixas planas, com luz uniforme.
* Imagens: a borda esquerda precisa ser o norte (ou o lado de cima, num script). Planos muito íngremes (acima de 80°)
  não são propostos.
* As marcas dos perfis escaneados acham mudanças de cor, de textura e linhas, não o significado das camadas: dê nome a
  elas.

## Cobertura

Inovação do Terra TI4 — RockFace Terra 1.21.0.
