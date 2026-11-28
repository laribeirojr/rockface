# RockFace Terra: ditado no campo

## Para que serve

Fale o boletim de uma sondagem como falaria a um colega, e o RockFace o lê nos seus campos:

* **camadas**: "de dois a quatro e meio metros, argila siltosa, vermelha, mole, com pedregulhos" — as
  profundidades, o solo principal e o secundário, a cor, a consistência ou compacidade e a origem;
* **SPT**: "SPT aos cinco metros: quatro, cinco, seis"; "trinta em doze" (30 golpes em 12 cm); "peso próprio trinta";
* **água**: "nível d'água a dois vírgula três metros, inicial"; "furo seco";
* **o fim do furo**: "fim do furo a doze vírgula quarenta e cinco metros, impenetrável";
* **amostras**: "amostra sete de seis a seis vírgula quarenta e cinco".

Funciona em português, inglês e espanhol, com os números falados por extenso ou escritos em algarismos. A fala é
reconhecida no computador, sem rede, pelos mesmos reconhecedores do ditado no microscópio.

Nada é gravado sem que você marque: cada proposta mostra as palavras de onde veio, e uma proposta com dúvida vem
desmarcada.

No celular, grave uma **nota de áudio** no furo. No escritório, **Ler o ditado** a transforma em entradas que aguardam
a revisão como as outras. A Mio também diz o que ainda está **pendente** num furo, por escrito ou por voz.

## Antes de começar

* Para falar é preciso um modelo de voz (Whisper ou Vosk), baixado uma vez em **Modelos de voz…**, como no ditado do
  microscópio. Para digitar, nada.
* O furo precisa existir no terreno.

## Passo a passo

1. No computador: selecione o furo na lista, abra a aba dele e clique em **Ditar…**.
2. Clique em **Ouvir** e fale, ou digite na caixa. Cada frase é lida na hora; também há o botão **Ler**.
3. Confira a tabela. **O quê** diz se é camada, SPT, água, amostra, fim ou nota. **Lido como** mostra o solo, a cor e
   o estado, ou o SPT como no caderno de campo. **Ouvido** mostra as palavras usadas. **Dúvidas** diz por que uma
   linha veio desmarcada: sem profundidade, base acima do topo, estado que não combina com o solo, SPT que não fecha,
   profundidade suposta a partir do último SPT, ou palavras que não puderam ser lidas.
4. Marque ou desmarque e clique em **Gravar o que está marcado no furo**. Uma camada ditada toma o seu lugar entre as
   camadas do furo: as partes das antigas que ela cobre são cortadas. O SPT ganha a sua amostra, e o fim do furo
   ganha o seu motivo.
5. **No campo, sem sinal** (o modo de campo do programa, sobre um pacote de campo): escolha **Ditado (camadas, SPT,
   água, fim)** e fale ou digite. O que for lido com certeza vira entradas do pacote, e o resto fica numa nota.
6. **Do celular**: em **Campo → Revisão**, selecione a nota de áudio e clique em **Ler o ditado**. A nota é transcrita
   antes, se preciso. As camadas, o SPT, a água, as amostras e o fim viram entradas do mesmo autor, ligadas à nota, e
   o que não pôde ser lido fica numa nota.
7. **Pergunte à Mio**: "o que falta no SP-03?", "what is missing in SP-03?", "¿qué falta en el SP-03?". A Mio lista as
   pendências da conferência do furo e as entradas de campo que ainda aguardam. Você pode digitar a pergunta ou usar o
   microfone da Mio.

## Como funciona

* **Limpeza:** saem as frases que os reconhecedores inventam no silêncio, as palavras de quem pensa enquanto fala
  ("hã", "então", "uh", "bueno") e a palavra dita duas vezes seguidas. Os números mantêm as repetições, porque "dois,
  dois" são dois golpes. Em inglês, "um" é pausa, não "one".
* **Itens:** o texto é cortado nas frases, nas palavras que começam outro tipo de entrada (SPT, água, amostra, fim do
  furo) e numa nova faixa de profundidade ("de … a …", "até …"). Assim funciona também sem pontuação, como alguns
  reconhecedores entregam.
* **Vocabulário:** os solos, as origens e os estados são os nomes do próprio programa nas três línguas, com os
  adjetivos ("siltosa", "sandy", "arcillosa") e sinônimos ("rijo", "fofo", "firm"). Os códigos gravados são os do
  programa, então hachuras, estados e conferências funcionam como nas camadas digitadas.
* **Números:** "dois vírgula três", "two point three", "dos coma tres", "um metro e meio", "four and a half". Um SPT
  são três segmentos de 15 cm, a não ser que se diga a penetração ("trinta em doze"). O N é a soma dos dois últimos,
  e um "N" dito que não bate vira dúvida.

## Por script

```python
s = prj.terra_example()
r = s.read_dictation("SP-03", "SPT aos treze metros: dez, doze, quinze.")
print([(i["kind"], i["fields"], i["doubts"]) for i in r["items"]])
s.apply_dictation("SP-03", "De onze a doze metros, silte arenoso, compacto. SPT aos doze metros: 20, 25, 30.")
s.field_dictation(entry_id)                       # uma nota de áudio da caixa de entrada, já transcrita
rf.terra_dictation.interpret("De 0 a 2 m, argila siltosa, vermelha, mole.").to_dict()
```

## Limites e problemas comuns

* O reconhecimento é tão bom quanto o modelo de voz e o microfone. Leia a coluna **Ouvido** antes de gravar.
* Um SPT dito só com o N ("N nove") não é gravado: diga os três segmentos.
* Uma camada dita sem profundidades, ou com "até" quando o topo não é a base da última camada, precisa da
  profundidade; vem desmarcada.
* O celular não reconhece a fala sozinho (precisaria de rede). Ele grava a nota de áudio, e o computador a lê.

## Cobertura

Inovação TI3 do Terra — RockFace Terra 1.15.0.
