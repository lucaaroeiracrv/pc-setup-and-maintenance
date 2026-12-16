# Escolhendo o sistema operacional

**Status:** comparação inicial; confirmar suporte, versões e compatibilidade no dia da instalação.

Este projeto documenta as seguintes opções e variantes de sistema operacional:

| Sistema | Perfil | Observações iniciais |
|---|---|---|
| Windows 11 | Windows principal | Opção recomendada para compatibilidade geral com jogos e aplicativos Windows. Verificar requisitos de hardware e edição/licença. |
| Windows 10 | Windows legado | Última versão geral 22H2. O suporte regular terminou em 14/10/2025; consumidores elegíveis inscritos no ESU podem receber atualizações críticas e importantes até 12/10/2027. Preferir Windows 11 quando compatível. |
| Linux Mint | Desktop Linux | Base Ubuntu, foco em desktop tradicional; oferece Cinnamon, MATE e Xfce. |
| Ubuntu | Desktop e desenvolvimento | Edição padrão com GNOME, ecossistema amplo e documentação extensa. |
| Kubuntu | Desktop KDE | Variante oficial do Ubuntu com KDE Plasma. |
| Xubuntu | Desktop leve | Variante oficial do Ubuntu com Xfce. |
| Arch Linux | Usuários avançados | Instalação e manutenção mais manuais; rolling release. |
| Bazzite | Desktop/gaming Linux | Sistema baseado em Fedora Atomic, com fluxo de atualização e rollback próprio. |

## Contexto deste computador

- CPU AMD Ryzen 9 5900X.
- GPU NVIDIA GeForce RTX 4070 Gigabyte.
- 16 GB de RAM DDR4.
- Inicialização UEFI, TPM 2.0 reportado e Secure Boot habilitado na coleta.
- Sistema instalado registrado no inventário: Windows 10 Pro. O plano de migração é avaliar Windows 11 ou uma das opções Linux listadas neste guia.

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

- [Manual de Formatação](../manuais/manual-formatacao.md)
- [FONTES.md](../../FONTES.md) — downloads e guias oficiais.
