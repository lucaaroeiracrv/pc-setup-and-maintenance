# Preparação do backup antes de formatar

**Objetivo:** copiar tudo o que precisa ser preservado do SSD para o HD ou para outro dispositivo antes de apagar o SSD e instalar o Windows 11 25H2.

**Status:** procedimento documentado; a execução e a validação do backup ainda precisam ser feitas no computador.

## Discos deste computador

| Disco | Modelo | Uso neste procedimento |
|---|---|---|
| SSD NVMe | WD Green SN350, 1 TB | Será apagado por completo para receber o Windows. |
| HDD SATA | WDC WD10EADS-00L5B1, 1 TB | Destino temporário dos arquivos durante a formatação. |

Na coleta anterior, o HDD apresentava 27.745 horas de funcionamento. A leitura SMART daquela ocasião não indicava setores realocados, pendentes ou incorrigíveis, mas era apenas uma amostra e não garante que o disco esteja livre de falhas.

**Não use o HDD como única cópia de arquivos insubstituíveis.** Atualize o SMART antes de utilizá-lo e mantenha uma segunda cópia dos arquivos mais importantes em outro dispositivo ou local.

## Regra principal

**Não copie os arquivos para outra pasta do próprio SSD que será formatado.** Tudo o que precisa sobreviver deve estar no HDD ou em outro dispositivo que não será apagado.

A letra da unidade pode mudar depois da reinstalação. Os exemplos usam D: apenas como referência. Identifique o HDD pelo modelo e pela capacidade antes de copiar ou restaurar arquivos.

## Estrutura recomendada no HDD

Crie a pasta Backup_Formatacao na raiz do HDD:

~~~text
HDD/
└── Backup_Formatacao/
    ├── Documentos/
    ├── Imagens/
    ├── Videos/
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

Não é necessário criar uma pasta para instaladores manuais: a estratégia escolhida é guardar somente a lista JSON exportada pelo WinGet e deixar o WinGet localizar os pacotes novamente após a instalação.

## 1. Copiar arquivos pessoais

Copie para as pastas correspondentes, conforme existirem:

- Área de Trabalho.
- Documentos, incluindo trabalhos, PDFs, arquivos do Word e materiais da faculdade.
- Downloads, verificando se há arquivos importantes.
- Imagens e Fotos.
- Vídeos.
- Projetos de programação que ainda não estejam sincronizados ou enviados para o GitHub.
- Outros arquivos pessoais armazenados em locais personalizados.

Não presuma que tudo está dentro das pastas padrão do Windows. Confira também outras unidades, pastas de trabalho e diretórios criados manualmente.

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

## 4. Exportar a lista de programas com WinGet

O objetivo é guardar apenas um arquivo JSON com identificadores dos programas reconhecidos pelo WinGet, sem salvar arquivos .exe, .msi ou .zip.

Abra o PowerShell e execute, ajustando a letra da unidade se necessário:

~~~powershell
winget export -o "D:\Backup_Formatacao\Programas\programas.json"
~~~

Depois:

1. Leia os avisos exibidos pelo comando.
2. Abra programas.json e confira os pacotes incluídos.
3. O WinGet pode não conseguir associar alguns programas instalados a um pacote disponível; eles serão avisados e não entram automaticamente no arquivo.
4. Remova do JSON os programas que não deseja reinstalar.
5. Guarde uma segunda cópia do JSON.

O arquivo JSON não contém os instaladores nem as configurações dos programas. Após a instalação do Windows, o WinGet procurará os pacotes nas fontes configuradas e tentará instalá-los. Consulte [Instalação de programas com WinGet](../instalacao-de-programas/README.md).

## 5. Outras informações importantes

- Verifique se o BitLocker ou a Criptografia de dispositivo está ativo. Se estiver, guarde a chave de recuperação em local privado, separado do computador e nunca no GitHub.
- Confira ativação e licença do Windows e de programas pagos.
- Confira sincronização de favoritos, senhas e extensões do navegador.
- Confira dados locais de aplicativos, máquinas virtuais, clientes de e-mail e ferramentas de desenvolvimento, se utilizados.
- Para jogos como Minecraft, confira mundos, mods, resource packs e configurações.
- Não copie indiscriminadamente Program Files, Program Files (x86), Windows ou toda a pasta AppData. Reinstale os programas e faça backup seletivo apenas dos dados/configurações realmente necessários.

## 6. Verificar o HDD e testar o backup

Antes de confiar no HDD:

1. Atualize a leitura SMART dos dois discos.
2. Compare os tamanhos das pastas copiadas com os originais.
3. Abra documentos, fotos, vídeos e projetos diretamente do HDD.
4. Confira o JSON do WinGet.
5. Confira a existência dos arquivos de backup do Ludusavi, incluindo mapping.yaml nas pastas dos jogos.
6. Confira config.json do Wallpaper Engine e, se escolhida, a cópia da Workshop.
7. Faça uma segunda cópia dos arquivos insubstituíveis em outro dispositivo.
8. Teste a abertura ou restauração de uma amostra dos arquivos.

## 7. Sequência imediatamente antes da formatação

1. Confirme que todos os itens acima foram concluídos.
2. Desligue o computador completamente e desconecte a energia.
3. Desconecte temporariamente o HDD WDC de 1 TB. O SSD NVMe permanece instalado.
4. Deixe conectado o pendrive bootável do Windows 11 25H2.
5. Faça a instalação limpa seguindo [o roteiro de formatação do Windows 11 25H2](formatacao-windows-11-25h2.md).

Desconectar o HDD reduz o risco de apagar o disco errado e também impede que o instalador coloque arquivos de inicialização no HDD por engano.

## 8. Depois da instalação

Quando o Windows iniciar corretamente pelo SSD:

1. Desligue o computador.
2. Reconecte o HDD.
3. Inicie o Windows e identifique o HDD pelo modelo e capacidade.
4. Se a letra mudou, atualize os caminhos usados nos comandos e aplicativos.
5. Se o Windows pedir para inicializar, formatar ou reparar o HDD, cancele e investigue. Não confirme essas operações sem entender a causa.
6. Abra alguns arquivos para confirmar que os dados continuam acessíveis.

**Não formatar nenhum disco até que o backup tenha sido verificado e uma restauração de teste tenha funcionado.**
