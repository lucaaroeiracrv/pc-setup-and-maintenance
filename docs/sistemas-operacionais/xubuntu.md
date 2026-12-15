# Xubuntu 26.04 LTS — instalação

**Versão deste guia:** Xubuntu 26.04 LTS — **Resolute Raccoon**.  
**Ambiente gráfico:** Xfce 4.20.  
**Objetivo:** instalar o Xubuntu como único sistema operacional no disco selecionado, preparando a mídia de instalação a partir do Windows.

> [!CAUTION]
> A opção de apagar o disco remove **todo o conteúdo do dispositivo selecionado**, incluindo o Windows, programas, arquivos pessoais e todas as partições existentes nele. Faça backup dos arquivos importantes e confirme cuidadosamente qual disco será selecionado. Não prossiga se houver qualquer dúvida sobre o disco ou sobre os dados armazenados nele.

## 1. Escolher a versão e a imagem

O Xubuntu é uma variante oficial da família Ubuntu que utiliza o ambiente gráfico **Xfce**, conhecido por sua leveza, simplicidade e possibilidades de personalização.

Este guia utiliza o **Xubuntu 26.04 LTS (Resolute Raccoon)**, lançado em 23 de abril de 2026. Essa versão inclui o Xfce 4.20 e recebe atualizações de segurança e manutenção por três anos, até abril de 2029.

### Desktop ou Minimal?

A página oficial disponibiliza imagens diferentes:

| Imagem | Características | Recomendação |
|---|---|---|
| **Desktop** | Imagem padrão, permite iniciar uma sessão Live, testar o sistema e depois instalar. | Recomendada para a maioria dos usuários e utilizada neste manual. |
| **Minimal** | Imagem com um conjunto reduzido de aplicativos pré-instalados. | Para quem deseja começar com uma instalação mais enxuta e instalar manualmente os programas adicionais. |

Para seguir este guia, escolha **Desktop**.

**Links oficiais:**

- [Site oficial do Xubuntu](https://xubuntu.org/)
- [Download do Xubuntu](https://xubuntu.org/download/)
- [Xubuntu 26.04 — página da versão](https://xubuntu.org/release/26.04/)
- [Notas de lançamento do Xubuntu 26.04](https://xubuntu.org/releasedocs/26.04/release-notes/)
- [Documentação oficial do Xubuntu](https://docs.xubuntu.org/)

## 2. Baixar a imagem ISO

A imagem ISO contém os arquivos necessários para iniciar e instalar o Xubuntu.

1. Acesse a [página oficial de download](https://xubuntu.org/download/) ou diretamente o [servidor oficial de imagens do Xubuntu 26.04](https://cdimage.ubuntu.com/xubuntu/releases/26.04/release/).
2. Localize **Xubuntu 26.04.1 LTS**.
3. Escolha a imagem **Desktop — AMD64** para computadores convencionais com processadores Intel ou AMD de 64 bits.
4. Clique no arquivo ISO para iniciar o download.
5. Aguarde a conclusão.

O arquivo terá um nome semelhante a:

```text
xubuntu-26.04.1-desktop-amd64.iso
```

Não escolha a imagem Minimal neste manual. Ela possui um conjunto reduzido de aplicativos e não é a opção padrão que queremos documentar aqui.

## 3. Verificar a imagem ISO

Antes de criar o pendrive, confira se o arquivo baixado não foi corrompido ou modificado.

Na página oficial da imagem, baixe também:

- `SHA256SUMS`: contém os hashes das imagens.
- `SHA256SUMS.gpg`: assinatura digital do arquivo de hashes.

### 3.1. Conferir o SHA256 pelo Windows

1. Abra o menu Iniciar e procure por **PowerShell** ou **Terminal**.
2. Execute o comando abaixo, substituindo o caminho pelo local real da ISO:

   ```powershell
   Get-FileHash "C:\caminho\para\xubuntu-26.04.1-desktop-amd64.iso" -Algorithm SHA256
   ```

3. O PowerShell exibirá o resultado no campo `Hash`.
4. Abra o arquivo `SHA256SUMS` com o Bloco de Notas.
5. Localize a linha que contém o nome exato da ISO baixada.
6. Compare os valores.

Os valores precisam ser idênticos. Se forem diferentes, não utilize a ISO: baixe novamente e repita a verificação.

### 3.2. Conferir a assinatura GPG

A verificação SHA256 confirma que a ISO corresponde ao hash publicado. Para confirmar também a autenticidade do arquivo de hashes, é necessário verificar a assinatura GPG.

O Ubuntu mantém um procedimento oficial para validar a assinatura e a chave pública utilizada nas imagens de instalação:

[Ubuntu — Image integrity verification](https://documentation.ubuntu.com/security/software-integrity/image-verification/).

O procedimento pode ser realizado no Windows utilizando o WSL e o GnuPG, conforme explicado nessa documentação. Não aceite uma assinatura inválida nem uma impressão digital que não corresponda à chave oficial publicada pelo projeto.

## 4. Criar o pendrive inicializável pelo Windows

Para preparar o pendrive no Windows, utilizaremos o **Rufus**, ferramenta gratuita para gravar imagens ISO em dispositivos USB. A documentação do Xubuntu também lista o Rufus como uma opção para Windows.

**Antes de começar:**

- Separe um pendrive de pelo menos 8 GB.
- Copie para outro local todos os arquivos que ainda precisar.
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
3. Escolha o arquivo ISO do Xubuntu.
4. Confira novamente se o dispositivo selecionado é realmente o pendrive.

Se o botão apresentar **DOWNLOAD**, abra a seta ao lado e selecione **SELECT** para indicar o arquivo que já foi baixado.

### 4.3. Gravar a imagem

1. Mantenha inicialmente as demais opções padrão do Rufus.
2. Para computadores modernos, caso o pendrive não inicialize com as opções padrão, tente novamente utilizando **GPT** em **Partition scheme** e **UEFI (non CSM)** em **Target system**.
3. Clique em **START**.
4. Se o Rufus informar que encontrou uma imagem ISOHybrid, selecione **Write in ISO Image mode** e confirme.
5. Se o programa solicitar arquivos adicionais, aceite o download.
6. Leia o aviso de que os dados do dispositivo serão apagados.
7. Confira uma última vez se o dispositivo selecionado é o pendrive correto e confirme.
8. Aguarde a gravação terminar. Quando o estado indicar **READY**, clique em **CLOSE**.

Não remova o pendrive durante a gravação.

Depois do processo, o Windows pode exibir uma mensagem solicitando a formatação do pendrive ou dizendo que não consegue ler uma partição. Cancele a mensagem e **não formate o dispositivo**.

## 5. Iniciar o computador pelo pendrive

1. Mantenha o pendrive conectado.
2. Reinicie o computador.
3. Durante a inicialização, pressione a tecla que abre o menu de inicialização (*Boot Menu*).
4. Selecione o pendrive.
5. Aguarde o Xubuntu iniciar.

A tecla do Boot Menu varia conforme o fabricante. Algumas possibilidades são `F12`, `F11`, `F10`, `F8` e `Esc`. Observe as instruções exibidas durante a inicialização ou consulte o manual do fabricante.

Se o computador iniciar o Windows normalmente, reinicie e tente novamente, conferindo se o pendrive foi selecionado no menu.

## 6. Testar o Xubuntu na sessão Live


Ao iniciar pelo pendrive, o Xubuntu apresenta um menu com opções para experimentar ou instalar o sistema. Escolha **Try Xubuntu** para iniciar a sessão temporária.

A sessão Live permite utilizar o Xfce sem instalar o sistema no disco.

Antes de instalar, teste:

- Se a área de trabalho abre corretamente.
- Se o teclado, mouse e portas USB funcionam.
- Se a conexão com a internet está disponível.
- Se o áudio funciona.
- Se a resolução e a imagem do monitor estão corretas.
- Se os periféricos necessários são reconhecidos.

O Xubuntu também pode executar uma verificação da integridade da mídia durante a inicialização. Recomendamos aguardar essa verificação terminar, em vez de ignorá-la.

Se aparecer uma tela preta ou houver problema gráfico durante a inicialização, reinicie e procure uma opção de **safe graphics** no menu, quando disponível. Isso pode ajudar a iniciar o sistema em computadores nos quais o driver gráfico padrão apresenta incompatibilidade.

Quando terminar os testes, abra o ícone **Install Xubuntu** na área de trabalho para iniciar o instalador.

## 7. Instalar o Xubuntu

O Xubuntu 26.04 utiliza o fluxo tradicional do instalador do Xubuntu. As telas podem apresentar pequenas diferenças de acordo com a atualização da imagem, mas as etapas principais são as seguintes.

### 7.1. Escolher idioma

1. Abra **Install Xubuntu**.
2. Na tela de boas-vindas, selecione Português (Brasil), caso esteja disponível.
3. Clique em **Install Xubuntu** para começar.

### 7.2. Configurar o teclado

1. Selecione o layout correspondente ao teclado utilizado.
2. Utilize a opção **Detect Keyboard Layout**, se não souber qual variante escolher.
3. Teste caracteres, acentos e símbolos no campo de digitação.
4. Clique em continuar quando o layout estiver correto.

### 7.3. Conectar à internet

Se o instalador encontrar uma conexão Wi-Fi, poderá apresentar uma tela para conectar-se à rede.

Conecte-se quando possível. A internet permite baixar atualizações e componentes adicionais durante a instalação. Se não houver conexão disponível, o processo poderá continuar sem ela.

### 7.4. Atualizações e software de terceiros


A tela **Updates and other software** apresenta opções importantes:

- **Download updates while installing Xubuntu:** baixa atualizações durante a instalação, se houver conexão com a internet.
- **Install third-party software for graphics and Wi-Fi hardware and additional media formats:** permite instalar componentes adicionais, como drivers gráficos proprietários e codecs multimídia.

Recomendação: marque as duas opções quando houver conexão com a internet. Isso facilita a configuração inicial e pode evitar etapas adicionais depois da instalação.

### 7.5. Escolher o disco de instalação

<badge color="danger">Atenção: etapa que apaga os dados</badge>

Na tela **Installation type**, selecione:

**Erase disk and install Xubuntu**

Essa opção utiliza o disco inteiro para instalar o Xubuntu.

> [!CAUTION]
> Essa operação apaga todo o conteúdo do disco selecionado, incluindo o Windows, programas, arquivos pessoais e todas as partições existentes nele. Faça backup antes de continuar.

1. Confira o disco de destino.
2. Verifique o modelo e a capacidade do dispositivo.
3. Selecione a opção de apagar o disco e instalar o Xubuntu.
4. Se o instalador apresentar opções adicionais de criptografia ou gerenciamento de volumes, não altere configurações que não compreender. A configuração padrão é suficiente para a instalação descrita neste guia.
5. Clique em **Install Now** quando tiver certeza de que escolheu o disco correto.

O instalador apresentará uma confirmação das alterações que serão feitas no disco. Leia essa tela com atenção. Somente clique em **Continue** quando tiver certeza de que o dispositivo pode ser apagado.

As notas da versão Xubuntu 26.04 registram um problema conhecido no instalador relacionado à seleção de mais de uma partição raiz (`/`). Se a tela de resumo ou de particionamento apresentar uma configuração inesperada, interrompa a instalação e consulte as [notas oficiais da versão](https://xubuntu.org/releasedocs/26.04/release-notes/) antes de confirmar.

### 7.6. Configurar localização e fuso horário

1. Na tela **Where are you?**, informe sua cidade ou selecione a região no mapa.
2. Confira se o fuso horário está correto.
3. Clique em continuar.

Com internet, o instalador pode detectar a localização automaticamente.

### 7.7. Criar o usuário

Na tela **Who are you?**, preencha:

- **Your name:** nome exibido no sistema.
- **Your computer's name:** identificação do computador na rede.
- **Pick a username:** nome utilizado para entrar no Xubuntu.
- **Choose a password:** senha de acesso e autorização de operações administrativas.

Escolha uma senha forte e guarde-a em local seguro.

Quando houver a opção entre login automático e exigir senha, selecione a exigência de senha para proteger o acesso ao computador.

### 7.8. Confirmar e instalar

O instalador exibirá uma apresentação das etapas e começará a instalação em segundo plano.

1. Confira as informações apresentadas.
2. Confirme somente se o disco correto será apagado.
3. Aguarde a cópia dos arquivos e a configuração do sistema.
4. Não desligue o computador nem remova o pendrive durante a instalação.
5. Quando o instalador informar que terminou, escolha reiniciar.

## 8. Primeiro reinício

1. Quando o sistema solicitar a remoção da mídia de instalação, retire o pendrive.
2. Pressione `Enter`, caso solicitado.
3. Aguarde o computador iniciar pelo disco.
4. Entre com o usuário e a senha criados durante a instalação.

Se o computador iniciar novamente pelo pendrive, remova-o e reinicie.

## 9. Configuração inicial do Xubuntu

Depois de entrar no sistema, faça as configurações abaixo.

### 9.1. Atualizar o sistema

1. Abra o menu de aplicativos.
2. Procure por **Software Updater** ou **Atualizador de Programas**.
3. Aguarde a verificação de atualizações.
4. Instale as atualizações disponíveis.
5. Reinicie quando solicitado.

Também é possível atualizar pelo terminal:

```bash
sudo apt update
sudo apt upgrade
```

O primeiro comando atualiza a lista de pacotes; o segundo instala as atualizações disponíveis.

### 9.2. Conferir drivers, especialmente NVIDIA

O Xubuntu utiliza a mesma infraestrutura de drivers do Ubuntu. Para placas NVIDIA, prefira os drivers disponibilizados pelos repositórios oficiais.

1. Abra o Terminal pelo menu de aplicativos.
2. Confira os dispositivos que possuem drivers adicionais:

   ```bash
   ubuntu-drivers devices
   ```

3. Para instalar o driver recomendado, execute:

   ```bash
   sudo ubuntu-drivers install --recommended
   ```

4. Aguarde a conclusão e reinicie o computador.

Evite executar instaladores de drivers baixados diretamente de fontes desconhecidas. A Canonical recomenda utilizar a ferramenta `ubuntu-drivers` ou o aplicativo de drivers adicionais.

### 9.3. Conferir o idioma

1. Abra o menu de aplicativos.
2. Procure por **Language Support** ou **Suporte a Idiomas**.
3. Confira se Português (Brasil) está instalado.
4. Caso existam pacotes de idioma ausentes, instale-os.
5. Confira também a região e os formatos de data, hora e números.

### 9.4. Conferir os codecs multimídia

Se a opção de instalar software de terceiros foi marcada durante a instalação, o sistema já deverá contar com suporte adicional a determinados formatos de áudio e vídeo.

Caso algum formato continue sem funcionar, abra o Terminal e instale o pacote de extras:

```bash
sudo apt install ubuntu-restricted-extras
```

Durante a instalação, podem aparecer telas de confirmação de licença para determinados componentes. Leia as instruções antes de aceitar. Instale esse pacote somente se precisar dos formatos e componentes adicionais.

### 9.5. Conhecer o gerenciador de programas

O Xubuntu disponibiliza ferramentas para pesquisar, instalar e atualizar programas. O menu de aplicativos inclui a loja de software e utilitários de gerenciamento.

1. Abra o menu de aplicativos.
2. Procure por **App Center** ou **Software**.
3. Pesquise o programa desejado.
4. Confira a descrição e a origem do pacote.
5. Instale e autorize a operação quando solicitado.

Prefira os repositórios oficiais e fontes confiáveis. Evite adicionar repositórios desconhecidos ou executar comandos de instalação encontrados em sites sem verificar sua procedência.

### 9.6. Configurar o ambiente Xfce

O Xubuntu utiliza o Xfce 4.20. Suas principais opções estão reunidas no **Settings Manager** (Gerenciador de Configurações).

Recomenda-se conferir:

- **Appearance:** temas, ícones e aparência das janelas.
- **Display:** resolução, orientação e taxa de atualização do monitor.
- **Panel:** posição, tamanho e itens dos painéis.
- **Window Manager:** comportamento e decoração das janelas.
- **Keyboard:** layout e atalhos.
- **Mouse and Touchpad:** velocidade, aceleração e comportamento do apontador.
- **Power Manager:** suspensão, tela e economia de energia.
- **Session and Startup:** aplicativos iniciados junto com o sistema.

O Xfce permite personalizar painéis e menus sem exigir extensões complexas. O menu Whisker pode ser utilizado para localizar aplicativos e configurações.

Faça as alterações de acordo com sua preferência e evite instalar temas ou plugins de fontes desconhecidas.

### 9.7. Configurar snapshots e backups

É importante separar a recuperação do sistema do backup de arquivos pessoais. São duas necessidades diferentes.

#### Timeshift — snapshots do sistema

O Timeshift permite criar snapshots do sistema para restaurar arquivos e configurações do sistema em caso de problemas. Ele não substitui o backup de documentos pessoais.

Para instalar:

```bash
sudo apt install timeshift
```

Depois:

1. Abra o Timeshift pelo menu.
2. Selecione o tipo **RSYNC**.
3. Escolha o dispositivo onde os snapshots serão armazenados.
4. Defina a frequência e a quantidade de snapshots.
5. Conclua a configuração e crie o primeiro snapshot depois de atualizar o sistema.

Sempre que possível, utilize um dispositivo separado para armazenar os snapshots. Se eles ficarem apenas no mesmo disco do sistema, uma falha desse disco poderá comprometer ambos.

#### Déjà Dup — backup de arquivos pessoais

O Déjà Dup permite criar cópias de segurança de documentos e arquivos pessoais, com opção de agendamento e criptografia.

Para instalar:

```bash
sudo apt install deja-dup
```

Depois:

1. Abra **Backups** ou **Déjà Dup** pelo menu.
2. Escolha as pastas pessoais que deseja proteger.
3. Defina um destino de backup, preferencialmente um disco externo, servidor ou serviço de nuvem.
4. Configure a frequência.
5. Ative a criptografia, caso deseje proteger o conteúdo armazenado no destino.

O Déjà Dup protege arquivos pessoais, mas não cria uma imagem completa do sistema. Timeshift e Déjà Dup são ferramentas complementares.

### 9.8. Conferência final

Antes de considerar a instalação concluída, confira:

- O computador inicia diretamente no Xubuntu sem depender do pendrive.
- O idioma, teclado e fuso horário estão corretos.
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

## Fontes e documentação

- [Site oficial do Xubuntu](https://xubuntu.org/)
- [Download do Xubuntu](https://xubuntu.org/download/)
- [Xubuntu 26.04 — página da versão](https://xubuntu.org/release/26.04/)
- [Servidor oficial de imagens do Xubuntu 26.04](https://cdimage.ubuntu.com/xubuntu/releases/26.04/release/)
- [Notas de lançamento do Xubuntu 26.04](https://xubuntu.org/releasedocs/26.04/release-notes/)
- [Documentação oficial de instalação do Xubuntu](https://docs.xubuntu.org/user/C/installation.html)
- [Verificação da integridade da imagem ISO do Ubuntu](https://documentation.ubuntu.com/security/software-integrity/image-verification/)
- [Criar um pendrive inicializável pelo Windows com Rufus](https://ubuntu.com/desktop/docs/en/26.04/how-to/create-a-bootable-usb-stick/)
- [Rufus — site oficial](https://rufus.ie/)
- [Instalar drivers NVIDIA](https://ubuntu.com/desktop/docs/en/26.04/how-to/graphics/install-nvidia-drivers/)
- [Pacote Timeshift](https://packages.ubuntu.com/resolute/timeshift)
- [Pacote Déjà Dup](https://packages.ubuntu.com/resolute/deja-dup)
- [Déjà Dup — site do projeto GNOME](https://apps.gnome.org/DejaDup/)
