# Linux Mint — instalação

**Status:** guia inicial; selecionar a versão suportada e conferir as instruções oficiais no dia da instalação.

## Escolha da edição

O Linux Mint oferece Cinnamon, MATE e Xfce. Cinnamon é a edição padrão recomendada para começar; MATE e Xfce são alternativas com interfaces e consumo de recursos diferentes. Conferir as versões atualmente suportadas na página oficial, sem fixar neste documento um número de versão ou nome de ISO.

## Preparação

- Fazer backup dos dados e confirmar que ele pode ser restaurado.
- Baixar a ISO somente pelo site oficial do Linux Mint.
- Verificar a integridade e autenticidade da ISO conforme o guia oficial.
- Criar o pendrive inicializável com uma ferramenta confiável.
- Inicializar em modo UEFI quando esse for o modo usado pelo Windows.

## Teste em sessão Live

Antes de instalar, iniciar pelo pendrive e testar a sessão Live. Verificar rede, áudio, USB, vídeo, resolução e comportamento geral. A sessão Live é temporária e não substitui a instalação.

Se houver problema gráfico, consultar as opções de compatibilidade e inicialização documentadas pelo Linux Mint. Não aplicar parâmetros de boot permanentemente sem registrar o motivo e a forma de reversão.

## Instalação

1. Abrir o instalador na sessão Live.
2. Selecionar idioma, teclado, rede e opções necessárias.
3. Revisar cuidadosamente a tela de tipo de instalação.
4. Não escolher **apagar disco e instalar** neste computador sem confirmar que o disco inteiro pode ser apagado.
5. Não definir partições ou pontos de montagem por tentativa. O particionamento será documentado em guia próprio depois que os discos forem identificados.
6. Se o instalador oferecer instalação ao lado de outro sistema, não prosseguir antes de conferir o plano de dual boot e o espaço disponível.

## Pós-instalação

- Aplicar atualizações pelo Gerenciador de Atualizações.
- Abrir o Gerenciador de Drivers e avaliar os drivers recomendados para a GPU NVIDIA.
- Conferir áudio, rede, vídeo, monitor e periféricos.
- Criar um snapshot do sistema usando a ferramenta recomendada pelo projeto, depois de entender seu destino e consumo de espaço.
- Registrar a versão instalada e eventuais ajustes.

## Fontes oficiais

- [Download do Linux Mint](https://linuxmint.com/download.php)
- [Guia de instalação do Linux Mint](https://linuxmint-installation-guide.readthedocs.io/en/latest/)
- [Escolher a edição](https://linuxmint-installation-guide.readthedocs.io/en/latest/choose.html)
- [Verificar a ISO](https://linuxmint-installation-guide.readthedocs.io/en/latest/verify.html)
