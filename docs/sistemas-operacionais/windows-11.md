# Windows 11 — instalação limpa

**Status:** guia inicial; revisar as páginas oficiais antes de cada instalação.

## Compatibilidade preliminar deste computador

As informações já coletadas indicam:

- Processador AMD Ryzen 9 5900X: consta na lista de processadores AMD compatíveis com Windows 11 publicada pela Microsoft.
- TPM 2.0: reportado pela plataforma.
- Inicialização UEFI: habilitada.
- Secure Boot: habilitado na coleta.

Esses itens indicam compatibilidade preliminar dos requisitos de CPU e firmware, mas não substituem a verificação completa pelo PC Health Check ou pela ferramenta oficial equivalente. Confirmar armazenamento, estado do sistema, drivers, criptografia e demais requisitos antes da instalação.

## Objetivo

Registrar o procedimento de instalação limpa do Windows 11 no SSD destinado ao sistema operacional. Este guia não define o particionamento final do computador: isso depende da identificação dos discos e da estratégia de dual boot.

## Antes de começar

- Conferir se o computador atende aos requisitos oficiais do Windows 11, incluindo processador compatível, TPM 2.0, UEFI e Secure Boot.
- Confirmar a edição/licença e registrar o estado da ativação atual.
- Fazer backup dos arquivos pessoais, saves e configurações conforme a documentação de backup e recuperação.
- Salvar a chave de recuperação do BitLocker, caso a criptografia esteja ativa.
- Identificar SSD e HD por modelo e capacidade. Não confiar apenas nas letras de unidade.
- Preparar um pendrive vazio de pelo menos 8 GB; a criação da mídia apaga seu conteúdo.
- Baixar a mídia somente pela página oficial da Microsoft.

## Criar a mídia de instalação

1. Abrir a página oficial de download do Windows 11.
2. Escolher a ferramenta de criação de mídia ou a ISO, conforme a necessidade.
3. Criar o pendrive inicializável seguindo as instruções da Microsoft.
4. Guardar a mídia em local seguro e não alterar arquivos da instalação manualmente.

## Instalação

1. Conectar o pendrive e iniciar o computador pelo menu de boot UEFI.
2. Selecionar a mídia de instalação.
3. Conferir idioma, formato regional e teclado.
4. Seguir o instalador e selecionar a opção de instalação personalizada quando for realizar uma instalação limpa.
5. Identificar cuidadosamente o SSD de destino pelo modelo e capacidade.
6. Só excluir ou formatar partições depois de confirmar, sem dúvida, que pertencem ao disco de destino e que o backup foi verificado.
7. Se houver qualquer dúvida sobre qual disco está selecionado, cancelar a instalação e identificar os discos antes de continuar.

> **Atenção:** excluir partições destrói os dados nelas. Este guia não autoriza apagar o HD de arquivos nem define tamanhos de partição.

## Pós-instalação

- Conectar à rede e executar o Windows Update até não haver atualizações pendentes relevantes.
- Instalar drivers necessários a partir das páginas oficiais dos fabricantes, priorizando chipset e GPU.
- Conferir Gerenciador de Dispositivos, ativação, resolução e taxa de atualização do monitor.
- Restaurar arquivos e programas somente depois de confirmar que o sistema está estável.
- Registrar versões de Windows, drivers e alterações relevantes no inventário.

## Fontes oficiais

- [Baixar o Windows 11](https://www.microsoft.com/pt-br/software-download/windows11)
- [Maneiras de instalar o Windows 11](https://support.microsoft.com/pt-br/windows/deployment/install-upgrade/ways-to-install-windows-11)
- [Lista de processadores AMD compatíveis com Windows 11](https://learn.microsoft.com/pt-br/windows-hardware/design/minimum/supported/windows-11-supported-amd-processors)
