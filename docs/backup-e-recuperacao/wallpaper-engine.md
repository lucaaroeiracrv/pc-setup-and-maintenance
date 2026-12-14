# Wallpaper Engine — backup e restauração

O Wallpaper Engine possui dois tipos de dados que podem ser importantes:

1. Configurações e playlists, armazenadas no arquivo config.json.
2. Wallpapers baixados da Steam Workshop, que podem ser baixados novamente pela conta Steam ou preservados em uma cópia offline.

O Steam App ID do Wallpaper Engine é 431960.

## Antes de formatar

### 1. Fechar os aplicativos

Feche completamente o Wallpaper Engine e a Steam antes de copiar os arquivos, para evitar que alguma configuração seja alterada durante a cópia.

### 2. Guardar configurações e playlists

Na instalação padrão da Steam, o arquivo principal fica em:

~~~text
C:\Program Files (x86)\Steam\steamapps\common\wallpaper_engine\config.json
~~~

A biblioteca Steam pode estar em outro caminho. Localize a pasta real de instalação do Wallpaper Engine.

Copie para:

~~~text
HDD/Backup_Formatacao/Wallpaper Engine/Configuracoes/
~~~

Guarde:
- config.json;
- config.json.bkp ou config.json.bak, se existir;
- outros arquivos config_backup_*.json, se existirem.

O config.json armazena configurações e playlists. As playlists podem conter caminhos absolutos e informações associadas ao nome do usuário do Windows e aos monitores. Por isso, a cópia precisa ser restaurada com atenção.

### 3. Guardar wallpapers da Workshop para uso offline

A pasta padrão de downloads da Workshop é:

~~~text
C:\Program Files (x86)\Steam\steamapps\workshop\content\431960
~~~

Se a Steam estiver em outra biblioteca, procure steamapps/workshop/content/431960 na biblioteca correspondente.

Copie a pasta 431960 inteira para:

~~~text
HDD/Backup_Formatacao/Wallpaper Engine/Wallpapers-Workshop/431960/
~~~

A pasta pode ocupar muitos gigabytes. Confira o espaço disponível no HDD e valide a cópia.

**Não é obrigatório guardar todos os arquivos da Workshop:** quando você reinstalar o Wallpaper Engine e entrar na mesma conta Steam, os wallpapers aos quais está inscrito poderão ser baixados novamente. A cópia offline é uma proteção adicional para wallpapers que deseja preservar localmente.

## Depois da formatação — restaurar configurações

1. Reconecte o HDD e confirme sua letra/unidade.
2. Instale a Steam e entre na mesma conta.
3. Instale o Wallpaper Engine e abra-o uma vez.
4. Feche Wallpaper Engine e Steam.
5. Faça uma cópia do config.json novo para uma pasta temporária, como segurança.
6. Copie o config.json antigo do HDD para a pasta de instalação do Wallpaper Engine, substituindo o novo somente depois de confirmar o destino.
7. Se existirem backups antigos de configuração, mantenha-os separados até testar.
8. Abra o Wallpaper Engine e confira configurações, playlists, monitores e wallpapers.

### Nome de usuário e caminhos

As configurações são associadas ao usuário do Windows. O arquivo pode conter o nome do usuário e caminhos absolutos para a biblioteca Steam e para os wallpapers.

- Manter o mesmo nome de usuário do Windows e o mesmo caminho de instalação da Steam pode reduzir ajustes necessários.
- Se o nome de usuário mudar, o bloco correspondente no config.json pode precisar ser adaptado.
- Se a biblioteca Steam estiver em outra unidade ou pasta, os caminhos salvos no arquivo podem precisar ser corrigidos.
- As playlists também podem estar associadas a identificadores de monitor; confira-as após a restauração.

Não faça substituições indiscriminadas no JSON. Se for necessário editar caminhos, faça uma cópia de segurança do arquivo e altere apenas os valores que correspondem ao caminho antigo.

## Restaurar wallpapers offline

A documentação oficial do Wallpaper Engine descreve um método para transformar os downloads da Workshop em uma cópia local:

1. Depois de instalar o Wallpaper Engine, feche-o.
2. Copie a pasta 431960 salva no HDD para a pasta de instalação do Wallpaper Engine em projects/431960.
3. Renomeie a cópia para backup.
4. O resultado esperado é:

~~~text
steamapps/common/wallpaper_engine/projects/backup/
~~~

5. Inicie novamente o Wallpaper Engine e confira se os wallpapers aparecem no navegador como cópias locais.

Esse procedimento é útil para preservar wallpapers mesmo que sejam removidos da Workshop. Não apague manualmente a pasta steamapps/workshop/content/431960: isso pode confundir a Steam e causar novos downloads. Se quiser remover cópias duplicadas da Workshop, cancele as inscrições pela Steam e deixe o cliente gerenciar os arquivos.

## Fontes

- [Wallpaper Engine — cópia de segurança da Steam Workshop](https://help.wallpaperengine.io/pt/steam/backup.html)
- [Wallpaper Engine — discussão respondida pelo desenvolvedor sobre config.json e playlists](https://steamcommunity.com/app/431960/discussions/2/3109152828492021451/)
- [Wallpaper Engine — resposta do desenvolvedor sobre restaurar config.json e nome do usuário](https://steamcommunity.com/app/431960/discussions/2/3469487093573886869/)
