# Arch Linux — instalação

**Objetivo:** instalar o Arch Linux como único sistema operacional no disco selecionado, preparando o pendrive a partir do Windows. Este guia apresenta dois caminhos: instalação guiada com **archinstall** ou instalação **manual** pelo terminal.

> [!CAUTION]
> Este manual descreve uma instalação limpa. O particionamento e a formatação apagam os dados do disco selecionado. Se o Windows ou arquivos pessoais ainda estiverem nesse disco, eles serão removidos. Faça e confira o backup antes de começar. Para reduzir o risco de erro, desconecte temporariamente outros discos que não serão utilizados, especialmente unidades que precisam ser preservadas.
>
> Não prossiga se houver qualquer dúvida sobre o disco de destino. Nunca escolha um dispositivo somente pela posição em uma lista: confirme modelo, capacidade e identificação.

## 1. Características e escolha do método

Arch Linux é uma distribuição *rolling release*: recebe atualizações contínuas, sem depender de grandes versões periódicas. A instalação oferece bastante controle, mas exige atenção na configuração e na manutenção.

Há dois caminhos neste manual:

| Método | Como funciona | Quando escolher |
|---|---|---|
| **archinstall** | Instalador guiado em terminal. Apresenta menus para configurar disco, sistema, usuários, bootloader e ambiente gráfico. | Para realizar a instalação com orientação e menos comandos manuais. É a opção recomendada para a primeira instalação. |
| **Manual** | Segue a Installation Guide da ArchWiki, com comandos para particionar, formatar, instalar e configurar o sistema. | Para quem deseja controlar cada etapa e entende o efeito dos comandos utilizados. |

Os dois métodos são válidos e chegam a uma instalação do Arch Linux. A diferença está na forma de configurar o sistema.

**Como navegar pelo guia:**
- Quem escolher **archinstall** deve seguir o passo **8.1** e, depois de concluir o instalador, pular diretamente para o passo **9 — Primeiro reinício**.
- Quem escolher a **instalação manual** deve seguir o passo **8.2** completo e, depois, continuar no passo **9**.
- Os passos anteriores à escolha do método e os passos posteriores ao primeiro reinício são comuns aos dois caminhos.

A instalação básica do Arch não inclui necessariamente um ambiente gráfico. Para utilizar o computador como desktop, escolha um ambiente durante o archinstall ou instale um no caminho manual.

## 2. Preparação

Antes de baixar a ISO:

- Fazer backup dos dados importantes e verificar se os arquivos podem ser abertos a partir do backup.
- Confirmar que o computador utiliza arquitetura x86_64.
- Separar um pendrive de pelo menos 2 GB. Um dispositivo de 4 GB ou mais é preferível.
- Ter uma conexão com a internet disponível durante a instalação.
- Identificar o disco que receberá o Arch Linux e confirmar sua capacidade e modelo.
- Consultar o manual da placa-mãe para saber como acessar a UEFI e o menu de inicialização.

### 2.1. Secure Boot e modo UEFI

A imagem oficial de instalação do Arch Linux **não oferece suporte ao Secure Boot**. Para inicializar pelo pendrive oficial, será necessário desativar temporariamente o Secure Boot nas configurações da UEFI.

1. Reinicie o computador e entre na configuração da UEFI.
2. Localize a opção **Secure Boot** e desative-a.
3. Mantenha o modo de inicialização **UEFI** habilitado. Não altere para Legacy/CSM.
4. Salve as alterações e desligue ou reinicie o computador.

Não desative TPM, não altere o modo SATA/AHCI e não modifique outras opções sem necessidade.

**Importante:** deixe o Secure Boot desativado após a instalação. Não o reative simplesmente porque o sistema iniciou. Para utilizá-lo com Arch Linux, é necessário configurar uma cadeia de inicialização assinada e cadastrar as chaves necessárias. Esse procedimento é avançado e está fora do fluxo básico deste manual. Consulte a documentação oficial antes de qualquer alteração.

## 3. Baixar a imagem ISO

A ISO contém o ambiente temporário utilizado para iniciar o computador e instalar o Arch Linux.

1. Acesse a [página oficial de downloads do Arch Linux](https://archlinux.org/download/).
2. Na seção de imagens ISO, baixe a versão mais recente para arquitetura x86_64.
3. Baixe também a assinatura PGP correspondente ao arquivo ISO, normalmente identificada pela extensão .sig.
4. Se desejar, baixe o arquivo de somas SHA256 disponibilizado na mesma página.
5. Salve os arquivos em uma pasta de fácil acesso, como Downloads.

O nome do arquivo contém a data da imagem e terá um formato semelhante a:

~~~text
archlinux-YYYY.MM.DD-x86_64.iso
archlinux-YYYY.MM.DD-x86_64.iso.sig
~~~

Não utilize imagens hospedadas em sites desconhecidos. Prefira sempre a página oficial ou um espelho listado pelo próprio projeto.

## 4. Verificar a integridade e autenticidade da ISO

A verificação ajuda a confirmar que a ISO não foi corrompida durante o download e que a assinatura corresponde à chave de publicação do Arch Linux.

### 4.1. Conferir o SHA256 pelo Windows

1. Abra o PowerShell ou Terminal.
2. Execute o comando abaixo, substituindo o caminho pelo local real do arquivo ISO:

~~~powershell
Get-FileHash "C:\Users\SEU_USUARIO\Downloads\archlinux-YYYY.MM.DD-x86_64.iso" -Algorithm SHA256
~~~

3. A ferramenta exibirá o valor SHA256 do arquivo.
4. Compare o resultado com o SHA256 publicado na página oficial de downloads para aquela mesma ISO.

Os valores precisam ser idênticos. Se forem diferentes, não utilize o arquivo: baixe a ISO novamente e repita a verificação.

### 4.2. Conferir a assinatura PGP no Windows

Para verificar a assinatura pelo Windows, utilize o GnuPG:

1. Instale o [Gpg4win](https://www.gpg4win.org/), que inclui o GnuPG.
2. Abra o PowerShell ou Terminal na pasta onde estão a ISO e o arquivo .sig.
3. Consulte a página oficial de downloads do Arch Linux e confira qual chave está indicada como responsável por assinar a ISO mais recente.
4. Obtenha a chave pública pelo mecanismo indicado na própria página oficial. Para a chave de publicação identificada atualmente pelo projeto como pierre@archlinux.org, o comando documentado é:

~~~powershell
gpg --auto-key-locate clear,wkd -v --locate-external-key pierre@archlinux.org
~~~

5. Confira a identidade e a impressão digital (*fingerprint*) da chave obtida com as informações da página oficial. Não confie somente em um nome ou identificador curto.
6. Verifique a assinatura, substituindo os nomes pelos arquivos baixados:

~~~powershell
gpg --verify archlinux-YYYY.MM.DD-x86_64.iso.sig archlinux-YYYY.MM.DD-x86_64.iso
~~~

A saída deve indicar uma assinatura válida (*Good signature*) e a chave precisa corresponder à chave de assinatura publicada pelo Arch Linux. Um aviso de que a chave ainda não é considerada confiável pelo seu conjunto pessoal de chaves não substitui a conferência da impressão digital.

Se a assinatura for inválida, a chave não corresponder ou o hash for diferente, **não utilize a ISO**.

A página oficial de downloads contém os arquivos e as instruções atualizadas de verificação. Consulte-a novamente no dia da instalação, pois as imagens e as chaves podem mudar.

## 5. Criar o pendrive inicializável pelo Windows

O [Rufus](https://rufus.ie/) pode ser utilizado para gravar a imagem ISO do Arch Linux em um pendrive.

**Antes de começar:**
- Conecte o pendrive ao computador.
- Copie para outro local qualquer arquivo que ainda precise dele.
- Tenha em mãos a ISO já verificada.
- Feche programas que estejam acessando o pendrive.

> [!CAUTION]
> A gravação apaga todo o conteúdo do dispositivo selecionado. Confira o nome e a capacidade do pendrive antes de iniciar. Não selecione um HD ou SSD por engano.

### 5.1. Baixar e abrir o Rufus

1. Acesse o [site oficial do Rufus](https://rufus.ie/).
2. Baixe a versão mais recente para Windows.
3. Abra o Rufus. A versão portátil pode ser executada sem instalação.

### 5.2. Selecionar a ISO e gravar

1. Em **Dispositivo**, selecione o pendrive correto.
2. Em **Seleção de boot**, clique em **SELECIONAR**.
3. Escolha o arquivo ISO do Arch Linux.
4. Confira novamente o dispositivo selecionado.
5. Clique em **INICIAR**.
6. Se o Rufus perguntar qual modo de gravação utilizar, mantenha inicialmente o modo padrão de imagem ISO.
7. Aguarde a conclusão da gravação e feche o Rufus.

Se o pendrive não inicializar corretamente, repita a gravação e, quando a janela de seleção aparecer, escolha **Modo Imagem DD**. A ArchWiki documenta esse modo como alternativa para problemas de inicialização com o modo ISO padrão.

O Windows pode exibir uma mensagem dizendo que precisa formatar o pendrive ou que não consegue ler uma partição. Cancele a mensagem e **não formate o dispositivo**.

## 6. Iniciar o computador pelo pendrive

1. Mantenha o pendrive conectado.
2. Reinicie o computador.
3. Durante a inicialização, pressione a tecla que abre o menu de inicialização (*Boot Menu*).
4. Selecione a entrada do pendrive identificada como UEFI.
5. Aguarde o carregamento do ambiente de instalação do Arch Linux.

A tecla do Boot Menu varia conforme o fabricante. F12, F11, F10, F8 e Esc são exemplos comuns. Consulte o manual da placa-mãe caso não saiba qual utilizar.

Se o computador iniciar o Windows ou outro sistema instalado, reinicie e selecione novamente o pendrive pelo Boot Menu.

## 7. Preparar o ambiente live

O ambiente live é um sistema temporário carregado pelo pendrive. As configurações feitas nele não representam ainda a instalação definitiva.

Antes de iniciar qualquer um dos métodos de instalação, faça as verificações a seguir.

### 7.1. Confirmar a inicialização em UEFI

No terminal do ambiente live, execute:

~~~bash
cat /sys/firmware/efi/fw_platform_size
~~~

O resultado esperado é **64**. Se o arquivo ou diretório não existir, o computador provavelmente iniciou em modo Legacy/CSM. Reinicie e selecione a entrada UEFI do pendrive.

### 7.2. Configurar o teclado

Para utilizar o layout brasileiro ABNT2 durante a instalação, execute:

~~~bash
loadkeys br-abnt2
~~~

Se o teclado físico utilizar outro layout, consulte os mapas disponíveis e escolha o correspondente. O layout utilizado no ambiente live não garante automaticamente que o sistema instalado ficará com a mesma configuração.

### 7.3. Conferir e sincronizar o relógio

O ambiente live utiliza sincronização de horário pela rede. Confira o estado:

~~~bash
timedatectl status
~~~

Se a sincronização não estiver ativa, execute:

~~~bash
timedatectl set-ntp true
~~~

### 7.4. Conectar à internet

A conexão é necessária para baixar os pacotes durante a instalação.

**Por cabo de rede:** conecte o cabo Ethernet ao computador. A configuração por DHCP normalmente é automática no ambiente live.

**Por Wi-Fi:**

1. Abra o utilitário interativo:

~~~bash
iwctl
~~~

2. Liste os dispositivos de rede:

~~~text
device list
~~~

3. Identifique o nome da interface sem fio, que pode ser algo como wlan0 ou wlan1.
4. Substitua NOME_DA_INTERFACE pelo nome apresentado e procure as redes disponíveis:

~~~text
station NOME_DA_INTERFACE scan
station NOME_DA_INTERFACE get-networks
~~~

5. Conecte-se à sua rede, substituindo NOME_DA_REDE pelo nome correto:

~~~text
station NOME_DA_INTERFACE connect "NOME_DA_REDE"
~~~

6. Informe a senha quando solicitado e saia do utilitário:

~~~text
exit
~~~

Confira se a conexão funciona:

~~~bash
ping -c 3 archlinux.org
~~~

Se não houver resposta, resolva o problema de conexão antes de iniciar o instalador. O archinstall não configura a conexão Wi-Fi antes de ser executado.

### 7.5. Identificar os discos

Antes de particionar ou formatar qualquer dispositivo, execute:

~~~bash
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE,MOUNTPOINTS
~~~

Confira o nome, o modelo e a capacidade de cada unidade. Um SSD NVMe pode aparecer como /dev/nvme0n1; um SSD ou HDD SATA pode aparecer como /dev/sda.

**Não copie comandos de particionamento antes de substituir os exemplos pelo dispositivo correto.** A identificação pode variar de um computador para outro.

---

## 8. Escolher e executar o método de instalação

Neste ponto, escolha apenas um dos métodos abaixo. Não execute o archinstall e, em seguida, repita a instalação manual no mesmo disco.

### 8.1. Método A — instalação guiada com archinstall

O archinstall é o instalador guiado disponibilizado na própria imagem oficial do Arch Linux. Ele apresenta menus em terminal para configurar o sistema antes de começar a instalação.

#### 8.1.1. Iniciar o instalador

No terminal, execute:

~~~bash
archinstall
~~~

Use as setas do teclado, a barra de espaço e a tecla Enter para navegar. A disposição e os nomes de algumas opções podem mudar conforme a versão do archinstall; consulte a documentação oficial caso uma tela esteja diferente.

#### 8.1.2. Configurar as opções principais

Revise as opções abaixo. Nem todas são obrigatórias, mas é importante conferir cada uma antes de instalar.

| Configuração | Orientação |
|---|---|
| **Idioma do instalador** | Escolha Português, se estiver disponível, ou mantenha inglês. |
| **Locales** | Configure Português do Brasil (pt_BR.UTF-8) e o layout de teclado correspondente ao teclado físico. |
| **Espelhos e repositórios** | Selecione uma região de espelhos próxima, como Brazil, quando disponível. |
| **Disk configuration** | Selecione cuidadosamente o disco inteiro que receberá o Arch Linux. Para uma instalação limpa, utilize o particionamento automático e confirme que o instalador apagará somente o disco escolhido. |
| **Sistema de arquivos** | Ext4 é uma opção simples. Btrfs também pode ser utilizado, mas exige entender suas opções e subvolumes. |
| **Swap** | Confira a opção selecionada. Zram ou arquivo de swap podem ser utilizados; não é obrigatório criar uma partição de swap separada neste layout simples. |
| **Bootloader** | Escolha um bootloader compatível com UEFI, como systemd-boot ou GRUB. |
| **Kernel** | O kernel padrão Linux é adequado para começar. |
| **Hostname** | Defina o nome que identificará o computador na rede. |
| **Authentication** | Crie um usuário comum com permissões administrativas. Defina uma senha de root caso deseje manter essa conta habilitada. |
| **Profile** | Se quiser uma interface gráfica, selecione o perfil Desktop e escolha um ambiente, como KDE Plasma, GNOME ou Xfce. |
| **Graphics driver** | Se utilizar placa NVIDIA, escolha o driver NVIDIA oferecido pelo instalador, conferindo a compatibilidade com a GPU e o kernel. |
| **Network configuration** | Configure uma interface com DHCP ou copie a configuração de rede utilizada no ambiente live. |
| **Timezone** | Selecione America/Sao_Paulo para o horário de Brasília. |
| **Automatic time sync (NTP)** | Mantenha habilitado. |
| **Additional packages** | Inclua amd-ucode para processadores AMD ou intel-ucode para processadores Intel, caso ainda não esteja selecionado por outra opção. |

**Atenção à rede Wi-Fi:** se optar por copiar a configuração do ambiente live, o instalador pode copiar também as credenciais da rede sem fio para o sistema instalado. Utilize essa opção somente se estiver de acordo.

**Atenção ao perfil Desktop:** se não selecionar um ambiente gráfico, o resultado poderá ser uma instalação somente em terminal. Não confunda a conclusão do Archinstall com a instalação automática de todos os aplicativos de desktop.

#### 8.1.3. Revisar e iniciar a instalação

Antes de escolher a opção **Install**, revise o resumo apresentado pelo instalador:

- O disco selecionado é realmente o destino da instalação.
- O particionamento e a formatação correspondem ao que foi planejado.
- O bootloader está configurado para UEFI.
- Existe pelo menos um usuário comum com permissão administrativa.
- O fuso horário e o idioma estão corretos.
- O perfil gráfico e o driver de vídeo correspondem ao que deseja instalar.

O instalador pode exibir uma confirmação final antes de formatar o disco. Leia-a cuidadosamente. **A instalação não deve ser confirmada se houver qualquer dúvida sobre a unidade selecionada.**

1. Confirme a instalação.
2. Aguarde o download e a instalação dos pacotes.
3. Não desligue o computador durante o processo.
4. Quando o instalador informar que é seguro reiniciar, siga a orientação exibida.

Depois de concluir, pule a seção 8.2 e continue no **passo 9 — Primeiro reinício**.

### 8.2. Método B — instalação manual

Este método segue o fluxo da Installation Guide oficial da ArchWiki. O exemplo abaixo considera uma instalação limpa em computador UEFI, utilizando uma tabela GPT, uma partição EFI e uma partição raiz Ext4.

O layout é intencionalmente simples:

| Partição | Tamanho de referência | Tipo | Ponto de montagem |
|---|---:|---|---|
| EFI System Partition | 1 GiB | FAT32 / EFI System | /boot |
| Raiz | Espaço restante | Ext4 / Linux filesystem | / |

Não é necessário criar uma partição separada para /home ou swap neste exemplo. Layouts com Btrfs, criptografia, LVM, dual boot ou partições adicionais exigem ajustes e devem seguir a documentação específica da ArchWiki.

> [!CAUTION]
> Os comandos abaixo formatam partições e podem destruir dados. O exemplo utiliza um SSD NVMe identificado como /dev/nvme0n1. **Se o disco tiver outro nome, substitua cada dispositivo pelo identificador correto antes de executar qualquer comando.** Em um disco SATA, por exemplo, as partições normalmente aparecem como /dev/sda1 e /dev/sda2.
>
> Antes de continuar, execute novamente lsblk e confirme modelo e capacidade do disco escolhido.

#### 8.2.1. Criar a tabela de partições

Abra o particionador, substituindo o exemplo pelo disco correto:

~~~bash
cfdisk /dev/nvme0n1
~~~

No cfdisk:

1. Selecione GPT como tipo de tabela de partições, caso seja solicitado.
2. Crie uma primeira partição com 1 GiB de tamanho.
3. Altere o tipo dessa partição para **EFI System**.
4. Crie uma segunda partição ocupando o restante do espaço livre.
5. Mantenha o tipo da segunda partição como **Linux filesystem**.
6. Confira a tabela apresentada.
7. Escolha **Write** e confirme a gravação.
8. Escolha **Quit** para sair.

A tabela de partições só deve ser gravada depois de conferir o disco e os tamanhos. Não execute esse procedimento em uma unidade que contenha dados que precisam ser preservados.

#### 8.2.2. Formatar as partições

O exemplo considera que o disco escolhido é /dev/nvme0n1 e que a primeira partição é a EFI e a segunda é a raiz.

~~~bash
mkfs.fat -F 32 /dev/nvme0n1p1
mkfs.ext4 /dev/nvme0n1p2
~~~

Se os nomes das partições forem diferentes no seu computador, ajuste os dois comandos. A formatação apaga o conteúdo das partições selecionadas.

#### 8.2.3. Montar as partições

Monte primeiro a partição raiz e depois a partição EFI:

~~~bash
mount /dev/nvme0n1p2 /mnt
mkdir -p /mnt/boot
mount /dev/nvme0n1p1 /mnt/boot
~~~

Confira o resultado:

~~~bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
~~~

A partição Ext4 deve aparecer montada em /mnt e a partição FAT32 em /mnt/boot.

#### 8.2.4. Instalar o sistema base

O comando abaixo instala o sistema mínimo, o kernel padrão, o firmware, o microcódigo AMD, o gerenciador de rede e as ferramentas necessárias para a configuração.

~~~bash
pacstrap -K /mnt base linux linux-firmware amd-ucode networkmanager sudo nano grub efibootmgr base-devel
~~~

Se o computador utilizar processador Intel, substitua amd-ucode por intel-ucode. Não instale os dois sem necessidade.

A instalação pode levar alguns minutos, dependendo da velocidade da conexão e do computador.

#### 8.2.5. Gerar o arquivo de montagem automática

Gere o arquivo fstab, que registra as partições para que sejam montadas corretamente durante a inicialização:

~~~bash
genfstab -U /mnt >> /mnt/etc/fstab
~~~

Confira o resultado:

~~~bash
cat /mnt/etc/fstab
~~~

Verifique se as partições raiz e EFI aparecem com os pontos de montagem esperados. Não prossiga se houver erro ou se alguma partição estiver ausente.

#### 8.2.6. Entrar no sistema instalado

Entre no ambiente recém-instalado:

~~~bash
arch-chroot /mnt
~~~

A partir daqui, os comandos são executados dentro do sistema instalado, não no ambiente live.

#### 8.2.7. Configurar fuso horário e relógio

Para configurar o horário de Brasília:

~~~bash
ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
hwclock --systohc
~~~

#### 8.2.8. Configurar idioma e teclado

1. Abra o arquivo de localização:

~~~bash
nano /etc/locale.gen
~~~

2. Localize e remova o caractere # do início das linhas correspondentes aos idiomas desejados. Para Português do Brasil, habilite:

~~~text
pt_BR.UTF-8 UTF-8
~~~

3. Se quiser manter também o inglês disponível, habilite:

~~~text
en_US.UTF-8 UTF-8
~~~

4. Salve o arquivo e gere as localidades:

~~~bash
locale-gen
~~~

5. Defina o idioma padrão:

~~~bash
echo "LANG=pt_BR.UTF-8" > /etc/locale.conf
~~~

6. Configure o teclado do terminal. O exemplo utiliza ABNT2; altere se o teclado físico for diferente:

~~~bash
echo "KEYMAP=br-abnt2" > /etc/vconsole.conf
~~~

O layout do ambiente gráfico poderá ser ajustado posteriormente nas configurações do desktop escolhido.

#### 8.2.9. Definir o nome do computador

Escolha um nome simples para o computador. O exemplo utiliza arch-pc; substitua pelo nome desejado:

~~~bash
echo "arch-pc" > /etc/hostname
~~~

Abra o arquivo hosts:

~~~bash
nano /etc/hosts
~~~

Inclua as linhas:

~~~text
127.0.0.1   localhost
::1         localhost
127.0.1.1   arch-pc.localdomain arch-pc
~~~

Se utilizar outro hostname, ajuste também a última linha.

#### 8.2.10. Configurar senhas e usuário administrativo

Defina a senha da conta root:

~~~bash
passwd
~~~

Crie um usuário comum. Substitua usuario pelo nome de usuário desejado:

~~~bash
useradd -m -G wheel -s /bin/bash usuario
passwd usuario
~~~

O grupo wheel será utilizado para conceder permissões administrativas por meio do sudo.

Abra a configuração do sudo:

~~~bash
EDITOR=nano visudo
~~~

Localize a linha abaixo e remova o caractere # do início:

~~~text
%wheel ALL=(ALL:ALL) ALL
~~~

Salve e feche o editor. Essa alteração permite que usuários pertencentes ao grupo wheel utilizem o sudo.

#### 8.2.11. Configurar a rede

Habilite o NetworkManager para que o sistema instalado possa gerenciar conexões Ethernet e Wi-Fi:

~~~bash
systemctl enable NetworkManager
~~~

O serviço será iniciado automaticamente no próximo boot. A configuração da rede será concluída no primeiro acesso ao sistema.

#### 8.2.12. Instalar um ambiente gráfico

O sistema base não inclui uma interface gráfica. Escolha **apenas uma** das opções abaixo. Os comandos instalam o ambiente e habilitam seu gerenciador de login.

**KDE Plasma:**

~~~bash
pacman -Syu plasma-meta sddm konsole dolphin pipewire pipewire-alsa pipewire-pulse wireplumber
systemctl enable sddm
~~~

**GNOME:**

~~~bash
pacman -Syu gnome gdm pipewire pipewire-alsa pipewire-pulse wireplumber
systemctl enable gdm
~~~

**Xfce:**

~~~bash
pacman -Syu xfce4 xfce4-goodies lightdm lightdm-gtk-greeter pipewire pipewire-alsa pipewire-pulse wireplumber
systemctl enable lightdm
~~~

Se preferir iniciar o Arch somente pelo terminal e configurar o ambiente gráfico depois, pule esta etapa. Nesse caso, será necessário instalar o ambiente antes de utilizar o desktop.

#### 8.2.13. Instalar e configurar o bootloader GRUB

O exemplo deste método utiliza o GRUB em modo UEFI. Como a partição EFI foi montada em /boot, execute:

~~~bash
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=ArchLinux
grub-mkconfig -o /boot/grub/grub.cfg
~~~

A saída do segundo comando deve indicar que o arquivo de configuração foi gerado. Se houver erro, não reinicie: consulte a documentação de GRUB e confira o modo UEFI e a montagem da partição EFI.

#### 8.2.14. Finalizar a instalação manual

1. Saia do ambiente chroot:

~~~bash
exit
~~~

2. Desmonte as partições:

~~~bash
umount -R /mnt
~~~

3. Reinicie o computador:

~~~bash
reboot
~~~

4. Retire o pendrive quando o computador começar a reiniciar, para que ele inicialize pelo disco instalado.

Depois de concluir, continue no **passo 9 — Primeiro reinício**.

## 9. Primeiro reinício

Esta etapa é comum aos dois métodos.

1. Retire o pendrive de instalação.
2. Aguarde o computador iniciar pelo disco onde o Arch Linux foi instalado.
3. Se aparecer o menu do bootloader, selecione a entrada do Arch Linux.
4. Entre com o usuário e a senha criados durante a instalação.

Se o computador voltar ao ambiente live, desligue-o e confira a ordem de inicialização na UEFI. Se aparecer erro do bootloader, não formate o disco novamente: consulte a documentação do bootloader utilizado.

## 10. Pós-instalação e preparação para uso

O Arch é uma distribuição rolling release. Antes de instalar aplicativos, conclua as verificações de base e leia as notícias do projeto.

### 10.1. Confirmar rede, usuário e permissões

Se o NetworkManager estiver instalado, confirme o serviço:

```bash
systemctl status NetworkManager
```

Se estiver inativo:

```bash
sudo systemctl enable --now NetworkManager
```

Confirme que o usuário comum consegue utilizar `sudo`:

```bash
sudo -v
```

Não use a conta root como usuário diário. Se não houver um usuário comum com sudo, siga a documentação oficial para criar e configurar um antes de continuar.

### 10.2. Conferir localidade, teclado e horário

Confira se a localidade e o fuso horário estão corretos:

```bash
locale
localectl status
timedatectl status
```

Para definir o fuso horário brasileiro:

```bash
sudo timedatectl set-timezone America/Sao_Paulo
```

Para configurar o layout ABNT2 na sessão gráfica, use as configurações do ambiente desktop. O comando `loadkeys br-abnt2` utilizado no ambiente live não configura automaticamente o teclado instalado.

Se Português (Brasil) não estiver disponível, revise `/etc/locale.gen`, habilite `pt_BR.UTF-8 UTF-8` e gere as localidades com:

```bash
sudo locale-gen
```

Confira também `/etc/locale.conf` e as configurações do gerenciador de login.

### 10.3. Atualizar o sistema por completo

Antes de atualizar, confira as notícias:

- https://archlinux.org/news/

Depois execute:

```bash
sudo pacman -Syu
```

**Nunca faça atualização parcial.** Não utilize `pacman -Sy` isoladamente nem sincronize os bancos de pacotes e instale apenas um pacote sem completar a atualização. Sempre que atualizar o sistema, conclua a operação integralmente.

Se houver aviso de intervenção manual, leia a notícia e siga as instruções correspondentes. Não feche o terminal nem reinicie enquanto pacman estiver instalando pacotes.

### 10.4. Conferir microcódigo e bootloader

Confirme se o pacote de microcódigo está instalado:

```bash
pacman -Q amd-ucode
```

Para processadores Intel, consulte `intel-ucode`. Se o pacote não estiver instalado, instale o correspondente à CPU e confira as instruções para carregar o microcódigo no bootloader utilizado. A instalação do pacote, sozinha, não garante que o bootloader esteja configurado corretamente.

Confira também se o sistema inicia diretamente pelo disco, sem o pendrive, e registre se foi utilizado GRUB ou systemd-boot.

### 10.5. Conferir o driver NVIDIA

Para a GeForce RTX 4070 (arquitetura Ada Lovelace), a tabela atual da ArchWiki lista `nvidia-open` como opção suportada para o kernel padrão. No exemplo de instalação com kernel Linux:

```bash
sudo pacman -Syu nvidia-open nvidia-utils
```

Para Linux LTS, kernels personalizados ou outro cenário, consulte a tabela da ArchWiki e instale o pacote de módulo correspondente ao kernel. Não misture módulos de kernel incompatíveis.

Reinicie e confira:

```bash
nvidia-smi
```

Se o comando falhar, confira os módulos carregados, logs de boot, versão do kernel e compatibilidade do pacote. Não instale o instalador .run da NVIDIA.

### 10.6. Conferir áudio, vídeo e periféricos

Teste:
- Saída de áudio e microfone.
- Rede cabeada e Wi-Fi.
- Bluetooth e USB.
- Resolução, escala, disposição e taxa de atualização dos monitores.
- Suspensão, retomada e desligamento.

Se o ambiente gráfico foi instalado com PipeWire, confira a saída com:

```bash
wpctl status
```

Corrija somente o componente que estiver ausente. Evite instalar simultaneamente servidores de áudio diferentes sem necessidade. Para o monitor LG UltraGear 27GS60F-B, selecione até 180 Hz se a taxa estiver disponível e estável.

### 10.7. Configurar manutenção básica

Habilite o descarte periódico em SSD compatível:

```bash
sudo systemctl enable --now fstrim.timer
systemctl status fstrim.timer
```

É opcional instalar um firewall, mas não habilite regras que possam bloquear serviços necessários. Para conferir discos, use `smartctl` depois de instalar `smartmontools`; leia os resultados antes de concluir que uma unidade está saudável ou defeituosa.

Antes de uma atualização importante, mantenha uma mídia live disponível e um backup atualizado dos dados.

### 10.8. Instalar programas e configurar o ambiente

1. Utilize `pacman` para os pacotes dos repositórios oficiais.
2. Habilite o repositório `multilib` somente se precisar de bibliotecas/aplicativos de 32 bits, como dependências do Steam; após alterar `/etc/pacman.conf`, faça uma atualização completa com `sudo pacman -Syu`.
3. Utilize AUR somente quando o programa não estiver nos repositórios oficiais. Revise PKGBUILD, arquivos .install, URLs, fontes e comandos antes de compilar.
4. Não execute `makepkg` como root. Utilize um usuário comum com as permissões adequadas.
5. Considere Flatpak para aplicativos gráficos que não estejam nos repositórios, conforme o catálogo em [Instalação de programas por sistema](../instalacao-de-programas/README.md).

Não instale drivers, kernels ou atualizadores por scripts aleatórios.

### 10.9. Recuperar dados e configurar backup

Conecte o disco de backup somente depois de confirmar modelo e capacidade. Restaure seletivamente documentos, fotos, projetos e saves. Não apague a cópia original até validar a restauração.

Configure snapshots se o sistema de arquivos e a ferramenta escolhida suportarem o fluxo planejado. Mantenha backup de arquivos pessoais em outro dispositivo/local; snapshots locais não protegem contra falha física do disco.

### 10.10. Conferência final

- [ ] O Arch inicia pelo disco e o bootloader funciona.
- [ ] O usuário comum utiliza sudo.
- [ ] Idioma, teclado, fuso horário e rede corretos.
- [ ] Atualização completa concluída sem intervenção pendente.
- [ ] Microcódigo configurado e carregado pelo bootloader.
- [ ] NVIDIA reconhecida pelo `nvidia-smi`, quando aplicável.
- [ ] Áudio, vídeo, USB, Bluetooth e suspensão testados.
- [ ] Temporizador fstrim ativo em SSD compatível.
- [ ] Programas instalados por fontes revisadas.
- [ ] Backup pessoal restaurado e conferido.

Registre versão, kernel, bootloader e driver:

```bash
cat /etc/os-release
uname -r
pacman -Q | grep -E '^(nvidia|amd-ucode|intel-ucode)'
```


## Fontes e documentação oficial

- [Site oficial do Arch Linux](https://archlinux.org/)
- [Downloads do Arch Linux](https://archlinux.org/download/)
- [ArchWiki — Installation guide](https://wiki.archlinux.org/title/Installation_guide)
- [ArchWiki — archinstall](https://wiki.archlinux.org/title/archinstall)
- [Documentação oficial do archinstall — Guided installation](https://github.com/archlinux/archinstall/blob/master/docs/installing/guided.rst)
- [ArchWiki — Criar pendrive inicializável](https://wiki.archlinux.org/title/USB_flash_installation_medium)
- [Rufus — site oficial](https://rufus.ie/)
- [ArchWiki — Secure Boot](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot)
- [ArchWiki — Configuração de rede](https://wiki.archlinux.org/title/Network_configuration)
- [ArchWiki — Microcode](https://wiki.archlinux.org/title/Microcode)
- [ArchWiki — NVIDIA](https://wiki.archlinux.org/title/NVIDIA)
- [ArchWiki — Manutenção e atualizações do sistema](https://wiki.archlinux.org/title/System_maintenance)
- [ArchWiki — GRUB](https://wiki.archlinux.org/title/GRUB)
- [ArchWiki — KDE Plasma](https://wiki.archlinux.org/title/KDE)
- [Arch Linux — Notícias oficiais](https://archlinux.org/news/)
