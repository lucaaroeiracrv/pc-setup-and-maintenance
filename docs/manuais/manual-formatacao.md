# Manual de Formatação

**Objetivo:** conduzir todo o processo de backup, escolha e instalação de um sistema operacional, reinstalação dos programas, restauração dos dados e atualização da documentação do computador.

**Regra:** siga as etapas na ordem. Cada guia técnico detalha como executar uma tarefa; este manual organiza quando executá-la e para qual documento seguir.

## Etapa 1 — Backup

Não inicie a instalação do sistema operacional antes de concluir e verificar todos os backups.

### 1.1 — Arquivos pessoais

Copie do disco que será alterado para o HDD ou para outro dispositivo de backup:

- Área de Trabalho.
- Documentos, PDFs, trabalhos e arquivos do Word.
- Downloads, depois de revisar o conteúdo.
- Imagens e fotos.
- Vídeos.
- Músicas e áudios.
- Projetos de programação e arquivos que não estejam sincronizados.
- Pastas e arquivos pessoais armazenados em outros locais.

Use a estrutura sugerida em [Preparação do backup](../backup-e-recuperacao/preparacao.md). Não copie Program Files, Program Files (x86) ou a pasta Windows como substituto da reinstalação dos programas.

### 1.2 — Wallpaper Engine

Siga o procedimento de [backup e restauração do Wallpaper Engine](../backup-e-recuperacao/wallpaper-engine.md).

Guarde as configurações/playlists e, se desejar manter wallpapers offline, a cópia da Workshop.

### 1.3 — Saves de jogos com Ludusavi

Siga [Backup e restauração de saves](../backup-e-recuperacao/saves.md).

- Faça o backup pelo Ludusavi.
- Confira quais jogos foram reconhecidos.
- Verifique Steam Cloud jogo a jogo.
- Faça uma cópia complementar de Steam/userdata, se existir.
- Registre separadamente os jogos e saves não cobertos pelo Ludusavi.

O Ludusavi preserva saves; não instala os jogos nem os launchers.

### 1.4 — Listas de programas para reinstalação

Registre os aplicativos antes de formatar, conforme o sistema que pretende instalar:

- **Windows 10/11:** exporte o JSON do WinGet para `Backup_Formatacao/Programas/programas.json`.
- **Linux Mint, Ubuntu, Kubuntu e Xubuntu:** exporte os pacotes APT e aplicativos Flatpak para arquivos de texto.
- **Arch Linux:** exporte os pacotes explicitamente instalados e os pacotes externos/AUR.
- **Bazzite:** registre aplicativos Flatpak, ferramentas Homebrew (se instaladas) e o estado da imagem.

Siga os comandos da seção [Antes de formatar — registrar os programas Linux](../instalacao-de-programas/README.md) e a seção WinGet do mesmo catálogo. Guarde todos os arquivos no disco externo/HDD, não no disco que será formatado.

Essas listas são inventários, não backups de instaladores, configurações, logins ou licenças. Revise os nomes e reinstale apenas o que realmente utiliza.

### 1.5 — Outros dados e verificações

- Confira projetos locais, bancos de dados, arquivos de configuração e dados de aplicativos.
- Confira sincronização de navegadores e contas.
- Verifique licenças e métodos de ativação dos programas pagos.
- Se BitLocker/Criptografia de dispositivo estiver ativo, guarde a chave de recuperação em local privado, nunca no repositório.
- Atualize a leitura SMART do disco que receberá o backup.
- Mantenha uma segunda cópia dos arquivos insubstituíveis em outro dispositivo/local.

### 1.6 — Validar o backup

- Abra documentos, fotos, vídeos e projetos diretamente do destino.
- Confira as listas de programas exportadas para o sistema que será instalado.
- Confira os arquivos do Ludusavi e a restauração de uma amostra.
- Confira o config.json do Wallpaper Engine e a cópia offline da Workshop, se feita.
- Confirme que o backup está em um disco diferente daquele que será formatado.

**Só avance quando os arquivos importantes estiverem copiados e verificados.**

## Etapa 2 — Escolher o sistema e o tipo de instalação

Escolha uma opção antes de particionar ou instalar.

### Instalação de um único sistema

- [Windows](../sistemas-operacionais/windows.md)
- [Linux Mint](../sistemas-operacionais/linux-mint.md)
- [Ubuntu](../sistemas-operacionais/ubuntu.md)
- [Kubuntu](../sistemas-operacionais/kubuntu.md)
- [Xubuntu](../sistemas-operacionais/xubuntu.md)
- [Arch Linux](../sistemas-operacionais/arch-linux.md)
- [Bazzite](../sistemas-operacionais/bazzite.md)

**Observação:** o Windows 10 está documentado para necessidades de compatibilidade ou uso legado. O suporte regular terminou em 14/10/2025. Consulte o guia e as condições do ESU antes de escolhê-lo.

### Dual boot: Windows 11 + Linux

- [Windows + Linux Mint](../dual-boot/windows-linux-mint.md)
- [Windows + Ubuntu](../dual-boot/windows-ubuntu.md)
- [Windows + Kubuntu](../dual-boot/windows-kubuntu.md)
- [Windows + Xubuntu](../dual-boot/windows-xubuntu.md)
- [Windows + Arch Linux](../dual-boot/windows-arch.md)
- [Windows + Bazzite](../dual-boot/windows-bazzite.md)

**Atenção:** os seis procedimentos estão documentados, mas ainda não foram executados nem validados fisicamente neste computador. Antes de particionar, confirme o estado do BitLocker, UEFI/GPT, o espaço disponível e os discos reais no [índice de dual boot](../dual-boot/README.md). Não execute o procedimento se o instalador indicar que uma partição do Windows será apagada ou formatada.

Consulte também [Escolha do sistema operacional](../sistemas-operacionais/00-escolhendo-o-sistema.md) e [Planejamento de dual boot](../dual-boot/README.md).

## Etapa 3 — Instalar o sistema operacional escolhido

1. Abra o guia correspondente à opção escolhida na Etapa 2.
2. Confira pré-requisitos, mídia de instalação, modo UEFI, BitLocker e plano de discos.
3. Identifique os discos por modelo e capacidade, nunca apenas pela letra da unidade.
4. Siga o procedimento do guia escolhido. O guia Windows 10 e Windows 11 inclui a criação do pendrive inicializável pela ferramenta oficial da Microsoft, com download específico para cada versão.
5. Não execute operações de exclusão, formatação ou redimensionamento quando o destino não estiver inequívoco.
6. Conclua a configuração inicial e confirme que o sistema inicia corretamente.

## Etapa 4 — Instalar os programas novamente

Execute esta etapa somente depois que o sistema operacional estiver instalado e atualizado o suficiente para receber os drivers e aplicativos.

Consulte [Instalação de programas por sistema](../instalacao-de-programas/README.md).

- **Windows 11/10:** preparar o App Installer/WinGet e importar o arquivo programas.json do backup. No Windows 10, considere também a inscrição no ESU, se o dispositivo for elegível. Revisar os pacotes ignorados ou que falharam.
- **Linux Mint/Ubuntu/Kubuntu/Xubuntu:** instalar pelo APT e Flatpak conforme o catálogo, conferindo a origem e evitando cópias duplicadas.
- **Arch Linux:** instalar pelos repositórios oficiais com pacman; revisar PKGBUILDs antes de usar AUR.
- **Bazzite:** priorizar Bazzite Portal, Bazaar/Flatpak, Homebrew e Distrobox; evitar instalar pacotes diretamente no host.

Instale também Steam e os demais launchers que utiliza. O WinGet não reinstala jogos da Steam e não restaura configurações, logins ou licenças.

## Etapa 5 — Restaurar arquivos e dados

### 5.1 — Arquivos pessoais

Copie os documentos, fotos, vídeos, áudios e projetos do HDD para os locais escolhidos no sistema recém-instalado. Não apague a cópia de backup até confirmar que tudo foi recuperado.

### 5.2 — Saves dos jogos

1. Instale os jogos que deseja recuperar.
2. Instale/abra o Ludusavi.
3. Aponte o local de restauração para o backup no HDD.
4. Confira os jogos reconhecidos, caminhos e eventuais redirecionamentos.
5. Selecione os jogos e execute a restauração.
6. Abra os jogos e confirme o progresso.
7. Resolva possíveis conflitos com Steam Cloud somente depois de identificar qual cópia contém o progresso correto.

Consulte [Backup e restauração de saves](../backup-e-recuperacao/saves.md).

### 5.3 — Wallpaper Engine

1. Instale Steam e Wallpaper Engine.
2. Feche os aplicativos.
3. Faça uma cópia de segurança das configurações novas.
4. Restaure o config.json e os dados preservados, conforme o procedimento.
5. Confira playlists, caminhos, monitores e wallpapers.

Consulte [Wallpaper Engine — backup e restauração](../backup-e-recuperacao/wallpaper-engine.md).

### 5.4 — Conferir o ambiente recuperado

- Abra documentos e projetos importantes.
- Teste jogos e saves.
- Confira configurações do Wallpaper Engine.
- Entre novamente em aplicativos e serviços.
- Confira licenças, configurações e extensões que precisem de restauração manual.

Mantenha a cópia de backup até concluir todas as verificações.

## Etapa 6 — Atualizar este repositório

Depois de concluir a instalação e a restauração, atualize os documentos para refletir o estado real do computador.

1. Atualize [hardware/inventario.md](../../hardware/inventario.md) com o sistema operacional instalado, edição, versão/build, data de instalação, drivers relevantes, UEFI/Secure Boot/TPM e demais informações que tenham mudado.
2. Confira se os dados de hardware continuam corretos; atualize somente o que foi efetivamente alterado ou medido novamente.
3. Atualize o resumo do computador e os links do [README.md](../../README.md), se o sistema, o hardware ou a estrutura dos guias tiver mudado.
4. Confira os links internos dos documentos alterados e corrija referências a arquivos que tenham sido renomeados ou removidos.
5. Mantenha as referências técnicas junto do guia correspondente, ao final do documento.

Não publique chaves de recuperação, senhas, tokens, números de série ou relatórios que revelem identificadores privados.

**A formatação só está documentada como concluída depois que o repositório representa a configuração real e atual do computador.**
