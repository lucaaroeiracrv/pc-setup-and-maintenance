# Windows 11 — instalação limpa

**Cenário documentado:** instalação do Windows 11 25H2 usando um pendrive bootável já preparado. O procedimento específico deste computador tem como alvo o SSD WD Green SN350 de 1 TB e preserva o HDD WDC de 1 TB.

**Status:** procedimento documentado; confirmar mídia, backup e estado real do computador antes de executar.

## Compatibilidade preliminar deste computador

As informações já coletadas indicam:

- Processador AMD Ryzen 9 5900X.
- TPM 2.0 reportado.
- Inicialização UEFI habilitada.
- Secure Boot habilitado na coleta.

Esses itens indicam compatibilidade preliminar, mas não substituem a verificação completa dos requisitos, firmware, drivers e ativação.

## Sobre a mídia 25H2 já preparada

Este guia parte do princípio de que o pendrive bootável do Windows 11 25H2 já está pronto. Não inclui a criação da mídia.

Se a imagem usada for modificada ou obtida de fonte não oficial, a procedência e as alterações precisam ser avaliadas por quem a preparou. Imagens modificadas podem remover componentes, alterar segurança, atualizações, ativação ou comportamento do instalador. Este repositório não valida nem garante a integridade de ISOs de terceiros.

Use uma licença válida para a edição instalada. Não presuma que a ativação ocorrerá automaticamente só porque a instalação terminou.

## Discos envolvidos

| Disco | Modelo | Destino |
|---|---|---|
| SSD NVMe de 1 TB | WD Green SN350 | Será apagado por completo neste cenário de instalação limpa. |
| HDD SATA de 1 TB | WDC WD10EADS-00L5B1 | Deve permanecer intacto e desconectado durante a instalação. |

Este procedimento só se aplica quando o objetivo é instalar o Windows 11 no SSD e apagar todas as partições desse SSD. Para dual boot, use o guia específico da combinação escolhida; não aplique o procedimento de apagar todas as partições.

## Antes de iniciar

- Concluir e validar o backup descrito em [Preparação do backup](../backup-e-recuperacao/preparacao.md).
- Confirmar que os arquivos importantes também existem em uma segunda cópia.
- Conferir a chave de recuperação do BitLocker, caso esteja ativo.
- Confirmar a edição/licença que será instalada.
- Desligar o PC completamente e desconectar o cabo de energia.
- Desconectar temporariamente o HDD WDC de 1 TB da placa-mãe ou da alimentação.
- Manter conectado o SSD NVMe e o pendrive bootável 25H2.

Desconectar o HDD reduz o risco de selecionar o disco errado e evita que o instalador utilize o HDD para arquivos de inicialização.

## Iniciar pelo pendrive

1. Conecte o pendrive bootável.
2. Ligue o computador e abra o menu de boot da placa-mãe Gigabyte; normalmente é a tecla F12.
3. Selecione a entrada do pendrive identificada como UEFI.
4. Aguarde a inicialização do instalador.
5. Selecione idioma, formato regional e teclado, conforme as telas apresentadas pela mídia.

As telas podem variar conforme a mídia 25H2 utilizada.

## Instalação personalizada e exclusão das partições do SSD

**Atenção: excluir partições apaga os dados nelas.**

1. Selecione a opção de instalação personalizada/avançada, se apresentada.
2. Na lista de discos e partições, identifique o SSD WD Green SN350 de 1 TB.
3. Como o HDD estará desconectado, o SSD deverá ser o único disco interno disponível. O pendrive também pode aparecer na lista; não o selecione como destino.
4. Confirme cuidadosamente o modelo e a capacidade antes de excluir qualquer coisa.
5. Exclua todas as partições pertencentes ao SSD de destino, uma de cada vez.
6. Continue até restar somente o espaço não alocado do SSD, com capacidade aproximada de 931 GiB.
7. Selecione o espaço não alocado do SSD e avance.
8. Deixe o instalador criar automaticamente as partições EFI, MSR, Windows e Recuperação.

Não crie partições manualmente sem uma necessidade específica. Não use comandos diskpart/clean neste procedimento. Não exclua partições do pendrive. Se houver qualquer dúvida sobre qual linha corresponde ao SSD, pare e cancele antes de confirmar.

## Durante a instalação e primeiro reinício

1. Aguarde a cópia dos arquivos e as etapas do instalador.
2. O computador reiniciará.
3. No primeiro reinício, não inicie novamente a instalação pelo pendrive. Se necessário, remova o pendrive quando o computador reiniciar ou escolha Windows Boot Manager/SSD no menu de boot.
4. Termine a configuração inicial do Windows.
5. Confirme que o Windows iniciou pelo SSD.

## Reconectar o HDD preservado

1. Depois de confirmar que o Windows iniciou normalmente, desligue o PC.
2. Desconecte a energia.
3. Reconecte o HDD WDC.
4. Ligue o computador.
5. No Windows, confirme que o HDD e seus arquivos aparecem.
6. A letra da unidade pode ter mudado; localize Backup_Formatacao pelo conteúdo e confirme o modelo/capacidade do disco.

Se o Windows pedir para inicializar, formatar ou reparar o HDD, cancele. Não confirme operações destrutivas nem grave dados no disco antes de entender o motivo.

## Pós-instalação essencial

1. Conecte-se à internet.
2. Execute o Windows Update e reinicie quando necessário.
3. Instale os drivers de chipset AMD e os drivers de GPU NVIDIA a partir das páginas oficiais.
4. Se faltar conexão de rede, use o driver correspondente ao modelo/revisão exatos da placa-mãe; não escolha uma revisão por aproximação.
5. Confira o Gerenciador de Dispositivos.
6. Confira ativação e edição do Windows.
7. Confira resolução e taxa de atualização do monitor LG UltraGear 27GS60F-B; o monitor suporta até 180 Hz, mas a taxa precisa ser selecionada nas configurações avançadas de vídeo.
8. Quando o Windows estiver atualizado e estável, prossiga para a Etapa 4 do [Manual de Formatação](../manuais/manual-formatacao.md), que orienta a instalação dos programas.

## Referências

- [Preparação do backup](../backup-e-recuperacao/preparacao.md)
- [Escolha do sistema operacional](00-escolhendo-o-sistema.md)
- [Manual de Formatação](../manuais/manual-formatacao.md)
- [Baixar o Windows 11](https://www.microsoft.com/pt-br/software-download/windows11)
- [Maneiras de instalar o Windows 11](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/ways-to-install-windows-11)
