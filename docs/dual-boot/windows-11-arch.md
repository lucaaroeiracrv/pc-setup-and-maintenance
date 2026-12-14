# Dual boot — Windows 11 + Arch Linux

**Status:** PLANEJADO — este arquivo é um esqueleto de documentação, não um procedimento executável de particionamento.

## Guias relacionados

- [Instalação do Windows 11](../sistemas-operacionais/windows-11.md)
- [Instalação do Arch Linux](../sistemas-operacionais/arch-linux.md)
- [Planejamento geral de dual boot](README.md)
- [Manual de Formatação](../manuais/manual-formatacao.md)

## Antes de desenvolver o procedimento

- Confirmar o modelo e a capacidade de cada disco.
- Confirmar UEFI e tabela GPT.
- Verificar BitLocker/Criptografia de dispositivo e guardar a chave em local privado.
- Registrar o layout de partições atual sem alterá-lo.
- Definir qual sistema será instalado primeiro e em qual disco/partição.
- Definir a estratégia de partição EFI e recuperação.
- Documentar instalação e recuperação do bootloader escolhido.
- Testar o cenário de Secure Boot e o driver NVIDIA adequado à RTX 4070.
- Fazer backup validado e segunda cópia dos dados importantes.

## Procedimento

A sequência de instalação, particionamento, bootloader e recuperação ainda será escrita e validada para o computador real. Não executar operações de exclusão, formatação ou redimensionamento com base apenas neste esqueleto.

## Fontes

- [Arch Linux — Installation Guide](https://wiki.archlinux.org/title/Installation_guide)
- [ArchWiki — Dual boot](https://wiki.archlinux.org/title/Dual_boot)
