# Windows 11 26H2 — instalação limpa

**Versão de referência:** Windows 11 2026 Update — versão **26H2**.  
**Cenário documentado:** instalação limpa no SSD NVMe WD Green SN350 de 1 TB, preservando o HDD WDC de 1 TB.  
**Mídia:** pendrive inicializável criado pelo Windows usando a ferramenta oficial da Microsoft.

**Status:** procedimento documentado; confirmar backup, compatibilidade, mídia, licença e identificação real dos discos antes de executar.

> [!CAUTION]
> A instalação limpa descrita neste guia apaga todas as partições do SSD selecionado. Neste computador, isso remove o Windows, os programas e todos os arquivos que estiverem no SSD WD Green SN350. O HDD WDC de 1 TB deverá permanecer desconectado durante a instalação para não correr o risco de apagá-lo por engano.

## 1. Verificar a compatibilidade do computador

O Windows 11 exige que o computador atenda aos requisitos mínimos da Microsoft.

Os principais requisitos são:

- Processador de 64 bits, com pelo menos 1 GHz e dois núcleos, presente na lista de processadores compatíveis.
- Pelo menos 4 GB de memória RAM.
- Dispositivo de armazenamento com pelo menos 64 GB.
- Firmware UEFI compatível com Secure Boot.
- TPM 2.0.
- Placa de vídeo compatível com DirectX 12 e driver WDDM 2.0.
- Tela HD (720p) maior que 9 polegadas.

### Compatibilidade já registrada neste computador

As informações coletadas anteriormente indicam:

| Componente/configuração | Informação registrada |
|---|---|
| Processador | AMD Ryzen 9 5900X |
| Memória RAM | 16 GB DDR4 |
| Placa de vídeo | NVIDIA GeForce RTX 4070 Gigabyte |
| Firmware | UEFI |
| TPM | TPM 2.0 reportado |
| Secure Boot | Habilitado na coleta anterior |

Esses dados indicam compatibilidade preliminar, mas devem ser conferidos novamente antes da instalação.

### Conferir pelo Windows

1. Execute o aplicativo oficial [Verificação de integridade do PC (PC Health Check)](https://aka.ms/GetPCHealthCheckApp).
2. Clique em **Verificar agora** para conferir a compatibilidade com o Windows 11.
3. Pressione `Win + R`, digite `msinfo32` e pressione Enter.
4. Confira se **Modo da BIOS** aparece como **UEFI** e se **Estado da Inicialização Segura** aparece como **Ativado**.
5. Pressione `Win + R`, digite `tpm.msc` e pressione Enter.
6. Confira se o TPM está pronto para uso e se a versão da especificação é **2.0**.

Não tente contornar os requisitos mínimos com imagens modificadas ou alterações não documentadas.

**Fonte oficial:** [Requisitos de sistema do Windows 11](https://support.microsoft.com/pt-br/windows/experience/compatibility/windows-11-system-requirements).

## 2. Preparar a instalação

Antes de criar o pendrive:

- Concluir e validar o backup descrito em [Preparação do backup](../backup-e-recuperacao/preparacao.md).
- Confirmar que os arquivos importantes também existem em uma segunda cópia.
- Conferir a chave de recuperação do BitLocker, caso esteja ativo.
- Confirmar a edição/licença do Windows que será instalada (Home ou Pro).
- Ter acesso à conta Microsoft associada à licença digital, caso exista.
- Separar um pendrive vazio com pelo menos 8 GB.
- Ter uma conexão estável com a internet.

### Discos envolvidos neste computador

| Disco | Modelo | Destino |
|---|---|---|
| SSD NVMe de 1 TB | WD Green SN350 | Será apagado por completo durante a instalação limpa. |
| HDD SATA de 1 TB | WDC WD10EADS-00L5B1 | Deve permanecer intacto e desconectado durante a instalação. |

O SSD de 1 TB aparece no Windows Setup com capacidade aproximada de 931 GiB.

Este procedimento está preparado para o cenário acima. Se os discos, modelos ou capacidades forem diferentes no dia da instalação, pare e identifique os dispositivos novamente. Nunca selecione um disco apenas por sua posição na lista.

## 3. Criar o pendrive inicializável pelo Windows

Utilizaremos a **Media Creation Tool**, ferramenta oficial da Microsoft. Ela baixa os arquivos da versão atual do Windows 11 e prepara automaticamente o pendrive inicializável.

> [!CAUTION]
> A criação da mídia apaga todo o conteúdo do pendrive selecionado. Faça uma cópia dos arquivos que deseja preservar e confira cuidadosamente o dispositivo antes de continuar.

### 3.1. Baixar a ferramenta oficial

1. Acesse [Baixar o Windows 11 — Microsoft](https://www.microsoft.com/pt-br/software-download/windows11).
2. Localize a seção **Criar mídia de instalação do Windows 11**.
3. Clique em **Baixar agora**.
4. Salve o arquivo `MediaCreationTool.exe` no computador.
5. Conecte o pendrive vazio de pelo menos 8 GB.

A página oficial indica a versão atual do Windows 11. Na data desta revisão, ela corresponde ao Windows 11 2026 Update (26H2).

### 3.2. Criar a mídia

1. Abra o arquivo `MediaCreationTool.exe` como administrador.
2. Aceite os termos de licença.
3. Na tela **O que você quer fazer?**, selecione **Criar mídia de instalação para outro computador**.
4. Clique em **Avançar**.
5. Confira o idioma, a edição e a arquitetura.
6. Para este computador, utilize arquitetura **64 bits (x64)**.
7. Se as opções estiverem diferentes das desejadas, desmarque **Usar as opções recomendadas para este computador** e selecione o idioma correto.
8. Escolha **Unidade flash USB**.
9. Clique em **Avançar**.
10. Selecione o pendrive correto pelo nome e pela capacidade.
11. Confira novamente se não selecionou outro disco ou unidade externa.
12. Clique em **Avançar** e aguarde o download e a criação da mídia.
13. Quando a ferramenta informar que o pendrive está pronto, clique em **Concluir**.

Não remova o pendrive enquanto a ferramenta estiver trabalhando. A mídia estará pronta para iniciar o instalador do Windows 11.

**Fonte oficial:** [Criar mídia de instalação para o Windows](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/create-installation-media-for-windows).

## 4. Preparar os discos e iniciar pelo pendrive

A instalação será realizada no SSD, mantendo o HDD de backup desconectado.

1. Conclua a criação do pendrive.
2. Desligue o computador completamente.
3. Desconecte o cabo de energia.
4. Desconecte temporariamente o HDD WDC de 1 TB da placa-mãe ou da alimentação.
5. Mantenha conectado o SSD NVMe WD Green SN350 e o pendrive de instalação.
6. Reconecte a energia e ligue o computador.
7. Abra o menu de boot da placa-mãe Gigabyte; normalmente, utilize a tecla `F12`.
8. Selecione a entrada do pendrive identificada como **UEFI**.
9. Aguarde o Windows Setup iniciar.

Desconectar o HDD reduz o risco de apagar o disco incorreto e evita que o instalador utilize o HDD para arquivos de inicialização.

Se o computador iniciar o sistema instalado em vez do pendrive, desligue-o completamente e tente novamente pelo menu de boot.

## 5. Instalar o Windows 11

As telas podem variar ligeiramente conforme a atualização da ferramenta de instalação, mas o fluxo principal é o seguinte.

### 5.1. Idioma e teclado

1. Na tela inicial do Windows Setup, selecione o idioma desejado.
2. Selecione o formato de hora e moeda.
3. Escolha o layout do teclado.
4. Clique em **Avançar**.

### 5.2. Iniciar a instalação

1. Clique em **Instalar Windows 11**.
2. Caso apareça uma tela de confirmação informando que os arquivos, aplicativos e configurações serão removidos, leia o aviso e confirme somente se estiver realizando a instalação limpa planejada.
3. Aguarde a próxima etapa.

### 5.3. Chave do produto e edição

Se o instalador solicitar uma chave do produto:

- Informe uma chave válida correspondente à licença que será utilizada; ou
- Se o computador já possui uma licença digital para a mesma edição e o Windows será reinstalado no mesmo dispositivo, selecione **Não tenho uma chave do produto**.

Se for apresentada uma lista de edições, escolha a edição correspondente à licença existente:

- **Windows 11 Home:** somente quando a licença do dispositivo for Home.
- **Windows 11 Pro:** quando a licença do dispositivo for Pro.

Não escolha uma edição diferente esperando que a licença existente a ative automaticamente.

Em alguns computadores, a chave está armazenada no firmware e será detectada automaticamente. Nesse caso, o instalador pode não apresentar essa tela.

### 5.4. Termos de licença

Leia os termos apresentados e aceite-os para continuar.

### 5.5. Escolher a instalação personalizada

Quando aparecer a pergunta sobre o tipo de instalação, selecione:

**Personalizada: instalar apenas o Windows (avançado)**

Essa opção permite escolher o disco e remover as partições antigas para realizar uma instalação limpa.

### 5.6. Excluir as partições do SSD

> [!CAUTION]
> **Esta etapa apaga os dados.** Não exclua nenhuma partição antes de identificar o SSD correto e confirmar que o backup foi concluído.

1. Na lista de discos e partições, identifique o SSD WD Green SN350 de 1 TB.
2. Como o HDD estará desconectado, o SSD deverá ser o único disco interno disponível.
3. Confirme a capacidade aproximada de 931 GiB e confira as informações do dispositivo.
4. Selecione cada partição pertencente ao SSD de destino e clique em **Excluir**.
5. Confirme cada operação solicitada.
6. Continue até que reste apenas o **espaço não alocado** do SSD.
7. Selecione esse espaço não alocado.
8. Clique em **Avançar**.

O Windows Setup criará automaticamente as partições necessárias, incluindo EFI, MSR, Windows e Recuperação.

Não exclua partições de qualquer outro disco ou unidade. Não utilize comandos `diskpart` ou `clean` neste procedimento. Se houver qualquer dúvida sobre qual linha corresponde ao SSD, pare e cancele antes de confirmar.

### 5.7. Aguardar a instalação

1. O instalador começará a copiar os arquivos e preparar o sistema.
2. O computador será reiniciado algumas vezes.
3. Não desligue o computador durante o processo.
4. No primeiro reinício, não inicie novamente a instalação pelo pendrive. Remova o pendrive quando o computador reiniciar ou escolha **Windows Boot Manager** no menu de inicialização, se necessário.

## 6. Configuração inicial do Windows 11

Depois que o Windows iniciar pelo SSD, será apresentada a experiência de configuração inicial (*OOBE*).

1. Selecione o país ou região.
2. Confirme o layout do teclado.
3. Adicione outro layout, se necessário.
4. Conecte-se à internet.
5. Dê um nome ao computador, caso essa etapa seja apresentada.
6. Siga as instruções para configurar o dispositivo para uso pessoal ou organizacional.
7. Entre com a conta Microsoft solicitada ou crie uma conta, conforme o tipo de licença e uso.
8. Leia as opções de privacidade e escolha as preferências desejadas.
9. Aguarde a conclusão da configuração.

As edições Home e Pro destinadas ao uso pessoal exigem conexão com a internet e uma conta Microsoft durante a configuração inicial. Não utilize procedimentos de contorno de requisitos ou de configuração para instalação não suportada.

## 7. Primeiro acesso e ativação

Depois que a área de trabalho aparecer:

1. Confirme que o Windows iniciou pelo SSD.
2. Abra **Configurações → Sistema → Ativação**.
3. Confira se o Windows está ativado.
4. Confirme se a edição instalada corresponde à licença.
5. Caso exista uma licença digital, conecte-se à conta Microsoft vinculada a ela e aguarde a verificação online.
6. Se houver erro de ativação, utilize a solução de problemas de ativação da Microsoft antes de comprar outra licença.

Uma licença digital pode ser reaplicada após a reinstalação no mesmo dispositivo, desde que a edição instalada corresponda à licença. Não presuma que toda licença pode ser transferida para outro computador.

## 8. Reconectar o HDD preservado

Somente depois de confirmar que o Windows iniciou corretamente pelo SSD:

1. Desligue o computador completamente.
2. Desconecte o cabo de energia.
3. Reconecte o HDD WDC de 1 TB.
4. Ligue o computador.
5. No Windows, confirme que o HDD e seus arquivos aparecem.
6. A letra da unidade pode ter mudado. Localize a pasta `Backup_Formatacao` pelo conteúdo e confirme o modelo e a capacidade do disco.

Se o Windows pedir para inicializar, formatar, reparar ou verificar o HDD, cancele. Não confirme operações destrutivas nem grave dados no disco antes de entender o motivo.

## 9. Pós-instalação essencial

### 9.1. Atualizar o Windows

1. Abra **Configurações → Windows Update**.
2. Clique em **Verificar se há atualizações**.
3. Instale as atualizações disponíveis.
4. Reinicie quando solicitado.
5. Repita a verificação até não haver atualizações pendentes.

Confira também a seção **Opções avançadas → Atualizações opcionais** para verificar drivers disponibilizados pelo Windows Update.

### 9.2. Instalar drivers do computador

Instale os drivers necessários utilizando fontes oficiais:

- **Chipset AMD:** use a página oficial da AMD, selecionando o chipset/plataforma correspondente.
- **GPU NVIDIA:** utilize a página oficial de drivers NVIDIA para a RTX 4070.
- **Rede, áudio e demais componentes:** consulte a página de suporte da placa-mãe Gigabyte, selecionando o modelo e a revisão exatos.
- Não escolha drivers de outra revisão de placa-mãe por aproximação.

Depois da instalação, abra o **Gerenciador de Dispositivos** e verifique se não existem dispositivos desconhecidos ou marcados com erro.

### 9.3. Conferir o monitor

O monitor registrado neste projeto é o **LG UltraGear 27GS60F-B**, com suporte a até 180 Hz.

1. Abra **Configurações → Sistema → Tela**.
2. Entre em **Tela avançada**.
3. Selecione o monitor correto.
4. Escolha a taxa de atualização de até 180 Hz, caso esteja disponível.
5. Confirme se a resolução está correta.

A taxa disponível depende também da conexão e do cabo utilizado.

### 9.4. Conferir segurança e recuperação

- Confira se a Segurança do Windows está ativa.
- Confira se o Windows Update está funcionando.
- Guarde a chave de recuperação do BitLocker em local privado, se a criptografia estiver ativa.
- Não armazene senhas, chaves de produto ou chaves de recuperação no repositório.

### 9.5. Instalar os programas

Quando o Windows estiver atualizado e estável, prossiga para a Etapa 4 do [Manual de Formatação](../manuais/manual-formatacao.md), que orienta a reinstalação dos programas utilizando WinGet.

## Referências oficiais

- [Baixar o Windows 11](https://www.microsoft.com/pt-br/software-download/windows11)
- [Criar mídia de instalação do Windows](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/create-installation-media-for-windows)
- [Requisitos de sistema do Windows 11](https://support.microsoft.com/pt-br/windows/experience/compatibility/windows-11-system-requirements)
- [Maneiras de instalar o Windows 11](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/ways-to-install-windows-11)
- [Reinstalar o Windows com mídia de instalação](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/reinstall-windows-with-the-installation-media)
- [Ativar o Windows](https://support.microsoft.com/pt-br/windows/activation/activate-windows)
- [PC Health Check](https://aka.ms/GetPCHealthCheckApp)
- [AMD — Drivers e suporte](https://www.amd.com/pt/support)
- [NVIDIA — Download de drivers](https://www.nvidia.com/Download/index.aspx)
- [Gigabyte — Suporte](https://www.gigabyte.com/Support)
