# Instalação de programas por sistema

## Windows — exportar e importar com WinGet

**Objetivo deste computador:** não salvar instaladores .exe, .msi ou .zip. Guardar somente a lista JSON dos pacotes reconhecidos pelo WinGet e usar esse arquivo depois da formatação para reinstalar em lote os aplicativos disponíveis.

O WinGet exporta os identificadores dos pacotes reconhecidos, não os instaladores. Na importação, procura os pacotes nas fontes configuradas e tenta instalá-los em sequência. Programas não reconhecidos na exportação ou indisponíveis na importação precisam ser tratados separadamente.

### Antes da formatação — exportar a lista

1. Confirme que o WinGet está disponível:

~~~powershell
winget --version
~~~

2. Crie a pasta Backup_Formatacao/Programas no HDD.
3. Abra o PowerShell e execute, ajustando a letra da unidade:

~~~powershell
winget export -o "D:\Backup_Formatacao\Programas\programas.json"
~~~

4. Leia os avisos exibidos. O WinGet pode não conseguir associar um programa instalado a um pacote do catálogo.
5. Abra programas.json e revise os identificadores.
6. Remova do JSON os programas que não deseja reinstalar.
7. Guarde uma segunda cópia do JSON em outro dispositivo.

Não use --include-versions se a intenção for instalar versões atuais disponíveis após a formatação. Sem uma versão fixada, a importação usa a versão mais recente disponível.

### Depois da formatação — preparar o WinGet

1. Conecte o computador à internet.
2. Confirme que o App Installer está instalado e atualizado. O WinGet é distribuído por meio do App Installer.
3. Abra um novo PowerShell e execute:

~~~powershell
winget --version
~~~

Se o comando não for reconhecido, instale ou atualize o App Installer pela Microsoft Store e abra um novo terminal.

4. Atualize as fontes:

~~~powershell
winget source update
~~~

### Importar e instalar os pacotes

Execute o comando abaixo, usando a letra atual do HDD:

~~~powershell
winget import -i "D:\Backup_Formatacao\Programas\programas.json" --ignore-unavailable --ignore-versions --accept-package-agreements --accept-source-agreements
~~~

O WinGet tentará instalar os pacotes listados em sequência. Os parâmetros significam:

| Parâmetro | Função |
|---|---|
| -i | Indica o arquivo JSON que contém os pacotes. |
| --ignore-unavailable | Não interrompe por pacotes que não estão disponíveis nas fontes. |
| --ignore-versions | Ignora versões fixadas e procura a versão mais recente. |
| --accept-package-agreements | Aceita os contratos dos pacotes para evitar prompts correspondentes. |
| --accept-source-agreements | Aceita os contratos das fontes. |

Mesmo com esses parâmetros, alguns instaladores podem solicitar elevação administrativa, reinicialização, escolhas ou confirmação. Leia a saída do comando e anote os pacotes que falharam ou foram ignorados.

### O que o JSON faz e o que não faz

| Item | Resultado |
|---|---|
| Pacote reconhecido e disponível | WinGet tenta baixar e instalar. |
| Pacote não reconhecido na exportação | Não entra automaticamente na lista; revisar o aviso. |
| Pacote indisponível na importação | É ignorado com --ignore-unavailable; revisar a saída. |
| Versão | Sem versão fixada, procura uma versão atual disponível. |
| Configurações e preferências | Não são restauradas pelo JSON. |
| Logins, licenças e tokens | Precisam ser configurados novamente. |
| Arquivos pessoais e projetos | Precisam de backup separado. |
| Jogos da Steam | Não são substituídos pelo WinGet; reinstalar pela Steam. |
| Saves | Restaurar separadamente com Ludusavi ou Steam Cloud. |

O comando import não garante que todos os programas serão instalados sem intervenção. Ele é uma forma de reinstalação em lote e deve ser acompanhado pela revisão do resultado.

## Linux Mint e Ubuntu

- APT para pacotes dos repositórios da distribuição.
- Flatpak quando recomendado pelo projeto ou quando for a versão desejada.
- Conferir a origem e a manutenção do pacote antes de instalar.

## Arch Linux

- pacman para os repositórios oficiais.
- AUR com cautela: revisar PKGBUILD, mantenedor e instruções antes de compilar ou instalar.

## Bazzite

- Priorizar Flatpak/Bazaar e os mecanismos recomendados pela documentação do Bazzite.
- Evitar package layering sem necessidade.
- Conferir a compatibilidade da aplicação com a versão atual do sistema.

## Automação futura

O repositório ainda não contém um script próprio de instalação. Por enquanto, os comandos acima devem ser executados manualmente e a saída revisada. Um futuro script deverá mostrar o que será instalado, registrar falhas e não executar operações destrutivas.
