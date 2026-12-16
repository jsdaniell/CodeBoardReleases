# CodeBoard

**A board for the Claude Code sessions of all your projects.** Each task is a card cabled to its
folder; CodeBot, the board's manager, starts the tasks, holds each to the gates you chose for its
folder, counts what it spends, and tells you what needs you. The pull requests are opened,
checked and merged from the board.

[codeboard.app](https://codeboard.app) · [Download the latest version](https://github.com/jsdaniell/CodeBoardReleases/releases/latest) · [Português](#português)

## Download

Open the [latest release](https://github.com/jsdaniell/CodeBoardReleases/releases/latest) and take
the file for your computer:

| Your computer | File |
| :--- | :--- |
| Mac with an Apple chip (M1 and later) | `CodeBoard-<version>-Apple-Silicon.dmg` |
| Mac with an Intel chip | `CodeBoard-<version>-Intel.dmg` |
| Windows, 64-bit | `CodeBoard-<version>-x64.exe` |

The `.zip`, `.blockmap` and `.yml` files are what the app downloads to update itself: you don't
need them.

## Install

- **macOS 13 or later.** Open the `.dmg` and drag CodeBoard to Applications. The Mac builds are
  signed and notarized by Apple: they open with no warning.
- **Windows 10 or later.** The installer is not signed yet, so Windows may warn before it runs it:
  choose **More info**, then **Run anyway**.

## What you need

- A **Claude account** whose plan includes Claude Code. In CodeBoard you press **Connect** and sign
  in on Anthropic's own page; CodeBoard never sees your credentials and has no login of its own.
- **git**, for the folders you put on the board.
- The **GitHub CLI** (`gh`), signed in, for pull requests and their checks.

## Updates

CodeBoard updates itself from this page: when a new version is out, it tells you, and installs it
when you say so. Each release lists what changed, in English and in Portuguese.

## Free

CodeBoard is free. It runs Claude Code on your own account: Claude is paid by you to Anthropic.
The app's code is not in this repository; this page holds its installers and the
[notices of the software it includes](THIRD-PARTY-NOTICES.md).

---

## Português

**Um quadro para as sessões do Claude Code de todos os seus projetos.** Cada tarefa é um cartão
ligado à sua pasta; o CodeBot, o gerente do quadro, começa as tarefas, faz cada uma passar pelos
gates que você escolheu para a pasta, conta o que ela gasta e avisa o que precisa de você. Os pull
requests são abertos, verificados e mesclados pelo próprio quadro.

### Baixar

Abra a [versão mais recente](https://github.com/jsdaniell/CodeBoardReleases/releases/latest) e
pegue o arquivo do seu computador:

| Seu computador | Arquivo |
| :--- | :--- |
| Mac com chip Apple (M1 em diante) | `CodeBoard-<versão>-Apple-Silicon.dmg` |
| Mac com chip Intel | `CodeBoard-<versão>-Intel.dmg` |
| Windows, 64 bits | `CodeBoard-<versão>-x64.exe` |

Os arquivos `.zip`, `.blockmap` e `.yml` são o que o app baixa para se atualizar: você não
precisa deles.

### Instalar

- **macOS 13 ou mais novo.** Abra o `.dmg` e arraste o CodeBoard para Aplicativos. Os builds de
  Mac são assinados e notarizados pela Apple: abrem sem aviso.
- **Windows 10 ou mais novo.** O instalador ainda não tem assinatura, então o Windows pode avisar
  antes de rodá-lo: escolha **Mais informações** e depois **Executar assim mesmo**.

### O que você precisa

- Uma **conta do Claude** cujo plano inclua o Claude Code. No CodeBoard você aperta **Conectar** e
  entra na própria página da Anthropic; o CodeBoard nunca vê suas credenciais e não tem login
  próprio.
- O **git**, para as pastas que você põe no quadro.
- O **GitHub CLI** (`gh`), conectado, para os pull requests e as verificações deles.

### Atualizações

O CodeBoard se atualiza por esta página: quando sai uma versão nova, ele avisa e instala quando
você mandar. Cada versão lista o que mudou, em inglês e em português.

### Gratuito

O CodeBoard é gratuito. Ele roda o Claude Code na sua própria conta: o Claude é pago por você à
Anthropic. O código do app não está neste repositório; esta página guarda os instaladores e os
[avisos do software que ele inclui](THIRD-PARTY-NOTICES.md).
