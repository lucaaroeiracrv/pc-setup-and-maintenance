# Dual boot — Windows 11 + Ubuntu

**Status:** DOCUMENTADO — procedimento baseado nos guias do projeto e na documentação oficial. Ainda precisa ser conferido no computador real antes de alterar partições.

**Objetivo:** manter o Windows 11 e instalar Ubuntu no mesmo computador. O procedimento principal considera o mesmo SSD, em UEFI/GPT. A alternativa de SSDs separados também é explicada.

> [!CAUTION]
> **Não utilize a opção de apagar o disco inteiro.** Não selecione **Erase disk**, **Erase disk and install**, **Automated Installation** ou opção equivalente. Instale Ubuntu somente no espaço não alocado reservado para ele.
>
> Nunca formate a partição EFI do Windows, a partição NTFS do Windows, a partição MSR ou as partições de recuperação. Se o resumo do instalador indicar que alguma delas será removida ou formatada, cancele.

> [!IMPORTANT]
> O inventário do projeto ainda registra Windows 10 Pro, mas este procedimento é para **Windows 11 + Ubuntu**. Confirme que o Windows 11 já está instalado e iniciando normalmente. O guia de instalação limpa do Windows apaga o disco selecionado no fluxo padrão; não aplique a etapa de exclusão de todas as partições quando estiver preparando dual boot.

## Guias relacionados

- [Instalação do Windows 10 e Windows 11](../sistemas-operacionais/windows.md)
- [Instalação de Ubuntu](../sistemas-operacionais/ubuntu.md)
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

### 1.5. Reservar espaço para Ubuntu

O caminho mais simples para compartilhar o SSD é reduzir a partição do Windows pelo próprio Windows.

1. Pressione **Win + R**, digite **diskmgmt.msc** e pressione Enter.
2. Localize o SSD que contém o Windows e identifique a partição principal, normalmente **C:**.
3. Clique com o botão direito nessa partição e escolha **Diminuir Volume**.
4. Aguarde o Windows calcular o espaço disponível.
5. Libere espaço suficiente para Ubuntu. Como referência, reserve **100 GiB ou mais para uso desktop confortável; reserve espaço adicional para jogos.**.
6. Confirme a redução e aguarde.
7. Confira se surgiu uma área identificada como **Não alocado** (*Unallocated*) no mesmo SSD.

**Muito importante:**

- Deixe o espaço como **Não alocado**. Não crie um volume NTFS pelo Windows.
- Não exclua, mova ou reduza manualmente as partições EFI, MSR ou Recovery.
- Não selecione a partição C: nem qualquer partição do Windows no instalador Linux.
- Se o Windows não liberar espaço suficiente, pare e revise o armazenamento. Não force o redimensionamento com ferramentas desconhecidas.

### 1.6. Mesmo SSD ou discos separados

**Mesmo SSD:** o Windows permanece nas partições existentes e Ubuntu será instalado somente no espaço não alocado. Quando indicado na seção 4, a partição EFI existente será reutilizada sem formatação.

**Discos separados:** se houver um segundo SSD, é possível instalar Ubuntu nele e manter o Windows no primeiro. Para distribuições com particionamento manual, crie no segundo SSD uma partição EFI própria (FAT32, aproximadamente 512 MiB) e uma partição raiz Ext4. Não utilize a EFI do Windows no outro SSD. Selecione cada unidade pelo modelo e capacidade, nunca pela posição na lista. Depois, utilize o Boot Menu UEFI da placa-mãe para alternar entre os sistemas.

Não escolha o HDD que contém o backup como única cópia de segurança ou como unidade de sistema sem conferir seu estado SMART. O inventário registra muitas horas de funcionamento nesse HDD.

### 1.7. Secure Boot e particularidades desta distribuição

O Ubuntu utiliza uma cadeia de inicialização assinada compatível com Secure Boot. Mantenha o Secure Boot habilitado. Ao instalar o driver proprietário NVIDIA, pode ser solicitado o cadastro de uma chave MOK; conclua esse registro no próximo reinício. No cenário de disco compartilhado, o instalador Ubuntu não consegue instalar com segurança ao lado de uma instalação Windows ainda criptografada com BitLocker. Desative o BitLocker conforme a documentação oficial, depois de guardar a chave de recuperação.

Não altere TPM, modo SATA/AHCI ou outras opções de armazenamento sem uma necessidade confirmada. Mudanças no Secure Boot e na ordem de inicialização podem fazer o Windows solicitar a chave de recuperação do BitLocker.

## 2. Preparar a mídia de instalação

Siga o download, a verificação da ISO e a criação do pendrive descritos no [guia de instalação de Ubuntu](../sistemas-operacionais/ubuntu.md). A gravação apaga o pendrive; confira o nome e a capacidade antes de confirmar.

## 3. Iniciar pelo pendrive

1. Mantenha o pendrive conectado.
2. Reinicie o computador.
3. Abra o menu de inicialização (*Boot Menu*) da placa-mãe.
4. Selecione a entrada do pendrive identificada como **UEFI**.
5. Aguarde o carregamento do ambiente Live/instalador.
6. Quando houver uma sessão Live, teste interface, resolução, teclado, mouse e conexão de rede.

Se o computador iniciar diretamente no Windows, reinicie e selecione explicitamente a entrada UEFI do pendrive. Não altere o modo para Legacy/CSM.

## 4. Instalar Ubuntu no espaço reservado

### 4.1. Abrir o instalador

1. Na sessão **Try Ubuntu**, abra **Install Ubuntu**.
2. Selecione **Interactive installation**.
3. Escolha **Default selection** para uma instalação inicial mais enxuta, se preferir.
4. Habilite drivers de terceiros e formatos multimídia quando essa opção for apresentada.
5. Continue até a etapa de configuração do disco.

### 4.2. Preferir a instalação ao lado do Windows

Se o instalador identificar corretamente o **Windows Boot Manager** e oferecer **Install Ubuntu alongside another operating system**, essa é a opção mais simples para este cenário.

1. Selecione **Install Ubuntu alongside another operating system**.
2. Confira se o Windows está identificado e se o disco selecionado é o SSD redimensionado.
3. Ajuste o espaço destinado ao Ubuntu, utilizando somente o espaço livre reservado.
4. Revise o resumo e confirme que as partições existentes do Windows serão preservadas.
5. Não avance se o instalador indicar que vai apagar o disco inteiro.

### 4.3. Alternativa: particionamento manual

Se a opção de instalar ao lado não aparecer, escolha **Manual installation**.

1. Localize o espaço **não alocado** reservado no Windows.
2. Crie uma partição Ext4 nesse espaço, com ponto de montagem **/**.
3. Para uso desktop com programas e arquivos, 100 GiB ou mais é uma reserva prática.
4. Localize a partição EFI existente do Windows e defina o ponto de montagem **/boot/efi** ou a função EFI indicada pelo instalador.
5. **Não marque a EFI existente para formatação.**
6. Não altere as partições NTFS, MSR ou Recovery.

O Ubuntu configura swapfile automaticamente; não é necessário criar uma partição swap separada.

### 4.4. Instalação em um segundo SSD

Se utilizar um segundo SSD, selecione-o como destino e crie nele uma EFI própria (FAT32, cerca de 512 MiB, montada em **/boot/efi**) e uma partição Ext4 raiz (**/**). Formate somente as partições novas do segundo SSD. Não selecione nem formate a EFI do Windows no primeiro SSD.

### 4.5. Revisar e instalar

A partição Ext4 nova deve ser formatada e montada em **/**; a EFI do Windows, quando compartilhada, deve ser reutilizada sem formatação; todas as partições do Windows devem permanecer intactas.

Se o resumo indicar exclusão ou formatação de uma partição do Windows, volte e corrija. Confirme a instalação somente depois de verificar o destino e as operações.


## 5. Primeiro reinício e configuração inicial

1. Reinicie e retire o pendrive quando solicitado.
2. Entre no Ubuntu e instale as atualizações disponíveis.
3. Se o driver NVIDIA não tiver sido instalado, execute:

~~~bash
sudo ubuntu-drivers install --recommended
~~~

4. Reinicie. Se aparecer uma tela de gerenciamento MOK, conclua o registro da chave criada durante a instalação do driver.
5. Teste a GPU com **nvidia-smi**.
6. Confira se o GRUB ou o Boot Menu UEFI permite iniciar tanto Ubuntu quanto Windows.

O instalador pode oferecer **Install Ubuntu alongside another operating system**. Se não estiver disponível, utilize o particionamento manual. Consulte a [documentação oficial de dual boot do Ubuntu](https://ubuntu.com/os/docs/latest/how-to/installation/dual-boot/), especialmente se houver BitLocker ou Intel RST.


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
- Ubuntu inicia pelo disco, sem depender do pendrive.
- É possível escolher os dois sistemas pelo GRUB ou pelo menu UEFI da placa-mãe.
- A partição EFI do Windows continua presente e não foi formatada.
- As partições NTFS, MSR e Recovery do Windows permanecem intactas.
- O Secure Boot está no estado esperado para a distribuição escolhida.
- Drivers, resolução, áudio, rede e periféricos funcionam.
- A chave de recuperação do BitLocker continua guardada em local privado.
- O backup permanece disponível até que os dados e os dois sistemas tenham sido testados.

Depois de validar o dual boot, atualize o inventário conforme a **Etapa 6 — Atualizar este repositório** do Manual de Formatação.

## Fontes oficiais

- [Ubuntu — instalar em dual boot](https://ubuntu.com/os/docs/latest/how-to/installation/dual-boot/)
- [Ubuntu — desligar BitLocker no Windows](https://ubuntu.com/desktop/docs/en/26.04/how-to/installation/bitlocker-during-installation/)
- [Ubuntu Desktop 26.04 — instalação](https://ubuntu.com/desktop/docs/en/26.04/tutorial/install-ubuntu-desktop/)
- [Ubuntu — drivers NVIDIA](https://ubuntu.com/desktop/docs/en/26.04/how-to/graphics/install-nvidia-drivers/)
