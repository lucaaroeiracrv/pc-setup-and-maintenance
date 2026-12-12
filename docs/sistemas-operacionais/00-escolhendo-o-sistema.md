# Escolhendo o sistema operacional

**Status:** PLANEJADO

Este projeto documentará seis famílias/edições de sistema:

| Sistema | Perfil | Observações iniciais |
|---|---|---|
| Windows 11 | Windows principal | Opção padrão para compatibilidade geral com jogos e aplicativos Windows. |
| Windows 10 | Windows legado | Suporte convencional encerrado em 14/10/2025; avaliar ESU e necessidade real. |
| Linux Mint | Desktop Linux | Base Ubuntu, foco em desktop tradicional. |
| Ubuntu | Desktop e desenvolvimento | Ecossistema amplo e documentação extensa. |
| Arch Linux | Usuários avançados | Instalação e manutenção mais manuais; rolling release. |
| Bazzite | Desktop/gaming Linux | Sistema baseado em Fedora Atomic, com fluxo de atualização e rollback próprio. |

## Contexto deste computador

- CPU AMD Ryzen 9 5900X.
- GPU NVIDIA GeForce RTX 4070 Gigabyte.
- 16 GB de RAM DDR4.
- Inicialização UEFI, TPM 2.0 reportado e Secure Boot habilitado na coleta.
- Windows 10 Pro atualmente instalado.

A presença de GPU NVIDIA deve ser considerada na comparação entre distribuições, especialmente na seleção da imagem do Bazzite e na instalação/configuração dos drivers. A temperatura da CPU e a configuração atual da RAM também devem ser registradas como linha de base antes de comparar desempenho.

## Como escolher

A decisão deverá considerar:

- Compatibilidade de aplicativos e jogos usados.
- Compatibilidade de anti-cheat e launchers no Linux.
- Suporte à RTX 4070 e ao driver NVIDIA.
- Necessidade de ferramentas de desenvolvimento.
- Familiaridade com terminal e manutenção Linux.
- Espaço disponível no SSD.
- Necessidade de dual boot.
- Situação de suporte e atualizações de segurança de cada sistema.

Não declarar uma distribuição universalmente melhor. Registrar testes e limitações observados neste computador.

## Links

Consultar [FONTES.md](../../FONTES.md) para os downloads e guias oficiais.
