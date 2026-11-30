# visual-mac

Guias passo a passo para deixar o **Windows 11** e o **Ubuntu XFCE (Xubuntu)** com aparência de macOS: menu bar no topo, dock embaixo, botões da janela à esquerda, busca estilo Spotlight e pré-visualização rápida de arquivos.

Só usa ferramentas gratuitas, e cada guia ensina a desfazer tudo.

## Guias

| Sistema | Guia | Ferramentas principais |
|---|---|---|
| Windows 11 | [windows-11-visual-mac.md](windows-11-visual-mac.md) | Seelen UI, Windhawk, Flow Launcher, QuickLook |
| Xubuntu 22.04 / 24.04 | [xubuntu-xfce-visual-mac.md](xubuntu-xfce-visual-mac.md) | WhiteSur (tema, ícones, wallpapers), McMojave cursors, Plank, Ulauncher |

## O que cada guia entrega

| Recurso do macOS | Windows 11 | Xubuntu XFCE |
|---|---|---|
| Menu bar no topo | Seelen UI (Fancy Toolbar) | Painel do XFCE no topo + AppMenu (opcional) |
| Dock | Seelen UI (Weg) | Plank |
| Spotlight | Flow Launcher (`Alt+Espaço`) | Ulauncher |
| Quick Look | QuickLook (`Espaço` no Explorer) | — |
| Tema / ícones / cursor | Tema do Seelen + transparência do Windows | WhiteSur + McMojave cursors |
| Botões da janela à esquerda | — | xfwm4 (`CHM\|`) |
| Gestos no touchpad | Nativo do Windows | Touchegg |
| Fonte | Inter | Inter |

## Início rápido

### Windows 11

```powershell
winget install --id Seelen.SeelenUI -e
winget install --id RamenSoftware.Windhawk -e
winget install --id QL-Win.QuickLook -e
winget install --id Flow-Launcher.Flow-Launcher -e
```

Depois, siga o [guia do Windows](windows-11-visual-mac.md) a partir do passo 2.

### Xubuntu

```bash
sudo apt update
sudo apt install -y git sassc gtk2-engines-murrine gnome-themes-extra plank fonts-inter dconf-cli
```

Depois, siga o [guia do Xubuntu](xubuntu-xfce-visual-mac.md) a partir do passo 2.

## Antes de começar

- **Faça backup.** No Windows, crie um ponto de restauração. No Xubuntu, copie `~/.config/xfce4`. Os dois guias mostram como no passo 0.
- **Máquina corporativa:** o Windhawk e o Seelen UI injetam código no Explorer, e o antivírus/EDR pode bloquear. Confirme com a TI.
- **Builds Insider do Windows** quebram mods com frequência. Os guias evitam ExplorerPatcher e SecureUxTheme por isso.
- **Wayland no XFCE:** o Plank e o menu global podem não funcionar. Use a sessão X11.

## Problemas comuns

**O dock do Seelen UI não some.** O modo padrão (`On Overlap`) só esconde o dock quando uma janela encosta nele. Troque para `Always` em *Configurações → Dock → Hide mode*, ou no arquivo `%APPDATA%\com.seelen.seelen-ui\settings.json`, em `"@seelen/weg"`, coloque `"hideMode": "Always"`. Reinicie o Seelen UI depois.

**A barra de tarefas do Windows continua aparecendo.** Ative *Configurações → Personalização → Barra de tarefas → Comportamentos → Ocultar automaticamente*, ou use o mod *Taskbar height and icon size* no Windhawk.

**O tema WhiteSur não aparece no XFCE.** Confira o nome instalado com `ls ~/.themes /usr/share/themes | grep -i whitesur` e use exatamente esse nome nos comandos `xfconf-query`.

## Desfazer

Cada guia termina com uma seção **Desfazer**, que traz os comandos para remover as ferramentas e voltar à aparência padrão.

## Créditos

Este repositório só reúne instruções. Os projetos abaixo pertencem aos seus autores:

- [Seelen UI](https://github.com/eythaann/Seelen-UI)
- [Windhawk](https://github.com/ramensoftware/windhawk)
- [QuickLook](https://github.com/QL-Win/QuickLook)
- [Flow Launcher](https://github.com/Flow-Launcher/Flow.Launcher)
- [WhiteSur GTK](https://github.com/vinceliuice/WhiteSur-gtk-theme), [ícones](https://github.com/vinceliuice/WhiteSur-icon-theme), [wallpapers](https://github.com/vinceliuice/WhiteSur-wallpapers) e [McMojave cursors](https://github.com/vinceliuice/McMojave-cursors), de vinceliuice
- [Plank](https://launchpad.net/plank)
- [Ulauncher](https://github.com/Ulauncher/Ulauncher)
- [Touchegg](https://github.com/JoseExposito/touchegg)
- [Inter](https://rsms.me/inter/)

macOS é marca registrada da Apple Inc. Este projeto não tem nenhuma relação com a Apple.

## Contribuindo

Correções de comandos, novas distros (Mint XFCE, Debian XFCE) e capturas de tela são bem-vindas. Abra uma issue ou um pull request.
