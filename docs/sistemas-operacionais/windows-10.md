# Windows 10 22H2 — instalação limpa

**Versão de referência:** Windows 10 22H2 — última versão geral do Windows 10.  
**Cenário documentado:** instalação limpa no SSD NVMe WD Green SN350 de 1 TB, preservando o HDD WDC de 1 TB.  
**Mídia:** pendrive inicializável criado pelo Windows usando a ferramenta oficial da Microsoft.

> [!WARNING]
> **O Windows 10 é um sistema legado.** O suporte regular terminou em **14 de outubro de 2025**. Depois dessa data, a Microsoft deixou de fornecer atualizações gratuitas de segurança, atualizações de recursos e suporte técnico para a versão 22H2.
>
> Consumidores com dispositivos elegíveis inscritos no programa ESU podem receber atualizações críticas e importantes de segurança até **12 de outubro de 2027**. O ESU não oferece novos recursos, correções não relacionadas à segurança nem suporte técnico. Para uma instalação de uso diário, prefira o Windows 11 se o computador for compatível.

A instalação descrita neste guia apaga todas as partições do SSD selecionado. Neste computador, isso remove o Windows, os programas e todos os arquivos que estiverem no SSD WD Green SN350. O HDD WDC de 1 TB deverá permanecer desconectado durante a instalação para evitar apagá-lo por engano.

## 1. Sobre a versão e o suporte

O Windows 10 22H2 é a última versão geral disponibilizada para o Windows 10. Não existe uma versão 23H2 ou posterior da edição geral do Windows 10 para substituir a 22H2.

A Microsoft encerrou o suporte regular em 14 de outubro de 2025. O sistema continua funcionando e ainda pode ser instalado, mas não recebe atualizações gratuitas regulares de segurança ou suporte técnico.

### Programa ESU para consumidores

O programa **Extended Security Updates (ESU)** oferece uma extensão temporária de atualizações para dispositivos pessoais elegíveis que utilizam Windows 10 22H2.

- As atualizações ESU cobrem correções críticas e importantes de segurança.
- Não incluem novos recursos, melhorias de produto, correções não relacionadas à segurança ou suporte técnico.
- A cobertura do programa para consumidores termina em **12 de outubro de 2027**.
- A inscrição exige uma conta Microsoft de administrador e o atendimento aos requisitos do programa.
- As opções de inscrição e eventual custo podem variar por região.

Para dispositivos pessoais elegíveis, a inscrição pode ser iniciada em **Configurações → Atualização e Segurança → Windows Update → Inscrever-se agora**, quando o botão estiver disponível.

Leia os requisitos e as condições atuais antes de optar pelo Windows 10:

- [Fim do suporte do Windows 10](https://support.microsoft.com/pt-br/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025)
- [ESU do Windows 10 para consumidores](https://www.microsoft.com/pt-BR/windows/extended-security-updates)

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

Utilizaremos a **Media Creation Tool**, ferramenta oficial da Microsoft para baixar o Windows 10 22H2 e preparar o pendrive inicializável.

> [!CAUTION]
> A criação da mídia apaga todo o conteúdo do pendrive selecionado. Faça uma cópia dos arquivos que deseja preservar e confira cuidadosamente o dispositivo antes de continuar.

### 3.1. Baixar a ferramenta oficial

1. Acesse [Baixar o Windows 10 — Microsoft](https://www.microsoft.com/pt-br/software-download/windows10).
2. Localize a seção **Criar mídia de instalação do Windows 10**.
3. Clique em **Baixar agora**.
4. Salve o arquivo da Media Creation Tool no computador.
5. Conecte o pendrive vazio com pelo menos 8 GB.

A ferramenta disponibilizada pela Microsoft prepara a mídia do Windows 10 22H2.

### 3.2. Criar a mídia

1. Abra o arquivo baixado como administrador.
2. Aguarde a ferramenta iniciar e aceite os termos de licença.
3. Na tela **O que você quer fazer?**, selecione **Criar mídia de instalação para outro computador**.
4. Clique em **Avançar**.
5. Confira o idioma, a edição e a arquitetura.
6. Para este computador, utilize **Windows 10** e arquitetura **64 bits (x64)**.
7. Se as opções estiverem diferentes das desejadas, desmarque **Usar as opções recomendadas para este computador** e selecione o idioma e a arquitetura corretos.
8. Escolha **Unidade flash USB**.
9. Clique em **Avançar**.
10. Selecione o pendrive correto pelo nome e pela capacidade.
11. Confira novamente se não selecionou outro disco ou unidade externa.
12. Clique em **Avançar** e aguarde o download e a criação da mídia.
13. Quando a ferramenta informar que o pendrive está pronto, clique em **Concluir**.

Não remova o pendrive enquanto a ferramenta estiver trabalhando.

**Fonte oficial:** [Baixar o Windows 10 — criar mídia de instalação](https://www.microsoft.com/pt-br/software-download/windows10).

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

## 5. Instalar o Windows 10

As telas podem variar um pouco conforme a atualização da mídia, mas o fluxo principal é o seguinte.

### 5.1. Idioma e teclado

1. Na tela inicial do Windows Setup, selecione o idioma.
2. Selecione o formato de hora e moeda.
3. Escolha o layout do teclado.
4. Clique em **Avançar**.

### 5.2. Iniciar a instalação

1. Clique em **Instalar agora**.
2. Aguarde a próxima tela.

### 5.3. Chave do produto e edição

Se o instalador solicitar uma chave do produto:

- Informe uma chave válida correspondente à licença que será utilizada; ou
- Se o computador já possui uma licença digital do Windows 10 para a mesma edição e o sistema será reinstalado no mesmo dispositivo, selecione **Não tenho uma chave do produto**.

Se for apresentada uma lista de edições, escolha a edição correspondente à licença existente:

- **Windows 10 Home:** somente quando a licença do dispositivo for Home.
- **Windows 10 Pro:** quando a licença do dispositivo for Pro.

Neste computador, o inventário anterior registrava Windows 10 Pro. Confirme a edição/licença antes de prosseguir; não escolha Pro apenas porque ela aparece na lista.

Em alguns computadores, a chave está armazenada no firmware e será detectada automaticamente.

### 5.4. Termos de licença

Leia os termos apresentados, marque a opção de aceitação e continue.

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

O Windows Setup criará automaticamente as partições necessárias para a instalação.

Não exclua partições de qualquer outro disco ou unidade. Não utilize comandos `diskpart` ou `clean` neste procedimento. Se houver qualquer dúvida sobre qual linha corresponde ao SSD, pare e cancele antes de confirmar.

### 5.7. Aguardar a instalação

1. Aguarde a cópia dos arquivos e as etapas do instalador.
2. O computador será reiniciado algumas vezes.
3. Não desligue o computador durante o processo.
4. No primeiro reinício, não inicie novamente a instalação pelo pendrive. Remova o pendrive quando o computador reiniciar ou escolha **Windows Boot Manager** no menu de inicialização, se necessário.

## 6. Configuração inicial do Windows 10

Depois que o Windows iniciar pelo SSD, será apresentada a configuração inicial (*OOBE*).

1. Selecione região e idioma.
2. Confirme o layout do teclado.
3. Adicione outro layout, se necessário.
4. Conecte-se à rede, quando solicitado.
5. Siga as instruções para configurar o dispositivo para uso pessoal ou organizacional.
6. Entre com uma conta Microsoft ou escolha uma opção de conta local, caso seja oferecida para a edição e o fluxo de instalação.
7. Leia as opções de privacidade e selecione suas preferências.
8. Aguarde a conclusão da configuração.

Se pretende inscrever o computador no ESU para consumidores, será necessário utilizar uma conta Microsoft de administrador durante o processo de inscrição, mesmo que tenha configurado inicialmente uma conta local.

## 7. Primeiro acesso e ativação

Depois que a área de trabalho aparecer:

1. Confirme que o Windows iniciou pelo SSD.
2. Abra **Configurações → Atualização e Segurança → Ativação**.
3. Confira se o Windows está ativado.
4. Confirme se a edição instalada corresponde à licença.
5. Caso exista uma licença digital, conecte-se à conta Microsoft vinculada a ela e aguarde a verificação online.
6. Se houver erro de ativação, utilize a solução de problemas de ativação da Microsoft antes de comprar outra licença.

Uma licença digital pode ser reaplicada após a reinstalação no mesmo dispositivo, desde que a edição instalada corresponda à licença.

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

### 9.1. Atualizar o Windows 10

1. Abra **Configurações → Atualização e Segurança → Windows Update**.
2. Clique em **Verificar se há atualizações**.
3. Instale as atualizações que estiverem disponíveis para o dispositivo.
4. Reinicie quando solicitado.

Lembre-se: o Windows 10 22H2 não recebe mais atualizações gratuitas regulares de segurança após 14 de outubro de 2025. Para continuar recebendo atualizações críticas e importantes, o dispositivo pessoal precisa atender aos requisitos e estar inscrito no ESU.

### 9.2. Inscrever-se no ESU, se elegível

Para consumidores, o dispositivo deve atender aos requisitos publicados pela Microsoft, incluindo:

- Windows 10 versão 22H2 em edição elegível (Home, Pro, Pro Education ou Workstations).
- Atualizações mais recentes instaladas.
- Pacote de preparação de licenciamento ESU exigido pela Microsoft.
- Conta Microsoft de administrador.

Quando o dispositivo for elegível:

1. Abra **Configurações → Atualização e Segurança → Windows Update**.
2. Procure a opção **Inscrever-se agora**.
3. Siga as instruções para entrar com a conta Microsoft de administrador.
4. Leia as modalidades de inscrição apresentadas para sua região e escolha a opção desejada.
5. Confirme se a inscrição foi concluída.
6. Verifique periodicamente o Windows Update para instalar as atualizações ESU.

A cobertura do programa para consumidores termina em **12 de outubro de 2027**. A inscrição não transforma o Windows 10 em um sistema com suporte regular e não inclui novos recursos nem suporte técnico.

Confira os requisitos atuais em [ESU do Windows 10 para consumidores](https://www.microsoft.com/pt-BR/windows/extended-security-updates).

### 9.3. Instalar drivers do computador

Utilize fontes oficiais:

- **Chipset AMD:** use a página oficial da AMD, selecionando o chipset/plataforma correspondente.
- **GPU NVIDIA:** utilize a página oficial de drivers NVIDIA para a RTX 4070.
- **Rede, áudio e demais componentes:** consulte a página de suporte da placa-mãe Gigabyte, selecionando o modelo e a revisão exatos.
- Não escolha drivers de outra revisão de placa-mãe por aproximação.

Depois da instalação, abra o **Gerenciador de Dispositivos** e verifique se não existem dispositivos desconhecidos ou marcados com erro.

### 9.4. Conferir o monitor

O monitor registrado neste projeto é o **LG UltraGear 27GS60F-B**, com suporte a até 180 Hz.

1. Abra **Configurações → Sistema → Tela**.
2. Entre em **Configurações avançadas de vídeo**.
3. Selecione o monitor correto.
4. Escolha a taxa de atualização de até 180 Hz, caso esteja disponível.
5. Confirme se a resolução está correta.

A taxa disponível depende também da conexão e do cabo utilizado.

### 9.5. Conferir segurança e recuperação

- Confira se o Windows Defender/Segurança do Windows está ativo.
- Confirme se o dispositivo está inscrito no ESU, caso tenha optado por esse programa.
- Guarde a chave de recuperação do BitLocker em local privado, se a criptografia estiver ativa.
- Não armazene senhas, chaves de produto ou chaves de recuperação no repositório.

### 9.6. Instalar os programas

Quando o Windows estiver atualizado e estável, prossiga para a Etapa 4 do [Manual de Formatação](../manuais/manual-formatacao.md), que orienta a reinstalação dos programas utilizando WinGet.

## Referências oficiais

- [Baixar o Windows 10 — Microsoft](https://www.microsoft.com/pt-br/software-download/windows10)
- [Criar mídia de instalação para o Windows](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/create-installation-media-for-windows)
- [Requisitos de sistema do Windows 10](https://support.microsoft.com/pt-br/windows/experience/windows-10-system-requirements)
- [Fim do suporte do Windows 10](https://support.microsoft.com/pt-br/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025)
- [ESU do Windows 10 para consumidores](https://www.microsoft.com/pt-BR/windows/extended-security-updates)
- [Pacote de preparação do licenciamento ESU — KB5126256](https://support.microsoft.com/pt-br/servicing/os/windows-10/2026/09/kb5126256-windows-10-21h2-22h2-standalone-cbs)
- [Ativar o Windows](https://support.microsoft.com/pt-br/windows/activation/activate-windows)
- [AMD — Drivers e suporte](https://www.amd.com/pt/support)
- [NVIDIA — Download de drivers](https://www.nvidia.com/Download/index.aspx)
- [Gigabyte — Suporte](https://www.gigabyte.com/Support)
