# Roadmap — estado e próximas etapas

Este roadmap separa o que já está documentado do que ainda precisa ser aprofundado ou depende de acesso ao computador.

## Documentação já criada

- [x] Criar estrutura inicial de pastas e documentos-base.
- [x] Definir o escopo de sistemas operacionais.
- [x] Reunir fontes oficiais iniciais.
- [x] Criar guias iniciais de Windows 11, Linux Mint, Ubuntu, Arch Linux e Bazzite.
- [x] Criar manual operacional de formatação com backup, seleção do sistema, instalação de programas, restauração e atualização do repositório.
- [x] Criar manual de limpeza focado em ordem de desmontagem, cabos/conectores e montagem.
- [x] Criar guias técnicos de backup de arquivos, saves e Wallpaper Engine.
- [x] Documentar exportação e importação em lote de programas com WinGet.
- [x] Criar arquivos-base para as combinações de dual boot Windows 11 + Linux Mint, Ubuntu, Arch Linux e Bazzite.
- [x] Criar documentos-base de inventário, segurança e manutenção física.
- [x] Atualizar o inventário com CPU, GPU, placa-mãe, RAM, armazenamento, gabinete, monitores e periféricos identificados.
- [x] Registrar sistema operacional, BIOS, UEFI, Secure Boot, TPM, rede e áudio.
- [x] Registrar leituras preliminares de sensores e saúde dos discos, com ressalvas sobre a duração da amostra.
- [x] Revisar referências de CPU, GPU e placa-mãe com páginas oficiais dos fabricantes.
- [x] Alinhar os guias de desempenho, dual boot, backup, desmontagem, montagem e limpeza ao hardware já conhecido.

## Próximas etapas — documentação

- [ ] Completar e validar os guias individuais de dual boot com Windows 11.
- [ ] Completar os procedimentos de particionamento, bootloader e recuperação para cada combinação de dual boot.
- [ ] Validar os guias de instalação de Linux Mint, Ubuntu, Arch Linux e Bazzite no hardware real.
- [ ] Desenvolver guias de instalação de programas para APT/Flatpak, pacman/AUR e Bazzite.
- [ ] Criar listas de programas e modelos de configuração para cada sistema, se necessário.
- [ ] Desenvolver guias de desempenho por sistema operacional, BIOS, NVIDIA, AMD, memória, monitor e periféricos.
- [ ] Criar procedimentos de medição de FPS, frame time, 1% lows, latência, temperatura e estabilidade.
- [ ] Desenvolver guias de diagnóstico e recuperação.
- [ ] Desenvolver e testar scripts de coleta de hardware e instalação automatizada.
- [ ] Revisar links, comandos e capturas de tela antes de marcar cada guia como validado.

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
- [ ] Executar a instalação do sistema operacional escolhido.
- [ ] Testar a restauração real de saves com Ludusavi.
- [ ] Testar a restauração real de configurações e wallpapers do Wallpaper Engine.
- [ ] Testar a exportação/importação do catálogo WinGet e registrar pacotes não reconhecidos.
- [ ] Identificar fonte de alimentação pela etiqueta externa, sem abri-la.
- [ ] Identificar modelo exato do cooler AMD e quantidade/modelos/orientação das ventoinhas.
- [ ] Confirmar o mapa de cabos e conectores antes de validar o manual de limpeza.

## Dependências e bloqueios de segurança

Não publicar como definitivo o mapa de cabos e pinos antes de identificar as revisões físicas da placa-mãe e da GPU, a fonte, o cooler e as ventoinhas e consultar os manuais exatos.

Não formatar ou redimensionar discos até verificar o backup, a cópia secundária dos arquivos importantes e a chave do BitLocker, se aplicável. Desconectar discos que não serão alterados durante instalações que apagam ou particionam um disco reduz o risco de erro.

Não definir layout de partições nem comandos destrutivos antes de conhecer a capacidade dos discos, a estratégia de sistemas operacionais, o estado do BitLocker e a condição do backup.

Não assumir que dual boot entre Bazzite e outra distribuição Linux é suportado da mesma forma que dual boot com Windows. Confirmar cada cenário na documentação oficial do Bazzite.

Não publicar fotos que revelem números de série, UUID, endereços MAC, chaves de recuperação ou informações privadas.

As leituras de temperatura e SMART registradas no inventário são históricas e pontuais. Atualizá-las antes de tomar decisões de manutenção.
