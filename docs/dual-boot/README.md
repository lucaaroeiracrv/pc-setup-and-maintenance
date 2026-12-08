# Dual boot

**Status:** PLANEJADO

Guias previstos:

- Windows 11 + Linux Mint.
- Windows 11 + Ubuntu.
- Windows 11 + Arch Linux.
- Windows 11 + Bazzite.
- Windows 10 + Linux (legado).

## Regras obrigatórias

- Fazer backup verificado antes de alterar partições.
- Conferir BitLocker e guardar a chave de recuperação.
- Confirmar UEFI/GPT e Secure Boot.
- Identificar os discos por modelo e capacidade.
- Não usar o HD de backup como destino de instalação.
- Não definir tamanhos de partições sem conhecer capacidade e uso previsto.
- Priorizar discos separados quando possível.
- Registrar como recuperar o Windows Boot Manager e o bootloader Linux.

## Atenção especial ao Bazzite

Seguir o guia oficial específico do Bazzite. Não presumir que o fluxo de GRUB/dual boot do Mint ou Ubuntu seja intercambiável com o Bazzite.

Fontes: [Linux Mint multi-boot](https://linuxmint-installation-guide.readthedocs.io/en/latest/multiboot.html), [Ubuntu dual boot](https://ubuntu.com/os/docs/latest/how-to/installation/dual-boot/), [Arch Wiki](https://wiki.archlinux.org/title/Dual_boot), [Bazzite dual boot/instalação](https://docs.bazzite.gg/General/Installation_Guide/install-guide/).
