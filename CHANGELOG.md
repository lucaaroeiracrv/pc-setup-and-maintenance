# Changelog

Todas as alterações relevantes deste projeto serão registradas aqui.

## [Unreleased]

- Criado roteiro operacional de formatação limpa do Windows 11 25H2 usando pendrive bootável existente.
- Documentada a estratégia de preservar o HDD WDC de 1 TB: backup validado, desconexão temporária durante a instalação e reconexão após o primeiro boot pelo SSD.
- Ampliada a preparação de backup com estrutura Backup_Formatacao, cópia de arquivos pessoais, verificação SMART, segunda cópia e testes de restauração.
- Detalhado o backup e a restauração de saves com Ludusavi, incluindo seleção de vários jogos, caminhos absolutos, redirecionamentos, Steam Cloud e cópia complementar de Steam/userdata.
- Detalhado o backup de config.json, playlists e arquivos de Steam Workshop do Wallpaper Engine, incluindo restauração e caminhos dependentes do usuário e da biblioteca Steam.
- Documentada a exportação do catálogo de programas com WinGet para programas.json e a importação após a formatação; removida a dependência de guardar instaladores manuais.
- Atualizado o README, o roadmap e as fontes para refletir o fluxo de preparação, instalação, restauração e reinstalação de programas.
- Atualizado o inventário com os modelos identificados de CPU, GPU, placa-mãe, memória, SSD, HDD, gabinete, monitores e periféricos.
- Corrigida a especificação oficial do Ryzen 9 5900X: boost de até 4,8 GHz e Tjmax de 90 °C.
- Registrado que o Ryzen 9 5900X boxed não inclui solução térmica e que o cooler instalado precisa ser identificado separadamente.
- Sinalizadas as revisões físicas ainda pendentes da placa-mãe e da RTX 4070, incluindo a diferença de conectores de alimentação documentada pela Gigabyte.
- Registradas informações de BIOS, Windows, UEFI, Secure Boot, TPM, rede, áudio e driver NVIDIA.
- Registradas leituras preliminares de temperatura e saúde dos discos, explicitando que são medições pontuais e não diagnósticos.
- Alinhados os documentos de desempenho, dual boot, backup, desmontagem, montagem e limpeza ao hardware atual.
- Registrado o HDD com 27.745 horas como inadequado para ser tratado como única cópia de backup, mesmo sem alertas SMART na amostra anterior.
- Acrescentadas fontes oficiais da AMD, Gigabyte e Microsoft para os componentes e requisitos identificados.

## [0.1.0] - Estrutura inicial

- Criada a estrutura base de documentação.
- Incluídos Windows 11, Windows 10, Linux Mint, Ubuntu, Arch Linux e Bazzite no escopo.
- Criados modelos para inventário de hardware, backup, instalação, dual boot e manutenção física.
- Adicionadas fontes oficiais iniciais.
- Procedimentos dependentes de modelos específicos marcados como pendentes.
