# Dual boot — Windows 11 + Ubuntu

**Status:** PLANEJADO — este arquivo é um esqueleto de documentação, não um procedimento executável de particionamento.

## Guias relacionados

- [Instalação do Windows 11](../sistemas-operacionais/windows-11.md)
- [Instalação do Ubuntu](../sistemas-operacionais/ubuntu.md)
- [Planejamento geral de dual boot](README.md)
- [Manual de Formatação](../manuais/manual-formatacao.md)

## Antes de desenvolver o procedimento

- Confirmar o modelo e a capacidade de cada disco.
- Confirmar UEFI e tabela GPT.
- Verificar BitLocker/Criptografia de dispositivo e guardar a chave em local privado.
- Registrar o layout de partições atual sem alterá-lo.
- Definir qual sistema será instalado primeiro e em qual disco/partição.
- Definir a estratégia de partição EFI e recuperação.
- Documentar como recuperar Windows Boot Manager e o bootloader do Ubuntu.
- Testar o cenário de Secure Boot e o driver NVIDIA adequado à RTX 4070.
- Fazer backup validado e segunda cópia dos dados importantes.

## Procedimento

A sequência de instalação, particionamento, bootloader e recuperação ainda será escrita e validada para o computador real. Não executar operações de exclusão, formatação ou redimensionamento com base apenas neste esqueleto.

## Fontes

- [Documentação de instalação do Ubuntu Desktop](https://ubuntu.com/desktop/docs/)
- [Ubuntu — instalar em dual boot](https://ubuntu.com/os/docs/latest/how-to/installation/dual-boot/)
- [Ubuntu — BitLocker durante a instalação](https://ubuntu.com/desktop/docs/en/latest/how-to/installation/bitlocker-during-installation/)
