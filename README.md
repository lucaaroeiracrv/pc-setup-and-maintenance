# PC Setup and Maintenance

Manual pessoal para organizar a instalação de sistemas operacionais, dual boot, backup, reinstalação de programas, manutenção física, desempenho e diagnóstico do computador.

> **Estado atual:** os guias de instalação dos sistemas e as seis combinações de dual boot com Windows 11 estão documentados. Os procedimentos ainda precisam ser validados na prática. O mapa físico de conexões também depende da identificação de componentes e revisões ainda pendentes.

## Computador

Resumo do último inventário registrado em [hardware/inventario.md](hardware/inventario.md):

| Componente | Modelo / informação | Estado |
|---|---|---|
| Processador | AMD Ryzen 9 5900X — 12 núcleos / 24 threads | Identificado |
| Placa de vídeo | Gigabyte GeForce RTX 4070 WINDFORCE OC 12G | Modelo identificado; revisão física pendente |
| Placa-mãe | Gigabyte B550M DS3H AC R2 | Modelo identificado; revisão física pendente |
| Memória RAM | 16 GB DDR4 Kingston — 2 × 8 GB, dual-channel | Identificada; operava a 2400 MT/s na coleta |
| SSD | WD Green SN350 NVMe — 1 TB | Identificado |
| HDD | WDC WD10EADS — 1 TB | Identificado; muitas horas de uso registradas |
| Fonte | Modelo e potência não identificados | Pendente |
| Gabinete | Thermaltake View 27 | Identificado |
| Cooler do processador | Cooler AMD com ventoinha | Modelo exato pendente |
| Ventoinhas do gabinete | Quantidade, modelos e orientação não confirmados | Pendente |
| Monitor principal | LG UltraGear 27GS60F-B — Full HD, até 180 Hz | Identificado |
| Monitor secundário | Dell 2208WFP — 1680 × 1050, até 75 Hz | Identificado |

O último sistema operacional registrado no inventário é **Windows 10 Pro 64 bits, build 19045**. Atualize essa informação após uma nova instalação.

**Importante:** não presumir revisões, conectores, modelos ou especificações que ainda não foram confirmados. Consulte o inventário antes de seguir instruções específicas de hardware.

## Manuais principais

- [Manual de Formatação](docs/manuais/manual-formatacao.md) — backup, escolha do sistema, instalação, programas, restauração e atualização dos dados do computador.
- [Manual de Limpeza — desmontagem e montagem](docs/manuais/manual-limpeza.md) — ordem de desmontagem, referência de conectores, remontagem e verificações de segurança.

## Sistemas operacionais

- [Escolha do sistema operacional](docs/sistemas-operacionais/00-escolhendo-o-sistema.md)
- [Windows 10 e Windows 11](docs/sistemas-operacionais/windows.md)
- [Linux Mint](docs/sistemas-operacionais/linux-mint.md)
- [Ubuntu](docs/sistemas-operacionais/ubuntu.md)
- [Kubuntu](docs/sistemas-operacionais/kubuntu.md)
- [Xubuntu](docs/sistemas-operacionais/xubuntu.md)
- [Arch Linux](docs/sistemas-operacionais/arch-linux.md)
- [Bazzite](docs/sistemas-operacionais/bazzite.md)

## Dual boot — Windows 11 + Linux

Índice com pré-requisitos e os seis procedimentos específicos:

- [Índice de dual boot](docs/dual-boot/README.md)
- [Windows 11 + Linux Mint](docs/dual-boot/windows-linux-mint.md)
- [Windows 11 + Ubuntu](docs/dual-boot/windows-ubuntu.md)
- [Windows 11 + Kubuntu](docs/dual-boot/windows-kubuntu.md)
- [Windows 11 + Xubuntu](docs/dual-boot/windows-xubuntu.md)
- [Windows 11 + Arch Linux](docs/dual-boot/windows-arch.md)
- [Windows 11 + Bazzite](docs/dual-boot/windows-bazzite.md)

Os guias estão documentados, mas não foram executados nem validados fisicamente neste computador. Antes de particionar, confirme o backup, o estado do BitLocker, UEFI/GPT, o espaço disponível e as unidades corretas. Nunca confirme uma operação que indique apagar ou formatar partições do Windows.

## Backup e recuperação

- [Preparação do backup](docs/backup-e-recuperacao/preparacao.md)
- [Backup e restauração de saves com Ludusavi](docs/backup-e-recuperacao/saves.md)
- [Backup e restauração do Wallpaper Engine](docs/backup-e-recuperacao/wallpaper-engine.md)

## Instalação de programas

- [Instalação de programas por sistema](docs/instalacao-de-programas/README.md)

O guia reúne exportação das listas de pacotes antes da formatação, procedimentos de reinstalação para WinGet, APT/Flatpak, pacman/AUR e Bazzite, além de uma lista de aplicativos por categoria.

## Hardware e manutenção

- [Inventário de hardware](hardware/inventario.md)
- [Ferramentas e segurança](hardware/ferramentas-e-seguranca.md)
- [Limpeza preventiva](hardware/limpeza.md)
- [Teste após montagem](hardware/teste-pos-montagem.md)

O mapa exato de cabos e pinos só deve ser finalizado depois de identificar a revisão física da placa-mãe e da GPU, a fonte, o cooler e as ventoinhas.

## Desempenho e scripts

- [Planejamento de desempenho](docs/desempenho/README.md)
- [Scripts do projeto](scripts/README.md)

Essas áreas ainda estão em desenvolvimento. Medições e testes devem preceder qualquer alteração de BIOS, tensão, energia ou configuração de drivers.

## Como utilizar o repositório

1. Para reinstalar ou trocar o sistema, comece pelo [Manual de Formatação](docs/manuais/manual-formatacao.md).
2. Conclua e valide o backup antes de particionar ou formatar.
3. Escolha o sistema e siga o guia individual ou o procedimento de dual boot correspondente.
4. Reinstale os programas e restaure os arquivos e saves.
5. Atualize [hardware/inventario.md](hardware/inventario.md) e este README quando o sistema ou o hardware mudar.
6. Para desmontar ou limpar o computador, siga o [Manual de Limpeza](docs/manuais/manual-limpeza.md).

As referências oficiais de cada sistema e componente ficam junto do respectivo guia, ao final de cada documento. Não há um catálogo central de fontes.

## Segurança

- Faça backup verificado antes de particionar, formatar ou redimensionar discos.
- Identifique discos por modelo e capacidade; não confie apenas em letras ou na posição da lista.
- Desconecte fisicamente discos que não serão alterados durante instalações destrutivas, sempre que possível.
- Guarde chaves de recuperação do BitLocker em local privado; nunca as publique no GitHub.
- Não envie saves, documentos, logs privados, números de série, UUIDs, endereços MAC ou dados pessoais ao repositório.
- Nunca abra a fonte de alimentação.
- Não execute scripts agressivos nem comandos destrutivos sem compreender seu efeito.
- Consulte o manual exato de cada componente antes de desmontar ou reconectar cabos.
- Não aplique instruções de dual boot de uma distribuição a outra sem confirmar que o procedimento é adequado àquela distribuição.
