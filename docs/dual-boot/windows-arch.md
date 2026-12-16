# Dual boot — Windows 11 + Arch Linux

**Status:** DOCUMENTADO — procedimento baseado nos guias do projeto e na documentação oficial. Ainda precisa ser conferido no computador real antes de alterar partições.

**Objetivo:** manter o Windows 11 e instalar Arch Linux no mesmo computador. O procedimento principal considera o mesmo SSD, em UEFI/GPT. A alternativa de SSDs separados também é explicada.

> [!CAUTION]
> **Não utilize a opção de apagar o disco inteiro.** Não selecione **Erase disk**, **Erase disk and install**, **Automated Installation** ou opção equivalente. Instale Arch Linux somente no espaço não alocado reservado para ele.
>
> Nunca formate a partição EFI do Windows, a partição NTFS do Windows, a partição MSR ou as partições de recuperação. Se o resumo do instalador indicar que alguma delas será removida ou formatada, cancele.

> [!IMPORTANT]
> O inventário do projeto ainda registra Windows 10 Pro, mas este procedimento é para **Windows 11 + Arch Linux**. Confirme que o Windows 11 já está instalado e iniciando normalmente. O guia de instalação limpa do Windows apaga o disco selecionado no fluxo padrão; não aplique a etapa de exclusão de todas as partições quando estiver preparando dual boot.

## Guias relacionados

- [Instalação do Windows 10 e Windows 11](../sistemas-operacionais/windows.md)
- [Instalação de Arch Linux](../sistemas-operacionais/arch-linux.md)
- [Manual de Formatação](../manuais/manual-formatacao.md)
- [Planejamento geral de dual boot](README.md)

## 1. Preparar o Windows e os discos

### 1.1. Concluir o backup

1. Conclua a **Etapa 1 — Backup** do [Manual de Formatação](../manuais/manual-formatacao.md).
2. Confira documentos, fotos, projetos, saves e demais arquivos pessoais.
3. Guarde a chave de recuperação do BitLocker/Criptografia de Dispositivo em local privado.
4. Mantenha uma segunda cópia dos arquivos importantes em outro dispositivo ou local.
5. Não utilize como única cópia de segurança o disco que será redimensionado.

Não publique senhas, chaves de recuperação ou identificadores privados no repositório.

### 1.2. Confirmar UEFI e GPT

1. Pressione **Win + R**, digite **msinfo32** e pressione Enter.
2. Confira se **Modo da BIOS** apresenta **UEFI**.
3. Abra o Gerenciamento de Disco com **Win + R** e o comando **diskmgmt.msc**.
4. Clique com o botão direito no rótulo do disco que contém o Windows e selecione **Propriedades → Volumes**.
5. Confira se **Estilo de partição** indica **Tabela de Partição GUID (GPT)**.

Pelo PowerShell, também é possível conferir:

~~~powershell
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle, Size
~~~

Se o disco do Windows estiver em MBR ou o computador iniciar em Legacy/CSM, **pare**. Não converta o disco nem altere a UEFI por tentativa.

### 1.3. Verificar BitLocker e Criptografia de Dispositivo

Abra o Terminal ou PowerShell como administrador e execute:

~~~powershell
manage-bde -status
~~~

Guarde a chave de recuperação antes de qualquer mudança na inicialização. **Não confunda suspender a proteção com descriptografar a unidade.** A necessidade de desativar completamente o BitLocker varia conforme a distribuição e está indicada na seção 1.7. Se o instalador apresentar alerta de BitLocker ou não reconhecer o Windows, interrompa o procedimento e siga a documentação oficial específica.

### 1.4. Desativar a Inicialização Rápida

1. Abra **Painel de Controle → Hardware e Sons → Opções de Energia**.
2. Selecione **Escolher a função dos botões de energia**.
3. Clique em **Alterar configurações não disponíveis no momento**.
4. Desmarque **Ligar inicialização rápida** e salve.

Se a opção não estiver disponível e você não utiliza hibernação, é possível desativá-la pelo Terminal/PowerShell como administrador:

~~~powershell
powercfg /h off
~~~

Esse comando também desativa a hibernação. Só o utilize se estiver de acordo com essa alteração.

### 1.5. Reservar espaço para Arch Linux

O caminho mais simples para compartilhar o SSD é reduzir a partição do Windows pelo próprio Windows.

1. Pressione **Win + R**, digite **diskmgmt.msc** e pressione Enter.
2. Localize o SSD que contém o Windows e identifique a partição principal, normalmente **C:**.
3. Clique com o botão direito nessa partição e escolha **Diminuir Volume**.
4. Aguarde o Windows calcular o espaço disponível.
5. Libere espaço suficiente para Arch Linux. Como referência, reserve **80 a 120 GiB ou mais para sistema, ambiente gráfico e aplicativos. Jogos exigem espaço adicional.**.
6. Confirme a redução e aguarde.
7. Confira se surgiu uma área identificada como **Não alocado** (*Unallocated*) no mesmo SSD.

**Muito importante:**

- Deixe o espaço como **Não alocado**. Não crie um volume NTFS pelo Windows.
- Não exclua, mova ou reduza manualmente as partições EFI, MSR ou Recovery.
- Não selecione a partição C: nem qualquer partição do Windows no instalador Linux.
- Se o Windows não liberar espaço suficiente, pare e revise o armazenamento. Não force o redimensionamento com ferramentas desconhecidas.

### 1.6. Mesmo SSD ou discos separados

**Mesmo SSD:** o Windows permanece nas partições existentes e Arch Linux será instalado somente no espaço não alocado. Quando indicado na seção 4, a partição EFI existente será reutilizada sem formatação.

**Discos separados:** se houver um segundo SSD, é possível instalar Arch Linux nele e manter o Windows no primeiro. Para distribuições com particionamento manual, crie no segundo SSD uma partição EFI própria (FAT32, aproximadamente 512 MiB) e uma partição raiz Ext4. Não utilize a EFI do Windows no outro SSD. Selecione cada unidade pelo modelo e capacidade, nunca pela posição na lista. Depois, utilize o Boot Menu UEFI da placa-mãe para alternar entre os sistemas.

Não escolha o HDD que contém o backup como única cópia de segurança ou como unidade de sistema sem conferir seu estado SMART. O inventário registra muitas horas de funcionamento nesse HDD.

### 1.7. Secure Boot e particularidades desta distribuição

**Arch Linux exige um cuidado especial:** a mídia oficial do Arch Linux não oferece suporte ao Secure Boot. Desative temporariamente o Secure Boot na UEFI antes de iniciar o pendrive e mantenha o modo UEFI habilitado. Guarde a chave de recuperação do BitLocker. Depois da instalação, mantenha o Secure Boot desativado, a menos que configure e teste uma cadeia de inicialização assinada.

Não altere TPM, modo SATA/AHCI ou outras opções de armazenamento sem uma necessidade confirmada. Mudanças no Secure Boot e na ordem de inicialização podem fazer o Windows solicitar a chave de recuperação do BitLocker.

## 2. Preparar a mídia de instalação

Siga o download, a verificação da ISO e a criação do pendrive descritos no [guia de instalação de Arch Linux](../sistemas-operacionais/arch-linux.md). A gravação apaga o pendrive; confira o nome e a capacidade antes de confirmar.

## 3. Iniciar pelo pendrive

1. Mantenha o pendrive conectado.
2. Reinicie o computador.
3. Abra o menu de inicialização (*Boot Menu*) da placa-mãe.
4. Selecione a entrada do pendrive identificada como **UEFI**.
5. Aguarde o carregamento do ambiente Live/instalador.
6. Quando houver uma sessão Live, teste interface, resolução, teclado, mouse e conexão de rede.

Se o computador iniciar diretamente no Windows, reinicie e selecione explicitamente a entrada UEFI do pendrive. Não altere o modo para Legacy/CSM.

## 4. Instalar Arch Linux no espaço reservado

### 4.1. Escolher o método

O guia de instalação do Arch Linux apresenta dois métodos: **archinstall** e instalação manual. Ambos podem ser usados em dual boot, desde que o particionamento seja adaptado para preservar o Windows.

**Não copie o layout de disco do guia de instalação simples.** O exemplo de instalação de um único sistema cria uma nova partição EFI e pode apagar a tabela existente. Neste dual boot, o Windows já possui uma partição EFI que deve ser preservada.

### 4.2. Método A — archinstall

1. No ambiente Live, configure teclado, internet e confirme o modo UEFI seguindo as etapas 7.1 a 7.5 do [guia Arch Linux](../sistemas-operacionais/arch-linux.md).
2. Inicie o instalador:

~~~bash
archinstall
~~~

3. Em **Disk configuration**, selecione **Manual partitioning**.
4. Identifique o disco pelo modelo e capacidade.
5. Selecione o espaço não alocado reservado para o Arch Linux e crie uma partição Linux filesystem para a raiz.
6. Configure a nova partição como Ext4, ponto de montagem **/** e formatação habilitada.
7. Localize a EFI existente do Windows. Configure o ponto de montagem **/efi** e mantenha a formatação **desabilitada**.
8. Não altere as partições NTFS, MSR, Recovery ou a estrutura da EFI existente.
9. Em **Bootloader**, selecione **GRUB**.
10. Selecione o kernel padrão **linux**, o microcódigo correto (amd-ucode para AMD ou intel-ucode para Intel), NetworkManager e um usuário comum com permissões administrativas.
11. Revise o resumo e confirme que somente a nova partição Linux será formatada.
12. Conclua a instalação e reinicie.

Se a versão do archinstall não permitir selecionar a EFI existente sem formatá-la, **não continue por tentativa**. Cancele e utilize o método manual ou consulte a documentação atual do archinstall.

### 4.3. Método B — instalação manual no mesmo SSD

O exemplo considera um disco GPT existente, uma EFI do Windows e espaço não alocado. Os nomes são exemplos; identifique os dispositivos reais.

1. Liste os discos e partições:

~~~bash
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE,MOUNTPOINTS
~~~

2. Abra o particionador no disco que contém o Windows, substituindo o exemplo:

~~~bash
cfdisk /dev/nvme0n1
~~~

3. **Não crie uma nova tabela GPT.** A tabela existente deve continuar intacta.
4. Selecione somente a linha **Free space** correspondente ao espaço liberado pelo Windows.
5. Crie uma nova partição Linux filesystem nesse espaço.
6. Revise a tabela. Não exclua nem redimensione as partições EFI, MSR, NTFS ou Recovery.
7. Grave somente depois de confirmar que a única mudança é a criação da nova partição Linux.

### 4.4. Formatar e montar somente a partição Linux

Identifique o nome da nova partição criada. O exemplo utiliza /dev/nvme0n1p6; substitua pelo identificador real.

~~~bash
mkfs.ext4 /dev/nvme0n1p6
mount /dev/nvme0n1p6 /mnt
mkdir -p /mnt/efi
~~~

Monte a **EFI existente do Windows**. O exemplo utiliza /dev/nvme0n1p1:

~~~bash
mount /dev/nvme0n1p1 /mnt/efi
~~~

**Não execute mkfs.fat, mkfs.vfat ou qualquer comando de formatação na EFI existente.** Ela contém os arquivos de inicialização do Windows.

Confira:

~~~bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
~~~

A nova partição Ext4 deve aparecer em /mnt e a EFI FAT32 existente em /mnt/efi.

**Se estiver instalando em um segundo SSD:** crie nele uma EFI própria FAT32 de aproximadamente 1 GiB e uma partição raiz Ext4. Nesse cenário, formate somente as partições novas e monte a EFI nova em /mnt/efi. Não use a EFI do Windows do outro SSD. Não aplique os comandos deste exemplo ao SSD que contém o Windows.

### 4.5. Instalar o sistema base e gerar o fstab

Para processador AMD:

~~~bash
pacstrap -K /mnt base linux linux-firmware amd-ucode networkmanager sudo nano grub efibootmgr os-prober fuse3 base-devel
~~~

Para processador Intel, substitua amd-ucode por intel-ucode.

Gere e confira o arquivo de montagem:

~~~bash
genfstab -U /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab
~~~

Confirme que a raiz está em / e a EFI está em /efi. Não prossiga se os pontos estiverem incorretos.

### 4.6. Configurar o Arch Linux

Entre no sistema instalado:

~~~bash
arch-chroot /mnt
~~~

Complete as configurações básicas conforme as seções 8.2.7 a 8.2.12 do [guia Arch Linux](../sistemas-operacionais/arch-linux.md): fuso horário America/Sao_Paulo, idioma e teclado, hostname, senhas, usuário no grupo wheel, sudo, NetworkManager e ambiente gráfico, se desejado.

Não substitua a montagem EFI deste guia pela configuração de instalação simples.

### 4.7. Instalar o GRUB para UEFI

Com o chroot ativo e a EFI montada em /efi:

~~~bash
grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=ArchLinux
~~~

Confirme que o comando termina sem erro.

### 4.8. Configurar a detecção do Windows

Abra a configuração do GRUB:

~~~bash
nano /etc/default/grub
~~~

Defina:

~~~text
GRUB_DISABLE_OS_PROBER=false
~~~

Salve o arquivo e gere o menu:

~~~bash
grub-mkconfig -o /boot/grub/grub.cfg
~~~

A saída deverá indicar a geração da configuração e, se a detecção funcionar, apresentar o Windows Boot Manager. Se o os-prober não localizar o Windows dentro do chroot, conclua a instalação, reinicie no Arch e execute novamente a geração do GRUB com a EFI montada.

### 4.9. Finalizar

Saia do chroot, desmonte as partições e reinicie:

~~~bash
exit
umount -R /mnt
reboot
~~~

Retire o pendrive quando o computador reiniciar. Mantenha o Secure Boot desativado, conforme a seção 1.7.


## 5. Primeiro reinício e configuração inicial

1. No primeiro boot, selecione Arch Linux no GRUB ou no Boot Menu UEFI.
2. Entre com o usuário comum configurado.
3. Confira a rede e atualize o sistema:

~~~bash
sudo pacman -Syu
~~~

4. Confira se o microcódigo AMD/Intel está instalado.
5. Instale ou confirme o driver NVIDIA conforme a seção correspondente do [guia Arch Linux](../sistemas-operacionais/arch-linux.md). Para a RTX 4070, siga a opção compatível com GPUs Turing e mais recentes e com o kernel instalado.
6. Confira se o GRUB mostra **Windows Boot Manager** além do Arch Linux.

Se o Windows não aparecer, confira se a EFI continua montada em /efi e se o os-prober está configurado. Gere novamente com **grub-mkconfig -o /boot/grub/grub.cfg**. Como alternativa, selecione Windows Boot Manager diretamente pelo Boot Menu UEFI.

**Secure Boot:** mantenha-o desativado enquanto não houver uma configuração assinada do GRUB/kernel implementada e validada. Não reative o Secure Boot sem antes configurar e testar a cadeia assinada do Arch.


## 6. Recuperar o menu de inicialização, se necessário

1. Desligue e ligue o computador.
2. Se o menu do Linux não aparecer, abra o Boot Menu da placa-mãe e selecione a entrada do Linux ou do Windows.
3. Se iniciar diretamente no Windows, entre na UEFI e confira a ordem de inicialização. Escolha a entrada do Linux como primeira opção se desejar que o menu do GRUB apareça primeiro.
4. Se iniciar diretamente no Linux, o Windows continua disponível pelo GRUB ou pelo Boot Menu UEFI.
5. Se uma atualização do Windows alterar a ordem de inicialização, restaure a ordem pela UEFI. Não formate a partição EFI nem reinstale sistemas sem diagnosticar o problema.

Se Windows Boot Manager ou Linux desaparecer da lista UEFI, use o pendrive de recuperação correspondente e siga a documentação oficial. Não execute comandos de reparo encontrados aleatoriamente na internet.

## 7. Conferência final

Antes de finalizar:

- O Windows 11 inicia e mantém seus arquivos.
- Arch Linux inicia pelo disco, sem depender do pendrive.
- É possível escolher os dois sistemas pelo GRUB ou pelo menu UEFI da placa-mãe.
- A partição EFI do Windows continua presente e não foi formatada.
- As partições NTFS, MSR e Recovery do Windows permanecem intactas.
- O Secure Boot está no estado esperado para a distribuição escolhida.
- Drivers, resolução, áudio, rede e periféricos funcionam.
- A chave de recuperação do BitLocker continua guardada em local privado.
- O backup permanece disponível até que os dados e os dois sistemas tenham sido testados.

Depois de validar o dual boot, atualize o inventário conforme a **Etapa 6 — Atualizar este repositório** do Manual de Formatação.

## Fontes oficiais

- [ArchWiki — Dual boot with Windows](https://wiki.archlinux.org/title/Dual_boot_with_Windows)
- [ArchWiki — Installation Guide](https://wiki.archlinux.org/title/Installation_guide)
- [ArchWiki — EFI System Partition](https://wiki.archlinux.org/title/EFI_system_partition)
- [ArchWiki — GRUB e os-prober](https://wiki.archlinux.org/title/GRUB)
- [ArchWiki — Secure Boot](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface/Secure_Boot)
