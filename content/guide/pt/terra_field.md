# RockFace Terra: a equipe de campo, os pacotes de campo e a revisão

## Para que serve

Organizar o trabalho de campo de um local e trazer o que o campo registra para o local sem redigitar:

* a **equipe**: quem vê o local, quem envia entradas de campo, quem as revisa e quem gerencia a equipe;
* os **formulários de campo**: o SPT, uma camada, um nível d'água, uma amostra com seus dados de laboratório, o
  boletim diário e os seus próprios formulários;
* os **pacotes de campo**: os dados do local levados a um notebook ou tablet com o RockFace, onde o **modo de
  campo** registra entradas sem sinal; o pacote volta ao escritório;
* a **revisão**: toda entrada do campo (de um celular ou de um pacote) aguarda na caixa de entrada do local até um
  revisor aceitá-la ou recusá-la, com um registro de quem decidiu o quê.

Os celulares da equipe usam o aplicativo de campo da página seguinte,
[RockFace Terra: coleta de campo no celular](terra_field_phone.md).

## Antes de começar

Um local com seus furos. Para as fotos, os vídeos e as notas de áudio, uma pasta: por padrão a pasta do projeto
(`<projeto>_media`); um projeto num servidor precisa de uma pasta escolhida na aba **Equipe**.

## Passo a passo

1. Abra a aba **Campo**.
2. Em **Equipe**, adicione cada membro: **Usuário**, **Nome**, **Papel** e, se o membro trabalha só em alguns
   furos, **Furos** (códigos separados por vírgulas). Clique em **Salvar o membro**.
3. **Novo código de acesso** dá o código do membro para o aplicativo do celular. Ele é mostrado uma vez; um novo
   código substitui o antigo.
4. Para trabalhar em outro computador: em **Pacotes de campo**, escolha o membro (ou todos os furos), deixe
   **Com os mapas** marcado e clique em **Criar um pacote de campo…**. Copie o arquivo `.rfield` para o notebook ou
   tablet.
5. Nesse computador, **Modo de campo num pacote…** abre o pacote: escolha o furo e o formulário, preencha e clique
   em **Salvar a entrada no pacote**. Um código de furo que não está no pacote vira um furo novo.
6. De volta ao escritório, **Receber um pacote de volta…** põe as entradas e os arquivos do pacote na caixa de
   entrada.
7. Em **Revisão**, a lista mostra o que está **a decidir**. Selecione uma ou mais entradas e clique em **Aceitar**,
   ou em **Recusar…** com o motivo (o autor o vê no celular).
8. Uma nota de áudio: **Transcrever o áudio** escreve o texto neste computador; o texto acompanha o anexo.
   **Abrir o arquivo** abre uma foto, um vídeo ou uma nota de áudio.
9. A aba **Registro** lista cada decisão: quando, por quem, o autor, o furo e o conteúdo.

## Opções

| Campo | O que muda |
|---|---|
| Papel | **leitor** vê; **campo** também envia entradas; **revisor** também aceita e recusa; **gestor** também altera a equipe |
| Furos | Os furos que o membro vê e para os quais envia entradas (vazio = todos); furos novos são sempre permitidos |
| As entradas aguardam revisão | Desligado: as entradas são aplicadas ao chegar (uma pessoa só no campo) |
| Pasta das fotos… | Onde ficam os arquivos de campo; os anexos do furo apontam para ela |
| Com os mapas | O pacote leva os mapas de fundo do local, reduzidos para uma tela pequena |
| Formulários | Os cinco formulários do RockFace e os dos seus conjuntos de modelos (tipo *campo*): campos de número, profundidade, texto, opção ou sim/não, cada um com sua unidade, e no que o formulário se torna — um SPT, uma camada, uma leitura d'água, uma amostra com seus valores de laboratório ou uma nota |

## Como funciona

* **Uma entrada** leva seu tipo (um furo novo ou corrigido, uma posição, camadas, um SPT, uma leitura d'água, uma
  amostra, uma nota, uma foto, um vídeo ou uma nota de áudio), o furo, o autor, o dispositivo, a hora e a revisão
  do furo sobre a qual foi feita. Cada entrada tem seu próprio identificador, então uma entrada enviada duas vezes
  é guardada uma vez.
* **Conflitos**: cada entrada aceita avança a revisão do seu furo. Uma entrada que altera os dados, a posição ou as
  camadas de um furo e foi feita sobre uma revisão anterior fica como **conflito**: só entra com **Aceitar o
  conflito**.
* **Falhas**: uma entrada cujos valores o local recusa (uma profundidade abaixo de zero, um tipo de leitura que não
  existe) fica como **não pôde ser aplicada**, com o motivo.
* **As entradas aceitas** alteram o local como se fossem digitadas no programa: o SPT entra com seus três
  segmentos, a leitura d'água com seu tipo, a posição convertida para as coordenadas do local, os arquivos anexados
  ao furo.
* **Os códigos de acesso** são guardados só como hashes com sal; no modo servidor os papéis da equipe seguem os do
  servidor (petrógrafo → campo, gestor → revisor, administrador → gestor).

## Por script

```python
s.set_member("ana", "Ana", "field", holes=["SP-03"])
s.set_member("rui", "Rui", "reviewer")
code = s.issue_code("ana")
e = s.form_entry("SPT (3 × 15 cm)", {"top_m": "12,0", "b1": 9, "b2": 11, "b3": 13}, "SP-03", author="ana")
s.receive_field([e])
s.accept_field([e["id"]], reviewer="rui")
s.field_package("ana.rfield", "ana")
s.receive_field_package("ana.rfield")
```

## Limites e problemas comuns

* Uma nota de áudio gravada por outro aplicativo (não WAV) só é transcrita com o ffmpeg instalado; o aplicativo de
  campo grava WAV.
* A revisão aplica uma entrada por vez, na ordem em que foram feitas; um conflito não decidido não impede as outras.
* Um pacote pertence ao seu local: o pacote de outro local é recusado.

## Cobertura

COVERAGE E2, E28, GD5, GD6 — RockFace Terra 1.12.0.
