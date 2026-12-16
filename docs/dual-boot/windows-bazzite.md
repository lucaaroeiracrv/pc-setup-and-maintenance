# Dual boot — Windows 11 + Bazzite

**Status:** DOCUMENTADO — procedimento baseado nos guias do projeto e na documentação oficial. Ainda precisa ser conferido no computador real antes de alterar partições.

**Objetivo:** manter o Windows 11 e instalar Bazzite no mesmo computador. O procedimento principal considera o mesmo SSD, em UEFI/GPT. A alternativa de SSDs separados também é explicada.

> [!CAUTION]
> **Não utilize a opção de apagar o disco inteiro.** Não selecione **Erase disk**, **Erase disk and install**, **Automated Installation** ou opção equivalente. Instale Bazzite somente no espaço não alocado reservado para ele.
>
> Nunca formate a partição EFI do Windows, a partição NTFS do Windows, a partição MSR ou as partições de recuperação. Se o resumo do instalador indicar que alguma delas será removida ou formatada, cancele.

> [!IMPORTANT]
> O inventário do projeto ainda registra Windows 10 Pro, mas este procedimento é para **Windows 11 + Bazzite**. Confirme que o Windows 11 já está instalado e iniciando normalmente. O guia de instalação limpa do Windows apaga o disco selecionado no fluxo padrão; não aplique a etapa de exclusão de todas as partições quando estiver preparando dual boot.

## Guias relacionados

- [Instalação do Windows 10 e Windows 11](../sistemas-operacionais/windows.md)
- [Instalação de Bazzite](../sistemas-operacionais/bazzite.md)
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

### 1.5. Reservar espaço para Bazzite

O caminho mais simples para compartilhar o SSD é reduzir a partição do Windows pelo próprio Windows.

1. Pressione **Win + R**, digite **diskmgmt.msc** e pressione Enter.
2. Localize o SSD que contém o Windows e identifique a partição principal, normalmente **C:**.
3. Clique com o botão direito nessa partição e escolha **Diminuir Volume**.
4. Aguarde o Windows calcular o espaço disponível.
5. Libere espaço suficiente para Bazzite. Como referência, reserve **120 GiB livres em SSD interno são recomendados; jogos podem exigir bastante espaço adicional.**.
6. Confirme a redução e aguarde.
7. Confira se surgiu uma área identificada como **Não alocado** (*Unallocated*) no mesmo SSD.

**Muito importante:**

- Deixe o espaço como **Não alocado**. Não crie um volume NTFS pelo Windows.
- Não exclua, mova ou reduza manualmente as partições EFI, MSR ou Recovery.
- Não selecione a partição C: nem qualquer partição do Windows no instalador Linux.
- Se o Windows não liberar espaço suficiente, pare e revise o armazenamento. Não force o redimensionamento com ferramentas desconhecidas.

### 1.6. Mesmo SSD ou discos separados

**Mesmo SSD:** o Windows permanece nas partições existentes e Bazzite será instalado somente no espaço não alocado. Quando indicado na seção 4, a partição EFI existente será reutilizada sem formatação.

**Discos separados:** se houver um segundo SSD, é possível instalar Bazzite nele e manter o Windows no primeiro. Para distribuições com particionamento manual, crie no segundo SSD uma partição EFI própria (FAT32, aproximadamente 512 MiB) e uma partição raiz Ext4. Não utilize a EFI do Windows no outro SSD. Selecione cada unidade pelo modelo e capacidade, nunca pela posição na lista. Depois, utilize o Boot Menu UEFI da placa-mãe para alternar entre os sistemas.

Não escolha o HDD que contém o backup como única cópia de segurança ou como unidade de sistema sem conferir seu estado SMART. O inventário registra muitas horas de funcionamento nesse HDD.

### 1.7. Secure Boot e particularidades desta distribuição

**Bazzite:** o Secure Boot pode permanecer habilitado, mas é necessário cadastrar a chave de assinatura da Universal Blue no primeiro boot. Siga a seção 9 do [guia de instalação do Bazzite](../sistemas-operacionais/bazzite.md). Mantenha a chave de recuperação do BitLocker guardada antes de começar.

Não altere TPM, modo SATA/AHCI ou outras opções de armazenamento sem uma necessidade confirmada. Mudanças no Secure Boot e na ordem de inicialização podem fazer o Windows solicitar a chave de recuperação do BitLocker.

## 2. Preparar a mídia de instalação

Siga o download, a verificação da ISO e a criação do pendrive descritos no [guia de instalação de Bazzite](../sistemas-operacionais/bazzite.md). A gravação apaga o pendrive; confira o nome e a capacidade antes de confirmar.

## 3. Iniciar pelo pendrive

1. Mantenha o pendrive conectado.
2. Reinicie o computador.
3. Abra o menu de inicialização (*Boot Menu*) da placa-mãe.
4. Selecione a entrada do pendrive identificada como **UEFI**.
5. Aguarde o carregamento do ambiente Live/instalador.
6. Quando houver uma sessão Live, teste interface, resolução, teclado, mouse e conexão de rede.

Se o computador iniciar diretamente no Windows, reinicie e selecione explicitamente a entrada UEFI do pendrive. Não altere o modo para Legacy/CSM.

## 4. Instalar Bazzite no espaço reservado

### 4.1. Escolher o cenário de instalação

A documentação oficial recomenda instalar o Bazzite em um **SSD separado** quando isso for possível. O procedimento abaixo também descreve o cenário de compartilhamento do mesmo SSD com Windows.

**A. Mesmo SSD — particionamento automático**

1. No Windows, desative o BitLocker/Criptografia de Dispositivo e a Inicialização Rápida, conforme a documentação oficial do Bazzite. Guarde a chave de recuperação antes de começar.
2. Reinicie o Windows para aplicar as alterações.
3. Abra o Gerenciamento de Disco e reduza a partição do Windows. Deixe o espaço como **Não alocado**.
4. Inicie o pendrive Bazzite em modo UEFI.
5. Abra o instalador e siga a opção de dual boot com particionamento automático.
6. Revise cuidadosamente o disco e as partições identificadas pelo instalador. Não confirme se houver indicação de que as partições NTFS, MSR ou Recovery do Windows serão apagadas.

> [!WARNING]
> A documentação oficial registra uma inconsistência no texto do botão **Format as EFI** em instalações dual boot: a mensagem diz que a EFI do Windows será formatada, mas o comportamento documentado é adicionar a entrada do Bazzite à EFI existente. Esse aviso é específico do fluxo atual de dual boot. Consulte a documentação oficial no dia da instalação e não confunda essa mensagem com uma autorização para apagar as partições do Windows. Se o resumo indicar a remoção de dados do Windows, cancele.

**B. SSD separado — recomendado quando viável**

1. Mantenha o Windows no SSD atual.
2. Instale o Bazzite em um segundo SSD interno, selecionando o dispositivo pelo modelo e capacidade.
3. Utilize o particionamento automático no SSD dedicado.
4. Confirme que o destino é o SSD do Bazzite, e não o SSD do Windows.
5. Conclua a instalação.

Em discos separados, o Bazzite e o Windows podem manter suas próprias partições EFI. A documentação recomenda utilizar o menu UEFI da placa-mãe para escolher o sistema, pois o GRUB pode não reconhecer corretamente todas as entradas de boot em discos diferentes.

### 4.2. Concluir a instalação

1. Revise o resumo de particionamento e confirme o destino.
2. Se desejar criptografia LUKS, configure-a somente depois de entender a senha necessária no boot e guardá-la em local seguro.
3. Crie o usuário e conclua conforme o [guia de instalação do Bazzite](../sistemas-operacionais/bazzite.md).
4. Reinicie e remova o pendrive quando solicitado.

Não utilize a ISO legada ou o particionamento manual neste procedimento sem conferir a documentação oficial correspondente. O fluxo documentado utiliza o particionamento automático da ISO atual.


## 5. Primeiro reinício e configuração inicial

1. No primeiro reinício, conclua o cadastro da chave Universal Blue se a tela de registro aparecer. Siga a seção 9 do [guia Bazzite](../sistemas-operacionais/bazzite.md).
2. Inicie o Bazzite e conclua as configurações de tela, idioma, teclado e usuário.
3. Atualize pelo Bazzite Updater ou com **ujust update**.
4. Confira a GPU NVIDIA:

~~~bash
nvidia-smi
~~~

5. **Se os sistemas compartilham o mesmo SSD:** execute o comando oficial para adicionar o Windows ao menu GRUB:

~~~bash
ujust regenerate-grub
~~~

6. Reinicie e confira se o GRUB apresenta Bazzite e Windows.
7. **Se estão em SSDs separados:** utilize preferencialmente o Boot Menu UEFI da placa-mãe. Não dependa exclusivamente do GRUB detectar o outro disco.

Se iniciar diretamente no Windows após instalar Bazzite, entre na UEFI e coloque a entrada Bazzite em primeiro lugar, ou utilize o Boot Menu.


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
- Bazzite inicia pelo disco, sem depender do pendrive.
- É possível escolher os dois sistemas pelo GRUB ou pelo menu UEFI da placa-mãe.
- A partição EFI do Windows continua presente e não foi formatada.
- As partições NTFS, MSR e Recovery do Windows permanecem intactas.
- O Secure Boot está no estado esperado para a distribuição escolhida.
- Drivers, resolução, áudio, rede e periféricos funcionam.
- A chave de recuperação do BitLocker continua guardada em local privado.
- O backup permanece disponível até que os dados e os dois sistemas tenham sido testados.

Depois de validar o dual boot, atualize o inventário conforme a **Etapa 6 — Atualizar este repositório** do Manual de Formatação.

## Fontes oficiais

- [Bazzite — Dual Boot Setup Guide](https://docs.bazzite.gg/General/Installation_Guide/dual_boot_setup_guide/)
- [Bazzite — Installation Guide](https://docs.bazzite.gg/General/Installation_Guide/install-guide/)
- [Bazzite — Secure Boot](https://docs.bazzite.gg/General/Installation_Guide/secure_boot/)
- [Bazzite — FAQ e requisitos](https://docs.bazzite.gg/General/FAQ/)
