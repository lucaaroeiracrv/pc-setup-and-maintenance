# Arch Linux — instalação

**Objetivo:** instalar o Arch Linux como único sistema operacional no disco selecionado, com driver NVIDIA e ambiente gráfico KDE Plasma ou GNOME, preparando a mídia de instalação a partir do Windows.

> [!CAUTION]
> A instalação apaga **todo o conteúdo do disco selecionado**, incluindo o Windows, programas, arquivos pessoais e todas as partições existentes nele. Faça backup dos arquivos importantes antes de continuar e confirme cuidadosamente qual disco será usado. Não prossiga se houver qualquer dúvida sobre o disco ou sobre os dados armazenados nele.

> [!NOTE]
> Este guia cobre a instalação **sem dual boot**. Para manter o Windows ao lado do Arch, use o guia de [dual boot Windows 11 + Arch Linux](../dual-boot/windows-11-arch.md) e não siga as etapas de particionamento deste documento.

> [!IMPORTANT]
> O Arch Linux **não possui instalador gráfico**. A instalação é feita em um terminal, digitando comandos, e depois dela o sistema ainda não tem interface gráfica, driver de vídeo nem áudio: tudo isso é instalado em seguida. Os comandos deste guia seguem a [Installation guide da ArchWiki](https://wiki.archlinux.org/title/Installation_guide) e foram conferidos com o código do `archinstall` (versão 4.5), mas **ainda não foram testados no hardware real** deste computador. Em caso de divergência, a ArchWiki atual é a fonte de verdade.

## Como usar este guia

Existem dois caminhos de instalação. Escolha **um** deles:

| | Caminho A — manual | Caminho B — `archinstall` |
|---|---|---|
| O que é | Você digita cada comando seguindo o guia oficial da ArchWiki. | Instalador guiado que já vem na ISO e faz perguntas em menus no terminal. |
| Vantagem | Você entende o que cada etapa faz e sabe consertar depois. Oficialmente suportado pelo projeto. | Mais rápido e com menos chance de erro de digitação. |
| Desvantagem | Mais longo e exige atenção a cada comando. | Esconde os detalhes e usa padrões próprios. Em caso de problema, o suporte da comunidade pede que você informe que usou o `archinstall`. |
| Seção | [Seção 8](#8-caminho-a--instalação-manual) | [Seção 9](#9-caminho-b--archinstall) |

As seções **1 a 7** valem para os dois caminhos. As seções **10 em diante** também.

**Se for usar o `archinstall`**, faça as seções 1 a 7 e **pule a seção 8**, indo direto para a seção 9.

### Decisões usadas como padrão neste guia

| Item | Escolha | Onde está explicado |
|---|---|---|
| Disco | Disco inteiro, apagando tudo | Seção 6.5 |
| Partições | EFI de 1 GiB + raiz com o restante do disco | Seção 1.1 |
| Sistema de arquivos | ext4 | Seção 1.2 |
| Swap | zram (dentro da RAM) | Seção 1.3 |
| Kernel | `linux` (padrão) | Seção 8.5 |
| Bootloader | GRUB ou systemd-boot, à sua escolha | Seção 7 |
| Ambiente gráfico | KDE Plasma ou GNOME, à sua escolha | Seção 1.4 |
| Driver NVIDIA | `nvidia-open` | Seção 11.2 |

## 1. Entender as escolhas

Esta seção explica os termos usados no resto do guia. Se você já conhece, pode pular.

### 1.1. Partições

Um disco funciona como um galpão grande: ele é dividido em áreas, chamadas **partições**, e cada uma tem um uso. Em um computador com UEFI, o Arch precisa de duas:

| Partição | Tamanho | Tipo | Formato | Onde é montada | Para que serve |
|---|---|---|---|---|---|
| **EFI** | 1 GiB | EFI System | FAT32 | `/boot` | Guarda o bootloader (o programa que inicia o sistema), o kernel e os arquivos de inicialização. |
| **Raiz** | Todo o restante do disco | Linux filesystem | ext4 | `/` | Guarda o sistema, os programas e os seus arquivos. |

Este guia **não** cria uma partição separada para `/home` (a pasta pessoal). Manter tudo na raiz é mais simples e aproveita todo o espaço do disco.

> [!NOTE]
> "Montar" uma partição significa conectá-la a uma pasta do sistema. Durante a instalação, o novo sistema é construído em `/mnt`, e só depois é que ele passa a ser o `/` de verdade.

### 1.2. Sistema de arquivos: ext4 ou Btrfs

O sistema de arquivos é o formato com que o disco guarda os arquivos, como o NTFS no Windows.

| | ext4 | Btrfs |
|---|---|---|
| Simplicidade | Muito simples. É o padrão histórico do Linux. | Mais recursos e mais conceitos para aprender. |
| Snapshots | Não tem. | Tem. |
| Indicado para | Primeira instalação. | Quem quer desfazer atualizações problemáticas. |

Um **snapshot** é uma "foto" do sistema em um momento, que permite voltar a ele se uma atualização quebrar algo. No Arch, que se atualiza continuamente, isso é útil, mas exige configurar ferramentas extras (como Snapper ou Timeshift). Este guia usa **ext4**.

### 1.3. Swap e zram

O **swap** é um espaço que o sistema usa como "memória reserva" quando a RAM está cheia. Com 16 GB de RAM, ele raramente será necessário. A forma mais simples de ter swap é o **zram**: um swap comprimido criado dentro da própria RAM, que não ocupa espaço no disco e não exige uma partição. Uma partição de swap só seria necessária se você quisesse **hibernar** o computador, o que este guia não cobre.

### 1.4. KDE Plasma ou GNOME

O Arch não instala nenhuma interface gráfica por padrão. Você escolhe uma. As duas são completas, com janelas, menu, configurações e gerenciador de arquivos, mas têm estilos diferentes:

| | KDE Plasma | GNOME |
|---|---|---|
| Visual | Tradicional, com barra de tarefas e menu iniciar parecidos com os do Windows. | Minimalista, com menos botões e menos elementos na tela. |
| Personalização | Muito alta. Quase tudo pode ser ajustado nas configurações. | Menor nas configurações padrão. Ajustes extras são feitos com a ferramenta GNOME Tweaks. |
| Estilo de uso | Parece com o Windows, com muitas opções à vista. | Mais enxuto e guiado. Usa muito o atalho `Super` (tecla Windows) e a tela de "Atividades". |
| Para quem vem do Windows | Mais familiar. | Mais diferente no começo. |
| Login | Plasma Login Manager (ou SDDM, conforme o caso). | GDM. |

Se ainda não souber qual escolher, comece pelo **KDE Plasma**. No Arch, a escolha **não é definitiva**: dá para instalar o outro depois e escolher qual usar na tela de login. Mantenha apenas um gerenciador de login ativo.

### 1.5. AUR

O **AUR** (*Arch User Repository*) é um repositório da comunidade com programas que **não** estão nos repositórios oficiais do Arch. Os pacotes do AUR são receitas (arquivos `PKGBUILD`) escritas por usuários, que o seu computador usa para baixar e compilar o programa. Eles **não passam por revisão oficial de segurança**, por isso é preciso ler a receita antes de instalar. O uso é opcional e está na [seção 11.8](#118-aur-opcional).

### 1.6. Comandos que aparecem no guia

| Comando | Para que serve |
|---|---|
| `pacman` | Gerenciador de pacotes do Arch: instala, remove e atualiza programas. |
| `lsblk` | Lista os discos e as partições, com nome, tamanho e modelo. Serve para ter certeza de qual disco você vai apagar. |
| `fdisk` | Cria e apaga partições em um disco. |
| `nano` | Editor de texto simples, usado no terminal. `Ctrl+O` e `Enter` salvam; `Ctrl+X` sai. |
| `systemctl` | Liga, desliga e habilita serviços do sistema. |

> [!CAUTION]
> Os comandos deste guia usam **nomes em maiúsculas como marcadores**, por exemplo `/dev/DISCO` e `/dev/PARTICAO_RAIZ`. Eles precisam ser **substituídos** pelos nomes reais, conferidos com o `lsblk`. Se você copiar o comando sem substituir, ele falha sem causar dano, mas **nunca "adivinhe" o nome de um disco**: um nome errado em comandos como `fdisk` e `mkfs` apaga os dados do disco errado.

## 2. Baixar a imagem ISO

A imagem ISO contém o ambiente de instalação do Arch.

1. Acesse a [página oficial de download do Arch Linux](https://archlinux.org/download/).
2. Procure o servidor (*mirror*) do **Brasil** na lista de downloads diretos e baixe o arquivo `archlinux-x86_64.iso` (a versão mais recente é indicada na página).
3. Se for usar a verificação PGP da seção 3, baixe também o arquivo de assinatura `.iso.sig`, que fica no mesmo local.
4. Anote os valores de verificação (SHA-256 e assinatura PGP) mostrados na página de download.

Baixe a ISO **somente** da página oficial. Não extraia o conteúdo: o arquivo será gravado inteiro no pendrive.

## 3. Verificar a imagem ISO

A verificação garante que o arquivo não foi corrompido nem adulterado. Faça pelo menos a verificação do SHA-256.

### 3.1. Verificar o SHA-256 (recomendado)

1. Abra o menu Iniciar e procure por **PowerShell** ou **Terminal**.
2. Execute o comando abaixo, trocando o caminho pelo local e nome reais da ISO:

   ```powershell
   Get-FileHash "C:\caminho\para\archlinux-x86_64.iso" -Algorithm SHA256
   ```

3. Compare o valor exibido em `Hash` com o **SHA-256 publicado na página de download** do Arch.

Os valores precisam ser idênticos. Se forem diferentes, apague a ISO, baixe novamente e repita a verificação.

### 3.2. Verificar a assinatura PGP (opcional)

A assinatura PGP confirma que a ISO foi gerada pelo projeto. No Windows, exige o programa [Gpg4win](https://www.gpg4win.org/). Com ele instalado e com o `.sig` na mesma pasta da ISO:

```powershell
gpg --keyserver-options auto-key-retrieve --verify archlinux-x86_64.iso.sig archlinux-x86_64.iso
```

O resultado deve conter `Good signature`. Compare também a impressão digital (*fingerprint*) da chave usada com a que está na página de download. Sem essa comparação, a verificação não prova nada.

## 4. Criar o pendrive inicializável pelo Windows

A ISO do Arch precisa ser gravada em modo **imagem (DD)**. Programas que "extraem" a ISO para o pendrive costumam falhar. O Rufus faz isso no modo correto.

**Antes de começar:**

- Separe um pendrive de **8 GB ou mais** que possa ser apagado. Prefira 16 GB, para folga.
- Copie para outro local qualquer arquivo que ainda precise dele.
- Tenha em mãos a ISO já baixada e verificada.

> [!CAUTION]
> A gravação apaga todo o conteúdo do pendrive. Confira o nome e a capacidade do dispositivo antes de iniciar. Não selecione um HD ou SSD por engano.

### 4.1. Gravar com o Rufus

1. Baixe o [Rufus](https://rufus.ie/) no site oficial e abra o programa. Ele não precisa de instalação.
2. Em **Dispositivo**, selecione o pendrive.
3. Em **Seleção de boot**, clique em **SELECIONAR** e escolha a ISO do Arch.
4. Clique em **INICIAR**.
5. Quando o Rufus perguntar o modo de gravação, escolha **Gravar em modo Imagem DD** (*Write in DD Image mode*) e confirme com **OK**.
6. Confirme o aviso de que os dados do pendrive serão destruídos e aguarde o fim da gravação.
7. Feche o Rufus e ejete o pendrive com segurança.

**Importante:** o Windows pode dizer que o pendrive precisa ser formatado ou que não consegue ler a mídia. Isso acontece porque o pendrive foi preparado para outro sistema. **Não formate.** Cancele a mensagem e siga para a próxima seção.

**Alternativa:** o Ventoy também é aceito, mas exige passos extras e não é coberto aqui.

## 5. Desativar o Secure Boot e iniciar pelo pendrive

> [!WARNING]
> **A ISO do Arch Linux não suporta Secure Boot.** É necessário **desativá-lo na BIOS** para iniciar o pendrive. Este computador estava com o Secure Boot **ligado** na coleta de informações, então esta etapa é obrigatória.
>
> **O Secure Boot pode ser reativado depois da instalação, mas o processo é mais complexo.** Ele exige assinar o bootloader e o kernel com ferramentas próprias, como o `sbctl`, e **não** é coberto neste guia. Veja o artigo [Secure Boot na ArchWiki](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot). **Enquanto isso não for configurado, deixe o Secure Boot desativado**: se você o reativar por conta própria, o Arch deixa de iniciar.

### 5.1. Desativar o Secure Boot

1. Reinicie o computador e entre na BIOS, pressionando a tecla indicada na tela durante a inicialização. Teclas comuns: `Delete`, `F2`, `F10`, `Esc`.
2. Procure a opção **Secure Boot**. Ela costuma ficar nas abas **Boot**, **Security** ou **Authentication**.
3. Altere para **Disabled** (desativado).
4. Confirme que o modo de inicialização está em **UEFI**. Se existir a opção **CSM** ou *Legacy*, deixe **desativada**.
5. Salve as alterações e saia (normalmente `F10`).

O caminho exato varia conforme o fabricante e a versão da BIOS. Em algumas BIOS é preciso primeiro alterar o modo do Secure Boot (por exemplo, de *Standard* para *Custom*) antes de poder desativá-lo. Consulte o manual da placa-mãe, se necessário.

### 5.2. Iniciar pelo pendrive

1. Mantenha o pendrive conectado e reinicie o computador.
2. Durante a inicialização, pressione a tecla do menu de inicialização (*Boot Menu*). Teclas comuns: `F12`, `F11`, `F10`, `F8`, `Esc`.
3. Selecione o pendrive. Se aparecerem duas entradas para o mesmo dispositivo, escolha a identificada como **UEFI**.
4. No menu do ambiente de instalação, deixe selecionada a primeira opção, **Arch Linux install medium**, e pressione `Enter`.

Se o computador iniciar o Windows normalmente, reinicie e confira se o pendrive foi selecionado no Boot Menu.

## 6. Preparar o ambiente live

Depois de iniciar, você será logado como **root** em um terminal. O terminal usa o **teclado americano** por padrão, e por isso a primeira etapa é trocar o layout.

> [!NOTE]
> Para alternar entre terminais virtuais, use `Alt` + setas. Para rolar a tela, use `Shift` + `PageUp` / `PageDown`. Se o texto ficar pequeno em um monitor de alta resolução, o comando `setfont ter-132b` aumenta a fonte.

### 6.1. Configurar o teclado

Para um teclado brasileiro ABNT2:

```bash
loadkeys br-abnt2
```

Se o seu teclado for de outro layout, liste os disponíveis com `localectl list-keymaps` e use o nome correspondente.

### 6.2. Confirmar o modo de inicialização UEFI

```bash
cat /sys/firmware/efi/fw_platform_size
```

O resultado esperado é `64`. Se aparecer um erro de arquivo inexistente, o computador iniciou em modo BIOS/CSM. Volte à seção 5 e confira a BIOS, porque este guia só funciona em UEFI.

### 6.3. Conectar à internet

O Arch baixa os programas durante a instalação, então a internet é **obrigatória**.

**Com cabo de rede:** a conexão costuma funcionar sozinha. Confira com:

```bash
ping -c 3 archlinux.org
```

Se aparecerem respostas com tempo (`time=...`), está funcionando. Pare o teste com `Ctrl+C`, se necessário.

**Com Wi-Fi:** use o `iwctl`, que já vem na ISO.

1. Verifique se o Wi-Fi não está bloqueado:

   ```bash
   rfkill list
   ```

   Se aparecer `Soft blocked: yes`, desbloqueie com `rfkill unblock wifi`.

2. Abra o `iwctl`:

   ```bash
   iwctl
   ```

3. Dentro dele (o prompt muda para `[iwd]#`), execute, trocando `INTERFACE` pelo nome encontrado no primeiro comando (costuma ser `wlan0`):

   ```text
   device list
   station INTERFACE scan
   station INTERFACE get-networks
   station INTERFACE connect NOME_DA_REDE
   ```

   O `iwctl` pedirá a senha da rede. Depois, saia com `exit`.

4. Teste a conexão:

   ```bash
   ping -c 3 archlinux.org
   ```

Dica: dentro do `iwctl`, a tecla `Tab` completa comandos e nomes de interface.

### 6.4. Conferir o relógio

```bash
timedatectl
```

Confirme que aparece `System clock synchronized: yes`. Se não aparecer, execute `timedatectl set-ntp true` e confira de novo.

### 6.5. Identificar o disco de destino

```bash
lsblk -o NAME,MODEL,SIZE,TYPE,MOUNTPOINTS
```

O comando mostra todos os dispositivos de armazenamento. Como ler:

- **NAME:** o nome do dispositivo. Discos NVMe aparecem como `nvme0n1`, e discos SATA ou USB como `sda`, `sdb` e assim por diante. As partições aparecem abaixo, com número no final (`nvme0n1p1`, `sda1`).
- **MODEL e SIZE:** o modelo e o tamanho. É por eles que você identifica o disco certo.
- **TYPE:** `disk` é um disco inteiro e `part` é uma partição. Ignore as linhas `loop` e `rom`.

O **pendrive de instalação** também aparece na lista. Identifique-o pelo tamanho e pelo modelo, e **nunca o selecione**. Se houver outros discos com dados, como um HD de backup, identifique-os também para não os selecionar por engano.

Anote o **nome do disco de destino** (por exemplo, `/dev/nvme0n1`). Ele será usado no lugar de `/dev/DISCO` nos comandos.

**Neste ponto:**

- para a **instalação manual**, siga para a [seção 7](#7-escolher-o-bootloader) e depois para a seção 8;
- para o **`archinstall`**, siga para a seção 7 (para escolher o bootloader) e depois para a seção 9.

## 7. Escolher o bootloader

O **bootloader** é o primeiro programa que roda quando o computador liga: ele carrega o kernel do Linux e inicia o sistema. Existem várias opções. As duas mais usadas em computadores com UEFI são o **GRUB** e o **systemd-boot**. Escolha uma agora, porque tanto a instalação manual quanto o `archinstall` pedem essa decisão.

| | GRUB | systemd-boot |
|---|---|---|
| Complexidade | Média. Tem muitos recursos e muitas opções. | Baixa. Poucos arquivos e uma configuração direta. |
| Configuração | Um arquivo é **gerado** pelo comando `grub-mkconfig` a partir de outros arquivos. | Arquivos de texto **simples**, que você escreve e edita à mão. |
| Funciona em | UEFI e BIOS antiga. | Somente UEFI. |
| Menu de inicialização | Menu completo, com submenus, temas e opções avançadas. | Menu simples e direto. |
| Dual boot com Windows | Detecta o Windows automaticamente com o `os-prober`, em qualquer disco, depois de uma configuração. | Detecta o Windows automaticamente só quando ele está na **mesma** partição EFI. Em outros casos, exige configuração manual. |
| Snapshots do Btrfs | Há ferramentas que listam os snapshots no menu (`grub-btrfs`). | Exige mais configuração manual. |
| Pacotes necessários | `grub` e `efibootmgr`. | Já faz parte do `systemd`, que vem no sistema base. |
| Documentação e uso | A mais ampla e a mais usada. | Menor, porém suficiente. |

**Sugestão:**

- **GRUB:** é a opção padrão deste guia. É a mais documentada e a mais flexível, principalmente se você pretende fazer dual boot com o Windows depois.
- **systemd-boot:** é a opção mais simples. Prefira-a se o computador ficará com um único sistema e você quer menos peças para entender.

Nos dois casos, o desempenho e a velocidade de inicialização são praticamente iguais. A escolha não é definitiva: trocar de bootloader depois é possível, mas exige alguns comandos.

> [!NOTE]
> O comando de instalação de cada bootloader está na [seção 8.14](#814-instalar-o-bootloader) (instalação manual). No `archinstall`, a escolha é feita em um menu (seção 9).

## 8. Caminho A — instalação manual

> [!NOTE]
> **Prefere o instalador guiado?** Pule esta seção e vá direto para a [seção 9 (`archinstall`)](#9-caminho-b--archinstall).

Este caminho segue a [Installation guide da ArchWiki](https://wiki.archlinux.org/title/Installation_guide). Siga as etapas **na ordem**. Antes de começar, confirme que você fez tudo da seção 6: teclado ajustado, UEFI confirmado, internet funcionando e o disco de destino identificado.

Nos comandos abaixo, substitua os marcadores em maiúsculas:

| Marcador | O que colocar | Exemplo |
|---|---|---|
| `/dev/DISCO` | O disco de destino inteiro | `/dev/nvme0n1` |
| `/dev/PARTICAO_EFI` | A primeira partição desse disco | `/dev/nvme0n1p1` (NVMe) ou `/dev/sda1` (SATA) |
| `/dev/PARTICAO_RAIZ` | A segunda partição desse disco | `/dev/nvme0n1p2` (NVMe) ou `/dev/sda2` (SATA) |

### 8.1. Particionar o disco

> [!CAUTION]
> Esta etapa define o que será apagado. Confira o nome do disco com o `lsblk` antes de continuar. As alterações só são gravadas quando você usa o comando `w` no `fdisk`; até lá, sair com `q` descarta tudo.

Abra o `fdisk` no disco de destino:

```bash
fdisk /dev/DISCO
```

Dentro dele (o prompt muda para `Command (m for help):`), digite os comandos da tabela, **um por vez**, pressionando `Enter` depois de cada um:

| Passo | Digite | O que acontece |
|---|---|---|
| 1 | `g` | Cria uma nova tabela de partições do tipo **GPT**, vazia. |
| 2 | `n` | Cria a primeira partição. Pressione `Enter` para aceitar o número `1` e `Enter` para aceitar o primeiro setor. Em **Last sector**, digite `+1G`. |
| 3 | `t` | Altera o tipo da partição. Como só existe uma, ela é selecionada automaticamente. Em **Partition type**, digite `1` (**EFI System**). |
| 4 | `n` | Cria a segunda partição. Pressione `Enter` **três vezes** para aceitar o número `2`, o primeiro setor e o último setor (todo o espaço restante). |
| 5 | `p` | Mostra a tabela. Confira o resultado. |
| 6 | `w` | **Grava** as alterações no disco e sai. |

Se, nos passos 2 ou 4, o `fdisk` perguntar `Do you want to remove the signature? [Y]es/[N]o`, responda `Y`. Isso apenas remove restos do sistema anterior.

No passo 5, o resultado deve ser parecido com este (os números podem variar):

```text
Device            Start        End    Sectors  Size Type
/dev/nvme0n1p1     2048    2099199    2097152    1G EFI System
/dev/nvme0n1p2  2099200 1953523711 1951424512  931G Linux filesystem
```

(Exemplo para um disco NVMe de 1 TB. Os nomes e os tamanhos no seu computador serão diferentes.)

A segunda partição já vem com o tipo padrão **Linux filesystem**, que está correto.

Confira os nomes das partições criadas:

```bash
lsblk -o NAME,MODEL,SIZE,TYPE /dev/DISCO
```

### 8.2. Formatar as partições

Formate a partição EFI com FAT32 e a partição raiz com ext4:

```bash
mkfs.fat -F 32 /dev/PARTICAO_EFI
mkfs.ext4 /dev/PARTICAO_RAIZ
```

> [!CAUTION]
> Estes comandos apagam o conteúdo das partições informadas. Confira cada nome antes de pressionar `Enter`. Nunca use o nome do pendrive de instalação nem o de outro disco com dados.

### 8.3. Montar as partições

Monte a raiz em `/mnt` e a partição EFI em `/mnt/boot`:

```bash
mount /dev/PARTICAO_RAIZ /mnt
mount --mkdir /dev/PARTICAO_EFI /mnt/boot
```

Confira:

```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS /dev/DISCO
```

A partição EFI deve aparecer montada em `/mnt/boot` e a raiz em `/mnt`.

### 8.4. Conferir os espelhos (opcional)

Os *mirrors* são os servidores de onde os pacotes são baixados. A ISO já vem com uma lista ordenada automaticamente. Para ver as primeiras linhas:

```bash
head -n 15 /etc/pacman.d/mirrorlist
```

Se quiser priorizar servidores do Brasil, o `reflector` (já presente na ISO) pode gerar uma lista nova:

```bash
reflector --country Brazil --protocol https --latest 10 --sort rate --save /etc/pacman.d/mirrorlist
```

Se o comando falhar ou não encontrar servidores, **mantenha a lista padrão**. Essa lista será copiada para o sistema instalado.

### 8.5. Instalar o sistema base

O comando `pacstrap` instala o sistema base no disco montado em `/mnt`:

```bash
pacstrap -K /mnt base linux linux-firmware amd-ucode networkmanager nano sudo zram-generator
```

O que cada pacote faz:

| Pacote | Função |
|---|---|
| `base` | Sistema mínimo do Arch. |
| `linux` | O **kernel** (núcleo do sistema). É o kernel padrão, escolhido para este guia. |
| `linux-firmware` | Arquivos de firmware que o hardware precisa (Wi-Fi, vídeo, entre outros). |
| `amd-ucode` | Atualizações de microcódigo do processador. Este computador usa um **Ryzen (AMD)**. Em um processador Intel, use `intel-ucode`. |
| `networkmanager` | Gerencia a rede (cabo e Wi-Fi) depois da instalação. |
| `nano` | Editor de texto para o terminal. |
| `sudo` | Permite executar comandos de administrador com a senha do usuário. |
| `zram-generator` | Cria o swap em zram (seção 8.13). |

O comando baixa e instala os pacotes, e pode levar alguns minutos. A opção `-K` inicializa o chaveiro de segurança do `pacman` no novo sistema.

> [!NOTE]
> O Arch oferece também o kernel `linux-lts` (versão de suporte longo). Ele é uma alternativa, não é necessário e não é usado neste guia.

### 8.6. Gerar o fstab

O arquivo `fstab` informa ao sistema quais partições montar na inicialização:

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

Confira o resultado:

```bash
cat /mnt/etc/fstab
```

Devem aparecer **duas** entradas: a raiz (`/`, `ext4`) e a partição EFI (`/boot`, `vfat`). Execute o `genfstab` **somente uma vez**, porque repetir o comando duplica as entradas.

### 8.7. Entrar no novo sistema (chroot)

```bash
arch-chroot /mnt
```

O prompt muda (por exemplo, para `[root@archiso /]#`). A partir daqui, os comandos valem **para o sistema que está sendo instalado**, e não mais para a ISO. Os marcadores `/dev/...` continuam valendo.

### 8.8. Fuso horário e relógio

```bash
ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
hwclock --systohc
```

### 8.9. Idioma e teclado

1. Abra o arquivo de idiomas:

   ```bash
   nano /etc/locale.gen
   ```

2. Remova o `#` do início das linhas `en_US.UTF-8 UTF-8` e `pt_BR.UTF-8 UTF-8`. Salve com `Ctrl+O` e `Enter`, e saia com `Ctrl+X`.

3. Gere os idiomas e defina o idioma do sistema:

   ```bash
   locale-gen
   echo "LANG=pt_BR.UTF-8" > /etc/locale.conf
   ```

4. Torne permanente o teclado ABNT2 no terminal:

   ```bash
   echo "KEYMAP=br-abnt2" > /etc/vconsole.conf
   ```

Se o seu teclado tiver outro layout, troque `br-abnt2` pelo correspondente.

### 8.10. Nome do computador

Escolha um nome sem espaços nem acentos:

```bash
echo "NOME_DO_COMPUTADOR" > /etc/hostname
```

### 8.11. Senhas, usuário e sudo

1. Defina a senha do **root** (administrador):

   ```bash
   passwd
   ```

2. Crie o seu usuário, trocando `SEU_USUARIO` por um nome em letras minúsculas, sem espaços:

   ```bash
   useradd -m -G wheel -s /bin/bash SEU_USUARIO
   passwd SEU_USUARIO
   ```

   A opção `-m` cria a pasta pessoal e `-G wheel` coloca o usuário no grupo que pode usar o `sudo`.

3. Autorize o grupo `wheel` a usar o `sudo`:

   ```bash
   EDITOR=nano visudo
   ```

   Procure a linha `# %wheel ALL=(ALL:ALL) ALL` e remova o `#` do início. Salve e saia.

Escolha senhas fortes e evite acentos, porque o teclado do terminal pode estar em outro layout antes de o sistema carregar por completo.

### 8.12. Habilitar serviços

```bash
systemctl enable NetworkManager
systemctl enable systemd-timesyncd
systemctl enable fstrim.timer
```

| Serviço | Para que serve |
|---|---|
| `NetworkManager` | Liga a rede automaticamente na inicialização. |
| `systemd-timesyncd` | Mantém o relógio sincronizado pela internet. |
| `fstrim.timer` | Faz a manutenção periódica do SSD (comando TRIM). |

### 8.13. Configurar o zram

Crie o arquivo de configuração:

```bash
nano /etc/systemd/zram-generator.conf
```

Com este conteúdo:

```ini
[zram0]
zram-size = min(ram / 2, 4096)
compression-algorithm = zstd
```

Isso cria um swap em zram com metade da RAM (limitado a 4 GiB), comprimido com `zstd`. O serviço é criado automaticamente na inicialização. A conferência está na seção 10.

### 8.14. Instalar o bootloader

Instale **apenas um** dos dois, conforme a escolha feita na [seção 7](#7-escolher-o-bootloader). Continue dentro do `chroot`.

#### Opção 1 — GRUB

```bash
pacman -S grub efibootmgr
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

Ao final do `grub-install`, deve aparecer `Installation finished. No error reported.` O `grub-mkconfig` deve listar a imagem do kernel, o microcódigo e o `initramfs`, com linhas parecidas com `Found linux image: /boot/vmlinuz-linux` e `Found initrd image: /boot/amd-ucode.img /boot/initramfs-linux.img`.

#### Opção 2 — systemd-boot

1. Instale o systemd-boot na partição EFI:

   ```bash
   bootctl install
   ```

2. Crie o arquivo de configuração do menu:

   ```bash
   nano /boot/loader/loader.conf
   ```

   Com este conteúdo (substituindo o que já existir):

   ```text
   default arch.conf
   timeout 3
   editor no
   ```

3. Crie a entrada do Arch:

   ```bash
   nano /boot/loader/entries/arch.conf
   ```

   Com este conteúdo:

   ```text
   title   Arch Linux
   linux   /vmlinuz-linux
   initrd  /amd-ucode.img
   initrd  /initramfs-linux.img
   ```

4. Acrescente a linha que aponta para a partição raiz, usando o identificador (UUID) dela, sem digitá-lo à mão:

   ```bash
   echo "options root=UUID=$(blkid -s UUID -o value /dev/PARTICAO_RAIZ) rw" >> /boot/loader/entries/arch.conf
   ```

5. Confira o arquivo:

   ```bash
   cat /boot/loader/entries/arch.conf
   ```

   A última linha deve ser parecida com `options root=UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx rw`, com um UUID de verdade.

6. Mantenha o bootloader atualizado junto com o sistema:

   ```bash
   systemctl enable systemd-boot-update.service
   ```

Em um processador Intel, troque `/amd-ucode.img` por `/intel-ucode.img`.

### 8.15. Finalizar e reiniciar

1. Saia do `chroot`:

   ```bash
   exit
   ```

2. Desmonte as partições:

   ```bash
   umount -R /mnt
   ```

3. Reinicie:

   ```bash
   reboot
   ```

4. Retire o pendrive quando a tela apagar e o computador reiniciar.

A seguir, vá para a [seção 10](#10-primeiro-boot).

## 9. Caminho B — `archinstall`

> [!NOTE]
> **Prefere o guia manual?** Volte para a [seção 8](#8-caminho-a--instalação-manual).

O `archinstall` é o instalador guiado que já vem na ISO do Arch. Ele apresenta um menu em que você configura cada item e, no final, executa a instalação. A ArchWiki o trata como uma **ferramenta auxiliar**, com padrões próprios, e o procedimento oficialmente suportado continua sendo o manual. Este guia foi conferido com a **versão 4.5** do `archinstall`: se os menus da sua ISO forem diferentes, siga o que aparecer na tela.

Antes de começar, confirme tudo da seção 6: teclado ajustado, UEFI confirmado, **internet funcionando** e disco de destino identificado.

### 9.1. Abrir o instalador

```bash
archinstall
```

O menu é navegado com as **setas** e o `Enter` (use `Esc` para voltar). Cada item do menu abre uma tela de configuração. Você pode configurar na ordem que quiser e só no final iniciar a instalação.

### 9.2. Configurar cada item do menu

| Item do menu | O que escolher |
|---|---|
| **Archinstall language** | O idioma do instalador. Pode manter **English**, porque os nomes deste guia estão em inglês. |
| **Locales** | Em teclado, **`br-abnt2`** (ou o layout do seu teclado). Em idioma do sistema, **`pt_BR`**, com codificação **UTF-8**. |
| **Mirrors and repositories** | Região **Brazil**. Nas opções de repositórios extras, habilite o **`multilib`** somente se for usar a Steam (seção 11.7). **Nunca habilite** os repositórios de *testing*. |
| **Disk configuration** | Veja a seção 9.3 logo abaixo. |
| **Swap** | Deixe a opção de **swap em zram** ativada. Mantenha o algoritmo de compressão padrão (`zstd`). |
| **Bootloader** | **Grub** ou **Systemd-boot**, conforme a escolha da [seção 7](#7-escolher-o-bootloader). Mantenha as demais opções (UKI, instalação removível) nos valores padrão. |
| **Kernels** | **`linux`** (o padrão). |
| **Additional firmware** | Mantenha o padrão. |
| **Hostname** | O nome do computador, sem espaços nem acentos. |
| **Authentication** | Defina a senha do **root** e crie o **seu usuário**. Ao criar o usuário, marque que ele **é administrador (sudo)**. |
| **Profile** | Veja a seção 9.4 logo abaixo. |
| **Applications** | **Audio: PipeWire.** Bluetooth, impressão e firewall são opcionais. |
| **Network configuration** | **Use NetworkManager.** É a opção necessária para configurar a rede pela interface gráfica no KDE Plasma e no GNOME. |
| **Pacman** | Opcional. Pode manter o padrão. |
| **Additional packages** | Opcional. Para usar o AUR depois, acrescente `git base-devel`. Se habilitou o `multilib` e vai usar a Steam, acrescente `steam` (veja a seção 11.7). |
| **Timezone** | **America/Sao_Paulo**. |
| **Automatic time sync (NTP)** | **Ativado**. |

### 9.3. Configurar o disco

> [!CAUTION]
> Esta etapa define o que será apagado. Identifique o disco pelo **modelo e pelo tamanho** (veja a seção 6.5). **Nunca marque o pendrive de instalação nem outros discos com dados.**

1. Abra **Disk configuration** e escolha **Use a best-effort default partition layout**.
2. Marque **somente** o disco de destino.
3. Quando pedir o sistema de arquivos principal, escolha **ext4**. A lista pode mostrar o **BTRFS** primeiro: não aceite o item que vier destacado sem conferir.
4. Se perguntar *"Would you like to create a separate partition for /home?"*, responda **No**.
5. Não ative a criptografia de disco (*Disk encryption*).

O resultado é o layout descrito na seção 1.1: uma partição EFI de **1 GiB**, em FAT32 e montada em `/boot`, e uma partição raiz **ext4** com o restante do disco.

### 9.4. Escolher o perfil: ambiente gráfico e driver NVIDIA

1. Abra **Profile** e escolha o tipo **Desktop**.
2. Selecione o ambiente gráfico (veja a comparação na [seção 1.4](#14-kde-plasma-ou-gnome)):
   - **KDE Plasma**, usando a variante recomendada, `plasma-meta`.
   - **GNOME**.
3. Quando pedir o **driver gráfico**, escolha **Nvidia (open kernel module for newer GPUs, Turing+)**. A RTX 4070 é uma GPU da geração Ada Lovelace e é compatível. **Não escolha** o driver `nouveau` (*open-source*).

O perfil já instala o gerenciador de login correspondente: o **Plasma Login Manager** no KDE Plasma e o **GDM** no GNOME.

### 9.5. Instalar

1. Revise o resumo da configuração. Confira especialmente o **disco**, o **sistema de arquivos** e o **bootloader**.
2. Se quiser reaproveitar a configuração, use **Save configuration** (opcional).
3. Selecione **Install** e confirme.
4. Aguarde o fim. O instalador baixa os pacotes pela internet e pode levar vários minutos.
5. Quando aparecer a mensagem de que a instalação terminou sem erros, saia do instalador. Se ele perguntar se você quer entrar no sistema recém-instalado (*chroot*), responda **não**.
6. Reinicie:

   ```bash
   reboot
   ```

7. Retire o pendrive quando a tela apagar e o computador reiniciar.

> [!NOTE]
> Se você usa Wi-Fi, pode ser necessário reconectar à rede depois do primeiro boot, pelo ícone de rede da interface gráfica ou pelo `nmtui` (seção 11.6).

A seguir, vá para a [seção 10](#10-primeiro-boot).

## 10. Primeiro boot

Depois de reiniciar:

1. Mantenha o **Secure Boot desativado** na BIOS (veja o aviso da seção 5).
2. Confira na BIOS que a entrada do disco onde o Arch foi instalado (**GRUB**, **Linux Boot Manager** ou o nome do disco) está **antes** do pendrive na ordem de inicialização. Se o computador voltar a iniciar pelo pendrive, retire-o.
3. O menu do bootloader aparece por alguns segundos. Deixe a opção **Arch Linux** selecionada e pressione `Enter`, ou aguarde.

O que você verá em seguida depende do caminho escolhido:

- **Instalação manual:** o sistema ainda **não tem interface gráfica**. Aparece uma tela de texto com `NOME_DO_COMPUTADOR login:`. Digite o nome do seu usuário e a senha (a senha não aparece enquanto é digitada). Siga as seções 10.1 a 10.3 e depois a seção 11.
- **`archinstall` com perfil Desktop:** a tela gráfica de login aparece direto. Entre com o usuário e a senha e abra o terminal (no KDE Plasma, o **Konsole**; no GNOME, o **Console**). Siga as seções 10.1 a 10.3, se quiser conferir, e depois a seção 11.

### 10.1. Conferir a internet

```bash
ping -c 3 archlinux.org
```

Se estiver usando **Wi-Fi** e não tiver conexão, veja a [seção 11.6](#116-rede-e-wi-fi).

### 10.2. Conferir o swap em zram

```bash
swapon --show
```

Deve aparecer um dispositivo `/dev/zram0`. Se não aparecer, verifique o arquivo `/etc/systemd/zram-generator.conf` (seção 8.13) e execute:

```bash
sudo systemctl daemon-reload
sudo systemctl start systemd-zram-setup@zram0.service
```

### 10.3. Conferir o relógio

```bash
timedatectl
```

Confirme que o fuso horário é `America/Sao_Paulo` e que aparece `System clock synchronized: yes`.

## 11. Configuração pós-instalação

> [!NOTE]
> **Quem usou o `archinstall` com perfil Desktop** já tem driver NVIDIA, ambiente gráfico e áudio instalados. Para essas etapas (11.2, 11.3, 11.4 e 11.5), faça apenas o bloco **Verificação**, no fim de cada uma. As seções 11.6, 11.7 e 11.8 valem para os dois caminhos.

### 11.1. Atualizar o sistema

```bash
sudo pacman -Syu
```

Esse comando atualiza **todo** o sistema. Confirme com `Y` quando solicitado. Faça isso antes de instalar qualquer outra coisa.

### 11.2. Driver da NVIDIA

**Instalação manual:** a ArchWiki indica o pacote **`nvidia-open`** para GPUs a partir da geração Turing, o que inclui a RTX 4070 (Ada Lovelace). Ele vem dos **repositórios oficiais**, e o `pacman` o atualiza junto com o kernel.

```bash
sudo pacman -S nvidia-open nvidia-utils nvidia-settings
```

Reinicie o computador. O pacote `nvidia-utils` desativa automaticamente o driver livre `nouveau` na inicialização seguinte.

> [!WARNING]
> **Não instale o driver baixado do site da NVIDIA** (o arquivo `.run`). A ArchWiki avisa que ele não é atualizado junto com o sistema e pode quebrar a cada atualização do kernel.

> [!NOTE]
> O pacote `nvidia-open` é construído para o kernel `linux`. Se você usar outro kernel, o pacote muda: `nvidia-open-lts` para o `linux-lts`, ou `nvidia-open-dkms` (que exige os *headers* do kernel) para os demais.

**Verificação (ambos os caminhos):**

```bash
nvidia-smi
```

Deve listar a **GeForce RTX 4070** e a versão do driver. Confira também o modo de vídeo (KMS), que o Wayland exige:

```bash
cat /sys/module/nvidia_drm/parameters/modeset
```

O resultado esperado é `Y`.

Se a tela ficar preta depois de instalar o driver, pressione `Ctrl+Alt+F3` para abrir um terminal e consulte a página [NVIDIA/Troubleshooting](https://wiki.archlinux.org/title/NVIDIA/Troubleshooting) da ArchWiki.

### 11.3. KDE Plasma

Instale esta seção **ou** a 11.4. Veja a comparação na [seção 1.4](#14-kde-plasma-ou-gnome).

**Instalação manual:**

```bash
sudo pacman -S plasma-meta plasma-login-manager konsole dolphin
sudo systemctl enable plasmalogin.service
```

| Pacote | Função |
|---|---|
| `plasma-meta` | Seleção recomendada de pacotes do KDE Plasma. |
| `plasma-login-manager` | Tela de login do KDE Plasma. |
| `konsole` | Terminal. |
| `dolphin` | Gerenciador de arquivos. |

O **SDDM** continua sendo uma alternativa de tela de login, se você preferir: instale `sddm` e habilite `sddm.service` no lugar dos dois itens do login manager acima. Mantenha **apenas um** ativo.

Reinicie o computador. Na tela de login, você pode escolher a **sessão** no canto da tela. A sessão **Wayland** é a padrão.

**Verificação (ambos os caminhos):** depois de entrar, abra o terminal e execute:

```bash
echo $XDG_SESSION_TYPE
```

O resultado esperado é `wayland`.

### 11.4. GNOME

Instale esta seção **ou** a 11.3.

**Instalação manual:**

```bash
sudo pacman -S gnome gnome-tweaks
sudo systemctl enable gdm.service
```

O `gnome` é um **grupo** de pacotes. Quando o `pacman` perguntar quais instalar (`Enter a selection (default=all)`), pressione `Enter` para instalar todos. O `gnome-tweaks` é a ferramenta de ajustes extras do GNOME.

Reinicie o computador. Na tela de login do GDM, clique no ícone de engrenagem, ao lado do botão de entrar, para escolher a sessão. A sessão **GNOME** (Wayland) é a padrão.

**Verificação (ambos os caminhos):**

```bash
echo $XDG_SESSION_TYPE
```

O resultado esperado é `wayland`.

### 11.5. Áudio

O Arch usa o **PipeWire** como servidor de áudio. **Instalação manual:**

```bash
sudo pacman -S pipewire pipewire-pulse pipewire-alsa wireplumber
```

Se o `pacman` avisar que o `pulseaudio` está em conflito e perguntar se deve substituí-lo, responda `Y`. Os serviços de áudio do PipeWire são ativados automaticamente no login. Saia da sessão e entre de novo, ou reinicie.

**Verificação (ambos os caminhos):**

```bash
pactl info | grep "Server Name"
```

O resultado deve conter **PipeWire**, por exemplo `PulseAudio (on PipeWire 1.x.x)`. Teste o som pelas configurações do sistema.

### 11.6. Rede e Wi-Fi

Com o **NetworkManager** (instalado nos dois caminhos), o cabo funciona sozinho. Para o **Wi-Fi**:

- **Na interface gráfica** (KDE Plasma ou GNOME): clique no ícone de rede na barra, escolha a rede e digite a senha.
- **No terminal**, em modo interativo:

  ```bash
  nmtui
  ```

  Escolha **Activate a connection**, selecione a rede Wi-Fi e digite a senha.

- **No terminal**, por comando:

  ```bash
  nmcli device wifi list
  nmcli device wifi connect "NOME_DA_REDE" --ask
  ```

Se o Wi-Fi não aparecer, confira se ele não está bloqueado com `rfkill list`.

### 11.7. Steam e programas de 32 bits (opcional)

> [!NOTE]
> **Esta seção é opcional e serve para programas de 32 bits**, como a **Steam** e muitos jogos dela. O repositório **`multilib`** contém as bibliotecas de 32 bits que esses programas precisam. Se você não pretende usar a Steam nem outros programas de 32 bits, **pode pular esta seção sem prejuízo**.

1. Habilite o repositório `multilib`. Abra o arquivo de configuração do `pacman`:

   ```bash
   sudo nano /etc/pacman.conf
   ```

   Procure estas duas linhas e **remova o `#`** do início de **ambas**:

   ```ini
   [multilib]
   Include = /etc/pacman.d/mirrorlist
   ```

   Salve e saia.

2. Atualize a lista de pacotes e o sistema:

   ```bash
   sudo pacman -Syu
   ```

3. Instale a Steam junto com a biblioteca de vídeo de 32 bits da NVIDIA:

   ```bash
   sudo pacman -S lib32-nvidia-utils steam
   ```

   Se o `pacman` perguntar qual provedor usar para `lib32-vulkan-driver`, escolha `lib32-nvidia-utils`.

4. Abra a Steam pelo menu de aplicativos. Na primeira execução, ela se atualiza sozinha. Para jogos de Windows, habilite o Proton em **Steam → Configurações → Compatibilidade → Ativar o Steam Play para todos os outros títulos**.

**Quem usou o `archinstall`** e habilitou o `multilib` no menu de repositórios pode pular os passos 1 e 2.

### 11.8. AUR (opcional)

Veja o que é o AUR na [seção 1.5](#15-aur). Resumindo: são pacotes da **comunidade**, **fora dos repositórios oficiais**, que o `pacman` não instala diretamente. Você baixa uma "receita" (o `PKGBUILD`), e o computador compila o programa. Use somente se precisar de algo que não existe nos repositórios oficiais.

> [!WARNING]
> Os pacotes do AUR **não passam por revisão oficial de segurança**. Qualquer usuário pode publicar uma receita. **Leia o `PKGBUILD` antes de compilar** e instale apenas pacotes de que você reconhece a origem e a popularidade. Nunca execute o `makepkg` como root.

1. Instale as ferramentas de compilação (se você não as incluiu no `archinstall`):

   ```bash
   sudo pacman -S --needed base-devel git
   ```

2. Baixe, **revise** e instale o pacote, trocando `NOME_DO_PACOTE` pelo nome encontrado em [aur.archlinux.org](https://aur.archlinux.org/):

   ```bash
   git clone https://aur.archlinux.org/NOME_DO_PACOTE.git
   cd NOME_DO_PACOTE
   less PKGBUILD
   makepkg -si
   ```

   O `less PKGBUILD` abre a receita para leitura (saia com `q`). O `makepkg -si` compila o pacote, resolve as dependências e instala.

Existem também programas auxiliares do AUR (como `yay` e `paru`) que automatizam esses passos. Eles são opcionais e, por serem também pacotes do AUR, são instalados do mesmo jeito. Os pacotes do AUR **não** são atualizados pelo `pacman -Syu`: é preciso atualizá-los separadamente.

## 12. Manutenção

O Arch é *rolling release*: não existem versões numeradas e o sistema se atualiza de forma contínua. A manutenção fica por sua conta, e segue algumas regras:

- **Atualize o sistema inteiro**, com frequência (por exemplo, uma vez por semana):

  ```bash
  sudo pacman -Syu
  ```

- **Nunca faça uma atualização parcial.** Não execute `pacman -Sy` sozinho nem instale pacotes depois de atualizar apenas a lista de pacotes: isso é uma configuração **não suportada** e pode quebrar o sistema. Use sempre `-Syu`.
- **Leia as [notícias do Arch Linux](https://archlinux.org/news/) antes de atualizar**, principalmente se ficou muito tempo sem atualizar. Algumas atualizações exigem uma ação manual e isso é anunciado ali.
- **Reinicie depois de atualizar** o kernel ou o driver da NVIDIA, para que a nova versão passe a valer.
- **Arquivos `.pacnew`:** quando uma atualização traz um arquivo de configuração novo, o `pacman` avisa e cria um arquivo `.pacnew` ao lado do antigo. Instale o `pacman-contrib` (`sudo pacman -S pacman-contrib`) e use o comando `pacdiff` para comparar e mesclar.
- **Cache de pacotes:** o `pacman` guarda os pacotes baixados e o espaço cresce com o tempo. Com o `pacman-contrib` instalado, `sudo paccache -r` remove as versões antigas e mantém as três mais recentes. Essas versões guardadas também permitem **voltar um pacote** (seção 13).
- **Pacotes do AUR** precisam ser atualizados à parte (veja a seção 11.8).

Guarde um registro da instalação: o bootloader escolhido, o ambiente gráfico, o kernel e as alterações feitas em arquivos de configuração.

## 13. Recuperação

Se o sistema deixar de iniciar depois de uma atualização, a mídia de instalação permite entrar no sistema instalado e consertá-lo. Mantenha o pendrive de instalação guardado.

1. Inicie pelo pendrive, como na seção 5. Com o **Secure Boot ainda desativado**.
2. Ajuste o teclado (`loadkeys br-abnt2`) e confira a internet (seção 6).
3. Identifique as partições com `lsblk -o NAME,MODEL,SIZE,TYPE,MOUNTPOINTS`.
4. Monte o sistema instalado, trocando os marcadores pelos nomes reais:

   ```bash
   mount /dev/PARTICAO_RAIZ /mnt
   mount /dev/PARTICAO_EFI /mnt/boot
   ```

5. Entre nele:

   ```bash
   arch-chroot /mnt
   ```

6. Aplique a correção necessária. Exemplos comuns:

   | Situação | Comando |
   |---|---|
   | Atualização interrompida pela metade | `pacman -Syu` |
   | Recriar a imagem de inicialização (`initramfs`) | `mkinitcpio -P` |
   | Atualizar o menu do **GRUB** | `grub-mkconfig -o /boot/grub/grub.cfg` |
   | Reinstalar o **GRUB** (se o bootloader sumiu) | O mesmo `grub-install` da seção 8.14, seguido do `grub-mkconfig` |
   | Reinstalar o **systemd-boot** | `bootctl install` |
   | Reinstalar o driver da NVIDIA | `pacman -S nvidia-open` |
   | Esqueceu a senha de um usuário | `passwd SEU_USUARIO` |

7. Para **voltar um pacote** à versão anterior, procure o arquivo no cache e instale-o:

   ```bash
   ls /var/cache/pacman/pkg | grep NOME_DO_PACOTE
   pacman -U /var/cache/pacman/pkg/NOME_DO_ARQUIVO.pkg.tar.zst
   ```

8. Saia, desmonte e reinicie:

   ```bash
   exit
   umount -R /mnt
   reboot
   ```

> [!NOTE]
> Como rede de segurança extra e **avançada**, é possível instalar também o kernel `linux-lts` (com o `nvidia-open-lts`) e escolhê-lo no menu do bootloader se o kernel padrão falhar. Isso não é necessário e não faz parte deste guia.

## 14. Conferência final

Antes de considerar a instalação concluída, confira:

- O computador inicia direto no Arch, sem depender do pendrive.
- O **Secure Boot** continua desativado na BIOS.
- O bootloader escolhido aparece e inicia o sistema.
- A interface gráfica abre (KDE Plasma ou GNOME) na sessão Wayland.
- O idioma, o teclado, o fuso horário e o relógio estão corretos.
- A internet funciona, por cabo e, se for o caso, por Wi-Fi.
- O som funciona (`pactl info` mostra PipeWire).
- O `nvidia-smi` lista a RTX 4070 e o `modeset` retorna `Y`.
- O `swapon --show` lista o `/dev/zram0`.
- O sistema foi atualizado com `sudo pacman -Syu`.
- Se usa Steam, a Steam abre e reconhece a placa de vídeo.
- Existe backup dos arquivos pessoais fora do disco do sistema.
- O pendrive de instalação está guardado para uma eventual recuperação.

Registre o bootloader, o ambiente gráfico, o kernel e a data da instalação para facilitar a manutenção.

## Fontes e documentação

- [Downloads do Arch Linux](https://archlinux.org/download/)
- [ArchWiki — Installation guide](https://wiki.archlinux.org/title/Installation_guide)
- [ArchWiki — Archinstall](https://wiki.archlinux.org/title/Archinstall) e [repositório do archinstall](https://github.com/archlinux/archinstall)
- [ArchWiki — USB flash installation medium](https://wiki.archlinux.org/title/USB_flash_installation_medium)
- [ArchWiki — Partitioning](https://wiki.archlinux.org/title/Partitioning) e [File systems](https://wiki.archlinux.org/title/File_systems)
- [ArchWiki — Zram](https://wiki.archlinux.org/title/Zram) e [Swap](https://wiki.archlinux.org/title/Swap)
- [ArchWiki — GRUB](https://wiki.archlinux.org/title/GRUB)
- [ArchWiki — systemd-boot](https://wiki.archlinux.org/title/Systemd-boot)
- [ArchWiki — Secure Boot](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot)
- [ArchWiki — Iwd (Wi-Fi)](https://wiki.archlinux.org/title/Iwd)
- [ArchWiki — NVIDIA](https://wiki.archlinux.org/title/NVIDIA)
- [ArchWiki — KDE](https://wiki.archlinux.org/title/KDE)
- [ArchWiki — GNOME](https://wiki.archlinux.org/title/GNOME)
- [ArchWiki — PipeWire](https://wiki.archlinux.org/title/PipeWire)
- [ArchWiki — Official repositories (multilib)](https://wiki.archlinux.org/title/Official_repositories) e [Steam](https://wiki.archlinux.org/title/Steam)
- [ArchWiki — Arch User Repository](https://wiki.archlinux.org/title/Arch_User_Repository)
- [ArchWiki — Pacman](https://wiki.archlinux.org/title/Pacman) e [System maintenance](https://wiki.archlinux.org/title/System_maintenance)
- [ArchWiki — Chroot](https://wiki.archlinux.org/title/Chroot)
- [ArchWiki — Dual boot](https://wiki.archlinux.org/title/Dual_boot)
- [Notícias do Arch Linux](https://archlinux.org/news/)
- [Rufus](https://rufus.ie/) e [Gpg4win](https://www.gpg4win.org/)
