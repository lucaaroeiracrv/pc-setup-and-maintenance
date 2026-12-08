# Bazzite — instalação e manutenção

**Status:** EM PESQUISA — confirmar a imagem e os passos no dia da instalação.

## Objetivo

Documentar a instalação do Bazzite Desktop neste computador com NVIDIA GeForce RTX 4070.

## Antes de baixar

1. Acessar o [seletor oficial de imagens do Bazzite](https://bazzite.gg/).
2. Selecionar uma imagem para desktop/laptop, não a variante destinada a handheld/Steam Deck.
3. Selecionar NVIDIA como fabricante da GPU.
4. Escolher KDE Plasma ou GNOME após avaliar a preferência.
5. Confirmar que a imagem selecionada corresponde à geração da RTX 4070.
6. Ler a documentação de instalação atual antes de gravar a ISO.

Não fixar o nome da imagem neste documento sem verificar o seletor oficial no dia do download.

## Instalação — pontos de atenção

- Fazer backup verificado do disco de destino.
- Desconectar unidades que não serão usadas, quando possível.
- Usar mídia de instalação compatível com a versão atual.
- Identificar o disco pelo modelo e capacidade, não apenas pela letra/unidade.
- Ler com atenção as opções de particionamento.
- Consultar a documentação de Secure Boot e NVIDIA.

A documentação atual do Bazzite descreve suporte a dual boot com Windows e orienta procedimentos diferentes para disco separado e disco compartilhado. Não extrapolar essas orientações para dual boot com outras distribuições Linux: o próprio projeto alerta que a coexistência com outras distribuições Linux não é oficialmente suportada em todos os cenários.

## Modelo de atualização

Bazzite utiliza uma abordagem de sistema baseada em imagens/Atomic. Não aplicar automaticamente instruções de APT, pacman ou Fedora tradicional.

Estudar e documentar:

- Flatpak e Bazaar para aplicativos gráficos.
- `ujust` para tarefas suportadas pelo projeto.
- `rpm-ostree` e package layering somente quando justificados.
- Atualização, rollback e recuperação.

## Fontes

- [Bazzite](https://bazzite.gg/)
- [Guia de instalação](https://docs.bazzite.gg/General/Installation_Guide/install-guide/)
- [Instalação em desktop/laptop](https://docs.bazzite.gg/General/Installation_Guide/Installing_Bazzite_for_Desktop_or_Laptop_Hardware/)
- [Secure Boot](https://docs.bazzite.gg/General/Installation_Guide/secure_boot/)
- [Atualizações e rollback](https://docs.bazzite.gg/Installing_and_Managing_Software/Updates_Rollbacks_and_Rebasing/)
