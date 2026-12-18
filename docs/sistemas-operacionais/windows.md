# Windows 10 e Windows 11 — instalação limpa

Este guia reúne os procedimentos de instalação limpa do Windows 10 e do Windows 11. As duas versões utilizam a mesma lógica geral de instalação; as diferenças de mídia, telas, configuração inicial e suporte estão identificadas nas seções correspondentes.

## Escolher a versão

| Característica | Windows 11 | Windows 10 |
|---|---|---|
| Versão de referência | 26H2 — 2026 Update | 22H2 — última versão geral |
| Requisitos | CPU compatível, TPM 2.0, UEFI e Secure Boot | Menos restritivos |
| Suporte | Sistema atual; conferir ciclo da edição | Suporte regular encerrado em 14/10/2025 |
| Mídia | Media Creation Tool do Windows 11 | Media Creation Tool do Windows 10 |

> [!WARNING]
> **O Windows 10 é um sistema legado.** O suporte regular terminou em 14 de outubro de 2025. Consumidores com dispositivos elegíveis inscritos no ESU podem receber atualizações críticas e importantes de segurança até **12 de outubro de 2027**. O ESU não inclui novos recursos, correções não relacionadas à segurança ou suporte técnico. Prefira o Windows 11 quando o computador for compatível.

## Como usar este guia

1. Leia a preparação e os avisos de segurança.
2. Escolha Windows 10 ou Windows 11.
3. Na seção de criação do pendrive, siga somente o download correspondente à versão escolhida.
4. Siga as etapas comuns de instalação e observe as diferenças identificadas.
5. Execute as configurações pós-instalação correspondentes à versão instalada.

---

## Parte A — Windows 11 26H2

**Versão de referência:** Windows 11 2026 Update — versão **26H2**.

### A.1. Requisitos e compatibilidade

Os principais requisitos mínimos incluem processador de 64 bits compatível, 4 GB de RAM, 64 GB de armazenamento, UEFI com Secure Boot, TPM 2.0, GPU compatível com DirectX 12/WDDM 2.0 e tela HD maior que 9 polegadas.

1. Execute o [PC Health Check](https://aka.ms/GetPCHealthCheckApp) e clique em **Verificar agora**.
2. Pressione `Win + R`, digite `msinfo32` e confira **Modo da BIOS: UEFI** e o estado do Secure Boot.
3. Pressione `Win + R`, digite `tpm.msc` e confirme que o TPM está pronto para uso e usa especificação 2.0.
4. Não tente contornar requisitos com imagens modificadas ou alterações não documentadas.

**Compatibilidade registrada neste computador (confirmar novamente):** Ryzen 9 5900X, 16 GB DDR4, RTX 4070 Gigabyte, UEFI, TPM 2.0 reportado e Secure Boot habilitado na coleta anterior.

### A.2. Baixar a ferramenta e criar a mídia

1. Acesse [Baixar o Windows 11 — Microsoft](https://www.microsoft.com/pt-br/software-download/windows11).
2. Em **Criar mídia de instalação do Windows 11**, clique em **Baixar agora**.
3. Conecte um pendrive vazio de pelo menos 8 GB. A criação apaga todo o conteúdo dele.
4. Execute a Media Creation Tool como administrador e aceite os termos.
5. Selecione **Criar mídia de instalação para outro computador** e avance.
6. Confira idioma, edição e arquitetura. Para este computador, utilize **64 bits (x64)**.
7. Se necessário, desmarque **Usar as opções recomendadas para este computador** e escolha as opções corretas.
8. Selecione **Unidade flash USB**, avance e escolha o pendrive correto pelo nome e capacidade.
9. Confira novamente o dispositivo selecionado e aguarde o download e a criação.
10. Quando a ferramenta informar que o pendrive está pronto, clique em **Concluir**.

---

## Parte B — Windows 10 22H2

**Versão de referência:** Windows 10 22H2 — última versão geral do Windows 10.

### B.1. Situação de suporte e ESU

O Windows 10 22H2 continua instalável, mas o suporte regular terminou em 14 de outubro de 2025. O ESU para consumidores elegíveis oferece somente atualizações críticas e importantes de segurança até 12 de outubro de 2027; não inclui novos recursos, correções não relacionadas à segurança ou suporte técnico.

Para dispositivos pessoais elegíveis, a inscrição pode aparecer em **Configurações → Atualização e Segurança → Windows Update → Inscrever-se agora**. Ela exige conta Microsoft de administrador e os requisitos publicados pela Microsoft. As opções e eventual custo podem variar por região.

- [Fim do suporte do Windows 10](https://support.microsoft.com/pt-br/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025)
- [ESU do Windows 10 para consumidores](https://www.microsoft.com/pt-BR/windows/extended-security-updates)

### B.2. Baixar a ferramenta e criar a mídia

1. Acesse [Baixar o Windows 10 — Microsoft](https://www.microsoft.com/pt-br/software-download/windows10).
2. Em **Criar mídia de instalação do Windows 10**, clique em **Baixar agora**.
3. Conecte um pendrive vazio de pelo menos 8 GB. A criação apaga todo o conteúdo dele.
4. Execute a Media Creation Tool como administrador e aceite os termos.
5. Selecione **Criar mídia de instalação para outro computador** e avance.
6. Confira idioma, edição e arquitetura. Para este computador, utilize **64 bits (x64)**.
7. Se necessário, desmarque **Usar as opções recomendadas para este computador** e escolha as opções corretas.
8. Selecione **Unidade flash USB**, avance e escolha o pendrive correto pelo nome e capacidade.
9. Confira novamente o dispositivo selecionado e aguarde o download e a criação.
10. Quando a ferramenta informar que o pendrive está pronto, clique em **Concluir**.

---

## Parte C — Instalação comum às duas versões

### C.1. Preparação, backup e identificação dos discos

Antes de iniciar:

- Concluir e validar o backup descrito em [Preparação do backup](../backup-e-recuperacao/preparacao.md), incluindo uma segunda cópia dos arquivos importantes.
- Conferir a chave de recuperação do BitLocker, caso esteja ativo.
- Confirmar a edição/licença que será instalada (Home ou Pro) e o acesso à conta Microsoft associada à licença digital, se aplicável.
- Ter conexão estável com a internet.

| Disco | Modelo | Destino |
|---|---|---|
| SSD NVMe de 1 TB | WD Green SN350 | Será apagado por completo durante a instalação limpa. |
| HDD SATA de 1 TB | WDC WD10EADS-00L5B1 | Deve permanecer desconectado durante a instalação. |

O SSD de 1 TB aparece no Windows Setup com capacidade aproximada de 931 GiB. Se os discos, modelos ou capacidades forem diferentes no dia da instalação, pare e identifique os dispositivos novamente. Nunca selecione um disco apenas por sua posição na lista.

> [!CAUTION]
> A instalação limpa apaga todas as partições do SSD selecionado. Neste computador, isso remove o Windows, os programas e todos os arquivos que estiverem no WD Green SN350. O HDD WDC de 1 TB deve permanecer desconectado para reduzir o risco de apagá-lo por engano.

### C.2. Iniciar pelo pendrive

1. Desligue o computador completamente e desconecte o cabo de energia.
2. Desconecte temporariamente o HDD WDC de 1 TB da placa-mãe ou da alimentação.
3. Mantenha conectado o SSD NVMe WD Green SN350 e o pendrive de instalação.
4. Reconecte a energia e ligue o computador.
5. Abra o menu de boot da placa-mãe Gigabyte; normalmente, utilize `F12`.
6. Selecione a entrada do pendrive identificada como **UEFI**.
7. Aguarde o Windows Setup iniciar.

Desconectar o HDD reduz o risco de apagar o disco incorreto e evita que o instalador utilize o HDD para arquivos de inicialização. Se o computador iniciar o sistema instalado, desligue-o completamente e tente novamente pelo menu de boot.

### C.3. Idioma, início e licença

1. Selecione idioma, formato de hora/moeda e layout do teclado; clique em **Avançar**.
2. **Windows 11:** clique em **Instalar Windows 11**. Leia e confirme qualquer aviso sobre remoção de arquivos, aplicativos e configurações somente se estiver realizando a instalação limpa planejada.
3. **Windows 10:** clique em **Instalar agora**.
4. Se o instalador solicitar uma chave, informe uma chave válida ou selecione **Não tenho uma chave do produto** se o dispositivo já possuir licença digital para a mesma edição e ela será reinstalada no mesmo computador.
5. Selecione a edição correspondente à licença: Home para licença Home ou Pro para licença Pro. Não escolha outra edição esperando que a licença existente a ative.
6. Em alguns computadores, a chave está armazenada no firmware e será detectada automaticamente.
7. Leia e aceite os termos de licença.

### C.4. Instalação personalizada e seleção do SSD

1. Quando aparecer o tipo de instalação, selecione **Personalizada: instalar apenas o Windows (avançado)**.
2. Na lista de discos e partições, identifique o SSD WD Green SN350 de 1 TB. Como o HDD estará desconectado, o SSD deverá ser o único disco interno disponível.
3. Confirme a capacidade aproximada de 931 GiB e confira as informações do dispositivo.
4. Selecione cada partição pertencente ao SSD de destino e clique em **Excluir**. Confirme as operações.
5. Continue até restar somente o **espaço não alocado** do SSD.
6. Selecione o espaço não alocado e clique em **Avançar**. O Windows Setup criará automaticamente as partições necessárias.

> [!CAUTION]
> Não exclua partições de qualquer outro disco ou unidade. Não utilize `diskpart` ou `clean` neste procedimento. Se houver dúvida sobre qual linha corresponde ao SSD, pare e cancele antes de confirmar.

### C.5. Aguardar a instalação

1. Aguarde a cópia dos arquivos e as etapas do instalador.
2. O computador será reiniciado algumas vezes. Não o desligue durante o processo.
3. No primeiro reinício, não inicie novamente a instalação pelo pendrive. Remova-o quando o computador reiniciar ou escolha **Windows Boot Manager** no menu de inicialização, se necessário.

### C.6. Configuração inicial (OOBE) e conta local

1. Selecione país/região, confirme o layout do teclado e adicione outro layout se necessário.
2. Se estiver instalando o Windows 11 Pro e quiser criar a conta local pelo caminho de domínio, escolha **Configurar para trabalho ou escola** quando essa opção aparecer. Para outras edições ou telas, siga a alternativa correspondente abaixo.
3. Se o Windows solicitar conexão com a internet, siga a alternativa correspondente à edição instalada.

**Windows 11 Pro — criar uma conta local durante a instalação:**

1. Quando aparecer a escolha entre configurar o dispositivo para uso pessoal ou para trabalho/escola, selecione **Configurar para trabalho ou escola**.
2. Avance até a tela de entrada e abra **Opções de entrada**.
3. Selecione **Ingressar no domínio em vez disso** (o nome pode aparecer como **Domain join instead**).
4. Crie o nome do usuário local e, se desejar, uma senha e perguntas de segurança.
5. Continue a configuração. Essa opção cria uma conta local; não é necessário entrar com uma conta Microsoft.

**Alternativa quando a opção de domínio não aparecer (Windows 11):**

A disponibilidade dos caminhos pode mudar entre versões e atualizações do instalador. Na tela de configuração inicial, pressione `Shift + F10` para abrir o Prompt de Comando e execute:

```cmd
OOBE\BYPASSNRO
```

Se o comando estiver disponível na mídia utilizada, o computador será reiniciado e a configuração oferecerá **Não tenho internet**. Selecione essa opção e depois **Continuar com configuração limitada** para criar uma conta local. Se o comando não for reconhecido, feche o Prompt de Comando e use outro caminho disponível para a build instalada; não altere o Registro aleatoriamente.

**Windows 11 Home:** a opção **Ingressar no domínio em vez disso** não é disponibilizada como no Pro. Utilize a alternativa acima somente se o comando estiver presente na mídia; os caminhos de configuração podem variar conforme a build.

**Windows 10:** conecte-se à rede quando solicitado ou escolha **Conta offline / Experiência limitada**, caso a opção seja apresentada. Crie o usuário local e conclua a configuração.

Depois de chegar à área de trabalho, conecte-se à internet, caso ainda esteja offline, e prossiga com as atualizações.

> [!NOTE]
> A Microsoft altera periodicamente a configuração inicial do Windows 11. As opções e os nomes das telas podem variar conforme a edição, a imagem de instalação e as atualizações incorporadas à mídia. Os métodos alternativos não são garantidos para todas as builds.

### C.7. Ativação

1. Confirme que o Windows iniciou pelo SSD.
2. Abra a tela de ativação: **Windows 11:** Configurações → Sistema → Ativação; **Windows 10:** Configurações → Atualização e Segurança → Ativação.
3. Confira se a edição instalada corresponde à pretendida (neste computador, a referência anterior era Windows Pro).
4. Se o instalador solicitar uma chave e você não tiver uma para informar, selecione **Não tenho uma chave do produto**. A instalação poderá continuar sem ativação.
5. Conecte-se à internet e verifique se uma licença digital elegível é reconhecida automaticamente no dispositivo.
6. Se houver erro, confira primeiro a edição instalada e o estado da licença. A solução de problemas oficial pode solicitar a conta Microsoft associada à licença digital, dependendo do tipo de licença.

Uma licença digital vinculada ao hardware pode reativar o Windows após a reinstalação no mesmo computador, desde que a edição instalada corresponda à licença. Isso não significa que toda instalação será ativada automaticamente ou que a licença possa ser transferida para outro computador.

> [!WARNING]
> Alguns usuários recorrem a ativadores não oficiais como alternativa técnica à ativação convencional. Eles não são métodos oficiais de licenciamento nem são reconhecidos como uma licença válida pela Microsoft. Podem envolver riscos de malware, alterações não desejadas no sistema, instabilidade e violação dos termos de licença. Este guia apenas registra a existência dessa alternativa; não fornece links nem instruções para obtê-la ou utilizá-la.

### C.8. Reconectar o HDD preservado

Somente depois de confirmar que o Windows iniciou corretamente pelo SSD:

1. Desligue o computador completamente e desconecte o cabo de energia.
2. Reconecte o HDD WDC de 1 TB.
3. Ligue o computador e confirme que o HDD e seus arquivos aparecem.
4. A letra da unidade pode ter mudado. Localize a pasta `Backup_Formatacao` pelo conteúdo e confirme modelo e capacidade.

Se o Windows pedir para inicializar, formatar, reparar ou verificar o HDD, cancele. Não confirme operações destrutivas nem grave dados no disco antes de entender o motivo.

## Parte D — Pós-instalação

Conclua as atualizações e os drivers antes de instalar todos os aplicativos e restaurar a biblioteca de jogos.

### D.1. Atualizar o Windows por completo

1. Conecte-se à internet.
2. Abra **Configurações → Windows Update** (no Windows 10: **Atualização e Segurança → Windows Update**).
3. Clique em **Verificar se há atualizações**.
4. Instale as atualizações disponíveis e reinicie quando solicitado.
5. Repita o processo até não haver atualizações pendentes.
6. Confira também **Opções avançadas → Atualizações opcionais**; instale drivers opcionais somente quando houver necessidade e a origem for confiável.

Não force o desligamento durante atualizações de sistema ou firmware.

**Windows 10:** o suporte regular da versão 22H2 terminou em 14/10/2025. Para consumidores elegíveis, o programa ESU oferece atualizações de segurança até 12/10/2027, desde que o dispositivo esteja devidamente inscrito. O ESU não substitui a migração para um sistema com suporte regular.

### D.2. Instalar drivers na ordem correta

1. Instale o driver de chipset AMD correspondente à plataforma B550 a partir do site oficial da AMD.
2. Instale o driver NVIDIA para a GeForce RTX 4070 a partir do site oficial da NVIDIA ou do aplicativo NVIDIA.
3. Para rede, Wi-Fi, Bluetooth, áudio e outros componentes, utilize o Windows Update ou a página de suporte da Gigabyte.
4. Antes de baixar BIOS ou drivers específicos, confirme a revisão física exata da placa-mãe e da GPU. O inventário ainda registra essas revisões como pendentes.
5. Reinicie quando os instaladores solicitarem.

Não instale utilitários de atualização de drivers de terceiros nem baixe drivers de outra revisão por aproximação.

### D.3. Conferir dispositivos e monitor

1. Abra o **Gerenciador de Dispositivos** e verifique se há dispositivos desconhecidos ou com triângulo amarelo.
2. Abra **Gerenciador de Tarefas → Desempenho** e confira se CPU, memória, SSD e GPU são identificados.
3. Abra **Configurações → Sistema → Tela → Tela avançada**.
4. Selecione o LG UltraGear 27GS60F-B, confirme 1920 × 1080 e escolha até 180 Hz, se disponível.
5. Confira também a resolução e a taxa do Dell secundário, a disposição física e qual monitor é o principal.
6. Teste Wi-Fi, Ethernet, Bluetooth, áudio, microfone, USB, webcam, suspensão e retomada.

### D.4. Segurança, ativação e criptografia

- Abra **Segurança do Windows** e confirme que a proteção contra vírus e ameaças e o firewall estão ativos.
- Em **Configurações → Sistema → Ativação**, confirme a edição e o estado de ativação do Windows.
- Verifique se BitLocker/Criptografia de dispositivo está ativo. Guarde a chave de recuperação em local privado, fora do computador e fora do GitHub.
- Não ative, desative ou altere a criptografia sem guardar e validar a chave de recuperação.
- Confira a data, o fuso horário, o idioma e as opções de privacidade.

### D.5. Instalar aplicativos com WinGet

Quando o sistema estiver atualizado e estável:

1. Confirme que o **App Installer** está instalado e atualizado pela Microsoft Store.
2. Abra um novo PowerShell:

```powershell
winget --version
winget source update
```

3. Importe o JSON criado antes da formatação, conforme o procedimento em [Instalação de programas por sistema](../instalacao-de-programas/README.md).
4. Leia a saída do comando e anote os pacotes que falharam ou foram ignorados.
5. Instale manualmente os aplicativos não reconhecidos e valide o editor/origem antes de aceitar.

O WinGet não reinstala jogos, não restaura saves, configurações, licenças, logins ou arquivos pessoais.

### D.6. Reconectar os dados e restaurar arquivos

Depois de confirmar que o Windows inicia pelo SSD e que os drivers estão funcionando:

1. Reconecte o HDD preservado, conforme a seção C.8.
2. Identifique a unidade pelo modelo e capacidade; não confie na letra anterior.
3. Restaure documentos, projetos e arquivos pessoais de forma seletiva.
4. Instale Steam e os jogos que deseja utilizar.
5. Restaure saves com Ludusavi e confira Steam Cloud jogo a jogo.
6. Restaure as configurações do Wallpaper Engine seguindo os guias específicos.
7. Mantenha o backup original até validar os arquivos e os jogos.

### D.7. Conferência final

- [ ] Windows atualizado e sem reinício pendente.
- [ ] Ativação e estado de criptografia conhecidos; chave de recuperação guardada quando aplicável.
- [ ] Chipset AMD e driver NVIDIA instalados a partir de fontes confiáveis.
- [ ] Gerenciador de Dispositivos sem dispositivos desconhecidos.
- [ ] Monitor principal em resolução e taxa corretas.
- [ ] Rede, áudio, USB, Bluetooth e suspensão testados.
- [ ] WinGet importado e falhas registradas.
- [ ] Arquivos pessoais, saves e configurações restaurados e conferidos.
- [ ] Inventário atualizado com edição, build, drivers e data.


## Referências oficiais

### Windows 11

- [Baixar o Windows 11](https://www.microsoft.com/pt-br/software-download/windows11)
- [Requisitos de sistema do Windows 11](https://support.microsoft.com/pt-br/windows/experience/compatibility/windows-11-system-requirements)
- [Maneiras de instalar o Windows 11](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/ways-to-install-windows-11)
- [PC Health Check](https://aka.ms/GetPCHealthCheckApp)

### Windows 10

- [Baixar o Windows 10](https://www.microsoft.com/pt-br/software-download/windows10)
- [Requisitos de sistema do Windows 10](https://support.microsoft.com/pt-br/windows/experience/windows-10-system-requirements)
- [Fim do suporte do Windows 10](https://support.microsoft.com/pt-br/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025)
- [ESU do Windows 10 para consumidores](https://www.microsoft.com/pt-BR/windows/extended-security-updates)

### Conta local no Windows 11

- [Set Up Windows 11 Without a Microsoft Account — Starry Hope](https://www.starryhope.com/minipcs/windows-11-without-microsoft-account/) (testes publicados em 17/12/2026 para Windows 11 26H2; referência complementar, não oficial).
- [How to bypass internet connection to install Windows 11 — Pureinfotech](https://pureinfotech.com/bypass-internet-connection-install-windows-11/) (testes publicados em 09/12/2026 para Windows 11 26H2; referência complementar, não oficial).

### Procedimentos comuns

- [Criar mídia de instalação para o Windows](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/create-installation-media-for-windows)
- [Reinstalar o Windows com mídia de instalação](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/reinstall-windows-with-the-installation-media)
- [Ativar o Windows](https://support.microsoft.com/pt-br/windows/activation/activate-windows)
- [AMD — Drivers e suporte](https://www.amd.com/pt/support)
- [NVIDIA — Download de drivers](https://www.nvidia.com/Download/index.aspx)
- [Gigabyte — Suporte](https://www.gigabyte.com/Support)