# Instalação e catálogo de programas por sistema

**Objetivo:** documentar como registrar os programas antes de reinstalar o computador e como instalar novamente um conjunto coerente de aplicativos em Windows, Linux Mint, Ubuntu, Kubuntu, Xubuntu, Arch Linux e Bazzite.

**Princípio:** instale somente o que realmente utiliza. As listas abaixo são uma base recomendada para este computador e não uma obrigação de instalar todos os itens. Confira o aplicativo, o editor, a origem e o formato antes de confirmar a instalação.

## 1. Regras para escolher a origem do programa

| Sistema | Preferência | Alternativas e cuidados |
|---|---|---|
| Windows 10/11 | WinGet e Microsoft Store | Site oficial do fornecedor quando não houver pacote WinGet confiável. |
| Linux Mint | APT para componentes do sistema; Flatpak para aplicativos gráficos quando fizer sentido | Gerenciador de Aplicativos do Mint integra os dois formatos. |
| Ubuntu | APT para componentes do sistema; Snap/App Center ou Flatpak conforme o aplicativo | Snap é o formato integrado ao App Center; Flatpak é complementar. |
| Kubuntu | APT para componentes do sistema; Discover com backend Flatpak para aplicativos gráficos | Confirme a origem mostrada no Discover. |
| Xubuntu | APT para componentes do sistema; Flatpak pela loja compatível ou terminal | Não adicione repositórios de terceiros sem verificar o fornecedor. |
| Arch Linux | pacman para repositórios oficiais | AUR somente quando necessário, depois de revisar o PKGBUILD e os arquivos de instalação. Flatpak é alternativa. |
| Bazzite | Bazzite Portal / ujust para tarefas específicas; Bazaar (Flatpak) para aplicativos gráficos | Homebrew para CLI, Distrobox para pacotes de outras distribuições; rpm-ostree layering é último recurso. |

Não instale o mesmo programa por APT, Snap, Flatpak e pacote externo ao mesmo tempo sem motivo concreto. Duas cópias podem criar atalhos duplicados, perfis separados, associações de arquivo diferentes e problemas de permissões.

**Drivers não são aplicativos comuns.** Instale drivers de GPU, chipset, rede e firmware pelo mecanismo recomendado pelo sistema. Não utilize AUR, Flatpak, AppImage ou instaladores aleatórios para substituir o gerenciamento oficial de drivers.

## 2. Antes de formatar — registrar os programas Linux

A lista de pacotes de uma distribuição não é um instalador universal. Guarde as listas em `Backup_Formatacao/Programas` no disco de backup. Os exemplos utilizam a pasta no diretório pessoal; ajuste o destino para o disco externo/HDD real.

Crie a pasta:

```bash
mkdir -p "$HOME/Backup_Formatacao/Programas"
```

### 2.1. Linux Mint, Ubuntu, Kubuntu e Xubuntu

Registre os pacotes APT marcados como instalados manualmente e os aplicativos Flatpak:

```bash
apt-mark showmanual > "$HOME/Backup_Formatacao/Programas/apt-manual.txt"
flatpak list --app --columns=application,origin > "$HOME/Backup_Formatacao/Programas/flatpak-aplicativos.txt"
```

Se o comando Flatpak não estiver disponível, registre essa informação e confira os programas instalados na loja gráfica.

Esses arquivos são inventários, não cópias de instaladores. A lista APT pode incluir metapacotes e ferramentas já presentes na instalação básica. Revise-a antes de reinstalar.

### 2.2. Arch Linux

Registre os pacotes instalados explicitamente, os pacotes que não pertencem aos repositórios sincronizados (frequentemente AUR) e os Flatpaks:

```bash
pacman -Qqe > "$HOME/Backup_Formatacao/Programas/arch-pacotes-explicitos.txt"
pacman -Qqm > "$HOME/Backup_Formatacao/Programas/arch-pacotes-externos.txt"
flatpak list --app --columns=application,origin > "$HOME/Backup_Formatacao/Programas/arch-flatpak-aplicativos.txt"
```

A lista externa não significa que todos os itens sejam AUR; ela também pode incluir pacotes locais. Revise os nomes, fontes e mantenedores antes de reinstalar.

### 2.3. Bazzite

Registre os aplicativos Flatpak, ferramentas Homebrew (se instaladas) e o estado da imagem:

```bash
flatpak list --app --columns=application,origin > "$HOME/Backup_Formatacao/Programas/bazzite-flatpak-aplicativos.txt"
brew list --formula > "$HOME/Backup_Formatacao/Programas/bazzite-homebrew.txt"
rpm-ostree status -v > "$HOME/Backup_Formatacao/Programas/bazzite-estado-imagem.txt"
```

Se Homebrew não estiver instalado, pule o segundo comando. O estado rpm-ostree é um registro para consulta, não um arquivo para importar de volta cegamente. Pacotes em camadas devem ser reavaliados no Bazzite novo antes de serem adicionados novamente.

### 2.4. Validar e guardar as listas

1. Abra os arquivos gerados e confira se contêm os aplicativos que pretende manter.
2. Remova itens que não deseja reinstalar e anote aplicativos instalados manualmente fora dos gerenciadores.
3. Copie a pasta para o disco de backup identificado pelo modelo e capacidade.
4. Guarde uma segunda cópia das listas importantes em outro dispositivo/local.
5. Não publique essas listas automaticamente no GitHub: elas podem revelar ferramentas, caminhos ou componentes do ambiente pessoal.

## 3. Windows 10/11 — exportar e importar com WinGet

O WinGet exporta identificadores dos pacotes reconhecidos, não os instaladores. A importação procura as versões disponíveis nas fontes configuradas e tenta instalar os pacotes em lote.

### 3.1. Antes da formatação — exportar

1. Abra o PowerShell e confira se o WinGet está disponível:

```powershell
winget --version
```

2. Crie a pasta `Backup_Formatacao/Programas` no disco de backup.
3. Exporte a lista:

```powershell
winget export -o "D:\Backup_Formatacao\Programas\programas.json"
```

4. Leia os avisos: alguns programas instalados podem não ter correspondência no catálogo.
5. Abra `programas.json`, revise os pacotes e remova o que não deseja reinstalar.
6. Guarde uma cópia adicional do JSON.

Não use `--include-versions` se preferir instalar as versões atuais disponíveis após a formatação.

### 3.2. Depois da formatação — preparar e importar

1. Conecte o computador à internet.
2. Atualize o **App Installer** pela Microsoft Store.
3. Abra um novo PowerShell:

```powershell
winget --version
winget source update
```

4. Importe a lista, ajustando a letra da unidade:

```powershell
winget import -i "D:\Backup_Formatacao\Programas\programas.json" --ignore-unavailable --ignore-versions --accept-package-agreements --accept-source-agreements
```

5. Leia toda a saída. Alguns instaladores podem solicitar elevação administrativa, reinicialização ou decisões adicionais.
6. Anote os pacotes ignorados ou com falha e trate-os individualmente.

| Parâmetro | Função |
|---|---|
| `-i` | Indica o arquivo JSON. |
| `--ignore-unavailable` | Ignora pacotes indisponíveis nas fontes, mas não corrige falhas. |
| `--ignore-versions` | Não exige versões fixadas no arquivo. |
| `--accept-package-agreements` | Aceita os contratos dos pacotes quando o instalador permite. |
| `--accept-source-agreements` | Aceita os contratos das fontes. |

O JSON não restaura configurações, logins, licenças, tokens, arquivos pessoais ou saves. Consulte também os guias de backup e restauração.

### 3.3. Programas Windows recomendados

A lista-base sugerida está na seção 8. Para procurar um identificador antes de instalar, utilize:

```powershell
winget search "nome do programa"
winget show --id ID.DO.PACOTE --exact
```

Exemplos de identificadores comuns:

| Aplicativo | ID WinGet |
|---|---|
| Google Chrome | `Google.Chrome` |
| Mozilla Firefox | `Mozilla.Firefox` |
| Visual Studio Code | `Microsoft.VisualStudioCode` |
| Git | `Git.Git` |
| Node.js LTS | `OpenJS.NodeJS.LTS` |
| Python | `Python.Python.3.14` |
| Steam | `Valve.Steam` |
| Discord | `Discord.Discord` |
| Spotify | `Spotify.Spotify` |
| VLC | `VideoLAN.VLC` |
| OBS Studio | `OBSProject.OBSStudio` |
| 7-Zip | `7zip.7zip` |

Os identificadores podem mudar ou deixar de estar disponíveis. Sempre execute `winget show` e confira o editor antes de instalar. Para este computador, a versão de Python e Node.js deve ser escolhida conforme os projetos e a compatibilidade das dependências, não apenas por ser a mais nova.

## 4. Linux Mint, Ubuntu, Kubuntu e Xubuntu — APT

As quatro distribuições utilizam APT para os pacotes dos repositórios Ubuntu/Mint. Os pacotes abaixo são opcionais: instale somente os grupos que realmente serão utilizados.

### 4.1. Atualizar o APT

```bash
sudo apt update
sudo apt upgrade
```

### 4.2. Desenvolvimento

Para ferramentas de desenvolvimento usadas nos projetos web e Python:

```bash
sudo apt install git curl wget build-essential python3 python3-pip python3-venv nodejs npm php-cli php-sqlite3 sqlite3 sqlitebrowser
```

- `git`: controle de versão.
- `build-essential`: compilador e ferramentas de build.
- `python3`, `python3-pip`, `python3-venv`: Python e ambientes virtuais.
- `nodejs`, `npm`: JavaScript e dependências de projetos.
- `php-cli`, `php-sqlite3`: PHP via terminal e integração SQLite.
- `sqlite3`, `sqlitebrowser`: banco SQLite e interface visual.

O APT pode oferecer uma versão de Node.js ou PHP diferente da versão exigida por um projeto. Antes de atualizar manualmente ou adicionar um PPA, confira `node --version`, `npm --version` e `php --version` e consulte a documentação do projeto.

### 4.3. Utilitários, multimídia e manutenção

Exemplos de ferramentas que podem ser úteis:

```bash
sudo apt install vlc obs-studio gimp gparted smartmontools timeshift ufw
```

- `vlc`: reprodução multimídia.
- `obs-studio`: captura e transmissão de tela/vídeo.
- `gimp`: edição de imagens.
- `gparted`: visualização e gerenciamento de partições.
- `smartmontools`: consulta SMART de discos.
- `timeshift`: snapshots do sistema, quando apropriado.
- `ufw`: firewall simples.

Não execute GParted em discos montados nem altere partições sem backup. Timeshift não substitui cópias de documentos pessoais.

### 4.4. Flatpak e Flathub

Mint, Ubuntu, Kubuntu e Xubuntu podem utilizar Flatpak, mas a integração muda conforme a edição. **No Linux Mint, Flatpak e Flathub já vêm integrados ao Gerenciador de Aplicativos**; confira a origem antes de instalar e não repita a configuração se Flathub já estiver listado. Para as outras edições, use o procedimento pelo terminal:

```bash
sudo apt install flatpak
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

A configuração da loja gráfica depende da edição:

| Distribuição | Integração gráfica |
|---|---|
| Linux Mint | Flatpak e Flathub já vêm integrados ao Gerenciador de Aplicativos. Não é necessário adicionar o repositório novamente. |
| Ubuntu | O App Center padrão é centrado em Snap. Para Flatpak, use Bazaar (recomendado na documentação Ubuntu) ou GNOME Software com os complementos adequados. |
| Kubuntu | Instale `plasma-discover-backend-flatpak` para adicionar Flatpak ao Discover. |
| Xubuntu | Pode utilizar GNOME Software com `gnome-software-plugin-flatpak` ou os comandos do terminal. |

Para atualizar e consultar:

```bash
flatpak update
flatpak list --app
```

Para instalar a loja Bazaar no Ubuntu e depois outros programas:

```bash
flatpak install flathub io.github.kolunmi.Bazaar
flatpak install flathub ID.DO.APLICATIVO
```

No Kubuntu, o backend Flatpak permite pesquisar e instalar pelo Discover. No Xubuntu, utilize GNOME Software com o complemento Flatpak ou instale diretamente pelo terminal.

Antes de copiar um ID, abra a página correspondente no Flathub e confira o aplicativo, o publicador, a verificação do ID e as permissões solicitadas. Alguns pacotes são mantidos pela comunidade e não são suportados pelo fornecedor do aplicativo.

## 5. Arch Linux — pacman e AUR

### 5.1. Atualizar antes de instalar

O Arch não suporta atualizações parciais. Atualize o sistema por completo:

```bash
sudo pacman -Syu
```

Não execute `pacman -Sy` isoladamente. Confira também as notícias do Arch Linux antes de grandes atualizações.

### 5.2. Instalar ferramentas dos repositórios oficiais

Exemplo de ferramentas para desenvolvimento, multimídia e manutenção:

```bash
sudo pacman -S --needed git curl wget base-devel python python-pip nodejs npm php php-sqlite sqlite sqlitebrowser firefox vlc obs-studio gimp gparted smartmontools
```

Os nomes e a disponibilidade podem mudar conforme os repositórios e a versão da distribuição. Confira a busca do pacman antes de adaptar o comando:

```bash
pacman -Ss NOME_DO_PACOTE
```

### 5.3. Habilitar multilib e instalar Steam

O Steam requer bibliotecas de 32 bits. Para habilitar o repositório:

1. Abra `/etc/pacman.conf` com um editor.
2. Localize o bloco `[multilib]`.
3. Remova o comentário das linhas `[multilib]` e `Include = /etc/pacman.d/mirrorlist`.
4. Salve o arquivo.
5. Faça uma atualização completa e instale Steam:

```bash
sudo pacman -Syu
sudo pacman -S --needed steam
```

Para a RTX 4070, confira a instalação do driver NVIDIA e das bibliotecas de 32 bits no guia [Arch Linux](../sistemas-operacionais/arch-linux.md). Não instale o Steam antes de resolver dependências multilib.

### 5.4. Utilizar o AUR com cautela

O AUR contém receitas de compilação mantidas por usuários. Um helper, como `yay`, facilita a consulta e compilação, mas não transforma o AUR em repositório oficial nem elimina a necessidade de revisão.

Se optar por instalar `yay`:

```bash
sudo pacman -S --needed base-devel git
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

Execute `makepkg` como usuário comum, nunca como root. Antes de confirmar qualquer pacote do AUR:

1. Confira o nome, mantenedor, comentários e histórico do pacote.
2. Leia o `PKGBUILD` e os arquivos `.install`, se existirem.
3. Confira URLs e fontes baixadas.
4. Observe comandos executados durante a compilação/instalação.
5. Recuse o pacote se não compreender as alterações ou se houver sinais de risco.

Não instale drivers NVIDIA, kernels ou atualizadores do sistema por AUR sem um motivo técnico claro.

## 6. Bazzite — Portal, Bazaar, Homebrew e contêineres

Bazzite é um sistema baseado em imagem. **Não use APT, pacman ou DNF diretamente no host** e não transforme rpm-ostree em um gerenciador de pacotes convencional.

Siga esta ordem:

1. **Bazzite Portal / ujust:** configurações, manutenção e tarefas mantidas pelo projeto.
2. **Bazaar / Flatpak:** principal origem para aplicativos gráficos.
3. **Homebrew:** ferramentas de terminal e linha de comando, depois de configurar o Homebrew conforme a documentação do Bazzite.
4. **Distrobox:** aplicações e pacotes de outras distribuições em contêiner isolado, quando necessário.
5. **AppImage:** alternativa portátil somente de fonte confiável; Gear Lever ajuda a integrar esses arquivos.
6. **rpm-ostree package layering:** último recurso, quando as opções anteriores não resolverem a necessidade.

Antes de executar um comando `ujust`, examine-o:

```bash
ujust --show NOME_DO_COMANDO
```

Atualize aplicativos Flatpak com:

```bash
flatpak update
flatpak list --app
```

Se Homebrew estiver configurado, pode ser utilizado para ferramentas CLI como Git, Node.js, Python e utilitários de terminal. Consulte a documentação atual para instalar/configurar o Homebrew antes de executar `brew install`.

Não use layering para instalar um aplicativo gráfico que exista no Bazaar/Flathub. Camadas no sistema base podem tornar atualizações mais complexas e devem ser justificadas.

## 7. Aplicativos gráficos recomendados no Flathub

Os IDs abaixo são exemplos de aplicativos listados no Flathub. Confira cada página antes de instalar, pois a manutenção, verificação e suporte variam entre aplicativos.

| Categoria | Aplicativo | ID Flatpak |
|---|---|---|
| Navegador | Firefox | `org.mozilla.firefox` |
| Navegador | Brave | `com.brave.Browser` |
| Desenvolvimento | Visual Studio Code | `com.visualstudio.code` |
| Comunicação | Discord | `com.discordapp.Discord` |
| Multimídia | Spotify | `com.spotify.Client` |
| Multimídia | VLC | `org.videolan.VLC` |
| Multimídia | OBS Studio | `com.obsproject.Studio` |
| Multimídia | GIMP | `org.gimp.GIMP` |
| Jogos | Heroic Games Launcher | `com.heroicgameslauncher.hgl` |
| Jogos | Lutris | `net.lutris.Lutris` |
| Jogos | ProtonUp-Qt | `net.davidotek.pupgui2` |
| Jogos | Steam | `com.valvesoftware.Steam` |
| Armazenamento | LocalSend | `org.localsend.localsend_app` |
| Armazenamento | qBittorrent | `org.qbittorrent.qBittorrent` |

**Observações sobre suporte:**
- O Flatpak do Visual Studio Code listado no Flathub é um empacotamento comunitário e não é suportado pela Microsoft. Consulte as limitações de integração, principalmente terminal e acesso a arquivos.
- O Flatpak do Steam no Flathub também é comunitário e não é suportado pela Valve. Em Arch, prefira o pacote oficial dos repositórios; em Bazzite, siga primeiro o Portal e a documentação de jogos.
- Não instale todos os launchers por precaução. Instale somente aqueles para as lojas e jogos que realmente utiliza.

## 8. Lista-base de programas deste computador

A lista é uma proposta inicial organizada por categoria. Ela deve ser ajustada com os programas realmente utilizados no Windows atual antes de uma reinstalação definitiva.

| Categoria | Aplicativo | Prioridade | Observação |
|---|---|---|---|
| Navegadores | Firefox ou Google Chrome | Escolher um principal | Não é necessário instalar os dois, a menos que haja uso separado. |
| Desenvolvimento | Visual Studio Code | Recomendada | Editor principal para projetos web e scripts. |
| Desenvolvimento | Git | Recomendada | Controle de versão e trabalho com GitHub. |
| Desenvolvimento | Python 3 | Recomendada | Usar versão compatível com os projetos. |
| Desenvolvimento | Node.js LTS + npm | Recomendada | Para ferramentas e dependências JavaScript. |
| Desenvolvimento | PHP CLI + SQLite | Recomendada | Para projetos PHP e bancos SQLite. |
| Desenvolvimento | DB Browser for SQLite | Opcional | Interface visual para consultar bancos SQLite. |
| Jogos | Steam | Recomendada | Plataforma principal; instalar os jogos depois do sistema e dos drivers. |
| Jogos | Heroic Games Launcher | Opcional | Apenas se utilizar Epic, GOG ou Amazon Games. |
| Jogos | Lutris | Opcional | Para jogos e serviços compatíveis com Wine. |
| Jogos | ProtonUp-Qt | Opcional | Para gerenciar ferramentas Proton/Wine quando necessário. |
| Comunicação | Discord | Opcional | Confirmar microfone, áudio e compartilhamento de tela. |
| Multimídia | VLC | Recomendada | Reprodutor multimídia. |
| Multimídia | OBS Studio | Opcional | Captura de tela e gravação/transmissão. |
| Multimídia | Spotify | Opcional | Instalar somente se utilizado. |
| Multimídia | GIMP | Opcional | Edição de imagens. |
| Utilitários | 7-Zip | Windows | Arquivos compactados; no Linux usar o gerenciador de arquivos e utilitários da distribuição. |
| Armazenamento | LocalSend | Opcional | Transferência local entre dispositivos. |
| Armazenamento | rclone | Opcional | CLI para provedores de armazenamento compatíveis; exige configurar contas novamente. |
| Manutenção | Timeshift | Linux Mint/Ubuntu/Kubuntu/Xubuntu | Snapshots do sistema; não substitui backup pessoal. No Arch, escolha uma solução compatível com o sistema de arquivos e configure-a separadamente. |
| Manutenção | GParted | Linux | Consultar partições; não alterar sem backup. |
| Manutenção | smartmontools | Linux | Consultar dados SMART de SSD/HDD. |
| Manutenção | Bazzite Portal e rollback | Bazzite | Preferir os mecanismos nativos do sistema, não Timeshift. |
| Backup de jogos | Ludusavi | Windows e Linux | Fazer backup/restaurar saves separadamente; não instala jogos. |

### 8.1. Diferenças importantes para jogos

- **Counter-Strike 2** possui requisitos oficiais listados para SteamOS + Linux na página da Steam; ainda assim, atualize o driver NVIDIA e teste o desempenho e os periféricos após a instalação.
- **VALORANT**: a tabela oficial de requisitos da Riot lista apenas Windows 10 e Windows 11. Portanto, não conte com suporte oficial para Linux/Wine; para continuar jogando, mantenha Windows instalado ou use dual boot. Não tente contornar o Vanguard.
- A compatibilidade de outros jogos depende de anti-cheat, launcher, Proton/Wine e atualizações. Consulte ProtonDB e a documentação do Bazzite antes de decidir qual sistema manter.

## 9. Atualizações e manutenção após instalar os programas

| Sistema | Atualização de aplicativos |
|---|---|
| Windows | `winget upgrade` para consultar e `winget upgrade --all` para atualizar os pacotes compatíveis; revisar cada resultado. |
| Mint / Ubuntu / Kubuntu / Xubuntu | `sudo apt update && sudo apt upgrade` e `flatpak update`, se utilizar Flatpak. |
| Arch Linux | `sudo pacman -Syu`; atualizar AUR separadamente com o helper escolhido e revisar as alterações. |
| Bazzite | Bazzite Updater ou `ujust update`; Flatpaks também são tratados pela atualização do Bazzite, mas podem ser atualizados pelo Bazaar. |

Não execute todos os comandos em sequência sem considerar o sistema em que está. No Arch, nunca faça atualização parcial. No Bazzite, não utilize APT, pacman ou DNF diretamente no host.

## 10. Referências oficiais

- [WinGet — documentação da Microsoft](https://learn.microsoft.com/windows/package-manager/winget/)
- [APT — documentação Ubuntu](https://ubuntu.com/desktop/docs/en/26.04/how-to/software/)
- [Flatpak — primeiros passos](https://docs.flatpak.org/en/latest/getting-started.html)
- [Flathub — instalação e configuração](https://flathub.org/setup)
- [ArchWiki — pacman](https://wiki.archlinux.org/title/Pacman)
- [ArchWiki — AUR](https://wiki.archlinux.org/title/Arch_User_Repository)
- [ArchWiki — atualizações parciais não são suportadas](https://wiki.archlinux.org/title/partial_upgrade)
- [Bazzite — instalação e gerenciamento de software](https://docs.bazzite.gg/Installing_and_Managing_Software/)
- [Bazzite — guia de jogos](https://docs.bazzite.gg/Gaming/)
- [ProtonDB — compatibilidade de jogos](https://www.protondb.com/)
- [Ludusavi — repositório oficial](https://github.com/mtkennerly/ludusavi)
- [Counter-Strike 2 — requisitos oficiais na Steam](https://store.steampowered.com/app/730/CounterStrike_2/)
- [VALORANT — requisitos oficiais de PC](https://playvalorant.com/en-us/specs/)
- [Suporte oficial do VALORANT — Vanguard](https://support-valorant.riotgames.com/hc/pt-br)
