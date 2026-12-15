# Kubuntu 26.04 LTS — instalação

**Versão deste guia:** Kubuntu 26.04 LTS — **Resolute Raccoon**.  
**Ambiente gráfico:** KDE Plasma 6.6.  
**Objetivo:** instalar o Kubuntu como único sistema operacional no disco selecionado, preparando a mídia de instalação a partir do Windows.

> [!CAUTION]
> A instalação com a opção de apagar o disco remove **todo o conteúdo do dispositivo selecionado**, incluindo o Windows, programas, arquivos pessoais e todas as partições existentes nele. Faça backup dos arquivos importantes e confirme cuidadosamente qual disco será selecionado. Não prossiga se houver qualquer dúvida sobre o disco ou sobre os dados armazenados nele.

## 1. Escolher a versão

O Kubuntu é uma variante oficial da família Ubuntu que utiliza o ambiente gráfico **KDE Plasma**, em vez do GNOME utilizado no Ubuntu Desktop padrão.

Este guia utiliza o **Kubuntu 26.04 LTS (Resolute Raccoon)**, lançado em 23 de abril de 2026. A versão traz o KDE Plasma 6.6 e recebe atualizações de segurança e manutenção até abril de 2029.

O projeto também publica versões intermediárias, que recebem suporte por um período menor. Para uma instalação voltada ao uso diário e à estabilidade, recomendamos a versão LTS.

**Links oficiais:**

- [Site oficial do Kubuntu](https://kubuntu.org/)
- [Download do Kubuntu](https://kubuntu.org/download/)
- [Notas de lançamento do Kubuntu 26.04 LTS](https://kubuntu.org/news/kubuntu-26-04-release-notes/)
- [Documentação oficial de instalação](https://help.ubuntu.com/community/GraphicalInstall/Kubuntu)

## 2. Baixar a imagem ISO

A imagem ISO contém os arquivos necessários para iniciar e instalar o Kubuntu.

1. Acesse a [página oficial de download](https://kubuntu.org/download/).
2. Localize **Kubuntu 26.04 LTS**.
3. Para computadores convencionais com processador Intel ou AMD de 64 bits, escolha a imagem **AMD64**.
4. Clique no link da versão LTS para acessar o servidor oficial de imagens.
5. Baixe o arquivo ISO e aguarde a conclusão.

O arquivo terá um nome semelhante a:

```text
kubuntu-26.04.1-desktop-amd64.iso
```

O número da atualização pontual pode mudar quando o projeto publicar novas imagens. Utilize sempre o arquivo disponibilizado pela página oficial, sem procurar ISOs antigas em sites de terceiros.

## 3. Verificar a imagem ISO

Antes de criar o pendrive, confira se o arquivo baixado não foi corrompido ou modificado.

O servidor de imagens do Ubuntu disponibiliza os arquivos:

- `SHA256SUMS`: contém os hashes das imagens.
- `SHA256SUMS.gpg`: assinatura digital do arquivo de hashes.

### 3.1. Conferir o SHA256 pelo Windows

1. Na página da imagem do Kubuntu, baixe também os arquivos `SHA256SUMS` e `SHA256SUMS.gpg`.
2. Abra o menu Iniciar e procure por **PowerShell** ou **Terminal**.
3. Execute o comando abaixo, substituindo o caminho pelo local real da ISO:

   ```powershell
   Get-FileHash "C:\caminho\para\kubuntu-26.04.1-desktop-amd64.iso" -Algorithm SHA256
   ```

4. Abra o arquivo `SHA256SUMS` com o Bloco de Notas.
5. Localize a linha referente ao nome exato da ISO baixada.
6. Compare o hash calculado pelo Windows com o valor dessa linha.

Os valores precisam ser idênticos. Se forem diferentes, não utilize a ISO: baixe novamente o arquivo e repita a verificação.

### 3.2. Conferir a assinatura GPG

A comparação SHA256 confirma que a ISO corresponde ao hash publicado. Para confirmar também a autenticidade do arquivo de hashes, verifique a assinatura GPG.

O Ubuntu mantém um procedimento oficial para validar as imagens de instalação, incluindo a obtenção e a conferência da chave pública:

[Ubuntu — Image integrity verification](https://documentation.ubuntu.com/security/software-integrity/image-verification/).

O procedimento pode ser realizado no Windows utilizando o WSL e o GnuPG, conforme explicado nessa documentação. Não aceite uma assinatura inválida nem uma impressão digital que não corresponda à chave oficial publicada pelo projeto.

## 4. Criar o pendrive inicializável pelo Windows

Para preparar o pendrive no Windows, utilizaremos o **Rufus**, ferramenta gratuita para gravar imagens ISO em dispositivos USB.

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
3. Escolha o arquivo ISO do Kubuntu.
4. Confira novamente se o dispositivo selecionado é realmente o pendrive.

Se o botão apresentar **DOWNLOAD**, abra a seta ao lado e selecione **SELECT** para indicar a ISO que já foi baixada.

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
4. Selecione o pendrive na lista.
5. Quando houver mais de uma entrada, selecione a correspondente ao modo de inicialização utilizado pelo computador. Em equipamentos configurados em UEFI, normalmente será a entrada identificada como **UEFI**.
6. Aguarde o Kubuntu iniciar.

A tecla do Boot Menu varia conforme o fabricante. Algumas possibilidades são `F12`, `F11`, `F10`, `F8` e `Esc`. Observe as instruções exibidas durante a inicialização ou consulte o manual do fabricante.

Se o computador iniciar o Windows normalmente, reinicie e tente novamente, conferindo se o pendrive foi selecionado.

## 6. Testar o Kubuntu na sessão Live


Ao iniciar pelo pendrive, selecione a opção **Try Kubuntu** quando ela estiver disponível. O sistema abrirá uma sessão Live com o ambiente KDE Plasma, executada temporariamente a partir do pendrive.

Antes de instalar, teste:

- Se a área de trabalho e os menus abrem corretamente.
- Se o teclado, mouse e portas USB funcionam.
- Se a conexão com a internet está disponível.
- Se o áudio funciona.
- Se a resolução e a imagem do monitor estão corretas.
- Se os periféricos necessários são reconhecidos.

A sessão Live é temporária. As alterações feitas nela não representam uma instalação permanente.

Quando terminar os testes, abra o ícone **Install Kubuntu** na área de trabalho para iniciar o instalador.

Se a interface gráfica não iniciar corretamente, reinicie e consulte as opções de compatibilidade apresentadas pelo menu de inicialização. Não altere permanentemente parâmetros de inicialização sem entender o motivo.

## 7. Instalar o Kubuntu

O Kubuntu 26.04 utiliza o **Calamares** como instalador. Ele apresenta as etapas de boas-vindas, localização, teclado, disco, usuário, resumo e instalação. A aparência pode mudar um pouco conforme as atualizações e configurações do projeto.

### 7.1. Boas-vindas e idioma

1. Abra **Install Kubuntu**.
2. Na tela inicial, selecione Português (Brasil), caso esteja disponível.
3. Confira se o instalador reconheceu corretamente o idioma.
4. Prossiga para a próxima etapa.

### 7.2. Localização e fuso horário

1. Selecione sua região no mapa ou na lista.
2. Confira se o fuso horário está correto.
3. Prossiga.

Essa configuração será utilizada para ajustar o horário do sistema.

### 7.3. Layout do teclado

1. Selecione o layout correspondente ao teclado utilizado.
2. Escolha a variante adequada, caso existam várias opções.
3. Utilize o campo de teste para conferir caracteres, acentos e símbolos.
4. Continue somente depois de confirmar que o layout está correto.

### 7.4. Particionamento e escolha do disco

<badge color="danger">Atenção: etapa que apaga os dados</badge>

Na etapa de particionamento, selecione a opção de **apagar o disco inteiro** (*Erase disk* ou nome equivalente) para instalar o Kubuntu como único sistema operacional no dispositivo escolhido.

> [!CAUTION]
> Essa opção apaga o disco inteiro, incluindo o Windows, programas, arquivos pessoais e todas as partições existentes nele. Faça backup antes de continuar.

1. Identifique o disco pelo modelo e pela capacidade.
2. Selecione somente o disco que pode ser apagado.
3. Mantenha o esquema automático de partições se não houver uma necessidade específica de configuração manual.
4. Se o instalador oferecer criptografia, leia a explicação antes de ativá-la.
5. Não escolha particionamento manual sem conhecer os pontos de montagem e as partições necessárias.

Se houver mais de um disco e você não tiver certeza de qual selecionar, interrompa o processo.

### 7.5. Criar o usuário

Preencha os campos solicitados pelo instalador:

- **Nome:** identificação exibida no sistema.
- **Nome de usuário:** nome utilizado para entrar no Kubuntu.
- **Nome do computador:** identificação do dispositivo na rede.
- **Senha:** senha de acesso e autorização de operações administrativas.

Escolha uma senha forte e guarde-a em local seguro. Mantenha a exigência de senha para entrar no sistema, caso essa opção seja apresentada.

### 7.6. Revisar o resumo

O Calamares apresenta um resumo das alterações que serão realizadas.

Confira cuidadosamente:

- Disco selecionado.
- Operação de apagamento e criação de partições.
- Localização e fuso horário.
- Layout do teclado.
- Usuário e configurações escolhidas.

Somente avance quando tiver certeza de que o disco correto será apagado e de que as configurações estão corretas.

### 7.7. Instalar o sistema

1. Clique em **Install** para iniciar.
2. Aguarde a cópia dos arquivos e a configuração do sistema.
3. Não desligue o computador nem remova o pendrive durante o processo.
4. Quando o instalador informar que terminou, escolha reiniciar o computador.

## 8. Primeiro reinício

1. Quando o sistema solicitar a remoção da mídia de instalação, retire o pendrive.
2. Pressione `Enter`, caso solicitado.
3. Aguarde o computador iniciar pelo disco.
4. Entre com o usuário e a senha criados durante a instalação.

Se o computador iniciar novamente pelo pendrive, remova-o e reinicie.

## 9. Configuração inicial do Kubuntu

Depois de entrar no sistema, faça as configurações abaixo para deixá-lo atualizado e pronto para uso.

### 9.1. Atualizar o sistema

As atualizações podem ser instaladas pela interface gráfica ou pelo terminal.

**Pelo Discover:**

1. Abra o menu de aplicativos.
2. Procure por **Discover**.
3. Entre na seção **Updates**.
4. Aguarde a verificação.
5. Instale as atualizações disponíveis.
6. Reinicie quando solicitado.

**Pelo terminal:**

1. Abra o **Konsole** pelo menu de aplicativos.
2. Execute:

   ```bash
   sudo apt update
   sudo apt upgrade
   ```

3. Digite a senha quando solicitada.
4. Confirme a instalação das atualizações, se necessário.
5. Reinicie o computador quando houver atualização de kernel ou quando o sistema solicitar.

O primeiro comando atualiza a lista de pacotes; o segundo instala as atualizações disponíveis.

### 9.2. Conferir os drivers

O Kubuntu utiliza a infraestrutura de drivers do Ubuntu. Para placas NVIDIA, prefira os drivers disponibilizados pelos repositórios oficiais, em vez de executar instaladores baixados diretamente do site da NVIDIA.

1. Abra o Konsole.
2. Confira os dispositivos que possuem drivers adicionais:

   ```bash
   ubuntu-drivers devices
   ```

3. Para instalar o driver recomendado, execute:

   ```bash
   sudo ubuntu-drivers install --recommended
   ```

4. Aguarde a conclusão e reinicie o computador.

O comando instala o driver recomendado para o hardware detectado. A Canonical recomenda essa ferramenta para gerenciar os drivers NVIDIA no Ubuntu e em suas variantes.

### 9.3. Conferir o idioma

1. Abra **System Settings** (Configurações do Sistema).
2. Entre em **Language & Region** (Idioma e Região).
3. Confira se Português (Brasil) está definido como idioma preferido.
4. Verifique também região, formatos de data, hora e números.
5. Caso sejam indicados pacotes de idioma ausentes, instale-os conforme a opção apresentada pelo sistema.

### 9.4. Conferir os codecs multimídia

Caso a reprodução de algum formato de áudio ou vídeo não funcione, pode ser necessário instalar componentes adicionais.

O pacote de extras do Kubuntu pode ser instalado pelo Konsole:

```bash
sudo apt install kubuntu-restricted-extras
```

Durante a instalação, podem aparecer telas de confirmação de licença para determinados componentes. Leia as instruções antes de aceitar. Instale esse pacote somente se precisar dos formatos e componentes adicionais.

### 9.5. Conhecer o Discover

O **Discover** é a loja de aplicativos do KDE. Ele permite pesquisar, instalar, remover e atualizar programas.

1. Abra o menu de aplicativos.
2. Procure por **Discover**.
3. Pesquise o programa desejado.
4. Abra a página do aplicativo e confira sua descrição e origem.
5. Clique em instalar e autorize a operação quando solicitado.

Prefira aplicativos dos repositórios oficiais ou de fontes confiáveis. O Discover também pode apresentar aplicativos distribuídos em outros formatos, dependendo dos componentes disponíveis no sistema.

### 9.6. Configurar o KDE Plasma

O KDE Plasma oferece diversas opções de personalização. A maior parte fica concentrada em **System Settings**.

Recomenda-se conferir:

- **Appearance & Style:** temas, cores, ícones e aparência geral.
- **Display & Monitor:** resolução, orientação e taxa de atualização do monitor.
- **Workspace Behavior:** comportamento das áreas de trabalho e efeitos.
- **Keyboard:** idioma e atalhos.
- **Mouse & Touchpad:** velocidade, aceleração e comportamento do apontador.
- **Power Management:** suspensão, tela e economia de energia.
- **Network:** redes e conexões.

O atalho `Alt + Space` abre o KRunner, que permite pesquisar aplicativos, arquivos e executar ações rapidamente.

Faça as alterações de acordo com sua preferência e evite instalar temas ou extensões de fontes desconhecidas.

### 9.7. Configurar snapshots e backups

Assim como nos outros sistemas deste projeto, é importante separar a recuperação do sistema do backup de arquivos pessoais.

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

- O computador inicia diretamente no Kubuntu sem depender do pendrive.
- O idioma, teclado e fuso horário estão corretos.
- A conexão com a internet funciona.
- Áudio, vídeo, resolução e periféricos estão funcionando.
- As atualizações foram instaladas.
- Os drivers necessários estão instalados.
- Os aplicativos essenciais foram instalados.
- O Timeshift e/ou Déjà Dup estão configurados, caso deseje utilizá-los.

Para registrar a versão instalada, abra o Konsole e execute:

```bash
lsb_release -a
```

Guarde as informações da versão e eventuais ajustes realizados para facilitar futuras manutenções.

## Fontes e documentação

- [Site oficial do Kubuntu](https://kubuntu.org/)
- [Download do Kubuntu](https://kubuntu.org/download/)
- [Notas de lançamento do Kubuntu 26.04 LTS](https://kubuntu.org/news/kubuntu-26-04-release-notes/)
- [Kubuntu 26.04 — pacote e configuração do Calamares](https://appstream.ubuntu.com/resolute/universe/metainfo/calamares-settings-kubuntu.html)
- [Calamares — guia do usuário](https://calamares.io/docs/users-guide/)
- [Verificação da integridade da imagem ISO do Ubuntu](https://documentation.ubuntu.com/security/software-integrity/image-verification/)
- [Criar um pendrive inicializável pelo Windows com Rufus](https://ubuntu.com/desktop/docs/en/26.04/how-to/create-a-bootable-usb-stick/)
- [Rufus — site oficial](https://rufus.ie/)
- [Instalar drivers NVIDIA](https://ubuntu.com/desktop/docs/en/26.04/how-to/graphics/install-nvidia-drivers/)
- [Pacote Timeshift](https://packages.ubuntu.com/resolute/timeshift)
- [Pacote Déjà Dup](https://packages.ubuntu.com/resolute/deja-dup)
- [Déjà Dup — site do projeto GNOME](https://apps.gnome.org/DejaDup/)
