# PC Setup and Maintenance

Manual pessoal para instalação de sistemas operacionais, dual boot, montagem e manutenção física, backup, recuperação de dados, instalação de programas e otimização do computador.

> **Status:** guias iniciais e roteiro completo de backup/formatação do Windows 11 25H2 documentados. A execução dos backups e a validação no computador ainda dependem de ação local. Fonte, modelo exato do cooler, ventoinhas e revisões físicas da placa-mãe e da GPU ainda precisam ser confirmados.

## Computador — inventário resumido

| Componente | Informação identificada | Estado |
|---|---|---|
| CPU | AMD Ryzen 9 5900X (12C/24T; boost oficial até 4,8 GHz) | Identificado |
| GPU | Gigabyte GeForce RTX 4070 WINDFORCE OC 12G (12 GB GDDR6X) | Modelo identificado; revisão física pendente |
| Placa-mãe | Gigabyte B550M DS3H AC R2 | Modelo identificado; revisão física pendente |
| RAM | 16 GB DDR4 Kingston (2 × 8 GB, dual-channel) | Identificada; operando a 2400 MT/s na coleta |
| SSD | WD Green SN350 NVMe 1 TB | Identificado |
| HD | WDC WD10EADS 1 TB | Identificado |
| Fonte | Modelo e potência não identificados | Pendente |
| Gabinete | Thermaltake View 27 | Identificado |
| Cooler CPU | Cooler AMD com ventoinha; modelo exato desconhecido | Parcial |
| Ventoinhas do gabinete | Modelos e quantidade não confirmados | Pendente |
| Monitor 1 | LG UltraGear 27GS60F-B, 1920 × 1080, até 180 Hz | Identificado |
| Monitor 2 | Dell 2208WFP, 1680 × 1050, até 75 Hz | Identificado |
| Mouse | Logitech G305 LIGHTSPEED | Identificado |
| Teclado | Acer Predator Aethon 303 | Identificado |
| Headset | HyperX Cloud Stinger 2 (P2) | Identificado |
| Fone Bluetooth | Samsung Galaxy Buds FE | Identificado |
| Sistema atual registrado | Windows 10 Pro 64 bits, build 19045 | Identificado |

Consulte o [inventário detalhado](hardware/inventario.md) para BIOS, conectividade, drivers, armazenamento, sensores, pendências e observações de segurança.

**Atenção:** revisões físicas da placa-mãe e da GPU ainda não foram confirmadas. Não usar um manual, BIOS, cabo ou adaptador específico de revisão antes de identificar a versão impressa no componente.

**Regra de documentação:** não presumir modelos ou especificações ausentes. Usar PENDENTE DE IDENTIFICAÇÃO até obter informações verificáveis.

## Escopo

- Instalação limpa: Windows 11 e Windows 10.
- Linux: Linux Mint, Ubuntu, Arch Linux e Bazzite Desktop.
- Planejamento de dual boot entre Windows e cada sistema Linux, respeitando as limitações documentadas de cada projeto.
- Inventário, desmontagem, limpeza e remontagem do hardware específico.
- Backup de documentos, saves e configurações; reinstalação de programas com WinGet.
- Otimização do sistema operacional, BIOS, drivers, GPU, RAM, monitor e periféricos.
- Diagnóstico e testes de estabilidade.

**Fora do escopo:** configurações internas de CS2, VALORANT ou outros jogos. O foco de desempenho é o computador e o sistema, não os ajustes dentro dos jogos.

## Navegação

### Sistemas operacionais

- [Escolha do sistema operacional](docs/sistemas-operacionais/00-escolhendo-o-sistema.md)
- [Windows 11 — instalação limpa](docs/sistemas-operacionais/windows-11.md)
- [Windows 10 e situação de suporte](docs/sistemas-operacionais/windows-10.md)
- [Linux Mint](docs/sistemas-operacionais/linux-mint.md)
- [Ubuntu](docs/sistemas-operacionais/ubuntu.md)
- [Arch Linux](docs/sistemas-operacionais/arch-linux.md)
- [Bazzite](docs/sistemas-operacionais/bazzite.md)

### Backup, formatação e restauração

- [Roteiro completo de formatação — Windows 11 25H2](docs/backup-e-recuperacao/formatacao-windows-11-25h2.md)
- [Preparação do backup](docs/backup-e-recuperacao/preparacao.md)
- [Backup e restauração de saves com Ludusavi](docs/backup-e-recuperacao/saves.md)
- [Backup e restauração do Wallpaper Engine](docs/backup-e-recuperacao/wallpaper-engine.md)
- [Instalação de programas com WinGet](docs/instalacao-de-programas/README.md)

### Outros guias

- [Planejamento de dual boot](docs/dual-boot/README.md)
- [Planejamento de desempenho](docs/desempenho/README.md)
- [Scripts](scripts/README.md)
- [Inventário de hardware](hardware/inventario.md)
- [Ferramentas e segurança](hardware/ferramentas-e-seguranca.md)
- [Roadmap](docs/roadmap.md)
- [Fontes oficiais](FONTES.md)

## Estrutura do repositório

- .github/ — modelos de issues.
- config/ — configuração local e exemplo de catálogo de programas.
- docs/ — sistemas operacionais, dual boot, backup, desempenho, instalação de programas e roadmap.
- hardware/ — inventário, desmontagem, ferramentas, limpeza, montagem e testes.
- scripts/ — automações planejadas.
- CHANGELOG.md — histórico de alterações.
- FONTES.md — fontes oficiais.
- README.md — índice principal.

## Comece por aqui

Para a formatação do Windows 11 25H2 deste computador:

1. Leia o [roteiro completo de formatação](docs/backup-e-recuperacao/formatacao-windows-11-25h2.md).
2. Conclua e valide o [backup](docs/backup-e-recuperacao/preparacao.md).
3. Faça os backups específicos do [Ludusavi](docs/backup-e-recuperacao/saves.md) e do [Wallpaper Engine](docs/backup-e-recuperacao/wallpaper-engine.md).
4. Exporte a lista JSON de programas com [WinGet](docs/instalacao-de-programas/README.md).
5. Somente depois desconecte o HDD e inicie a instalação limpa no SSD.

Os guias de instalação são pontos de partida. Eles não substituem a conferência das instruções oficiais no dia da instalação.

## Segurança

- Faça backup verificado antes de particionar, formatar ou redimensionar discos.
- Identifique discos por modelo e capacidade; nunca confie apenas em letras de unidade.
- Neste procedimento, desconecte fisicamente o HDD antes de excluir as partições do SSD.
- Não envie saves, documentos, logs privados, números de série, chaves de recuperação ou dados pessoais ao GitHub.
- Não abra a fonte de alimentação.
- Não use scripts de otimização agressivos nem comandos destrutivos sem revisão e confirmação explícita.
- Consulte o manual exato de cada componente antes de desmontar ou reconectar cabos.
- Não aplique instruções de dual boot de uma distribuição a outra sem confirmar que o procedimento é oficialmente suportado.

## Estado do projeto

Os guias iniciais de Windows 11, Windows 10, Linux Mint, Ubuntu, Arch Linux e Bazzite estão disponíveis. O processo de preparação, backup, formatação do SSD, preservação do HDD, restauração de saves e reinstalação em lote com WinGet está documentado. A execução real dos backups e testes ainda não foi realizada por este repositório.

A documentação detalhada de dual boot, otimização e diagnóstico ainda será desenvolvida. Os procedimentos físicos personalizados dependem da confirmação dos componentes e revisões ainda pendentes e da consulta aos manuais correspondentes.
