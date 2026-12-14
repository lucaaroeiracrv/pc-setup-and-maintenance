# PC Setup and Maintenance

Manual pessoal para instalação de sistemas operacionais, dual boot, montagem e manutenção física, backup, recuperação de dados, instalação de programas e otimização do computador.

> **Status:** os manuais operacionais de formatação e limpeza estão criados. Os guias individuais de dual boot e o mapa físico de cabos ainda precisam ser completados e validados. Fonte, modelo exato do cooler, ventoinhas e revisões físicas da placa-mãe e da GPU ainda dependem de confirmação.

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
| Sistema atual registrado | Windows 10 Pro 64 bits, build 19045 | Identificado; atualizar após a reinstalação |

Consulte o [inventário detalhado](hardware/inventario.md) para BIOS, conectividade, drivers, armazenamento, sensores, pendências e observações de segurança.

**Atenção:** revisões físicas da placa-mãe e da GPU ainda não foram confirmadas. Não usar um manual, BIOS, cabo ou adaptador específico de revisão antes de identificar a versão impressa no componente.

**Regra de documentação:** não presumir modelos ou especificações ausentes. Usar PENDENTE DE IDENTIFICAÇÃO até obter informações verificáveis.

## Manuais

- [Índice de manuais](docs/manuais/README.md)
- [Manual de Formatação](docs/manuais/manual-formatacao.md)
- [Manual de Limpeza — desmontagem e montagem](docs/manuais/manual-limpeza.md)

## Sistemas operacionais

- [Escolha do sistema operacional](docs/sistemas-operacionais/00-escolhendo-o-sistema.md)
- [Windows 11](docs/sistemas-operacionais/windows-11.md)
- [Linux Mint](docs/sistemas-operacionais/linux-mint.md)
- [Ubuntu](docs/sistemas-operacionais/ubuntu.md)
- [Arch Linux](docs/sistemas-operacionais/arch-linux.md)
- [Bazzite](docs/sistemas-operacionais/bazzite.md)
- [Planejamento e guias de dual boot](docs/dual-boot/README.md)

## Guias técnicos

- [Preparação do backup](docs/backup-e-recuperacao/preparacao.md)
- [Backup e restauração de saves com Ludusavi](docs/backup-e-recuperacao/saves.md)
- [Backup e restauração do Wallpaper Engine](docs/backup-e-recuperacao/wallpaper-engine.md)
- [Instalação de programas](docs/instalacao-de-programas/README.md)
- [Planejamento de desempenho](docs/desempenho/README.md)
- [Scripts](scripts/README.md)
- [Inventário de hardware](hardware/inventario.md)
- [Ferramentas e segurança](hardware/ferramentas-e-seguranca.md)
- [Limpeza preventiva](hardware/limpeza.md)
- [Teste após montagem](hardware/teste-pos-montagem.md)
- [Roadmap](docs/roadmap.md)
- [Fontes oficiais](FONTES.md)

## Estrutura do repositório

- .github/ — modelos de issues.
- docs/manuais/ — roteiros operacionais do começo ao fim.
- docs/ — guias técnicos de sistemas operacionais, dual boot, backup, desempenho e instalação de programas.
- hardware/ — inventário, ferramentas, limpeza e testes de manutenção.
- scripts/ — automações planejadas.
- CHANGELOG.md — histórico de alterações.
- FONTES.md — fontes oficiais.
- README.md — índice principal.

## Comece por aqui

1. Para reinstalar ou trocar o sistema, siga o [Manual de Formatação](docs/manuais/manual-formatacao.md).
2. Para desmontar e remontar componentes, siga o [Manual de Limpeza](docs/manuais/manual-limpeza.md).
3. Consulte os guias técnicos vinculados pelos manuais para os detalhes de cada ferramenta e componente.
4. Atualize o inventário sempre que o hardware ou o sistema operacional mudar.

## Segurança

- Faça backup verificado antes de particionar, formatar ou redimensionar discos.
- Identifique discos por modelo e capacidade; nunca confie apenas em letras de unidade.
- Desconecte fisicamente os discos que não serão alterados em instalações que apagam ou reparticionam uma unidade, sempre que possível.
- Não envie saves, documentos, logs privados, números de série, chaves de recuperação ou dados pessoais ao GitHub.
- Não abra a fonte de alimentação.
- Não use scripts de otimização agressivos nem comandos destrutivos sem revisão e confirmação explícita.
- Consulte o manual exato de cada componente antes de desmontar ou reconectar cabos.
- Não aplique instruções de dual boot de uma distribuição a outra sem confirmar que o procedimento é oficialmente suportado.

## Estado do projeto

Os manuais principais estão organizados. Os guias de instalação de Windows 11, Linux Mint, Ubuntu, Arch Linux e Bazzite possuem documentação inicial. Os guias individuais de dual boot ainda estão planejados e não devem ser utilizados como instruções executáveis até serem completados e validados. A execução real dos backups, instalação e testes de restauração ainda depende de ação no computador.
