# Arch Linux — instalação

**Status:** guia inicial; instalação avançada. Consultar a ArchWiki atual durante todo o procedimento.

## Características

Arch Linux é uma distribuição rolling release. A instalação e manutenção exigem mais interação manual do que as opções com instalador gráfico orientado. Este guia registra os pontos de preparação, mas não substitui a Installation Guide oficial.

## Preparação

- Fazer backup verificado dos dados.
- Confirmar que o computador usa arquitetura x86_64 compatível.
- Baixar a ISO apenas da página oficial do Arch Linux.
- Verificar a assinatura PGP da ISO, seguindo a documentação oficial.
- Preparar pendrive inicializável e conexão de rede.
- Confirmar se o sistema inicializa em UEFI e documentar o estado atual do Secure Boot.
- Definir previamente o destino da instalação e o plano de partições. Não improvisar comandos de particionamento.

## Processo de instalação — visão geral

A Installation Guide oficial deve ser seguida na ordem indicada. Em alto nível, o processo inclui:

1. Inicializar o ambiente live.
2. Confirmar o modo de boot, teclado, rede, relógio e conectividade.
3. Identificar os discos e partições com atenção redobrada.
4. Criar o sistema de arquivos somente no disco e nas partições previamente planejados.
5. Montar os sistemas de arquivos e instalar o sistema base.
6. Configurar fuso horário, localização, rede, usuários e segurança.
7. Instalar e configurar o bootloader apropriado para o cenário UEFI escolhido.
8. Reiniciar, validar a inicialização e atualizar o sistema.

Os comandos concretos serão adicionados em uma revisão posterior, depois de definir o layout de disco e o cenário de boot deste computador. Não copiar comandos destrutivos de tutoriais sem revisar cada dispositivo e argumento.

## Pós-instalação

- Consultar a documentação oficial para instalação de drivers NVIDIA compatíveis com a versão do kernel e os pacotes disponíveis.
- Configurar atualizações regulares e entender a relação entre atualização completa e pacotes instalados.
- Registrar os serviços habilitados, bootloader, kernel e configurações relevantes.
- Manter mídia de recuperação e procedimento de restauração documentados.

## Fontes oficiais

- [Downloads do Arch Linux](https://archlinux.org/download/)
- [ArchWiki — Installation guide](https://wiki.archlinux.org/title/Installation_guide)
- [ArchWiki — NVIDIA](https://wiki.archlinux.org/title/NVIDIA)
