# Dual boot

**Status:** seis procedimentos documentados. Ainda é necessário conferir o layout real dos discos, o estado do BitLocker e os requisitos do computador antes de executar qualquer alteração de partição.

## Situação registrada deste computador

- Sistema operacional registrado no inventário: Windows 10 Pro, 64 bits, build 19045. Os seis procedimentos têm como alvo **Windows 11**; confirme a migração para Windows 11 antes de utilizá-los.
- Inicialização reportada: UEFI.
- Secure Boot: habilitado na coleta.
- TPM 2.0: reportado pela plataforma.
- SSD NVMe: WD Green SN350 de 1 TB.
- HDD SATA: WDC WD10EADS de 1 TB.
- O HDD WDC registrava 27.745 horas de funcionamento na última coleta anotada. Atualize o SMART antes de confiar nele para armazenamento importante e mantenha uma segunda cópia do backup em outro dispositivo/local.
- Estado atual do BitLocker, tabela de partições (GPT/MBR), espaço livre e distribuição atual das partições ainda precisam ser confirmados.

Não conclua que o disco esteja pronto para redimensionamento apenas porque UEFI, TPM e Secure Boot aparecem habilitados. Confirme criptografia, GPT, espaço disponível, saúde dos discos e backup.

## Combinações documentadas

- [Windows 11 + Linux Mint](windows-linux-mint.md)
- [Windows 11 + Ubuntu](windows-ubuntu.md)
- [Windows 11 + Kubuntu](windows-kubuntu.md)
- [Windows 11 + Xubuntu](windows-xubuntu.md)
- [Windows 11 + Arch Linux](windows-arch.md)
- [Windows 11 + Bazzite](windows-bazzite.md)

Os procedimentos consideram Windows instalado primeiro e Linux depois. Para compartilhar um SSD, libere espaço pelo Gerenciamento de Disco do Windows e deixe-o **Não alocado** até a instalação. Não utilize opções de apagar o disco inteiro nos instaladores Linux.

## Regras obrigatórias

- Concluir e validar a Etapa 1 do [Manual de Formatação](../manuais/manual-formatacao.md).
- Confirmar Windows 11, UEFI e GPT antes de redimensionar.
- Verificar BitLocker/Criptografia de Dispositivo e guardar a chave de recuperação em local privado.
- Desativar a Inicialização Rápida do Windows.
- Identificar discos por modelo e capacidade, nunca apenas pela posição da lista.
- Reutilizar a partição EFI existente sem formatá-la quando o guia indicar.
- Nunca apagar partições NTFS, MSR ou Recovery do Windows.
- Priorizar um segundo SSD dedicado quando possível. Não presumir que o HDD de backup seja adequado como unidade de sistema.
- Dimensionar as partições conforme a capacidade, o espaço livre e o uso previsto.
- Manter disponíveis as entradas Windows Boot Manager e Linux no menu UEFI.
- Testar os dois sistemas antes de reativar a criptografia ou considerar o processo concluído.

## Diferenças importantes entre as distribuições

- **Linux Mint, Ubuntu, Kubuntu e Xubuntu:** reutilizam a EFI do Windows sem formatação quando os dois sistemas compartilham o mesmo SSD; a partição raiz Linux é criada no espaço não alocado.
- **Arch Linux:** exige desativar o Secure Boot para a mídia oficial e configurar o GRUB para preservar a EFI existente.
- **Bazzite:** possui fluxo próprio para dual boot com Windows. No mesmo SSD, segue o particionamento automático da ISO atual e requer o comando de regeneração do GRUB. Em discos separados, prefira o menu UEFI da placa-mãe.

Não extrapole instruções de uma distribuição para outra. O fluxo de GRUB, Secure Boot e particionamento do Bazzite não é intercambiável com Mint, Ubuntu ou Arch.

## Conferência antes da instalação

- [ ] Windows 11 instalado e inicializando normalmente.
- [ ] Backup verificado e segunda cópia dos arquivos importantes.
- [ ] Chave de recuperação do BitLocker guardada em local privado.
- [ ] Estado do BitLocker conferido e preparado conforme o guia da distribuição.
- [ ] Inicialização Rápida desativada.
- [ ] UEFI confirmado em msinfo32.
- [ ] GPT confirmado no disco correto.
- [ ] Modelo, capacidade e estado SMART dos discos conferidos.
- [ ] Espaço não alocado reservado, se os sistemas compartilharem SSD.
- [ ] Secure Boot preparado conforme a distribuição.
- [ ] Estratégia de recuperação do Windows Boot Manager e do bootloader Linux conhecida.

**Importante:** os guias estão documentados, mas não foram executados nem validados fisicamente neste computador. O dimensionamento final depende da conferência real do SSD e da decisão entre disco compartilhado ou separado.
