# RockFace Terra: coleta de campo no celular

## Para que serve

Registrar o campo no celular, com ou sem sinal, e enviar ao local quando a rede for alcançada:

* os furos mais próximos de você, com a distância e o rumo, e uma seta que **leva até o furo**;
* **a sua posição** registrada num furo, ou um **furo novo** onde você está;
* o **SPT**, uma **camada**, um **nível d'água**, uma **amostra com seus dados de laboratório** (umidade, limites,
  peso específico, penetrômetro de bolso), uma **nota** e os seus próprios **formulários**;
* **fotos**, **vídeos** e **notas de áudio**;
* um **mapa** do local com os furos, o limite, os mapas de fundo e você.

## Antes de começar

No computador do local, a página **Campo** do RockFace Terra (veja
[RockFace Terra: a equipe de campo, os pacotes de campo e a revisão](terra_field.md)): um membro com o papel *campo*
e um código de acesso. O celular e o computador na mesma rede (o Wi-Fi do escritório, ou o roteador do próprio
celular).

## Passo a passo

1. No computador, **Campo** → **Celulares**: deixe **HTTPS** marcado e clique em **Iniciar o servidor de campo**. A
   página mostra os endereços a abrir.
2. No celular, abra um dos endereços no navegador. Na primeira vez, o navegador pede para confiar no certificado do
   programa: aceite. Depois adicione a página à tela inicial.
3. Digite o **código de acesso** e um nome para o celular e toque em **Entrar**. O aplicativo guarda os dados do
   local: daí em diante ele abre sem sinal.
4. **Furos** lista os seus furos, os mais próximos primeiro. Toque num furo para ver suas camadas e SPT e para
   registrar:
   * **Ir até o furo**: a seta, a distância e o rumo;
   * **Registrar minha posição aqui**: a posição do GPS, com sua precisão;
   * **SPT**, **Camada**, **Nível d'água**, **Amostra, lab.**, **Nota**, ou outro formulário de **Formulários**;
   * **Foto** e **Vídeo** (a câmera), **Nota de áudio** (toque de novo para parar).
5. **+ Novo furo** cria um furo na sua posição.
6. **A enviar** lista o que está aguardando; com sinal, toque em **Sincronizar**. Depois da revisão, cada entrada
   mostra **aceito**, **recusado** (com o motivo) ou **conflito**.
7. No computador, as entradas chegam em **Campo** → **Revisão**.

## Opções

| Campo | O que muda |
|---|---|
| HTTPS | O celular só dá a posição, a câmera, o microfone e o aplicativo sem sinal a uma página segura; o HTTPS cria o certificado do próprio programa |
| Porta | A porta do servidor de campo (8765) |
| Furos do membro | O celular mostra e envia só esses (furos novos são sempre permitidos) |
| Idioma | O aplicativo segue o idioma do celular: inglês, português ou espanhol |

## Como funciona

* O aplicativo é uma página web que o celular guarda (um aplicativo web progressivo). Os dados do local, as
  entradas e os arquivos ficam no armazenamento do celular até serem enviados.
* Nada sai para um serviço externo: nem mapas de ruas, nem fontes, nem estatísticas de uso; o servidor é o
  programa RockFace.
* As distâncias e os rumos usam a fórmula de haversine numa esfera de 6 371 km, a mesma do programa.
* O autor de uma entrada é o membro cujo código a enviou.
* As notas de áudio são gravadas em WAV a 16 kHz, para o programa transcrevê-las no computador (Whisper ou Vosk).
  Para uma nota ditada, o microfone do próprio teclado funciona em qualquer campo de texto.
* As cores do aplicativo seguem a identidade da instalação.

## Por script

```python
srv = s.field_server(port=8765, https=True)
srv.start()
print(srv.urls)          # os endereços para os celulares
srv.poll()               # chame de tempos em tempos: as entradas dos celulares para a caixa de entrada
srv.stop()
```

## Limites e problemas comuns

* **O celular não abre a página**: o celular e o computador precisam estar na mesma rede, e o firewall do computador
  precisa liberar a porta.
* **Sem posição, câmera ou microfone**: a página não é segura; use HTTPS e confie no certificado.
* **iPhone**: a seta da bússola precisa da permissão de movimento; o rumo em graus funciona sem ela.
* Os mapas no celular são as imagens de fundo do local, reduzidas; não há mapas de ruas.

## Cobertura

COVERAGE GD1, GD2, GD3, GD4, GD5, GD6, E2 — RockFace Terra 1.12.0.
