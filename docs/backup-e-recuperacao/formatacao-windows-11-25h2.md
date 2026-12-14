# Roteiro de formatação — Windows 11 25H2

Este é o roteiro operacional para a reinstalação deste computador, usando o pendrive bootável 25H2 já preparado.

**Alvo:** SSD NVMe WD Green SN350 de 1 TB.  
**Preservar:** HDD SATA WDC WD10EADS-00L5B1 de 1 TB.  
**Estratégia:** fazer backup no HDD, desconectá-lo durante a instalação e reconectá-lo somente depois de o Windows iniciar pelo SSD.

> Este procedimento apaga todas as partições do SSD. Não comece antes de concluir a validação do backup.

## Fase 1 — Preparar e conferir os dados

Leia primeiro [Preparação do backup](preparacao.md).

- [ ] Criar Backup_Formatacao na raiz do HDD.
- [ ] Copiar Área de Trabalho, Documentos, Downloads, Imagens, Vídeos e demais arquivos pessoais.
- [ ] Copiar projetos locais e confirmar que alterações importantes foram enviadas ao GitHub.
- [ ] Fazer backup dos saves com Ludusavi em Backup_Formatacao/Saves/Ludusavi.
- [ ] Conferir Steam Cloud jogo por jogo.
- [ ] Copiar Steam/userdata como complemento, se existir.
- [ ] Fazer backup do config.json do Wallpaper Engine.
- [ ] Copiar a Workshop 431960 se quiser guardar wallpapers offline.
- [ ] Exportar programas.json com WinGet para Backup_Formatacao/Programas.
- [ ] Guardar a chave BitLocker em local privado, se aplicável.
- [ ] Atualizar SMART e verificar o HDD.
- [ ] Abrir arquivos diretamente do HDD e validar as cópias.
- [ ] Fazer uma segunda cópia dos arquivos insubstituíveis.

## Fase 2 — Isolar o HDD e iniciar o instalador

- [ ] Desligar completamente o computador.
- [ ] Desconectar o cabo de energia.
- [ ] Desconectar temporariamente o HDD WDC de 1 TB.
- [ ] Manter instalado o SSD WD Green SN350 NVMe.
- [ ] Conectar o pendrive bootável do Windows 11 25H2.
- [ ] Ligar o computador e abrir o menu de boot (normalmente F12 na Gigabyte).
- [ ] Selecionar a entrada UEFI do pendrive.

## Fase 3 — Apagar somente o SSD

<badge>Operação destrutiva</badge>

1. Escolha a instalação personalizada/avançada.
2. Localize o SSD WD Green SN350 de 1 TB na lista.
3. Não confunda o SSD com o pendrive de instalação.
4. Exclua todas as partições que pertencem ao SSD.
5. Confirme que restou apenas o espaço não alocado do SSD.
6. Selecione esse espaço e avance.
7. Deixe o instalador criar as partições necessárias.

Não exclua nem formate o pendrive. Não use diskpart/clean. Se o modelo ou a capacidade não estiverem claros, não continue.

## Fase 4 — Concluir a instalação

- [ ] Aguardar a cópia e a configuração dos arquivos.
- [ ] No primeiro reinício, impedir que o PC volte a iniciar pelo pendrive.
- [ ] Concluir a configuração inicial do Windows.
- [ ] Confirmar que o Windows iniciou pelo SSD.

## Fase 5 — Reconectar e verificar o HDD

- [ ] Desligar o computador.
- [ ] Desconectar a energia.
- [ ] Reconectar o HDD WDC.
- [ ] Iniciar o Windows.
- [ ] Identificar o HDD pelo modelo/capacidade.
- [ ] Localizar Backup_Formatacao.
- [ ] Abrir arquivos de amostra.
- [ ] Cancelar qualquer solicitação inesperada para inicializar ou formatar o HDD.

## Fase 6 — Preparar o Windows para restaurar os dados

1. Executar Windows Update.
2. Instalar chipset AMD, drivers de rede necessários e driver NVIDIA de fontes oficiais.
3. Conferir Gerenciador de Dispositivos, ativação e os dois monitores.
4. Confirmar a letra atual do HDD. Se mudou, atualizar os caminhos dos comandos seguintes.

## Fase 7 — Reinstalar os programas com WinGet

Consulte [Instalação de programas com WinGet](../instalacao-de-programas/README.md).

1. Abra o PowerShell.
2. Execute winget --version.
3. Se o comando não existir, instale ou atualize o App Installer pela Microsoft Store e abra um novo terminal.
4. Atualize as fontes com winget source update.
5. Importe o JSON salvo no HDD:

~~~powershell
winget import -i "D:\Backup_Formatacao\Programas\programas.json" --ignore-unavailable --ignore-versions --accept-package-agreements --accept-source-agreements
~~~

Troque D: pela letra atual do HDD. Revise a saída do comando: pacotes indisponíveis, não reconhecidos ou com falha podem exigir instalação separada. O JSON não restaura configurações, logins, licenças nem arquivos pessoais.

## Fase 8 — Restaurar saves e Wallpaper Engine

### Ludusavi

1. Reinstale os jogos que deseja recuperar.
2. Instale Ludusavi.
3. Aponte o caminho de restauração para Backup_Formatacao/Saves/Ludusavi.
4. Atualize o manifesto, confira e valide os backups.
5. Selecione os jogos e use a restauração pela interface.
6. Se o nome da pasta do usuário do Windows mudou, revise os redirecionamentos de caminho.
7. Abra os jogos e confirme o progresso antes de reativar ou resolver conflitos de Steam Cloud.

O Ludusavi grava os saves nos caminhos conhecidos; a Steam não precisa localizar a pasta de backup.

### Wallpaper Engine

1. Instale Steam e Wallpaper Engine.
2. Feche ambos.
3. Faça uma cópia do config.json novo.
4. Restaure o config.json antigo e confira playlists, nome do usuário, caminhos e monitores.
5. Se guardou a Workshop offline, siga o procedimento em [Wallpaper Engine — backup e restauração](wallpaper-engine.md).
6. Abra o aplicativo e confira os wallpapers.

## Critério para considerar a formatação concluída

- [ ] Windows inicia normalmente pelo SSD.
- [ ] HDD permanece acessível e arquivos de amostra abrem.
- [ ] Drivers e dispositivos aparecem sem erros relevantes.
- [ ] Programas do JSON foram instalados ou as exceções foram anotadas.
- [ ] Saves de jogos importantes foram restaurados e testados.
- [ ] Wallpaper Engine recuperou as configurações e playlists desejadas.
- [ ] Projetos e arquivos pessoais estão acessíveis.
- [ ] A segunda cópia dos dados importantes continua disponível.

## Observações sobre a mídia 25H2

Este roteiro pressupõe que a mídia de instalação já existe. Se ela foi criada a partir de uma ISO modificada ou de origem não oficial, o projeto não atesta a integridade, a segurança, o suporte, a ativação ou o comportamento dessa mídia. Confirme a origem e as alterações antes de executá-la e use uma licença válida para a edição instalada.
