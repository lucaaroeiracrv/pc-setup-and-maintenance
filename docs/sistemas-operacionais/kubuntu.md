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

## 9. Pós-instalação e preparação para uso

### 9.1. Conferir a primeira sessão KDE

1. Confirme que o Kubuntu inicia pelo disco sem o pendrive.
2. Abra **System Settings → Language & Region** e confira Português (Brasil), teclado e formatos regionais.
3. Em **System Settings → Date & Time**, confira o fuso horário America/Sao_Paulo.
4. Em **Display & Monitor**, confira resolução, escala, disposição e taxa de atualização.
5. Neste computador, o LG UltraGear 27GS60F-B suporta até 180 Hz; selecione essa taxa apenas se estiver disponível e estável.

### 9.2. Atualizar o sistema

Pelo Discover:
1. Abra **Discover → Updates**.
2. Aguarde a verificação.
3. Instale as atualizações disponíveis e reinicie quando solicitado.
4. Abra novamente a seção Updates para confirmar que não restaram atualizações.

Ou pelo Konsole:

```bash
sudo apt update
sudo apt upgrade
```

Não interrompa a atualização e reinicie quando houver atualização de kernel ou quando o sistema solicitar.

### 9.3. Conferir drivers NVIDIA

O Kubuntu usa os pacotes de drivers do Ubuntu. Para a RTX 4070, utilize o driver recomendado pela distribuição; não execute o instalador .run da NVIDIA.

```bash
ubuntu-drivers list
sudo ubuntu-drivers install
```

Reinicie e confirme:

```bash
nvidia-smi
```

Se a placa não aparecer, investigue a saída de `ubuntu-drivers devices`, o Secure Boot e as mensagens de erro antes de instalar outro pacote.

### 9.4. Conferir idioma, áudio e codecs

- Em **System Settings → Language & Region**, confira idioma, teclado e formato regional.
- Teste alto-falantes/fones, microfone, Bluetooth e dispositivos USB.
- Teste arquivos de áudio e vídeo. Se precisar de formatos adicionais, o pacote de extras do Kubuntu pode ser instalado por:

```bash
sudo apt install kubuntu-restricted-extras
```

Leia as telas de licença quando aparecerem e instale o pacote somente se precisar dos componentes adicionais.

### 9.5. Configurar Flatpak no Discover

O Discover pode gerenciar Flatpak quando o backend correspondente está instalado.

1. Instale os pacotes necessários:

```bash
sudo apt install flatpak plasma-discover-backend-flatpak
```

2. Adicione o Flathub:

```bash
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

3. Feche e abra novamente o Discover (ou reinicie a sessão).
4. Confira se a origem Flathub aparece ao pesquisar aplicativos.

Para atualizar aplicativos Flatpak pelo terminal:

```bash
flatpak update
```

O guia [Instalação de programas por sistema](../instalacao-de-programas/README.md) contém a lista recomendada e orientações para escolher entre APT e Flatpak. Evite instalar o mesmo programa nos dois formatos sem necessidade.

### 9.6. Segurança básica

Confira o firewall:

```bash
sudo ufw status verbose
```

Se estiver inativo, habilite-o para uso desktop local:

```bash
sudo ufw enable
```

Não habilite regras genéricas se estiver administrando o computador remotamente; primeiro autorize e teste os serviços que precisam de acesso.

### 9.7. Snapshots e backup pessoal

Para snapshots do sistema, instale Timeshift:

```bash
sudo apt install timeshift
```

Configure RSYNC, selecione um dispositivo com espaço suficiente e crie o primeiro snapshot depois das atualizações. Os snapshots não são backup de documentos pessoais.

Para cópias de arquivos, pode utilizar Déjà Dup:

```bash
sudo apt install deja-dup
```

Escolha pastas, destino externo/remoto e agendamento; faça uma restauração de teste. Mantenha outra cópia dos arquivos importantes.

### 9.8. Restaurar os dados e conferir periféricos

1. Conecte o disco de backup e confirme modelo e capacidade.
2. Restaure documentos, fotos, projetos e dados pessoais sem apagar a cópia original.
3. Teste rede, áudio, microfone, Bluetooth, impressora (se utilizada), USB, suspensão e retomada.
4. Configure o painel, atalhos, KRunner, energia e telas conforme preferência.
5. Instale os demais programas pelo catálogo do projeto.

### 9.9. Conferência final

- [ ] O Kubuntu inicia pelo disco sem o pendrive.
- [ ] Sistema atualizado e sem reinício pendente.
- [ ] NVIDIA reconhecida pelo `nvidia-smi`, quando aplicável.
- [ ] Discover mostra Flathub, caso Flatpak seja utilizado.
- [ ] Idioma, teclado, fuso horário e monitor corretos.
- [ ] Áudio, rede, Bluetooth, USB e suspensão testados.
- [ ] Snapshots e backup pessoal configurados, se desejados.
- [ ] Dados pessoais restaurados e conferidos.

Registre versão, kernel e sessão:

```bash
lsb_release -a
uname -r
echo "$XDG_SESSION_TYPE"
```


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
- [Pacote Discover Flatpak para Kubuntu](https://packages.ubuntu.com/resolute/plasma-discover-backend-flatpak)
- [Instalar aplicativos Flatpak — Ubuntu Wiki](https://wiki.ubuntu.com/Install_applications_from_Flatpak)
