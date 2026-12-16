# Preparação do backup antes de reinstalar ou alterar sistemas

**Objetivo:** preservar os arquivos e dados necessários antes de formatar, reinstalar ou redimensionar qualquer disco.

**Status:** procedimento documentado; a execução e a validação do backup ainda precisam ser feitas no computador.

## Armazenamento identificado

| Disco | Modelo | Uso previsto |
|---|---|---|
| SSD NVMe | WD Green SN350, 1 TB | Unidade atual do sistema; poderá ser reinstalada ou redimensionada conforme o cenário escolhido. |
| HDD SATA | WDC WD10EADS-00L5B1, 1 TB | Destino temporário de backup, desde que sua condição seja verificada. |

Na coleta anterior, o HDD apresentava 27.745 horas de funcionamento. A leitura SMART daquela ocasião não indicava setores realocados, pendentes ou incorrigíveis, mas era apenas uma amostra e não garante que o disco esteja livre de falhas.

**Não use o HDD como única cópia de arquivos insubstituíveis.** Atualize o SMART antes de utilizá-lo e mantenha uma segunda cópia dos arquivos mais importantes em outro dispositivo ou local.

## Regra principal

**Não copie arquivos para outra partição do mesmo disco que será formatado ou reparticionado.** Tudo o que precisa sobreviver deve estar em outro disco ou dispositivo que não será alterado.

A letra da unidade pode mudar depois da reinstalação. Os exemplos usam D: apenas como referência. Identifique o HDD pelo modelo e capacidade antes de copiar ou restaurar arquivos.

## Estrutura recomendada no HDD

Crie a pasta Backup_Formatacao na raiz do HDD:

~~~text
HDD/
└── Backup_Formatacao/
    ├── Documentos/
    ├── Imagens/
    ├── Videos/
    ├── Audios/
    ├── Projetos/
    ├── Saves/
    │   ├── Ludusavi/
    │   ├── Steam/
    │   └── Outros/
    ├── Wallpaper Engine/
    │   ├── Configuracoes/
    │   └── Wallpapers-Workshop/
    ├── Programas/
    │   └── programas.json
    └── Outros/
~~~

Não é necessário criar uma pasta para instaladores manuais: para Windows, a estratégia é guardar somente a lista JSON exportada pelo WinGet. Em outros sistemas operacionais, a reinstalação seguirá os gerenciadores de pacotes correspondentes.

## 1. Copiar arquivos pessoais

Copie para as pastas correspondentes, conforme existirem:

- Área de Trabalho.
- Documentos, incluindo trabalhos, PDFs, arquivos do Word e materiais da faculdade.
- Downloads, verificando se há arquivos importantes.
- Imagens e fotos.
- Vídeos.
- Músicas e áudios.
- Projetos de programação que ainda não estejam sincronizados ou enviados ao GitHub.
- Outros arquivos pessoais armazenados em locais personalizados.

Não presuma que tudo está dentro das pastas padrão do sistema. Confira também outras unidades, pastas de trabalho e diretórios criados manualmente.

Para projetos Git, confirme se as alterações importantes foram commitadas e enviadas ao remoto. O GitHub não substitui o backup de arquivos locais não versionados, bancos de dados, arquivos .env, configurações ou outros dados ignorados pelo Git.

## 2. Fazer backup dos saves

1. Verifique, jogo por jogo, se o Steam Cloud está habilitado e se a sincronização terminou.
2. Execute um backup pelo Ludusavi, usando Backup_Formatacao/Saves/Ludusavi como destino.
3. Confira no Ludusavi quais jogos foram encontrados e quais tiveram arquivos incluídos.
4. Faça uma cópia complementar da pasta Steam/userdata para Backup_Formatacao/Saves/Steam/userdata, se ela existir.
5. Para jogos fora da Steam ou não cobertos pelo manifesto do Ludusavi, localize e copie os dados separadamente.

Detalhes completos: [Backup e restauração de saves](saves.md).

## 3. Fazer backup do Wallpaper Engine

1. Feche o Wallpaper Engine e a Steam.
2. Copie o arquivo config.json da pasta de instalação do Wallpaper Engine; copie também config.json.bkp ou config.json.bak, se existirem.
3. Se quiser manter cópias offline dos wallpapers da Workshop, copie a pasta 431960 de steamapps/workshop/content/431960 para Backup_Formatacao/Wallpaper Engine/Wallpapers-Workshop.
4. Confira o tamanho da cópia e abra alguns arquivos para validar.
5. Registre a localização original da biblioteca Steam.

Detalhes e restauração: [Wallpaper Engine — backup e restauração](wallpaper-engine.md).

## 4. Registrar as listas de programas para Linux

Se a próxima instalação for Linux Mint, Ubuntu, Kubuntu, Xubuntu, Arch Linux ou Bazzite, registre os pacotes e aplicativos antes de alterar o disco. Siga a seção **Antes de formatar — registrar os programas Linux** do [catálogo de instalação de programas](../instalacao-de-programas/README.md). Ela contém os comandos específicos de APT/Flatpak, pacman/AUR e Bazzite/Flatpak/Homebrew.

Guarde os arquivos de texto na pasta `Backup_Formatacao/Programas` do HDD ou de outro dispositivo externo. Eles registram identificadores e origens; não contêm instaladores, configurações, senhas ou dados de programas. Revise a lista e reinstale apenas o que realmente utiliza.

## 5. Exportar a lista de programas com WinGet

O objetivo é guardar apenas um arquivo JSON com identificadores dos programas reconhecidos pelo WinGet, sem salvar arquivos .exe, .msi ou .zip.

Abra o PowerShell e execute, ajustando a letra da unidade se necessário:

~~~powershell
winget export -o "D:\Backup_Formatacao\Programas\programas.json"
~~~

Depois:

1. Leia os avisos exibidos pelo comando.
2. Abra programas.json e confira os pacotes incluídos.
3. O WinGet pode não conseguir associar um programa instalado a um pacote disponível; ele avisa e não inclui os pacotes sem correspondência.
4. Remova do JSON os programas que não deseja reinstalar.
5. Guarde uma segunda cópia do JSON.

O arquivo JSON não contém os instaladores nem as configurações dos programas. Após instalar o Windows, o WinGet procurará os pacotes nas fontes configuradas e tentará instalá-los. Consulte [Instalação de programas com WinGet](../instalacao-de-programas/README.md).

## 6. Outras informações importantes

- Verifique se o BitLocker ou a Criptografia de dispositivo está ativo. Se estiver, guarde a chave de recuperação em local privado, separado do computador e nunca no GitHub.
- Confira ativação e licença do Windows e de programas pagos.
- Confira sincronização de favoritos, senhas e extensões do navegador.
- Confira dados locais de aplicativos, máquinas virtuais, clientes de e-mail e ferramentas de desenvolvimento, se utilizados.
- Para jogos como Minecraft, confira mundos, mods, resource packs e configurações.
- Não copie indiscriminadamente Program Files, pastas de sistema ou toda a pasta AppData. Reinstale os programas e faça backup seletivo apenas dos dados/configurações realmente necessários.

## 7. Verificar o backup

Antes de alterar qualquer disco:

1. Atualize a leitura SMART dos discos envolvidos.
2. Compare os tamanhos das pastas copiadas com os originais.
3. Abra documentos, fotos, vídeos e projetos diretamente do HDD.
4. Confira o JSON do WinGet, se houver instalação Windows planejada.
5. Confira a existência dos arquivos de backup do Ludusavi, incluindo mapping.yaml nas pastas dos jogos.
6. Confira config.json do Wallpaper Engine e, se escolhida, a cópia da Workshop.
7. Faça uma segunda cópia dos arquivos insubstituíveis em outro dispositivo.
8. Teste a abertura ou restauração de uma amostra dos arquivos.

**Não formatar, redimensionar ou reinstalar até que o backup tenha sido verificado e uma restauração de teste tenha funcionado.**

Para a instalação limpa do Windows 10/11, consulte [Windows 10 e Windows 11](../sistemas-operacionais/windows.md).
