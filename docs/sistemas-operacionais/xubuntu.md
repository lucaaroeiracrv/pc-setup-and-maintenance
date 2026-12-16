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

## 9. Pós-instalação e preparação para uso

### 9.1. Conferir a primeira sessão Xfce

1. Confirme que o Xubuntu inicia pelo disco sem o pendrive.
2. Abra **Settings Manager → Language Support** e confira Português (Brasil).
3. Confira teclado, formatos regionais e fuso horário America/Sao_Paulo.
4. Em **Settings Manager → Display**, confira resolução, escala, monitores e taxa de atualização.
5. Neste computador, o LG UltraGear 27GS60F-B suporta até 180 Hz; selecione essa taxa apenas se estiver disponível e estável.

### 9.2. Atualizar o sistema

Pela interface, abra **Software Updater / Atualizador de Programas**, instale as atualizações, reinicie quando solicitado e repita a verificação.

Ou no Terminal:

```bash
sudo apt update
sudo apt upgrade
```

Não interrompa atualizações de kernel ou pacotes em andamento.

### 9.3. Conferir drivers NVIDIA

O Xubuntu utiliza a infraestrutura de drivers do Ubuntu. Para a RTX 4070, confira os drivers disponíveis e instale o recomendado:

```bash
ubuntu-drivers list
sudo ubuntu-drivers install
```

Reinicie e confira:

```bash
nvidia-smi
```

Não utilize o instalador .run da NVIDIA junto com os pacotes do Ubuntu. Se o comando falhar, verifique driver recomendado, Secure Boot e logs antes de tentar outra versão.

### 9.4. Conferir idioma, codecs e periféricos

- Confira se Português (Brasil) está completo em **Language Support**.
- Teste áudio, microfone, Bluetooth, webcam, USB, Wi-Fi/Ethernet, suspensão e retomada.
- Se algum formato multimídia não funcionar, instale `ubuntu-restricted-extras` somente se precisar dos codecs adicionais. Leia as telas de licença que forem apresentadas.

### 9.5. Configurar Flatpak e a loja gráfica

Instale o Flatpak e o GNOME Software com o complemento Flatpak:

```bash
sudo apt install flatpak gnome-software gnome-software-plugin-flatpak
```

Adicione o Flathub:

```bash
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

Feche e abra novamente a loja (ou reinicie a sessão) e confira se Flathub aparece como origem de aplicativos.

Para atualizar os aplicativos:

```bash
flatpak update
```

Use APT para pacotes da distribuição e Flatpak para aplicativos gráficos quando for conveniente. Consulte [Instalação de programas por sistema](../instalacao-de-programas/README.md) e evite instalar cópias duplicadas do mesmo programa.

### 9.6. Segurança básica

Confira o firewall:

```bash
sudo ufw status verbose
```

Se estiver inativo, pode habilitá-lo em uso desktop local:

```bash
sudo ufw enable
```

Se houver acesso remoto, prepare as regras e teste antes de ativar. Não habilite regras que não compreenda.

### 9.7. Snapshots e backup pessoal

Para snapshots do sistema:

```bash
sudo apt install timeshift
```

Abra o Timeshift, selecione RSYNC, escolha um dispositivo com espaço suficiente e configure a frequência. O snapshot não protege seus documentos pessoais contra falha do próprio disco.

Para backup de arquivos pessoais, pode instalar Déjà Dup:

```bash
sudo apt install deja-dup
```

Selecione as pastas, destino externo/remoto e agendamento; faça uma restauração de teste. Mantenha outra cópia dos arquivos importantes.

### 9.8. Restaurar dados e ajustar o Xfce

1. Conecte o disco de backup e identifique-o pelo modelo e capacidade.
2. Restaure documentos, fotos, projetos e arquivos pessoais; mantenha a cópia original até validar tudo.
3. No **Settings Manager**, confira Display, Appearance, Keyboard, Mouse and Touchpad, Power Manager e Session and Startup.
4. Instale aplicativos conforme o catálogo do projeto.

### 9.9. Conferência final

- [ ] O Xubuntu inicia pelo disco sem o pendrive.
- [ ] Sistema atualizado e sem reinício pendente.
- [ ] NVIDIA reconhecida pelo `nvidia-smi`, quando aplicável.
- [ ] Flathub aparece na loja, caso Flatpak seja utilizado.
- [ ] Idioma, teclado, fuso horário e monitores corretos.
- [ ] Rede, áudio, Bluetooth, USB e suspensão testados.
- [ ] Snapshots e backup pessoal configurados, se desejados.
- [ ] Dados pessoais restaurados e conferidos.

Registre versão, kernel e sessão:

```bash
lsb_release -a
uname -r
echo "$XDG_SESSION_TYPE"
```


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
- [Complemento Flatpak do GNOME Software](https://packages.ubuntu.com/resolute/gnome-software-plugin-flatpak)
- [Instalar aplicativos Flatpak — Ubuntu Wiki](https://wiki.ubuntu.com/Install_applications_from_Flatpak)
