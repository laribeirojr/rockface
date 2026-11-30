# Instalando o RockFace

## Para que serve

O RockFace Suite é instalado a partir de um arquivo por computador. Os sete programas — Petro, Atlas, Explorer,
Lab, MC, Terra e Tempo — e a linha de comando `rockface` vêm juntos, com os modelos de IA (aplicá-los e treiná-los no processador) e a Mio.
A partir da 1.0.0 há uma só edição, com IA. A mesma
instalação trabalha num arquivo de projeto e no banco de dados compartilhado da equipe (modo servidor).

## Antes de começar

* **Qual arquivo.** A [página de downloads](https://github.com/laribeirojr/rockface-releases/releases) (na fase de testes, aberta aos testadores convidados, com a conta
  do GitHub) traz, para cada versão:

| Computador | Arquivo |
|---|---|
| Windows 10 ou 11, 64 bits | `RockFace-Suite-<versão>-windows-x64-setup.exe` |
| Windows, sem instalar | `…-windows-x64-portable.zip` |
| macOS 13 ou mais novo, Apple silicon (M1–M4) | `…-macos-arm64.dmg` |
| macOS 13 ou mais novo, Intel | `…-macos-x86_64.dmg` |
| Linux x86_64 (Ubuntu, Debian, Mint, Fedora, RHEL, Rocky, Alma, openSUSE, Arch, Manjaro…) | `…-linux-x86_64.AppImage` |
| Linux, uma pasta simples | `…-linux-x86_64.tar.gz` |

* **Versões anteriores.** Até a 1.0.0rc3 havia duas edições, `RockFace-Suite-…` sem IA e `RockFace-Suite-AI-…`. A
  1.0.0 se instala sobre qualquer uma delas e mantém as preferências. A edição sem IA não é mais publicada. Num
  programa instalado, **Lab → IA → Hardware e dispositivo…** diz qual dispositivo os modelos usam neste computador.
* **Espaço.** Cerca de 2 GB.

## Passo a passo

**Windows**

1. Execute o `…-setup.exe`. Ele instala para o seu usuário sem direitos de administrador (ou para todos os usuários,
   se você escolher), depois que você aceita a licença.
2. Se o Windows SmartScreen disser "O Windows protegeu o computador" (os instaladores ainda não são
   assinados): **Mais informações → Executar assim mesmo**.
3. O menu Iniciar tem RockFace Petro, Atlas, Explorer, Lab e MC. Marque **Adicionar a linha de comando rockface ao
   PATH** para usar `rockface` num terminal. Desinstale em Configurações → Aplicativos.

**macOS**

1. Abra o `.dmg` e arraste **RockFace Suite** para **Aplicativos**.
2. Na primeira vez (os instaladores ainda não são assinados com um Apple Developer ID): clique com Control no
   aplicativo em Aplicativos → **Abrir** → **Abrir**; no macOS 15 e mais novos, Ajustes do Sistema → **Privacidade e
   Segurança** → **Abrir Mesmo Assim**.
3. O aplicativo abre o RockFace Petro; Atlas, Explorer, Lab e MC são abertos pelo Petro ou pelo terminal.

**Linux**

1. Torne o AppImage executável e instale-o no seu menu:

```bash
chmod +x RockFace-Suite-*-linux-x86_64.AppImage
./RockFace-Suite-*-linux-x86_64.AppImage --install      # menu entries for the seven programs, .rockface files
```

2. Ou extraia o `.tar.gz` e execute o instalador dele, que primeiro oferece instalar as bibliotecas do sistema de
   que o Qt precisa com o gerenciador de pacotes da sua distribuição (apt, dnf, zypper ou pacman):

```bash
tar xzf RockFace-Suite-*-linux-x86_64.tar.gz
cd RockFace-Suite-*/ && ./install.sh                     # for your user; sudo ./install.sh for every user
```

3. Abra o RockFace Petro pelo menu, ou execute `rockface petro` (o instalador põe `rockface` em `~/.local/bin`).

**Depois, em todo sistema:** execute uma vez **Ajuda → Executar o autoteste…** (veja
[Autoteste de uma instalação](selftest.md)).

## Opções

| Opção | O que faz |
|---|---|
| Windows: só para mim / para todos os usuários | Instalação por usuário (sem direitos de administrador) ou em Arquivos de Programas |
| Windows: ícone na área de trabalho, linha de comando no PATH | Ambos desmarcados por padrão |
| Linux `--install` / `--uninstall` (AppImage) | Adiciona ou remove as entradas do menu, os ícones e o tipo de arquivo `.rockface` |
| Linux `install.sh --prefix PASTA`, `--no-system-packages`, `--uninstall` | Onde instalar; pular o gerenciador de pacotes; remover |
| `ROCKFACE_AI_DEVICE` | O dispositivo dos modelos de IA (cpu, directml, coreml) numa sessão |

## Como funciona

* Cada instalador leva o seu próprio Python e todas as bibliotecas: nada mais é instalado no computador, e os
  programas instalados não mudam um Python que você já tenha.
* Todo instalador leva o ONNX Runtime (aplicar modelos; no Windows com o DirectML, que usa placas de vídeo NVIDIA, AMD e
  Intel; no macOS com o Core ML) e o PyTorch para o processador (treinamento). O NVIDIA CUDA não está nos
  instaladores desta versão.
* No Linux o AppImage roda em distribuições de 2022 em diante (glibc 2.34 ou mais nova: RHEL, Rocky e Alma 9 e as mais novas). O Qt precisa de algumas
  bibliotecas do sistema (OpenGL, EGL, fontconfig, xkbcommon, as bibliotecas XCB); as distribuições de desktop já as
  têm, e o `install.sh` instala o que faltar com o gerenciador de pacotes da própria distribuição, depois de
  perguntar.
* As preferências ficam na pasta do usuário, de modo que uma versão nova instalada sobre a antiga as mantém.
* Cada arquivo tem uma soma SHA-256 na página de downloads (`SHA256SUMS.txt`): `sha256sum -c SHA256SUMS.txt
  --ignore-missing` no Linux, `shasum -a 256` no macOS, `certutil -hashfile <arquivo> SHA256` no Windows.

## Por script

```python
import rockface.api as rf

print(rf.installation())     # version, installed or from source, edition ("ai" or "standard"), system
```

Num terminal: `rockface --version`, `rockface ai info` (o dispositivo e a IA encontrados), `rockface selftest`.

## Limites e problemas comuns

* **macOS: "RockFace-Suite.app está danificado e não pode ser aberto".** O aplicativo não está estragado: as cópias
  da 1.0.0 e da 1.1.0 têm uma assinatura incompleta, e o macOS 15 e 26 recusam um aplicativo baixado assim, sem o
  botão *Abrir Mesmo Assim*. Clique em **Cancelar** (não em *Mover para o Lixo*), arraste o aplicativo para
  **Aplicativos**, abra o **Terminal** e rode:

  ```
  xattr -dr com.apple.quarantine /Applications/RockFace-Suite.app
  ```

  Depois abra o aplicativo como sempre. Se o macOS ainda o recusar, rode também
  `codesign --force --deep --sign - /Applications/RockFace-Suite.app` e abra de novo. A partir da 1.1.1 os
  instaladores são assinados de novo depois de montados, e isso não é mais preciso.
* **macOS: as janelas abrem mas o teclado não digita nelas** (cópias da 1.0.0 à 1.2.0). Essas compilações estavam
  marcadas como aplicativos de segundo plano, e o macOS nunca as tornava o aplicativo ativo. Instale a 1.2.1 ou
  posterior. Para consertar uma cópia instalada, no **Terminal**:

  ```
  /usr/libexec/PlistBuddy -c "Set :LSBackgroundOnly false" /Applications/RockFace-Suite.app/Contents/Info.plist
  codesign --force --deep --sign - /Applications/RockFace-Suite.app
  ```

  depois feche o RockFace e abra de novo.
* **Os botões de voz não fazem nada, ou "Vosk is not installed"** (cópias da 1.0.0rc6 à 1.2.0): esses instaladores
  não traziam as bibliotecas de voz. Instale a 1.2.1 ou posterior; os modelos de voz já baixados são mantidos.
* **Linux: "AppImages require FUSE".** Instale o `libfuse2` (Ubuntu 22.04: `sudo apt install libfuse2`; Ubuntu
  24.04 e mais novos: `sudo apt install libfuse2t64`), ou execute `./…AppImage --appimage-extract-and-run`, ou use o
  `.tar.gz`.
* **Linux: "could not load the Qt platform plugin xcb".** Falta uma biblioteca do sistema: execute o `install.sh` do
  `.tar.gz` (ele as instala), ou instale `libxcb-cursor0` e `libxkbcommon-x11-0` (Debian, Ubuntu) ou
  `xcb-util-cursor` e `libxkbcommon-x11` (Fedora, RHEL, openSUSE, Arch).
* **Um servidor ou um computador sem tela.** A linha de comando funciona sem tela: `QT_QPA_PLATFORM=offscreen
  rockface selftest`.
* **Linux ARM e sistemas de 32 bits** não têm instalador nesta versão.

## Cobertura

1.0 (instaladores para Windows, macOS e Linux; a partir da 1.0.0 uma só edição, com IA; ROADMAP).
