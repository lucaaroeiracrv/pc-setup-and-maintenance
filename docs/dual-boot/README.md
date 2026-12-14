# Dual boot

**Status:** planejamento — os guias individuais ainda precisam ser completados e validados para o hardware e os discos reais.

## Situação atual deste computador

- Sistema instalado registrado: Windows 10 Pro, 64 bits, build 19045.
- Inicialização reportada: UEFI.
- Secure Boot: habilitado na coleta.
- TPM 2.0: reportado pela plataforma.
- Armazenamento identificado: SSD NVMe WD Green SN350 de 1 TB e HDD WDC WD10EADS de 1 TB.
- Estado do BitLocker, tabela de partições (GPT/MBR), espaço livre e distribuição atual das partições: ainda não confirmados.

Não concluir que o disco esteja pronto para redimensionamento apenas porque UEFI, TPM e Secure Boot estão habilitados. Conferir BitLocker, GPT, partições, espaço disponível e backup antes de qualquer mudança.

## Combinações planejadas

- [Windows 11 + Linux Mint](windows-11-linux-mint.md) — PLANEJADO.
- [Windows 11 + Ubuntu](windows-11-ubuntu.md) — PLANEJADO.
- [Windows 11 + Arch Linux](windows-11-arch.md) — PLANEJADO.
- [Windows 11 + Bazzite](windows-11-bazzite.md) — PLANEJADO.

Os arquivos individuais definem pré-requisitos e pontos que precisam ser pesquisados. Nenhum deles deve ser usado como tutorial de particionamento até que o procedimento esteja completo e validado.

## Regras obrigatórias

- Fazer backup verificado antes de alterar partições.
- Confirmar se o BitLocker/Criptografia do dispositivo está ativo e guardar a chave de recuperação em local privado.
- Confirmar UEFI/GPT e Secure Boot.
- Identificar os discos por modelo e capacidade, nunca apenas pela letra da unidade.
- Não usar o HDD como única cópia de backup. O WDC WD10EADS já registrava 27.745 horas de funcionamento na coleta; atualizar SMART e manter uma cópia adicional em outro dispositivo/local.
- Não definir tamanhos de partições sem conhecer capacidade, espaço livre e uso previsto.
- Priorizar discos separados quando possível, mas validar a estratégia com o inventário real.
- Registrar como recuperar o Windows Boot Manager e o bootloader Linux.

## Atenção especial ao Bazzite

Seguir o guia oficial específico do Bazzite. Não presumir que o fluxo de GRUB/dual boot do Mint ou Ubuntu seja intercambiável com o Bazzite. A documentação oficial do Bazzite deve ser conferida para o cenário exato.

## Próximas verificações obrigatórias

- [ ] Confirmar BitLocker/Criptografia do dispositivo e estado de proteção.
- [ ] Confirmar que o disco do Windows usa GPT.
- [ ] Registrar layout atual das partições e espaço livre sem alterá-los.
- [ ] Confirmar qual sistema operacional será mantido e qual será instalado.
- [ ] Definir em qual disco ficará cada sistema e onde ficará o backup.
- [ ] Testar a recuperação do backup antes de particionar.
- [ ] Documentar e testar a recuperação dos dois sistemas e do gerenciador de boot.

Fontes: [Linux Mint multi-boot](https://linuxmint-installation-guide.readthedocs.io/en/latest/multiboot.html), [Ubuntu dual boot](https://ubuntu.com/os/docs/latest/how-to/installation/dual-boot/), [Arch Wiki](https://wiki.archlinux.org/title/Dual_boot), [Bazzite dual boot](https://docs.bazzite.gg/General/Installation_Guide/dual_boot_setup_guide/).
