# Linux Mint — instalação

**Objetivo:** instalar o Linux Mint como único sistema operacional no disco selecionado, preparando a mídia de instalação a partir do Windows.

> [!CAUTION]
> A instalação automatizada apaga **todo o conteúdo do disco selecionado**, incluindo o Windows, programas, arquivos pessoais e todas as partições existentes nele. Faça backup dos arquivos importantes antes de continuar e confirme cuidadosamente qual disco será selecionado no instalador. Não prossiga se houver qualquer dúvida sobre o disco ou sobre os dados armazenados nele.

## 1. Escolher a edição

O Linux Mint oferece três edições principais. Todas utilizam a mesma base do sistema; a principal diferença entre elas é o ambiente gráfico, que determina a aparência, os recursos disponíveis e parte do consumo de recursos.

| Edição | Características | Quando escolher |
|---|---|---|
| **Cinnamon** | Ambiente moderno, inovador e completo. É a edição mais popular e desenvolvida principalmente pela equipe do Linux Mint. | Para quem quer a experiência mais completa do Mint e não tem uma preferência definida. É a recomendação padrão. |
| **MATE** | Ambiente clássico e tradicional, continuação do GNOME 2. Possui menos recursos que o Cinnamon, utiliza menos recursos do computador e pode ser mais rápido em computadores antigos. | Para quem prefere uma interface tradicional ou deseja uma alternativa mais leve que o Cinnamon. |
| **Xfce** | Ambiente leve, estável e com menor consumo de recursos. Oferece menos recursos integrados que Cinnamon e MATE. | Para quem prioriza leveza e simplicidade. |

As três edições são alternativas mantidas pelo projeto. Se ainda não souber qual escolher, comece pelo **Cinnamon**. A escolha pode ser alterada futuramente, mas isso não é necessário para concluir a instalação.

**Links oficiais:**

- [Site oficial do Linux Mint](https://linuxmint.com/)
- [Página de download e escolha da edição](https://www.linuxmint.com/download.php)
- [Comparação oficial entre Cinnamon, MATE e Xfce](https://linuxmint-installation-guide.readthedocs.io/en/latest/choose.html)
- [Versões do Linux Mint e prazos de suporte](https://linuxmint.com/download_all.php)

## 2. Baixar a imagem ISO

A imagem ISO contém os arquivos necessários para iniciar e instalar o Linux Mint.

1. Abra a [página oficial de download](https://www.linuxmint.com/download.php).
2. Localize a edição escolhida: Cinnamon, MATE ou Xfce.
3. Clique em **Download** na edição desejada.
4. Na lista de servidores, escolha um espelho (*mirror*) para iniciar o download.
5. Aguarde o download terminar.

O arquivo terá a extensão `.iso`. Não extraia o conteúdo e não tente abrir o arquivo como se fosse um instalador comum do Windows: ele será usado para criar o pendrive inicializável.

Confira também a página de [versões suportadas](https://linuxmint.com/download_all.php). Prefira uma versão estável que ainda receba atualizações de segurança. O número da versão não é fixado neste manual para que as instruções continuem válidas quando o projeto lançar novas versões.

## 3. Verificar o arquivo ISO

A verificação evita utilizar uma imagem que tenha sido corrompida durante o download ou modificada por terceiros.

O Linux Mint disponibiliza dois tipos de verificação:

- **Integridade (SHA256):** confirma que o arquivo baixado é idêntico ao disponibilizado pelo projeto.
- **Autenticidade (GPG):** confirma que o arquivo de somas SHA256 foi assinado pelo projeto Linux Mint.

### 3.1. Baixar os arquivos de verificação

Na mesma página/servidor espelho utilizado para baixar a ISO, localize estes dois arquivos:

- `sha256sum.txt`
- `sha256sum.txt.gpg`

Salve os dois arquivos no computador, de preferência na mesma pasta da ISO. Use a opção **Salvar link como** do navegador, em vez de abrir o conteúdo e salvá-lo manualmente.

### 3.2. Conferir a integridade pelo Windows

O Windows possui a ferramenta `CertUtil`, que calcula o SHA256 de um arquivo.

1. Abra o menu Iniciar e procure por **PowerShell** ou **Terminal**.
2. Execute o comando abaixo, substituindo o caminho pelo local e nome reais do arquivo ISO:

   ```powershell
   Get-FileHash "C:\caminho\para\linuxmint.iso" -Algorithm SHA256
   ```

3. O PowerShell mostrará um valor chamado `Hash`.
4. Abra o arquivo `sha256sum.txt` com o Bloco de Notas.
5. Localize a linha referente ao nome exato da ISO baixada.
6. Compare o hash calculado pelo Windows com o valor dessa linha.

Os valores precisam ser idênticos. Se forem diferentes, não utilize a ISO: baixe novamente o arquivo, preferencialmente de outro servidor espelho, e repita a verificação.

### 3.3. Conferir a autenticidade

Para verificar a assinatura GPG no Windows:

1. Instale o GnuPG para Windows a partir do [site oficial do GnuPG](https://www.gnupg.org/download/).
2. Abra o Terminal ou Prompt de Comando na pasta onde estão `sha256sum.txt` e `sha256sum.txt.gpg`.
3. Importe a chave oficial de assinatura do Linux Mint:

   ```powershell
   gpg --keyserver hkps://keyserver.ubuntu.com:443 --recv-key 27DEB15644C6B3CF3BD7D291300F846BA25BAE09
   ```

4. Confira se a chave importada apresenta esta impressão digital (*fingerprint*):

   ```text
   27DE B156 44C6 B3CF 3BD7 D291 300F 846B A25B AE09
   ```

5. Verifique a assinatura do arquivo de somas:

   ```powershell
   gpg --verify sha256sum.txt.gpg sha256sum.txt
   ```

A saída deve indicar uma assinatura válida (*Good signature*) de **Linux Mint ISO Signing Key** e corresponder à impressão digital acima. O GPG pode exibir um aviso dizendo que a chave não é certificada como confiável pelo computador; esse aviso, isoladamente, é esperado. O importante é confirmar a assinatura válida e a impressão digital correta.

Não instale uma ISO que falhe na verificação de integridade ou cuja autenticidade não possa ser confirmada.

## 4. Criar o pendrive inicializável pelo Windows

O guia oficial do Linux Mint recomenda o **balenaEtcher** para criar o pendrive quando a preparação é feita no Windows.

**Antes de começar:**

- Separe um pendrive que possa ser apagado.
- Copie para outro local qualquer arquivo que ainda precise dele.
- Conecte o pendrive ao computador.
- Tenha em mãos o arquivo ISO já baixado e verificado.

> [!CAUTION]
> O balenaEtcher apaga todo o conteúdo do dispositivo selecionado durante a gravação. Confira o nome e a capacidade do pendrive antes de iniciar. Não selecione um HD ou SSD por engano.

### 4.1. Baixar e abrir o balenaEtcher

1. Acesse o [site oficial do balenaEtcher](https://etcher.balena.io/).
2. Baixe a versão para Windows.
3. Instale e abra o programa.

### 4.2. Gravar a ISO no pendrive

Na janela do balenaEtcher:

1. Clique em **Flash from file** ou **Select image**, conforme o texto exibido na versão do programa.
2. Selecione o arquivo ISO do Linux Mint.
3. Clique em **Select target** ou **Select drive**.
4. Escolha o pendrive conectado.
5. Confira novamente se o dispositivo selecionado é realmente o pendrive que pode ser apagado.
6. Clique em **Flash!** para iniciar a gravação.
7. Aguarde a conclusão da gravação e da verificação automática do Etcher.

Não retire o pendrive enquanto o programa estiver trabalhando. Ao finalizar, feche o Etcher e remova o dispositivo com segurança.

**Importante:** o Windows pode exibir uma mensagem dizendo que precisa formatar o pendrive ou que não consegue ler uma das partições. Isso pode acontecer porque a mídia foi preparada para inicializar outro sistema operacional. **Não formate o pendrive.** Cancele a mensagem e prossiga para a inicialização pelo dispositivo.

## 5. Iniciar o computador pelo pendrive

Com a mídia pronta:

1. Mantenha o pendrive conectado.
2. Reinicie o computador.
3. Durante a inicialização, pressione a tecla que abre o menu de inicialização (*Boot Menu*).
4. No menu, selecione o pendrive.
5. Se houver duas entradas para o mesmo dispositivo, escolha a que corresponde ao modo de inicialização utilizado pelo computador. Em computadores configurados em UEFI, normalmente será a entrada identificada como **UEFI**.
6. Quando aparecer o menu do Linux Mint, selecione a opção padrão para iniciar o sistema e pressione `Enter`.

A tecla do Boot Menu depende do fabricante e do modelo. Algumas teclas comuns são `F12`, `F11`, `F10`, `F8`, `Esc` e `Delete`. Observe as instruções que aparecem na tela durante a inicialização ou consulte o manual do fabricante.

Se o computador iniciar o Windows normalmente, reinicie e tente novamente, conferindo se o pendrive foi selecionado no Boot Menu.

## 6. Testar o Linux Mint na sessão Live

Ao iniciar pelo pendrive, o Linux Mint abrirá uma sessão chamada **Live Session**. Ela permite utilizar o sistema temporariamente sem instalá-lo no disco.

A sessão normalmente inicia automaticamente com o usuário `mint`. Se for solicitada uma senha, pressione `Enter`.

Antes de instalar, teste o funcionamento básico do sistema:

- Verifique se a interface gráfica abre corretamente.
- Teste teclado, mouse e portas USB.
- Confira se a resolução e a imagem do monitor estão corretas.
- Teste a conexão com a internet.
- Confira se o áudio funciona.
- Abra alguns aplicativos e verifique se o sistema está funcionando normalmente.

A sessão Live pode ser mais lenta que o sistema instalado, pois é executada a partir do pendrive. Alterações feitas nela são temporárias e não representam a instalação definitiva.

Quando terminar os testes, clique duas vezes no ícone **Install Linux Mint** para iniciar o instalador.

## 7. Instalar o Linux Mint

O instalador apresenta as etapas abaixo. Os textos e a ordem de algumas telas podem variar ligeiramente conforme a versão.

### 7.1. Iniciar e escolher o idioma

1. Abra **Install Linux Mint** na área de trabalho.
2. Na tela inicial, clique em **Let's go!**, caso essa opção apareça.
3. Selecione **Português (Brasil)** como idioma da instalação.
4. Continue para a próxima etapa.

### 7.2. Configurar região e fuso horário

1. Selecione a região e o fuso horário correspondentes à sua localização.
2. Com conexão à internet, o instalador pode detectar o fuso horário automaticamente.
3. Confira se a cidade e o horário exibidos estão corretos.

### 7.3. Configurar o teclado

1. Selecione o layout correspondente ao teclado utilizado.
2. Escolha a variante adequada, se houver mais de uma opção.
3. Utilize o campo de teste para conferir caracteres, acentos e símbolos.
4. Continue somente depois de confirmar que o layout está correto.

### 7.4. Criar o usuário

Preencha as informações solicitadas:

- **Nome:** identificação exibida nas telas do sistema.
- **Nome de usuário:** identificação utilizada para entrar no Linux Mint.
- **Nome do computador:** nome pelo qual o dispositivo será identificado na rede.
- **Senha:** senha de acesso e autorização de operações administrativas.

Escolha uma senha forte e guarde-a em local seguro. Evite caracteres acentuados na senha, pois o teclado utilizado antes de o sistema carregar pode estar configurado em outro layout.

Mantenha a opção que exige a senha no início da sessão para proteger o acesso ao computador.

### 7.5. Escolher a instalação automatizada

Nesta etapa, selecione **Automated Installation** e escolha o disco no qual o Linux Mint será instalado.

> [!CAUTION]
> **Essa opção apaga o disco inteiro.** Se o Windows estiver instalado no disco selecionado, ele será removido junto com todos os programas, arquivos pessoais, partições e demais dados armazenados nesse disco. Faça backup antes da instalação e confirme o disco selecionado pelo nome/modelo e pela capacidade.

Confira cuidadosamente o disco apresentado pelo instalador. Se houver dúvida sobre qual dispositivo selecionar, não avance.

Depois de selecionar o disco correto, prossiga e leia a confirmação exibida pelo instalador antes de autorizar a operação.

### 7.6. Revisar as opções avançadas

O instalador pode apresentar opções avançadas relacionadas ao gerenciador de inicialização, arquivo de troca (*swapfile*) e criptografia.

- **GRUB:** gerenciador responsável por iniciar o Linux Mint. Mantenha a configuração padrão.
- **Swapfile:** arquivo que o sistema pode utilizar como espaço de troca quando necessário. A configuração sugerida pelo instalador atende à maioria dos casos.
- **Criptografia:** protege os dados armazenados na partição do sistema. Se decidir ativá-la, guarde a frase secreta em local seguro e evite acentos ou caracteres que possam ser digitados de maneira diferente antes de o sistema iniciar.

Se não souber o motivo para modificar uma dessas opções, mantenha os valores padrão.

### 7.7. Confirmar e iniciar a instalação

1. Leia o resumo das operações que serão realizadas.
2. Confira novamente o disco de destino e as informações apresentadas.
3. Confirme somente se estiver seguro de que aquele disco pode ser apagado.
4. Clique em **Install** para iniciar a instalação.
5. Aguarde a cópia dos arquivos e a configuração do sistema.
6. Quando o instalador informar que terminou, escolha reiniciar o computador.

Não desligue o computador nem remova o pendrive durante a instalação.

## 8. Primeiro reinício

Quando o computador solicitar a remoção da mídia de instalação:

1. Retire o pendrive.
2. Pressione `Enter` para continuar, caso seja solicitado.
3. Aguarde o computador iniciar pelo Linux Mint instalado no disco.
4. Entre com o usuário e a senha criados durante a instalação.

Se o computador voltar a iniciar pelo pendrive, retire-o e reinicie novamente.

## 9. Pós-instalação e preparação para uso

Siga as etapas na ordem. O Linux Mint já inclui boa parte dos recursos necessários, então não instale drivers ou ferramentas adicionais sem primeiro conferir o que está disponível.

### 9.1. Conferir a primeira inicialização

1. Confirme que o computador inicia pelo SSD sem o pendrive.
2. Conecte-se à rede e confira se data, hora e fuso horário estão corretos.
3. Abra **Configurações do Sistema → Idiomas** e confira Português (Brasil).
4. Abra **Configurações do Sistema → Tela** e confira a resolução, a escala e a taxa de atualização.
5. Neste computador, o monitor LG UltraGear 27GS60F-B suporta até 180 Hz. Selecione essa taxa somente se estiver disponível e estável para a conexão utilizada.

### 9.2. Configurar snapshots com Timeshift

O guia oficial do Mint recomenda configurar snapshots antes de começar a utilizar o sistema no dia a dia.

1. Abra **Menu → Administração → Timeshift**.
2. Selecione **RSYNC**.
3. Escolha a unidade onde os snapshots ficarão armazenados.
4. Defina a frequência e a quantidade de cópias que deseja manter.
5. Conclua a configuração e crie o primeiro snapshot.

Prefira uma unidade Linux compatível e com espaço suficiente. O HDD deste computador tem muitas horas de uso registradas: atualize o SMART e mantenha outra cópia dos arquivos importantes. Não trate Timeshift como substituto de backup pessoal nem como única cópia.

### 9.3. Instalar atualizações

1. Abra o **Gerenciador de Atualizações** pelo menu.
2. Clique em **Atualizar** para recarregar a lista de pacotes.
3. Leia os detalhes e instale as atualizações disponíveis.
4. Reinicie quando solicitado.
5. Abra novamente o Gerenciador de Atualizações e confira se restaram atualizações.

Não interrompa uma atualização em andamento. Para atualizações de kernel, use **Visualizar → Kernels do Linux** no Gerenciador de Atualizações e prefira kernels recomendados e suportados pela versão instalada. Não remova o kernel funcional até testar o novo.

### 9.4. Conferir os drivers, especialmente NVIDIA

1. Abra **Menu → Administração → Gerenciador de Drivers**.
2. Aguarde a detecção dos dispositivos.
3. Para a RTX 4070, confira se existe um driver NVIDIA recomendado e compatível.
4. Selecione a opção recomendada pelo Mint, aplique e reinicie.
5. Abra um terminal e execute:

```bash
nvidia-smi
```

O comando deve identificar a placa e apresentar a versão do driver. Se não funcionar, não tente instalar outro driver por cima nem execute o instalador `.run` do site da NVIDIA. Consulte o Gerenciador de Drivers e a documentação do Mint.

### 9.5. Conferir codecs e idiomas

- Abra **Menu → Som e vídeo → Instalar codecs multimídia** e conclua a instalação, caso os codecs ainda não estejam disponíveis.
- Abra **Preferências → Idiomas → Instalar/Remover idiomas**.
- Se Português (Brasil) indicar pacotes ausentes, selecione o idioma e instale os componentes.

### 9.6. Conferir Flatpak e instalar aplicativos

O Mint já oferece suporte ao Flatpak e integra aplicativos Flatpak ao Gerenciador de Aplicativos. Confira o estado atual:

```bash
flatpak remotes --show-details
flatpak list --app
```

Se o Flathub não estiver cadastrado, siga a instalação indicada na documentação do Flatpak. Para atualizar aplicativos e runtimes:

```bash
flatpak update
```

Use o Gerenciador de Aplicativos para comparar a origem e o formato dos pacotes. Evite instalar duas cópias do mesmo programa (por exemplo, APT e Flatpak) sem uma razão concreta. O catálogo e a lista recomendada estão em [Instalação de programas por sistema](../instalacao-de-programas/README.md).

### 9.7. Segurança básica e periféricos

1. Abra **Administração → Firewall** (ou instale a interface gráfica, se realmente precisar).
2. Confira se o firewall está ativo. Em um desktop doméstico, você pode habilitar o UFW localmente; não altere regras sem entender os serviços que precisam receber conexões.
3. Teste Wi-Fi, Ethernet, Bluetooth, áudio, microfone, USB, webcam, suspensão e retomada.
4. Confira se o monitor principal e a disposição das telas estão corretos.
5. Não instale pacotes de drivers de sites de terceiros nem scripts desconhecidos com permissões administrativas.

### 9.8. Restaurar arquivos e configurar backup pessoal

Depois de atualizar o sistema e confirmar que ele está estável:

1. Conecte o HDD de backup e confirme modelo e capacidade antes de copiar arquivos.
2. Restaure documentos, fotos, projetos e demais arquivos a partir de `Backup_Formatacao`.
3. Não mova nem apague a cópia original até conferir os arquivos restaurados.
4. Configure uma rotina de backup de arquivos pessoais em outro dispositivo ou local.

Timeshift protege arquivos do sistema e configurações; ele não substitui o backup de documentos, fotos, projetos e saves. Consulte [Preparação do backup](../backup-e-recuperacao/preparacao.md).

### 9.9. Conferência final

- [ ] O Mint inicia pelo SSD sem o pendrive.
- [ ] Atualizações concluídas e nenhum reinício pendente.
- [ ] Snapshot inicial do Timeshift criado.
- [ ] Driver NVIDIA validado com `nvidia-smi`, quando aplicável.
- [ ] Idioma, teclado, fuso horário e monitor configurados.
- [ ] Rede, áudio, USB, Bluetooth e suspensão testados.
- [ ] Flathub disponível e aplicativos instalados a partir de origens conferidas.
- [ ] Backup pessoal restaurado e mantido em uma segunda cópia.
- [ ] Edição, versão, kernel e driver de vídeo registrados no inventário.

Para registrar a versão:

```bash
cat /etc/linuxmint/info
uname -r
```


## Fontes e documentação

- [Site oficial do Linux Mint](https://linuxmint.com/)
- [Download do Linux Mint](https://www.linuxmint.com/download.php)
- [Versões suportadas](https://linuxmint.com/download_all.php)
- [Guia oficial de instalação](https://linuxmint-installation-guide.readthedocs.io/en/latest/)
- [Escolher a edição](https://linuxmint-installation-guide.readthedocs.io/en/latest/choose.html)
- [Verificar a ISO](https://linuxmint-installation-guide.readthedocs.io/en/latest/verify.html)
- [Verificar a ISO no Windows — tutorial da comunidade Linux Mint](https://forums.linuxmint.com/viewtopic.php?sid=d424d90a174e3ad060294b03888f5c06&t=291093)
- [Criar o pendrive inicializável](https://linuxmint-installation-guide.readthedocs.io/en/latest/burn.html)
- [balenaEtcher — site oficial](https://etcher.balena.io/)
- [Iniciar pelo pendrive](https://linuxmint-installation-guide.readthedocs.io/en/latest/boot.html)
- [Instalar o Linux Mint](https://linuxmint-installation-guide.readthedocs.io/en/latest/install.html)
- [Drivers](https://linuxmint-installation-guide.readthedocs.io/en/latest/drivers.html)
- [Codecs multimídia](https://linuxmint-installation-guide.readthedocs.io/en/latest/codecs.html)
- [Suporte a idiomas](https://linuxmint-installation-guide.readthedocs.io/en/latest/locales.html)
- [Snapshots do sistema](https://linuxmint-installation-guide.readthedocs.io/en/latest/timeshift.html)
- [Flatpak e Flathub no Linux Mint](https://flathub.org/setup/Linux%20Mint)
