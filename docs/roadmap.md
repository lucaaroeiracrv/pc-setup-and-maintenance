# Roadmap — estado e próximas etapas

Este roadmap separa o que já possui documentação inicial do que ainda precisa ser aprofundado ou depende de acesso ao computador.

## Documentação já criada

- [x] Criar estrutura inicial de pastas e documentos-base.
- [x] Definir o escopo de sistemas operacionais.
- [x] Reunir fontes oficiais iniciais.
- [x] Criar guias iniciais de Windows 11 e Windows 10.
- [x] Criar guias iniciais de Linux Mint, Ubuntu e Arch Linux.
- [x] Criar guia inicial de Bazzite Desktop com NVIDIA.
- [x] Criar documentos iniciais de planejamento de dual boot e instalação de programas.
- [x] Criar documentos iniciais de backup de arquivos, saves e Wallpaper Engine.
- [x] Criar roteiro operacional de formatação limpa do Windows 11 25H2, com preservação do HDD.
- [x] Detalhar backup e restauração de saves com Ludusavi, incluindo Steam Cloud e caminhos de usuário.
- [x] Detalhar backup de config.json, playlists e arquivos Steam Workshop do Wallpaper Engine.
- [x] Documentar exportação e importação em lote de programas com WinGet.
- [x] Atualizar README e navegação para o fluxo de preparação, formatação e restauração.
- [x] Criar documentos-base de inventário, segurança e manutenção física.
- [x] Atualizar o inventário com CPU, GPU, placa-mãe, RAM, armazenamento, gabinete, monitores e periféricos identificados.
- [x] Registrar sistema operacional, BIOS, UEFI, Secure Boot, TPM, rede e áudio.
- [x] Registrar leituras preliminares de sensores e saúde dos discos, com ressalvas sobre a duração da amostra.
- [x] Revisar referências de CPU, GPU e placa-mãe com páginas oficiais dos fabricantes.
- [x] Alinhar os guias de desempenho, backup, dual boot e manutenção ao hardware já conhecido.

## Próximas etapas — podem ser desenvolvidas sem acesso ao computador

- [ ] Revisar cada guia de instalação à luz das versões e instruções oficiais vigentes no dia do uso.
- [ ] Completar a comparação entre Windows 11, Linux Mint, Ubuntu, Arch Linux e Bazzite.
- [ ] Desenvolver o guia geral de dual boot: UEFI, ESP, BitLocker, Secure Boot, ordem de instalação, recuperação e backup do bootloader.
- [ ] Desenvolver guias separados de dual boot Windows + Linux Mint, Windows + Ubuntu e Windows + Arch Linux.
- [ ] Aprofundar o guia de dual boot com Bazzite respeitando os cenários oficialmente documentados pelo projeto.
- [ ] Criar guia de particionamento explicativo, sem definir tamanhos ou discos até o inventário estar completo.
- [ ] Desenvolver os guias de instalação de programas para APT/Flatpak, pacman/AUR e Bazzite.
- [ ] Criar listas de programas e modelos de configuração para cada sistema.
- [ ] Desenvolver guias de desempenho por sistema operacional, BIOS, NVIDIA, AMD, memória, monitor e periféricos.
- [ ] Criar procedimentos de medição de FPS, frame time, 1% lows, latência, temperatura e estabilidade.
- [ ] Desenvolver os guias de diagnóstico e recuperação.
- [ ] Desenvolver e testar scripts de coleta de hardware, exportação de programas e instalação automatizada.
- [ ] Revisar links, comandos e capturas de tela antes de marcar cada guia como concluído.

## Depende de acesso ao computador

- [x] Identificar CPU exata.
- [x] Identificar o modelo da placa-mãe.
- [x] Identificar modelo exato da RTX 4070.
- [x] Identificar RAM: módulos, capacidade, frequência configurada e canais.
- [ ] Confirmar a revisão física da placa-mãe e da GPU.
- [ ] Identificar fonte, modelo exato do cooler e ventoinhas do gabinete.
- [x] Identificar SSD e HD por modelo e capacidade.
- [x] Identificar os dois monitores, resolução e taxas máximas reportadas.
- [x] Verificar TPM 2.0, UEFI e Secure Boot.
- [ ] Confirmar estado do BitLocker e registrar chaves de recuperação somente em local privado, nunca no Git.
- [ ] Confirmar XMP/DOCP no BIOS e investigar por que a RAM está configurada a 2400 MT/s.
- [ ] Fazer nova coleta térmica prolongada da CPU; a amostra anterior foi curta demais para diagnóstico.
- [ ] Atualizar leituras SMART dos dois discos.
- [ ] Executar e validar o backup no HDD e em uma segunda cópia.
- [ ] Executar a instalação limpa do Windows 11 25H2.
- [ ] Testar a restauração real de saves com Ludusavi.
- [ ] Testar a restauração real de configurações e wallpapers do Wallpaper Engine.
- [ ] Testar a exportação/importação do catálogo WinGet e registrar pacotes não reconhecidos.
- [ ] Identificar fonte de alimentação pela etiqueta externa, sem abri-la.
- [ ] Identificar modelo exato do cooler AMD e quantidade/modelos/orientação das ventoinhas.
- [ ] Criar procedimentos personalizados de desmontagem, limpeza e remontagem depois de consultar manuais exatos.

## Dependências e bloqueios de segurança

Não escrever a sequência definitiva de remoção do cooler, GPU, placa-mãe ou cabos antes de identificar os modelos e revisões e consultar os manuais correspondentes.

Não formatar o SSD até verificar o backup, a cópia secundária dos arquivos importantes e a chave do BitLocker, se aplicável. Desconectar o HDD durante a instalação limpa reduz o risco de apagar o disco errado.

Não definir layout de partições nem scripts de instalação destrutivos antes de conhecer a capacidade dos discos, a estratégia de sistemas operacionais, o estado do BitLocker e a condição do backup.

Não assumir que dual boot entre Bazzite e outra distribuição Linux é suportado da mesma forma que dual boot com Windows. Confirmar cada cenário na documentação oficial do Bazzite.

Não publicar fotos que revelem números de série, UUID, endereços MAC, chaves de recuperação ou informações privadas.

As leituras de temperatura e SMART registradas no inventário são históricas e pontuais. Atualizá-las antes de tomar decisões de manutenção.
