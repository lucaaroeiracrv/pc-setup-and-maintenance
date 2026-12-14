# Backup e restauração de saves

**Objetivo:** preservar o progresso dos jogos antes de apagar o SSD e restaurá-lo depois da reinstalação do Windows.

## Ferramenta principal: Ludusavi

[Ludusavi](https://github.com/mtkennerly/ludusavi) faz backup e restauração de saves de jogos. Ele usa um manifesto com informações sobre os caminhos conhecidos dos jogos, incluindo dados em arquivos e, quando aplicável, no Registro do Windows.

O Ludusavi não instala jogos, não instala a Steam e não substitui o Steam Cloud. Ele copia os saves para uma pasta de backup e, quando solicitado, restaura os arquivos nos caminhos associados aos jogos.

Destino recomendado neste computador:

~~~text
HDD/Backup_Formatacao/Saves/Ludusavi/
~~~

A letra da unidade pode mudar; selecione a pasta real do HDD.

## Antes de formatar — criar o backup

1. Instale ou abra o Ludusavi.
2. Atualize o manifesto quando solicitado.
3. Faça a varredura dos jogos instalados.
4. Confira a lista de jogos reconhecidos. Nem todo jogo ou save personalizado necessariamente estará coberto pelo manifesto.
5. Nas configurações do Ludusavi, defina a pasta de backup como Backup_Formatacao/Saves/Ludusavi no HDD.
6. Use a prévia, quando disponível, para conferir quais arquivos serão incluídos.
7. Selecione os jogos desejados e execute o backup.
8. Confira os resultados, os avisos e o tamanho dos dados gravados.
9. Na tela de restauração, use a função de validação do backup, se disponível, para verificar a integridade.
10. Faça uma cópia complementar dos dados Steam/userdata, se existirem.

O backup do Ludusavi costuma criar uma pasta por jogo e arquivos de mapeamento, como mapping.yaml, que permitem reconhecer o jogo durante a restauração. No formato simples, os arquivos são organizados em diretórios que representam suas localizações originais; no formato ZIP, ficam em arquivos compactados.

## Steam Cloud e Steam userdata

- Confira a sincronização do Steam Cloud individualmente para cada jogo e espere a conclusão antes de formatar.
- Não presuma que todos os jogos usam Steam Cloud ou que todos os saves estão sincronizados.
- A pasta Steam/userdata é uma cópia complementar de dados do usuário Steam; ela não substitui o backup do Ludusavi e não garante conter todos os saves.
- Guarde uma cópia de Steam/userdata no HDD, mas não substitua a pasta nova inteira sem necessidade. Restaure seletivamente apenas se houver um dado específico que precise recuperar.

## Depois da formatação — restaurar os saves

A Steam não precisa conhecer a pasta de backup do Ludusavi. O Ludusavi lê o backup no HDD e grava os arquivos nos caminhos esperados pelo jogo.

1. Reinstale o Windows e reconecte o HDD.
2. Instale a Steam e entre na mesma conta.
3. Instale os jogos que deseja restaurar. Isso ajuda a garantir que os diretórios e componentes esperados já existam.
4. Instale a versão atual do Ludusavi a partir do repositório oficial.
5. Atualize o manifesto.
6. Abra as configurações e indique a pasta Backup_Formatacao/Saves/Ludusavi no HDD como local dos backups de restauração.
7. Abra a tela de restauração e confirme que os jogos e backups aparecem.
8. Valide os backups, quando possível.
9. Selecione um ou vários jogos e execute a restauração pela interface do Ludusavi.
10. Confira os avisos e, depois, abra os jogos para testar o progresso.

Não é necessário procurar a pasta individual de save de cada jogo nem arrastar arquivo por arquivo manualmente. A seleção e restauração podem ser feitas pelo Ludusavi. Entretanto, ainda é necessário escolher os jogos e confirmar a restauração; não é uma reinstalação automática de jogos.

## Atenção a mudanças de usuário e caminhos

O Ludusavi registra caminhos absolutos para evitar restaurações ambíguas. Se o nome da pasta do usuário do Windows mudar — por exemplo, C:/Users/usuario-antigo para C:/Users/usuario-novo — ou se uma biblioteca mudar de unidade, alguns saves podem exigir redirecionamentos.

O Ludusavi oferece redirecionamentos de caminho nas configurações, na área Other/Outros. Revise-os antes de restaurar; não presuma que o aplicativo adivinhará todos os caminhos personalizados.

## Conflitos com Steam Cloud

Se um jogo já tiver baixado um save da nuvem e você restaurar uma cópia local mais antiga, poderá haver conflito entre as versões. Não escolha automaticamente a versão mais recente sem conferir qual contém o progresso correto.

Para reduzir o risco, pode ser melhor desativar temporariamente o Steam Cloud para o jogo em questão até conferir o save restaurado. Depois do teste, reative a sincronização e resolva qualquer aviso considerando qual versão deseja manter.

## Jogos não reconhecidos ou fora das lojas

Para jogos ausentes da lista do Ludusavi, jogos modificados ou saves armazenados em caminhos incomuns:

1. Pesquise o caminho de salvamento específico do jogo.
2. Faça uma cópia manual para Backup_Formatacao/Saves/Outros.
3. Registre o nome do jogo e o caminho original em um arquivo de texto.
4. Restaure manualmente somente depois de instalar o jogo e fazer uma cópia dos arquivos novos.

## Fontes

- [Ludusavi — repositório oficial](https://github.com/mtkennerly/ludusavi)
- [Ludusavi — estrutura do backup](https://github.com/mtkennerly/ludusavi/blob/master/docs/help/backup-structure.md)
- [Ludusavi — redirecionamentos de caminho](https://github.com/mtkennerly/ludusavi/blob/master/docs/help/redirects.md)
- [Ludusavi — interface de linha de comando e restore](https://github.com/mtkennerly/ludusavi/blob/master/docs/cli.md)
- [Suporte Steam](https://help.steampowered.com/)
