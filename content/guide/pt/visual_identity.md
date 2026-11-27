# Identidade visual

## Para que serve

O RockFace pode mostrar as janelas na sua própria identidade ou na identidade da instituição para a qual uma edição foi
gerada: a logo da instituição no alto de cada programa, as suas cores nas abas, nos ícones, nos botões e nas seleções,
o nome da edição na barra de status, e as logos do RockFace e dos cinco programas nas cores da edição. As funções, os
projetos e os arquivos são os mesmos em qualquer identidade.

## Antes de começar

* A identidade da instituição vem só nos instaladores da sua edição. Onde ela não está instalada, a escolha abaixo
  não aparece e os programas ficam com a identidade do RockFace.

## Passo a passo

1. No RockFace Petro: **Exibir → Identidade visual** e a identidade desejada.
2. Todos os programas abertos (Petro, Atlas, Explorer, Lab, MC) mudam na hora; a escolha fica para a próxima vez.
3. **Exibir → Tema escuro** continua valendo nas duas identidades; o cabeçalho com a logo fica branco, o fundo para o
   qual a logo foi desenhada.

## Opções

| Onde | O que muda |
|---|---|
| **Exibir → Identidade visual** (preferência `brand`) | A identidade dos programas neste computador. |
| Variável de ambiente `ROCKFACE_BRAND` | A identidade para uma sessão, quando nada foi escolhido no programa. |
| O instalador de uma edição | A identidade com que os programas começam. |

## Como funciona

O instalador de uma edição traz a sua logo e indica a sua identidade como padrão. A identidade define a paleta da
interface (janela branca, as cores da instituição nas ações, na aba ativa e na seleção, com o texto sempre com contraste
de 4,5:1 ou mais) e coloca um cabeçalho acima da faixa de botões ou das barras de ferramentas: a logo à esquerda, o
programa e o projeto aberto à direita, e uma faixa fina nas cores da instituição. Cada identidade tem o seu
conjunto de logos: os ícones das janelas e da barra de tarefas, a logo da página inicial, os botões que abrem os
programas e os atalhos do instalador.

## Por script

```python
print(rf.visual_identity())        # {'current': ..., 'available': [...], 'name': ..., 'edition': ..., 'logos': ...}
rf.set_visual_identity("scivelyx") # a identidade própria do RockFace a partir da próxima vez
rf.logo("atlas", 256)             # o arquivo da logo do Atlas na identidade atual (PNG de 256 px)
rf.logo("mc", identity="scivelyx")   # a logo do MC na identidade própria do RockFace
```

## Limites e problemas comuns

* A identidade não aparece: esta instalação não a traz; instale a edição que a traz.
* As figuras e relatórios exportados mantêm os seus próprios estilos; a identidade muda só as janelas.

## Cobertura

O12 (a identidade visual de uma edição).
