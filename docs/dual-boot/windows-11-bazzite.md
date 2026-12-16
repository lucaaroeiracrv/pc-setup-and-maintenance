# Dual boot — Windows 11 + Bazzite

**Status:** PLANEJADO — este arquivo é um esqueleto de documentação, não um procedimento executável de particionamento.

> [!WARNING]
> Não utilize este documento como instrução para instalar, particionar ou redimensionar discos. O procedimento ainda precisa ser escrito e validado para o computador real.

## Guias relacionados

- [Instalação do Windows 10 e Windows 11](../sistemas-operacionais/windows.md)
- [Instalação do Bazzite](../sistemas-operacionais/bazzite.md)
- [Planejamento geral de dual boot](README.md)
- [Manual de Formatação](../manuais/manual-formatacao.md)

## Antes de desenvolver o procedimento

- Confirmar o modelo e a capacidade de cada disco.
- Confirmar UEFI e tabela GPT.
- Verificar BitLocker/Criptografia de dispositivo e guardar a chave em local privado.
- Registrar o layout de partições atual sem alterá-lo.
- Definir se os sistemas ficarão em discos separados ou compartilhados, conforme o cenário oficialmente suportado.
- Definir a estratégia de partição EFI e recuperação.
- Seguir as instruções próprias do Bazzite para NVIDIA, Secure Boot, atualizações e recuperação.
- Fazer backup validado e segunda cópia dos dados importantes.

## Procedimento

A sequência de instalação, particionamento, bootloader e recuperação ainda será escrita e validada para o computador real. Não executar operações de exclusão, formatação ou redimensionamento com base apenas neste esqueleto.

Não extrapolar instruções de dual boot do Bazzite com Windows para coexistência com outras distribuições Linux.

## Fontes

- [Bazzite — Guia de instalação](https://docs.bazzite.gg/General/Installation_Guide/install-guide/)
- [Bazzite — instalação em desktop/laptop](https://docs.bazzite.gg/General/Installation_Guide/Installing_Bazzite_for_Desktop_or_Laptop_Hardware/)
- [Bazzite — dual boot](https://docs.bazzite.gg/General/Installation_Guide/dual_boot_setup_guide/)
- [Bazzite — Secure Boot](https://docs.bazzite.gg/General/Installation_Guide/secure_boot/)
