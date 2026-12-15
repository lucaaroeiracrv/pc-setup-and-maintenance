# Ubuntu Desktop 26.04 LTS — instalação

**Versão deste guia:** Ubuntu 26.04 LTS — **Resolute Raccoon**.  
**ISO de referência:** Ubuntu 26.04.1 LTS, atualmente disponibilizada na página oficial de download.  
**Objetivo:** instalar o Ubuntu Desktop padrão, com ambiente GNOME, como único sistema operacional no disco selecionado. A mídia de instalação será preparada a partir do Windows.

> [!CAUTION]
> A opção de instalação descrita neste guia apaga **todo o conteúdo do disco selecionado**, incluindo o Windows, programas, arquivos pessoais e todas as partições existentes nele. Faça backup dos arquivos importantes e confirme cuidadosamente qual disco será selecionado. Não prossiga se houver qualquer dúvida sobre o disco ou sobre os dados armazenados nele.

## 1. Escolher a versão e a edição

Este manual é destinado ao **Ubuntu Desktop 26.04 LTS (Resolute Raccoon)**, lançado em 23 de abril de 2026. A versão LTS recebe cinco anos de atualizações de segurança e manutenção gratuitas, com suporte padrão até abril de 2031.

Na página oficial de download, a imagem mais recente desta versão é a **26.04.1 LTS**. O sufixo `.1` identifica uma atualização pontual da versão LTS, que reúne correções e atualizações disponibilizadas desde o lançamento inicial. É a imagem recomendada para uma nova instalação.

O Ubuntu também possui versões intermediárias e outras variantes (*flavors*), como Kubuntu, Xubuntu e Lubuntu, que utilizam ambientes gráficos diferentes. Este manual cobre somente o **Ubuntu Desktop padrão**, que utiliza o ambiente GNOME.

**Links oficiais:**

- [Site oficial do Ubuntu](https://ubuntu.com/)
- [Download do Ubuntu Desktop](https://ubuntu.com/download/desktop)
- [Notas de lançamento do Ubuntu 26.04 LTS](https://documentation.ubuntu.com/release-notes/26.04/)
- [Documentação do Ubuntu Desktop 26.04](https://ubuntu.com/desktop/docs/en/26.04/)

## 2. Baixar a imagem ISO

A imagem ISO contém os arquivos necessários para iniciar e instalar o Ubuntu.

1. Abra a [página oficial de download do Ubuntu Desktop](https://ubuntu.com/download/desktop).
2. Localize **Ubuntu 26.04.1 LTS — Resolute Raccoon**.
3. Para computadores convencionais com processador Intel ou AMD de 64 bits, escolha a opção **Intel or AMD 64-bit architecture (AMD64)**.
4. A opção **ARM 64-bit architecture (ARM64)** é destinada a computadores e dispositivos que utilizam processadores ARM. Não escolha essa imagem para um PC convencional Intel ou AMD.
5. Clique em Download e aguarde a conclusão.

O arquivo para computadores convencionais terá um nome semelhante a:

```text
ubuntu-26.04.1-desktop-amd64.iso
```

Não extraia o conteúdo nem tente executar o arquivo no Windows. Ele será utilizado para criar o pendrive inicializável.

### Requisitos de referência

A página oficial informa os seguintes requisitos recomendados para o Ubuntu Desktop 26.04:

- Processador dual-core de 2 GHz ou superior.
- 6 GB de memória RAM.
- 25 GB de espaço livre em disco.
- Porta USB ou unidade de DVD para a mídia de instalação.
- Conexão com a internet, que é útil durante a instalação.

Confira os [requisitos oficiais](https://ubuntu.com/download/desktop) antes de instalar em um computador com características diferentes.

## 3. Verificar a imagem ISO

A verificação ajuda a garantir que a imagem baixada não foi corrompida ou modificada.

O Ubuntu disponibiliza:

- **SHA256SUMS:** arquivo com os hashes das imagens de instalação.
- **SHA256SUMS.gpg:** assinatura digital do arquivo de hashes.
- **ubuntu.gpg:** conjunto de chaves públicas utilizado para verificar a assinatura.

A conferência completa possui duas partes: verificar a assinatura do arquivo de hashes e, depois, comparar o SHA256 da ISO com o valor autenticado.

### 3.1. Conferência rápida do SHA256 pelo Windows

1. Abra o menu Iniciar e procure por **PowerShell** ou **Terminal**.
2. Execute o comando abaixo, substituindo o caminho pelo local real do arquivo baixado:

   ```powershell
   Get-FileHash "C:\caminho\para\ubuntu-26.04.1-desktop-amd64.iso" -Algorithm SHA256
   ```

3. O PowerShell exibirá um valor chamado `Hash`.
4. Abra o arquivo `SHA256SUMS`, baixado da mesma página de lançamento, com o Bloco de Notas.
5. Localize a linha que contém o nome exato da ISO.
6. Compare os valores: o hash calculado pelo Windows deve ser idêntico ao valor da linha correspondente.

Essa comparação verifica se a ISO corresponde ao hash publicado. Para também confirmar a autenticidade do arquivo `SHA256SUMS`, continue com a verificação GPG.

### 3.2. Verificação completa da assinatura GPG usando WSL

O procedimento oficial do Ubuntu utiliza GnuPG e ferramentas de linha de comando. No Windows, podemos executá-lo pelo **WSL (Windows Subsystem for Linux)**.

Caso o WSL ainda não esteja instalado:

1. Abra o PowerShell como administrador.
2. Execute:

   ```powershell
   wsl --install
   ```

3. Reinicie o Windows se for solicitado.
4. Abra a distribuição Ubuntu instalada pelo WSL e conclua a criação do usuário, caso seja a primeira execução.

Agora, no terminal do WSL:

1. Instale as ferramentas necessárias:

   ```bash
   sudo apt update
   sudo apt install gnupg curl ubuntu-keyring
   ```

2. Crie uma pasta para a verificação e acesse-a:

   ```bash
   mkdir -p ~/verificar-ubuntu
   cd ~/verificar-ubuntu
   ```

3. Copie a ISO baixada no Windows para essa pasta. Substitua o caminho pelo nome de usuário e pela localização reais do arquivo:

   ```bash
   cp /mnt/c/Users/SEU_USUARIO/Downloads/ubuntu-26.04.1-desktop-amd64.iso .
   ```

4. Baixe o conjunto de chaves públicas oficial do Ubuntu:

   ```bash
   curl -o ubuntu.gpg https://archive.ubuntu.com/ubuntu/project/ubuntu-archive-keyring.gpg
   ```

5. Liste as chaves disponíveis no arquivo:

   ```bash
   gpg --no-default-keyring --keyring ./ubuntu.gpg --list-keys
   ```

6. Confira a impressão digital (*fingerprint*) da chave identificada como **Ubuntu CD Image Automatic Signing Key (2012)**. O valor publicado na documentação de segurança do Ubuntu é:

   ```text
   8439 38DF 228D 22F7 B374 2BC0 D94A A3F0 EFE2 1092
   ```

   Não prossiga caso a impressão digital não corresponda. A chave pública precisa ser validada antes de ser utilizada.

7. Baixe os arquivos de hashes e a assinatura referentes à versão 26.04.1:

   ```bash
   curl -O https://releases.ubuntu.com/26.04.1/SHA256SUMS
   curl -O https://releases.ubuntu.com/26.04.1/SHA256SUMS.gpg
   ```

8. Verifique a assinatura do arquivo de hashes:

   ```bash
   gpgv --keyring ./ubuntu.gpg ./SHA256SUMS.gpg ./SHA256SUMS
   ```

   A saída deve indicar uma assinatura válida (*Good signature*) da chave de assinatura de imagens do Ubuntu.

9. Confira o hash da ISO:

   ```bash
   sha256sum -c --ignore-missing ./SHA256SUMS
   ```

   O resultado esperado para a imagem baixada é `ubuntu-26.04.1-desktop-amd64.iso: OK`.

Se a assinatura for inválida, a impressão digital não corresponder ou a soma SHA256 apresentar falha, não utilize a ISO. Baixe novamente os arquivos e repita a verificação.

A documentação oficial detalha o processo e as formas de validar a chave pública: [Ubuntu — Image integrity verification](https://documentation.ubuntu.com/security/software-integrity/image-verification/).

## 4. Criar o pendrive inicializável pelo Windows

A documentação oficial do Ubuntu utiliza o **Rufus** para preparar um pendrive inicializável no Windows.

**Antes de começar:**

- Separe um pendrive de pelo menos 8 GB.
- Copie para outro local os arquivos que ainda precisar, pois o dispositivo será apagado.
- Conecte o pendrive ao computador.
- Tenha em mãos a ISO já baixada e verificada.

> [!CAUTION]
> A gravação apaga todos os dados do dispositivo selecionado. Confira o nome e a capacidade do pendrive antes de iniciar. Não selecione um HD ou SSD por engano.

### 4.1. Baixar e abrir o Rufus

1. Acesse o [site oficial do Rufus](https://rufus.ie/).
2. Baixe a versão mais recente compatível com o Windows.
3. Execute o programa.
4. Se for solicitado, permita que o Rufus procure atualizações.

### 4.2. Selecionar a ISO e o pendrive

1. Em **Device**, selecione o pendrive correto.
2. Em **Boot selection**, clique em **SELECT**.
3. Localize e selecione o arquivo `ubuntu-26.04.1-desktop-amd64.iso`.
4. Confirme que o dispositivo selecionado em **Device** continua sendo o pendrive que pode ser apagado.

Se o botão de seleção exibir **DOWNLOAD**, abra a seta ao lado e escolha **SELECT** para selecionar a ISO já baixada.

### 4.3. Conferir as opções e gravar

1. Mantenha inicialmente as demais opções padrão do Rufus. A documentação do Ubuntu recomenda não modificar essas opções sem necessidade.
2. Caso o pendrive não consiga inicializar em um computador moderno, tente novamente com **Partition scheme: GPT** e **Target system: UEFI (non CSM)**.
3. Clique em **START**.
4. Se o Rufus identificar a imagem como ISOHybrid, escolha **Write in ISO Image mode** e confirme.
5. Se o programa solicitar arquivos adicionais, selecione **Yes** para permitir o download.
6. Leia o aviso de que todos os dados do pendrive serão apagados.
7. Confira uma última vez o dispositivo selecionado e confirme.
8. Aguarde a gravação terminar.
9. Quando o estado indicar **READY**, clique em **CLOSE**.

Não remova o pendrive enquanto a gravação estiver em andamento.

Depois da gravação, o Windows pode exibir uma mensagem solicitando a formatação do dispositivo ou informando que não consegue ler uma partição. Cancele a mensagem e **não formate o pendrive**. Ele foi preparado para iniciar outro sistema operacional.

## 5. Iniciar o computador pelo pendrive

1. Mantenha o pendrive conectado.
2. Reinicie o computador.
3. Durante a inicialização, pressione a tecla que abre o menu de inicialização (*Boot Menu*).
4. No menu, selecione o pendrive.
5. Aguarde o Ubuntu iniciar.

Em computadores, a tecla `F12` é bastante comum. Outras possibilidades são `Esc`, `F2` e `F10`, dependendo do fabricante. Observe as mensagens exibidas na inicialização ou consulte o manual do equipamento.

Se o computador iniciar o Windows normalmente, reinicie e tente novamente, conferindo se o pendrive foi selecionado no Boot Menu.

## 6. Testar o Ubuntu antes de instalar

O instalador do Ubuntu permite experimentar o sistema antes de instalá-lo no disco.

Siga as primeiras telas:

1. Selecione o idioma.
2. Configure os recursos de acessibilidade, se necessário.
3. Selecione o layout do teclado.
4. Conecte-se à internet, se possível. A conexão é opcional, mas permite baixar atualizações e drivers adicionais durante a instalação.
5. Quando aparecer a escolha entre experimentar e instalar, selecione **Try Ubuntu**.

A sessão temporária permite utilizar o Ubuntu sem modificar a instalação existente no disco.

Antes de instalar, teste:

- Interface gráfica e funcionamento geral.
- Teclado e mouse.
- Conexão com a internet.
- Áudio.
- Resolução e imagem do monitor.
- Portas USB e periféricos.

A sessão pode ser mais lenta que o sistema instalado, pois está sendo executada pelo pendrive. Quando terminar os testes, clique no atalho **Install Ubuntu** na área de trabalho para voltar ao instalador.

> [!WARNING]
> Se o instalador apresentar um aviso relacionado a **Intel RST (Rapid Storage Technology)** ou não conseguir identificar o disco, interrompa o procedimento. Não altere opções de RST/AHCI por tentativa. Consulte a documentação específica do Ubuntu e do fabricante antes de modificar essas configurações.

## 7. Instalar o Ubuntu

O instalador do Ubuntu 26.04 LTS possui algumas escolhas importantes. A ordem ou a aparência de determinadas telas pode variar ligeiramente conforme as atualizações.

### 7.1. Escolher o tipo de instalação

Na tela de tipo de instalação, selecione **Interactive installation**.

Essa é a instalação guiada, recomendada para a maioria dos usuários. A opção automatizada é destinada a instalações preparadas previamente por meio de arquivos de configuração.

### 7.2. Selecionar os aplicativos

O instalador oferece duas opções:

| Opção | O que inclui |
|---|---|
| **Default selection** | Aplicativos essenciais para começar a usar o Ubuntu. Outros podem ser instalados depois pelo App Center. |
| **Extended selection** | Inclui aplicativos adicionais, ferramentas de escritório e utilitários. |

Recomendação: selecione **Default selection**. Isso mantém a instalação inicial mais enxuta e permite adicionar os programas necessários posteriormente.

### 7.3. Habilitar software de terceiros

O instalador oferece duas opções de software adicional:

- Drivers de terceiros para melhorar o suporte a determinados componentes, incluindo placas gráficas NVIDIA.
- Suporte a formatos adicionais de áudio e vídeo.

A documentação oficial recomenda habilitar as duas opções. Marque ambas para facilitar a configuração inicial do sistema.

### 7.4. Escolher o disco de instalação

Na tela de configuração do disco, selecione:

**Erase disk and install Ubuntu**

Essa opção utiliza o espaço inteiro do disco selecionado para instalar o Ubuntu.

> [!CAUTION]
> **Essa operação apaga o disco inteiro.** Se o Windows estiver instalado no disco selecionado, ele será removido junto com os programas, arquivos pessoais, partições e demais dados armazenados naquele disco. Faça backup antes de continuar.

Se houver mais de um disco no computador, confira cuidadosamente o modelo e a capacidade do dispositivo selecionado. Não prossiga se houver dúvida sobre qual disco será apagado.

### 7.5. Criptografia do disco (opcional)

O Ubuntu oferece opções de criptografia para proteger os dados armazenados no disco.

A opção **Encrypt with a passphrase** exige uma frase secreta para desbloquear os dados durante a inicialização. A documentação oficial a recomenda para quem deseja utilizar criptografia.

Se ativar a criptografia:

- Crie uma frase secreta forte.
- Guarde-a em local seguro, fora do computador.
- Não a esqueça: sem ela, os dados criptografados não poderão ser recuperados.

O Ubuntu também oferece criptografia apoiada por hardware em computadores compatíveis. Se não conhece essas opções ou não precisa de criptografia de disco, mantenha a configuração desativada.

### 7.6. Criar o usuário

Preencha os campos solicitados:

- **Your name:** nome que será exibido no sistema.
- **Your computer's name:** identificação do computador na rede.
- **Pick a username:** nome utilizado para entrar no sistema.
- **Choose a password:** senha de acesso e autorização de operações administrativas.

Escolha uma senha forte e guarde-a em local seguro.

Quando houver a opção de entrar automaticamente ou exigir senha, selecione **Require my password to log in** para proteger o acesso ao computador.

### 7.7. Selecionar o fuso horário

Selecione sua localização no mapa e confira se o fuso horário está correto. Com conexão à internet, o instalador pode detectar a localização automaticamente.

### 7.8. Revisar e confirmar

Antes de instalar, o Ubuntu apresenta um resumo das configurações escolhidas.

Confira:

- Idioma e teclado.
- Disco selecionado.
- Opções de software.
- Criptografia, caso tenha sido ativada.
- Dados do usuário e fuso horário.

Confirme somente quando tiver certeza de que o disco selecionado pode ser apagado.

Clique em **Install** e aguarde a cópia dos arquivos e a configuração do sistema. Não desligue o computador nem remova o pendrive durante esse processo.

## 8. Primeiro reinício

Quando a instalação terminar:

1. Clique em **Restart Now**.
2. Aguarde a solicitação para remover a mídia de instalação.
3. Retire o pendrive.
4. Pressione `Enter`, caso solicitado.
5. Aguarde o Ubuntu iniciar pelo disco.
6. Entre utilizando o usuário e a senha criados durante a instalação.

Caso tenha ativado a criptografia, informe a frase secreta para desbloquear o disco antes de iniciar o sistema.

## 9. Configuração inicial do Ubuntu

Depois da primeira inicialização, o Ubuntu apresenta o aplicativo **Initial Setup**, que permite concluir algumas preferências.

### 9.1. Configurar privacidade e aparência

O assistente inicial pode apresentar opções para:

- **Location Services:** permitir que aplicativos compatíveis utilizem informações de localização.
- **Device Information:** optar por compartilhar informações do dispositivo com a Canonical para ajudar a melhorar o Ubuntu. O compartilhamento não é habilitado por padrão.
- **Appearance:** escolher o esquema de cores e a aparência do ambiente.
- **App Center:** abrir a loja para pesquisar e instalar aplicativos adicionais.

Analise cada opção e escolha de acordo com sua preferência. As configurações de localização e aparência podem ser alteradas posteriormente em Configurações.

### 9.2. Atualizar o sistema

É importante instalar as atualizações disponíveis logo após a instalação.

**Pela interface gráfica:**

1. Abra o menu de aplicativos.
2. Procure por **Software Updater** ou **Atualizador de Programas**.
3. Aguarde a verificação de atualizações.
4. Instale as atualizações disponíveis.
5. Reinicie o computador quando solicitado.

**Pelo terminal:**

1. Pressione `Ctrl + Alt + T` para abrir o Terminal.
2. Execute:

   ```bash
   sudo apt update
   ```

3. Depois da atualização da lista de pacotes, execute:

   ```bash
   sudo apt upgrade
   ```

4. Digite `Y` e pressione `Enter` se for solicitada confirmação.
5. Reinicie o computador caso alguma atualização solicite.

O comando `apt update` atualiza a lista de pacotes disponíveis; `apt upgrade` instala as atualizações.

### 9.3. Conferir os drivers, especialmente NVIDIA

O Ubuntu já inclui suporte a diversos componentes. Para placas NVIDIA, é importante utilizar os drivers fornecidos pelos pacotes oficiais do Ubuntu, evitando baixar e executar instaladores aleatórios diretamente do site da NVIDIA.

Se o computador possuir uma GPU NVIDIA e o driver proprietário ainda não tiver sido instalado durante a instalação:

1. Abra o Terminal.
2. Execute:

   ```bash
   sudo ubuntu-drivers install --recommended
   ```

3. Aguarde a instalação.
4. Reinicie o computador.

Esse comando instala o driver recomendado para o hardware detectado.

**Observação sobre a interface gráfica:** no Ubuntu 26.04, o aplicativo antigo **Software & Updates** não vem instalado por padrão. Para recuperar a interface gráfica de drivers adicionais, instale:

```bash
sudo apt install software-properties-gtk
```

Depois, procure por **Additional Drivers** no menu e confira as opções disponíveis. Não instale versões de fontes desconhecidas nem escolha um driver manualmente sem necessidade.

### 9.4. Conferir o idioma

O idioma escolhido durante a instalação já é instalado junto com o inglês. Mesmo assim, podemos conferir se os pacotes de tradução e recursos adicionais estão completos.

1. Abra **Settings (Configurações)**.
2. Entre em **System → Region & Language**.
3. Acesse **Manage Installed Languages** ou procure por **Language Support** no menu.
4. Selecione **Install / Remove Languages**.
5. Confira se Português (Brasil) está instalado.
6. Instale os componentes ausentes, caso sejam apresentados.

Os pacotes de idioma podem incluir traduções, dicionários para correção ortográfica, fontes e métodos de entrada.

### 9.5. Conferir os formatos multimídia

Se as opções de software de terceiros foram marcadas durante a instalação, o Ubuntu já deverá contar com suporte adicional a determinados formatos de áudio e vídeo.

Teste a reprodução de arquivos multimídia. Caso algum formato específico não funcione, consulte a documentação oficial antes de instalar pacotes adicionais.

### 9.6. Instalar programas pelo App Center

O **App Center** é a loja de aplicativos do Ubuntu. Ele permite pesquisar, instalar, remover e atualizar programas.

O Ubuntu utiliza principalmente dois formatos de aplicativos:

- **Snap:** pacotes distribuídos pelo sistema Snap.
- **DEB:** pacotes dos repositórios do Ubuntu e de alguns desenvolvedores.

Prefira instalar programas pelo App Center ou pelos repositórios oficiais. Tenha cuidado ao adicionar repositórios de terceiros ou instalar pacotes baixados de sites desconhecidos.

### 9.7. Configurar snapshots e backups

Assim como no Linux Mint, é importante preparar uma forma de recuperação do sistema e proteger os arquivos pessoais. São duas necessidades diferentes, por isso podemos utilizar ferramentas complementares.

#### Timeshift — snapshots do sistema

O Timeshift permite criar snapshots dos arquivos e configurações do sistema para restaurar um estado anterior em caso de problemas. Ele não substitui o backup dos documentos pessoais.

O Timeshift não é parte obrigatória da instalação padrão do Ubuntu, mas está disponível nos repositórios do Ubuntu 26.04.

Para instalar:

```bash
sudo apt install timeshift
```

Depois:

1. Abra o Timeshift pelo menu.
2. Selecione o tipo **RSYNC**.
3. Escolha o dispositivo onde os snapshots serão armazenados.
4. Defina a frequência e a quantidade de snapshots.
5. Conclua a configuração e crie o primeiro snapshot depois de atualizar e configurar o sistema.

Sempre que possível, escolha um dispositivo separado para armazenar os snapshots. Se eles ficarem somente no mesmo disco do sistema, uma falha desse disco poderá comprometer tanto o sistema quanto os snapshots.

#### Déjà Dup — backup de arquivos pessoais

O Déjà Dup é uma ferramenta voltada para backup de documentos e arquivos pessoais. Ele oferece cópias incrementais, criptografia e agendamento, podendo utilizar destinos locais, remotos ou na nuvem.

Para instalar:

```bash
sudo apt install deja-dup
```

Depois:

1. Abra **Backups** ou **Déjà Dup** pelo menu.
2. Escolha as pastas pessoais que deseja proteger.
3. Defina um destino de backup, preferencialmente um disco externo, servidor ou serviço de nuvem.
4. Configure a frequência dos backups.
5. Ative a criptografia, caso deseje proteger o conteúdo armazenado no destino.

O Déjà Dup protege arquivos pessoais, mas não cria uma imagem completa do sistema. Timeshift e Déjà Dup são ferramentas complementares, não substitutas uma da outra.

### 9.8. Conferência final

Antes de considerar a instalação concluída, confira:

- O computador inicia diretamente no Ubuntu sem depender do pendrive.
- O idioma, o teclado e o fuso horário estão corretos.
- A conexão com a internet funciona.
- Áudio, vídeo, resolução e periféricos estão funcionando.
- As atualizações foram instaladas.
- Os drivers necessários estão instalados.
- Os aplicativos essenciais foram instalados.
- O Timeshift e/ou Déjà Dup estão configurados, caso deseje utilizá-los.

Para registrar a versão instalada, abra o Terminal e execute:

```bash
lsb_release -a
```

Guarde as informações da versão e eventuais ajustes realizados para facilitar futuras manutenções.

## Fontes e documentação oficial

- [Site oficial do Ubuntu](https://ubuntu.com/)
- [Download do Ubuntu Desktop](https://ubuntu.com/download/desktop)
- [Ubuntu 26.04.1 LTS — imagens de instalação](https://releases.ubuntu.com/26.04.1/)
- [Notas de lançamento do Ubuntu 26.04 LTS](https://documentation.ubuntu.com/release-notes/26.04/)
- [Documentação do Ubuntu Desktop 26.04](https://ubuntu.com/desktop/docs/en/26.04/)
- [Tutorial oficial de instalação do Ubuntu 26.04](https://ubuntu.com/desktop/docs/en/26.04/tutorial/install-ubuntu-desktop/)
- [Verificação da integridade da imagem ISO](https://documentation.ubuntu.com/security/software-integrity/image-verification/)
- [Criar um pendrive inicializável no Windows com Rufus](https://ubuntu.com/desktop/docs/en/26.04/tutorial/install-ubuntu-desktop/#create-a-bootable-usb-stick)
- [Rufus — site oficial](https://rufus.ie/)
- [Instalar drivers NVIDIA no Ubuntu](https://ubuntu.com/desktop/docs/en/26.04/how-to/graphics/install-nvidia-drivers/)
- [Instalar idiomas](https://ubuntu.com/desktop/docs/en/26.04/how-to/software/install-languages/)
- [Instalar e remover programas](https://ubuntu.com/desktop/docs/en/26.04/how-to/software/)
- [Pacote Timeshift no Ubuntu 26.04](https://packages.ubuntu.com/resolute/timeshift)
- [Pacote Déjà Dup no Ubuntu 26.04](https://packages.ubuntu.com/resolute/deja-dup)
- [Déjà Dup — site do projeto GNOME](https://apps.gnome.org/DejaDup/)
