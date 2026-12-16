# Bazzite — instalação

**Objetivo:** instalar o Bazzite (edição Desktop, com suporte a GPU NVIDIA) como único sistema operacional no disco selecionado, preparando a mídia de instalação a partir do Windows.

> [!CAUTION]
> A instalação apaga **todo o conteúdo do disco selecionado**, incluindo o Windows, programas, arquivos pessoais e todas as partições existentes nele. Faça backup dos arquivos importantes antes de continuar e confirme cuidadosamente qual disco será selecionado no instalador. Não prossiga se houver qualquer dúvida sobre o disco ou sobre os dados armazenados nele.

> [!NOTE]
> Este guia cobre a instalação **sem dual boot**. O documento de [planejamento de dual boot Windows 11 + Bazzite](../dual-boot/windows-bazzite.md) ainda está marcado como **PLANEJADO** e não contém um procedimento executável. Não o utilize como instrução de particionamento. Quando o procedimento for desenvolvido e validado, este aviso deverá ser atualizado.

## 1. Escolher a imagem

O Bazzite é distribuído em imagens diferentes conforme o tipo de dispositivo, a placa de vídeo e o ambiente gráfico. Todas usam a mesma base (Fedora Atomic); o seletor oficial entrega a ISO correta para cada combinação.

### 1.1. Requisitos mínimos e compatibilidade

Antes de baixar a imagem, confirme se o computador atende aos requisitos publicados pelo projeto:

| Componente | Requisito mínimo |
|---|---|
| **Processador** | Quad-core de 2 GHz ou superior, arquitetura x86-64. |
| **Memória RAM** | 8 GB. |
| **GPU** | Placa de vídeo compatível com Vulkan 1.3 ou superior. |
| **Armazenamento do sistema** | 50 GB livres em SSD interno; 120 GB livres são recomendados. |
| **Firmware** | UEFI obrigatório. CSM/Legacy Boot não é suportado. |
| **Tabela de partições** | O disco de instalação precisa utilizar GPT. Discos MBR não são aceitos. |
| **Pendrive** | 16 GB ou mais para a mídia de instalação. |

Uma conexão estável e sem limite de dados é recomendada para atualizações e uso normal, mas **não é obrigatória para executar a instalação**.

**Compatibilidade registrada neste projeto:** Ryzen 9 5900X, GeForce RTX 4070 e 16 GB de RAM. Esses componentes atendem aos requisitos de CPU, GPU e memória. Antes de instalar, confirme também se o SSD de destino possui espaço livre suficiente, se está em GPT e se o computador está iniciando em UEFI com CSM desativado.

**Atenção:** não tente converter ou formatar discos por tentativa. Se o SSD de destino estiver em MBR ou o computador estiver em modo Legacy/CSM, interrompa o processo e consulte a documentação oficial antes de alterar o particionamento ou a UEFI.

No [seletor oficial de imagens](https://bazzite.gg/#image-picker), responda às perguntas nesta ordem:

| Pergunta | Escolha para este computador | Observação |
|---|---|---|
| **Dispositivo** | **Desktop or Laptop** | Não escolha *Handheld* nem *Home Theater PC*: são variantes com o modo Steam Gaming Mode, voltadas a portáteis e HTPC. |
| **GPU principal (dedicada)** | **Nvidia** | O computador usa uma GeForce RTX 4070. |
| **Geração da GPU Nvidia** | **GTX 16xx or RTX series** | A opção *GTX 1080 or older (LTS)* é para placas antigas e **não** serve para a RTX 4070. |
| **Ambiente gráfico** | **KDE** ou **GNOME** | Veja a tabela abaixo. |

### Escolher o ambiente gráfico

| Ambiente | Características | Quando escolher |
|---|---|---|
| **KDE Plasma** | Visual tradicional, com barra de tarefas e menu iniciar. Muito personalizável. É a opção padrão do projeto. | Para quem vem do Windows ou não tem preferência definida. É a recomendação padrão. |
| **GNOME** | Visual simples e minimalista, pensado também para telas de toque. Menos opções de personalização na configuração padrão. | Para quem prefere uma interface enxuta e com poucas opções. |

Se ainda não souber qual escolher, comece pelo **KDE Plasma**.

> [!WARNING]
> Escolha o ambiente gráfico com atenção. A documentação oficial recomenda **não** trocar para outro ambiente gráfico depois, por rebase, em uma instalação existente. Para mudar de KDE para GNOME (ou o contrário), o caminho previsto é reinstalar com a ISO correspondente.

O nome da imagem e o número da versão não são fixados neste manual para que as instruções continuem válidas quando o projeto lançar novas versões. Confirme as opções no seletor no dia do download.

**Links oficiais:**

- [Site oficial e seletor de imagens](https://bazzite.gg/)
- [Compatibilidade de hardware e requisitos mínimos](https://docs.bazzite.gg/Gaming/Hardware_compatibility_for_gaming/)
- [Guia oficial de instalação](https://docs.bazzite.gg/General/Installation_Guide/install-guide/)
- [Pós-instalação](https://docs.bazzite.gg/General/Installation_Guide/post-installation/)
- [Solução de problemas da instalação](https://docs.bazzite.gg/General/Installation_Guide/troubleshoot_guide/)
- [Sistemas de arquivos para bibliotecas de jogos — FAQ](https://docs.bazzite.gg/General/FAQ/)

## 2. Baixar a imagem ISO

A imagem ISO contém os arquivos necessários para iniciar e instalar o Bazzite.

1. Abra o [seletor oficial de imagens](https://bazzite.gg/#image-picker).
2. Responda às perguntas da seção anterior.
3. Na tela final, abra a aba **New Users** (novos usuários).
4. Clique em **Download** e aguarde o fim do download.

O arquivo terá a extensão `.iso`. Não extraia o conteúdo nem tente abri-lo como um instalador comum do Windows: ele será usado para criar o pendrive inicializável.

Se o download direto falhar ou ficar muito lento, a documentação sugere usar um gerenciador de downloads, como o [Motrix](https://motrix.app/). O seletor também oferece uma alternativa por torrent.

> [!NOTE]
> Ao escolher a opção para GPU Nvidia, o seletor pode exibir um aviso sobre suporte em beta no *Steam Gaming Mode* e em HTPCs. Esse aviso não se aplica à edição Desktop escolhida neste guia.

## 3. Verificar o arquivo ISO

A verificação evita utilizar uma imagem corrompida durante o download. Ela compara o hash SHA256 calculado no computador com o valor correspondente publicado pelo projeto.

1. Abra a [documentação oficial de instalação](https://docs.bazzite.gg/General/Installation_Guide/install-guide/) e localize **Calculating ISO SHA256 Checksum Hash**. A página inclui o procedimento oficial de verificação e um tutorial em vídeo.
2. Utilize o valor SHA256 associado ao **nome exato da ISO** que foi baixada. Não compare com o hash de outra edição, GPU, ambiente gráfico ou versão.
3. Abra o menu Iniciar e procure por **PowerShell** ou **Terminal**.
4. Execute o comando abaixo, substituindo o caminho pelo local e nome reais da ISO:

~~~powershell
Get-FileHash "C:\caminho\para\bazzite.iso" -Algorithm SHA256
~~~

5. O PowerShell mostrará um valor chamado Hash.
6. Compare o resultado com o valor SHA256 publicado para aquela imagem.

Os valores precisam ser idênticos. Se forem diferentes, não utilize a ISO: baixe novamente o arquivo e repita a verificação.

> [!NOTE]
> O projeto pode alterar a forma de apresentar o checksum conforme o método de download. Se não conseguir localizar o valor oficial correspondente à ISO, interrompa a preparação e consulte a documentação ou a comunidade oficial. Não pule a verificação nem utilize um hash de uma imagem diferente.

## 4. Criar o pendrive inicializável pelo Windows

A documentação oficial recomenda o **Fedora Media Writer** para gravar a ISO. O Rufus e o Ventoy também são citados como alternativas.

**Antes de começar:**

- Separe um pendrive de **16 GB ou mais** que possa ser apagado.
- Copie para outro local qualquer arquivo que ainda precise dele.
- Conecte o pendrive ao computador.
- Tenha em mãos o arquivo ISO já baixado e verificado.

> [!CAUTION]
> A gravação apaga todo o conteúdo do dispositivo selecionado. Confira o nome e a capacidade do pendrive antes de iniciar. Não selecione um HD ou SSD por engano.

### 4.1. Baixar e abrir o Fedora Media Writer

1. Acesse a [página de versões do Fedora Media Writer](https://github.com/FedoraQt/MediaWriter/releases).
2. Baixe a versão para Windows.
3. Instale e abra o programa.

### 4.2. Gravar a ISO no pendrive

Na janela do Fedora Media Writer:

1. Escolha **Select .iso file** (ou a opção equivalente para usar uma imagem própria, conforme o texto exibido na versão do programa).
2. Selecione o arquivo ISO do Bazzite.
3. Escolha o pendrive conectado como destino.
4. Confira novamente se o dispositivo selecionado é realmente o pendrive que pode ser apagado.
5. Clique em **Write** para iniciar a gravação.
6. Aguarde a conclusão. Quando terminar, clique em **Finish**.
7. Feche o programa e ejete o pendrive com segurança.

Não retire o pendrive enquanto o programa estiver trabalhando.

**Importante:** o Windows pode exibir uma mensagem dizendo que precisa formatar o pendrive ou que não consegue ler uma das partições. Isso acontece porque a mídia foi preparada para iniciar outro sistema operacional. **Não formate o pendrive.** Cancele a mensagem e prossiga para a inicialização pelo dispositivo.

**Se usar Ventoy:** use a versão **1.1.18 ou mais recente**, pois versões antigas falham ao iniciar as ISOs atuais. O Ventoy também exige [passos extras para funcionar com Secure Boot](https://www.ventoy.net/en/doc_secure.html).

## 5. Iniciar o computador pelo pendrive

Com a mídia pronta:

1. Mantenha o pendrive conectado.
2. Reinicie o computador.
3. Durante a inicialização, pressione a tecla que abre o menu de inicialização (*Boot Menu*).
4. No menu, selecione o pendrive.
5. Se houver duas entradas para o mesmo dispositivo, escolha a que corresponde ao modo de inicialização do computador. Em computadores configurados em UEFI, normalmente será a entrada identificada como **UEFI**.
6. Quando aparecer o menu do instalador, selecione a opção padrão e pressione `Enter`.

A tecla do Boot Menu depende do fabricante e do modelo. Algumas teclas comuns são `F12`, `F11`, `F10`, `F9`, `F8`, `Esc` e `Delete`. Observe as instruções na tela durante a inicialização ou consulte o manual da placa-mãe.

Como alternativa, é possível mudar a ordem de inicialização na BIOS para iniciar primeiro pelo pendrive. A documentação oficial **não recomenda** manter essa configuração depois da instalação.

Se o computador iniciar o Windows normalmente, reinicie e tente novamente, conferindo se o pendrive foi selecionado no Boot Menu.

> [!IMPORTANT]
> O Secure Boot estava habilitado na coleta de informações deste computador. Ele pode permanecer ligado durante a instalação, mas exige um passo extra de registro de chave depois dela. Leia a [seção 9](#9-secure-boot) antes de começar, para não se surpreender com a tela azul do primeiro boot.

## 6. Conhecer o ambiente Live

Ao iniciar pelo pendrive, o Bazzite abre uma sessão **Live**, executada a partir da mídia. Ela permite ver a área de trabalho e os aplicativos pré-instalados e conhecer a interface antes de instalar.

Antes de instalar, faça uma checagem básica:

- Verifique se a interface gráfica abre corretamente.
- Confira se a resolução e a imagem do monitor estão corretas.
- Teste teclado e mouse.
- Teste a conexão com a internet, se desejar. A conexão **não é obrigatória** para instalar.

> [!NOTE]
> **Não use a sessão Live para jogar ou medir desempenho.** O desempenho não representa o sistema instalado. Além disso, o ambiente de instalação roda um kernel diferente do Bazzite normal e não inclui todo o suporte a hardware.

A documentação recomenda um **teclado físico USB com fio**. Ele é necessário em dispositivos sem tela sensível ao toque; existe teclado virtual para alguns cenários, mas é preciso ter tela touch ou mouse para navegar pelo instalador. Se ativar a criptografia LUKS, um teclado USB físico será necessário para digitar a senha ao iniciar o computador (veja a seção 7.3).

Quando estiver pronto, abra o instalador do Bazzite (**Install Bazzite**). Se aparecer uma janela de boas-vindas antes, siga por ela até o instalador.

## 7. Instalar o Bazzite

O instalador apresenta as etapas abaixo. Os textos e a ordem de algumas telas podem variar ligeiramente conforme a versão.

### 7.1. Escolher idioma, região e teclado

1. Selecione **Português (Brasil)** como idioma do sistema.
2. Selecione a região e o fuso horário correspondentes à sua localização.
3. Selecione o layout correspondente ao teclado utilizado.
4. Confira se a cidade e o horário exibidos estão corretos.
5. Utilize o campo de teste, se houver, para conferir caracteres, acentos e símbolos antes de continuar.

### 7.2. Selecionar o disco

Nesta etapa, escolha o disco no qual o Bazzite será instalado.

> [!CAUTION]
> **Essa operação apaga o disco inteiro.** Se o Windows estiver instalado no disco selecionado, ele será removido junto com todos os programas, arquivos pessoais, partições e demais dados desse disco. Selecione **somente** o disco de destino.

Boas práticas:

- Remova com segurança unidades externas antes de continuar.
- Se possível, desconecte discos que não serão usados.
- Identifique o disco pelo **modelo e pela capacidade**, e não apenas pela letra ou posição.
- Se houver dúvida sobre qual dispositivo selecionar, não avance.

O instalador atual oferece apenas o particionamento automático. Se precisar de particionamento manual, a documentação oficial indica a ISO legada e o [guia de instalação legado](https://docs.bazzite.gg/General/Installation_Guide/legacy-install/), que está fora do escopo deste manual.

### 7.3. Decidir sobre a criptografia do disco

A criptografia de disco (LUKS) é **opcional**. Ela protege os dados contra quem tiver acesso físico ao disco. A documentação oficial informa que não é um passo necessário para os cenários mais comuns.

> [!CAUTION]
> Se esquecer a senha de criptografia, **não será possível abrir o disco e os dados serão perdidos**. Além disso, é necessário um **teclado USB físico** para digitar a senha ao iniciar o computador.

- Se não precisa de criptografia, pule esta etapa.
- Se decidir ativá-la, guarde a senha em local seguro e evite acentos ou caracteres que possam ser digitados de forma diferente antes de o sistema carregar.

### 7.4. Criar o usuário

Preencha as informações solicitadas:

- **Nome de usuário:** identificação utilizada para entrar no sistema.
- **Senha:** senha de acesso. Ela também autoriza operações administrativas.

Escolha uma senha forte que você consiga lembrar e guarde-a em local seguro. Evite caracteres acentuados na senha, pois o teclado usado antes de o sistema carregar pode estar configurado em outro layout.

**Não ative a conta root.** A documentação oficial não recomenda.

### 7.5. Revisar e confirmar

1. Leia o resumo das alterações que serão feitas.
2. Confira novamente o disco de destino e as informações apresentadas.
3. Confirme somente se estiver seguro de que aquele disco pode ser apagado.
4. Inicie a instalação.
5. Aguarde a conclusão. O processo pode levar alguns minutos, dependendo do hardware.

Não desligue o computador nem remova o pendrive durante a instalação.

### 7.6. Reiniciar

Quando o instalador informar que terminou, reinicie o computador. A mídia de instalação pode ser removida assim que o computador começar a reiniciar.

## 8. Primeiro reinício

1. Retire o pendrive quando o computador estiver reiniciando.
2. Aguarde o computador iniciar pelo disco instalado.
3. Se o Secure Boot estiver habilitado, deve aparecer uma **tela azul** de registro de chave. Siga a seção seguinte.
4. Entre com o usuário e a senha criados durante a instalação.

Se o computador voltar a iniciar pelo pendrive, retire-o e reinicie novamente.

Se o computador iniciar direto no Windows (ou em outra entrada), entre na BIOS e confira se a entrada do Bazzite está primeira na ordem de inicialização.

## 9. Secure Boot

O Bazzite funciona com Secure Boot, mas é necessário **registrar a chave da Universal Blue**. Sem isso, manter o Secure Boot ligado na BIOS impede o Bazzite de iniciar.

> [!NOTE]
> Pule esta seção se o Secure Boot estiver desativado na BIOS ou não for suportado pela placa.

**Atenção ao digitar a senha:** a tela de registro usa o layout de teclado **inglês (QWERTY)**, independentemente do teclado real. Além disso, a senha é registrada com caracteres invisíveis, então **nada aparece na tela enquanto você digita**. A senha abaixo é composta apenas por letras minúsculas, o que evita problemas de layout.

### 9.1. Método A — durante a instalação (recomendado)

Ao reiniciar depois da instalação, aparece uma tela azul com as opções **Continue boot**, **Enroll MOK**, **Enroll key from disk** e **Enroll hash from disk**.

1. Selecione **Enroll MOK**.
2. Siga as telas de confirmação (**Continue** e depois **Yes**, conforme o texto exibido).
3. Quando solicitar uma senha, digite exatamente:

   ```text
   universalblue
   ```

4. Selecione **Reboot**.

Se o Secure Boot **estiver desativado** ou não for suportado, selecione **Continue boot**.

### 9.2. Método B — depois da instalação

Use este método se:

- você perdeu a tela azul do Método A;
- apareceu a mensagem de erro `bad shim signature` ou `you need to load the kernel first` no GRUB;
- uma atualização de BIOS reativou o Secure Boot e o Bazzite parou de iniciar.

Passos:

1. Entre na BIOS e **desative** o Secure Boot.
2. Inicie o Bazzite normalmente.
3. Abra um terminal do sistema e execute:

   ```bash
   ujust enroll-secure-boot-key
   ```

4. Se solicitar a senha para registrar a chave, digite:

   ```text
   universalblue
   ```

5. Para reiniciar diretamente na BIOS (quando houver suporte), execute:

   ```bash
   ujust bios
   ```

6. Na BIOS, **reative** o Secure Boot e salve.
7. No próximo boot, aparece a tela azul **MokManager**. Selecione **Enroll MOK** e digite `universalblue` quando solicitado.

Depois do reinício seguinte, a chave está registrada e o Secure Boot pode permanecer ligado.

## 10. Configuração inicial do sistema

Depois de entrar no Bazzite pela primeira vez, faça as configurações abaixo.

### 10.1. Conhecer o menu de inicialização (GRUB)

No primeiro boot, o sistema mostra uma tela com a implantação (*deployment*) atual e a anterior. Esse menu é a forma de **voltar a uma versão anterior** do sistema se uma atualização causar problemas. Veja a seção 10.5.

Se o menu não aparecer em um boot normal, é esperado: ele pode ser exibido manualmente em caso de falha de inicialização (veja a seção 10.5).

### 10.2. Ajustar as configurações do sistema

Na primeira inicialização, abra as configurações do ambiente gráfico e confira resolução, taxa de atualização, escala, idioma, teclado e fuso horário. A escala pode aparecer incorreta inicialmente.

**KDE Plasma:** abra **Configurações do Sistema → Tela e Monitor**.  
**GNOME:** abra **Configurações → Monitores**.

Se utilizar mais de um monitor, confira a disposição e a tela principal. Neste computador, o LG UltraGear 27GS60F-B suporta até 180 Hz; escolha essa taxa somente se estiver disponível e estável. Teste também áudio, microfone, rede, Bluetooth, USB, suspensão e retomada.

### 10.2.1. Conhecer o Bazzite Portal e o Bazaar

A documentação atual recomenda familiarizar-se primeiro com o **Bazzite Portal**, que reúne tarefas de manutenção e configurações específicas do projeto, e utilizar o **Bazaar** como loja principal para aplicativos gráficos.

1. Abra o Bazzite Portal pelo menu e leia as opções disponíveis antes de executar uma ação.
2. Para saber o que um comando `ujust` faz antes de executá-lo, utilize `ujust --show NOME_DO_COMANDO`.
3. Abra o Bazaar e confira a origem do aplicativo antes de instalá-lo.
4. Evite adicionar camadas ao sistema base apenas para instalar um aplicativo gráfico que já exista no Flathub.

A hierarquia de instalação e exemplos estão no [catálogo de programas](../instalacao-de-programas/README.md) e na [documentação oficial de software do Bazzite](https://docs.bazzite.gg/Installing_and_Managing_Software/).


### 10.3. Conferir o driver da NVIDIA

Diferente do Linux Mint, o Bazzite já vem com os drivers NVIDIA incorporados na imagem para GPUs NVIDIA. Não há etapa de "Gerenciador de Drivers" e **não é recomendado instalar drivers por conta própria**.

Para conferir:

1. Abra um terminal.
2. Execute:

   ```bash
   nvidia-smi
   ```

3. O comando deve listar a **GeForce RTX 4070** e a versão do driver.

Se o comando falhar ou a placa não aparecer, confira se foi baixada a imagem correta (Nvidia, *GTX 16xx or RTX series*) e se o registro da chave de Secure Boot foi concluído (seção 9).

Os codecs de vídeo também não exigem uma etapa separada: o Bazzite já vem com suporte a codificação e decodificação de vídeo aceleradas por hardware.

### 10.4. Atualizar o sistema

O Bazzite Desktop verifica atualizações automaticamente todos os dias. O sistema aguarda períodos de pouca atividade — por exemplo, quando o computador não está executando jogos ou tarefas intensivas — para baixar as atualizações. Elas são aplicadas no próximo reinício. Aplicativos instalados pelo Bazaar podem ser atualizados sem reiniciar.

Para atualizar manualmente pela interface gráfica:

1. Abra o **Bazzite Updater** pelo menu.
2. Verifique as atualizações disponíveis.
3. Aplique-as e reinicie o computador quando o sistema solicitar.

**Pelo terminal:** se estiver sem ambiente gráfico, conectado por SSH ou em um terminal TTY, abra um terminal do sistema e execute:

~~~bash
ujust update
~~~

Esse comando atualiza o sistema, os aplicativos Flatpak e os contêineres. Não é necessário utilizá-lo junto com o Bazzite Updater na mesma operação.

Pontos de atenção:

- O Bazzite precisa de **pelo menos 3% de espaço livre** no disco de instalação para atualizar corretamente.
- Conexões configuradas como limitadas (*metered*) pausam as atualizações automáticas.
- Para ver as diferenças de pacotes entre a imagem atual e a pendente, use:

~~~bash
rpm-ostree db diff
~~~

- Os registros de mudanças ficam na [página de lançamentos do Bazzite](https://github.com/ublue-os/bazzite/releases). Confira a versão e a branch correspondentes à sua instalação, pois muitos lançamentos são apenas da branch de testes.

As atualizações do sistema são aplicadas no próximo reinício. Não desligue o computador enquanto uma atualização estiver sendo preparada.

### 10.5. Voltar a uma versão anterior (rollback)

O Bazzite mantém implantações do sistema para permitir retornar a uma versão anterior quando uma atualização causar problemas. É uma forma de recuperação do **sistema operacional**, mas não equivale a um backup completo nem a um snapshot de todos os arquivos pessoais.

O sistema mantém, por padrão, **duas implantações**: a atual e a anterior. Se uma atualização causar problemas, é possível iniciar pela implantação anterior e defini-la como principal. O rollback do sistema não afeta os arquivos pessoais.

Formas de voltar:

- **Pelo Bazzite Updater:** se ainda houver acesso à sessão gráfica, abra o menu de rollback no aplicativo.
- **Pelo terminal:** se o ambiente gráfico não iniciar, abra um TTY e execute:

~~~bash
rpm-ostree rollback
~~~

Depois, reinicie o computador.
- **Pelo GRUB, se o sistema não iniciar:** selecione a implantação de backup **ostree:1** para iniciar a versão anterior. O Bazzite deve mostrar automaticamente o menu após uma falha de inicialização. Se ele não aparecer, pressione Esc uma vez e depois a seta para baixo. Se o menu estiver configurado para ficar oculto, pode ser necessário segurar Shift ou F8.

Depois de iniciar pela implantação anterior, utilize o Bazzite Updater ou o comando rpm-ostree rollback para defini-la como principal. Caso contrário, o sistema poderá tentar iniciar novamente a implantação que apresentou problema no próximo reinício.

Para impedir que uma versão funcional seja removida na próxima atualização, é possível fixar (*pin*) uma implantação:

~~~bash
rpm-ostree status -v
sudo ostree admin pin 0
~~~

O primeiro comando mostra os índices das implantações; 0 é normalmente a atual e 1 a anterior. **O índice pode mudar após cada operação do rpm-ostree**, portanto confira novamente antes de fixar. Para desafixar, use:

~~~bash
sudo ostree admin pin -u ÍNDICE
~~~

O rollback é semelhante a um snapshot somente no sentido de permitir voltar o sistema a um estado anterior. Ele **não substitui o backup** de documentos, fotos, projetos, saves ou bibliotecas de jogos. Mantenha esses arquivos em uma cópia separada.

### 10.6. Instalar programas

O Bazzite é um sistema baseado em imagem (*Atomic*). Por isso, a instalação de programas é diferente daquela utilizada em distribuições tradicionais.

**Não utilize apt, pacman ou dnf diretamente no sistema base.** Esses gerenciadores podem ser usados dentro de contêineres apropriados, mas não devem ser tratados como gerenciadores de pacotes do host.

A documentação recomenda a seguinte ordem:

1. **Bazzite Portal / ujust:** primeira opção para configurações e tarefas específicas do Bazzite. O Portal oferece uma interface para scripts mantidos pelo projeto; o conjunto de aplicativos disponíveis nele é limitado.
2. **Bazaar (Flatpak/Flathub):** principal opção para instalar aplicativos gráficos comuns.
3. **Homebrew:** indicado principalmente para ferramentas de linha de comando e utilitários de terminal.
4. **Contêineres (Distrobox / Quadlet):** utilize Distrobox para instalar pacotes de outras distribuições em um ambiente isolado e exportar aplicativos para o desktop. Quadlet é voltado à execução de serviços em contêineres.
5. **AppImage:** alternativa para aplicativos portáteis. Baixe somente de fontes confiáveis; o Gear Lever, disponível no Bazaar, ajuda a integrar e gerenciar AppImages.
6. **rpm-ostree (camadas de pacotes):** último recurso, quando as opções anteriores não atendem à necessidade. Pacotes em camadas podem causar conflitos e dificultar atualizações do sistema.

O guia detalhado de programas está em [instalação de programas](../instalacao-de-programas/README.md). Consulte também a [documentação oficial de instalação e gerenciamento de software](https://docs.bazzite.gg/Installing_and_Managing_Software/).

Evite instalar scripts aleatórios com permissões administrativas. Antes de utilizar um comando ujust, você pode conferir o que ele faz com ujust --show NOME_DO_COMANDO.

### 10.7. Discos secundários e bibliotecas de jogos

Se utilizar um segundo SSD ou HDD para armazenar jogos, confira o sistema de arquivos antes de criar uma biblioteca da Steam.

A documentação do Bazzite recomenda:

| Tipo de unidade | Sistema de arquivos recomendado |
|---|---|
| SSD | Btrfs |
| HDD | Ext4 |

**Não utilize uma biblioteca de jogos Proton/Wine em NTFS.** O uso de bibliotecas NTFS do Windows não é suportado e pode causar problemas de compatibilidade ou perda de dados. FAT32 e exFAT também não são recomendados para bibliotecas de jogos Linux.

Antes de alterar o sistema de arquivos:

1. Faça backup dos arquivos que deseja preservar.
2. Confira o modelo e a capacidade da unidade.
3. Confirme que a unidade não contém dados necessários.
4. Só então considere formatá-la com o sistema de arquivos adequado.

> [!CAUTION]
> Formatar um disco secundário apaga todo o seu conteúdo. Não formate o HDD ou SSD apenas para criar uma biblioteca de jogos caso ele também armazene documentos, fotos, projetos ou backups. Separe os dados e mantenha uma cópia segura antes de qualquer alteração.

Para configurar a montagem automática de unidades secundárias, consulte a [documentação oficial de montagem de discos](https://docs.bazzite.gg/Advanced/Auto-Mounting_Secondary_Drives/).

### 10.8. Conferência final

Antes de considerar a instalação concluída, confira:

- O computador inicia diretamente no Bazzite, sem depender do pendrive.
- O Secure Boot está funcionando (se estiver habilitado) e o sistema inicia sem a mensagem de `bad shim signature`.
- O idioma, o teclado, o fuso horário e a escala de tela estão corretos.
- A conexão com a internet funciona.
- Áudio, vídeo e periféricos básicos estão funcionando.
- O `nvidia-smi` lista a RTX 4070.
- As atualizações foram verificadas e aplicadas.
- O menu de rollback está acessível (GRUB, Bazzite Updater ou rpm-ostree rollback).
- Os discos destinados a bibliotecas de jogos utilizam Btrfs (SSD) ou Ext4 (HDD), se aplicável.
- Não há biblioteca Proton/Wine sendo utilizada diretamente em NTFS, FAT32 ou exFAT.
- Existe backup dos arquivos pessoais fora do disco do sistema.

Registre a imagem (KDE ou GNOME), a versão instalada e a data para facilitar futuras manutenções. Depois, siga o [Guia de Jogos do Bazzite](https://docs.bazzite.gg/Gaming/) para configurar Steam, Proton e outros launchers.

## Fontes e documentação

- [Bazzite — site oficial e seletor de imagens](https://bazzite.gg/)
- [Documentação do Bazzite](https://docs.bazzite.gg/)
- [Guia de instalação](https://docs.bazzite.gg/General/Installation_Guide/install-guide/)
- [Configuração pós-instalação](https://docs.bazzite.gg/General/Installation_Guide/post-installation/)
- [Guia de solução de problemas da instalação](https://docs.bazzite.gg/General/Installation_Guide/troubleshoot_guide/)
- [Compatibilidade de hardware](https://docs.bazzite.gg/Gaming/Hardware_compatibility_for_gaming/)
- [Secure Boot](https://docs.bazzite.gg/General/Installation_Guide/secure_boot/)
- [Atualizações, rollback e rebase](https://docs.bazzite.gg/Installing_and_Managing_Software/Updates_Rollbacks_and_Rebasing/)
- [Guia de atualização](https://docs.bazzite.gg/Installing_and_Managing_Software/Updates_Rollbacks_and_Rebasing/updating_guide/)
- [Rollbacks](https://docs.bazzite.gg/Installing_and_Managing_Software/Updates_Rollbacks_and_Rebasing/rolling_back_system_updates/)
- [Instalação e gerenciamento de software](https://docs.bazzite.gg/Installing_and_Managing_Software/)
- [Fedora Media Writer](https://github.com/FedoraQt/MediaWriter/releases)
- [Guia de jogos do Bazzite](https://docs.bazzite.gg/Gaming/)
