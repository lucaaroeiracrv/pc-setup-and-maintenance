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

### C.6. Configuração inicial (OOBE)

Etapas comuns: selecione país/região, confirme o layout do teclado, adicione outro layout se necessário, configure o dispositivo para uso pessoal ou organizacional, leia as opções de privacidade e aguarde a conclusão.

**Diferenças:**

- **Windows 11:** conecte-se à internet, dê um nome ao computador se solicitado e siga a configuração. As edições Home e Pro para uso pessoal exigem internet e conta Microsoft durante a configuração inicial.
- **Windows 10:** conecte-se à rede quando solicitado. Entre com conta Microsoft ou escolha conta local se essa opção for oferecida para a edição e o fluxo de instalação. Para inscrição no ESU de consumidores, será necessária uma conta Microsoft de administrador.

### C.7. Ativação

1. Confirme que o Windows iniciou pelo SSD.
2. Abra a tela de ativação: **Windows 11:** Configurações → Sistema → Ativação; **Windows 10:** Configurações → Atualização e Segurança → Ativação.
3. Confira se o Windows está ativado e se a edição corresponde à licença.
4. Se houver licença digital, conecte-se à conta Microsoft vinculada e aguarde a verificação online.
5. Se houver erro, utilize a solução de problemas de ativação da Microsoft antes de comprar outra licença.

Uma licença digital pode ser reaplicada após a reinstalação no mesmo dispositivo, desde que a edição instalada corresponda à licença. Não presuma que toda licença pode ser transferida para outro computador.

### C.8. Reconectar o HDD preservado

Somente depois de confirmar que o Windows iniciou corretamente pelo SSD:

1. Desligue o computador completamente e desconecte o cabo de energia.
2. Reconecte o HDD WDC de 1 TB.
3. Ligue o computador e confirme que o HDD e seus arquivos aparecem.
4. A letra da unidade pode ter mudado. Localize a pasta `Backup_Formatacao` pelo conteúdo e confirme modelo e capacidade.

Se o Windows pedir para inicializar, formatar, reparar ou verificar o HDD, cancele. Não confirme operações destrutivas nem grave dados no disco antes de entender o motivo.

## Parte D — Pós-instalação

### D.1. Atualizar o sistema

- **Windows 11:** Configurações → Windows Update.
- **Windows 10:** Configurações → Atualização e Segurança → Windows Update.

Em ambos, clique em **Verificar se há atualizações**, instale o que estiver disponível, reinicie quando solicitado e repita a verificação.

**Windows 10:** lembre-se de que 22H2 não recebe atualizações gratuitas regulares de segurança desde 14/10/2025. Para continuar recebendo atualizações críticas e importantes, o dispositivo pessoal precisa atender aos requisitos e estar inscrito no ESU.

### D.2. Inscrever-se no ESU do Windows 10, se elegível

Para consumidores, o dispositivo deve atender aos requisitos publicados pela Microsoft, incluindo Windows 10 22H2 em edição elegível (Home, Pro, Pro Education ou Workstations), atualizações recentes, pacote de preparação de licenciamento ESU e conta Microsoft de administrador.

1. Abra **Configurações → Atualização e Segurança → Windows Update**.
2. Procure **Inscrever-se agora**.
3. Siga as instruções para entrar com a conta Microsoft de administrador.
4. Leia as modalidades disponíveis para sua região e escolha a opção desejada.
5. Confirme a inscrição e verifique periodicamente o Windows Update.

A cobertura do programa para consumidores termina em **12 de outubro de 2027**. A inscrição não transforma o Windows 10 em sistema com suporte regular.

### D.3. Instalar drivers

Utilize fontes oficiais:

- **Chipset AMD:** página oficial da AMD, selecionando o chipset/plataforma correspondente.
- **GPU NVIDIA:** página oficial de drivers NVIDIA para a RTX 4070.
- **Rede, áudio e demais componentes:** página de suporte da placa-mãe Gigabyte, selecionando o modelo e a revisão exatos.
- Não escolha drivers de outra revisão de placa-mãe por aproximação.

Depois da instalação, abra o **Gerenciador de Dispositivos** e verifique se não existem dispositivos desconhecidos ou marcados com erro.

### D.4. Conferir o monitor

O monitor registrado neste projeto é o **LG UltraGear 27GS60F-B**, com suporte a até 180 Hz.

- **Windows 11:** Configurações → Sistema → Tela → Tela avançada.
- **Windows 10:** Configurações → Sistema → Tela → Configurações avançadas de vídeo.

Selecione o monitor correto, escolha até 180 Hz caso esteja disponível e confirme a resolução. A taxa disponível depende também da conexão e do cabo.

### D.5. Segurança e programas

- Confira se a Segurança do Windows está ativa.
- No Windows 10, confirme a inscrição no ESU, caso tenha optado por esse programa.
- Guarde a chave de recuperação do BitLocker em local privado, se a criptografia estiver ativa.
- Não armazene senhas, chaves de produto ou chaves de recuperação no repositório.

Quando o Windows estiver atualizado e estável, prossiga para a Etapa 4 do [Manual de Formatação](../manuais/manual-formatacao.md), que orienta a reinstalação dos programas utilizando WinGet.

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

### Procedimentos comuns

- [Criar mídia de instalação para o Windows](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/create-installation-media-for-windows)
- [Reinstalar o Windows com mídia de instalação](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/reinstall-windows-with-the-installation-media)
- [Ativar o Windows](https://support.microsoft.com/pt-br/windows/activation/activate-windows)
- [AMD — Drivers e suporte](https://www.amd.com/pt/support)
- [NVIDIA — Download de drivers](https://www.nvidia.com/Download/index.aspx)
- [Gigabyte — Suporte](https://www.gigabyte.com/Support)