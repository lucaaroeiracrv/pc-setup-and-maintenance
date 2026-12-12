# Preparação do backup antes de formatar

**Status:** PLANEJADO — nenhum disco deve ser formatado até concluir e validar o backup.

## Armazenamento identificado

O computador possui um SSD NVMe WD Green SN350 de 1 TB e um HDD WDC WD10EADS-00L5B1 de 1 TB.

Na coleta anterior, o HDD apresentava 27.745 horas de funcionamento. Embora os contadores SMART apresentados naquela leitura não indicassem setores realocados, pendentes ou incorrigíveis, essa leitura é pontual e não garante que o disco esteja livre de falhas.

**Regra:** não usar esse HDD como única cópia de arquivos importantes. Atualizar SMART antes de utilizá-lo para backup e manter uma cópia adicional em outro dispositivo ou local.

## Estrutura desejada no HD

~~~text
HD/
├── Documentos/
├── Imagens/
├── Videos/
├── Projetos/
└── Backup/
    ├── Instaladores/
    └── Saves/
        ├── Ludusavi/
        ├── Steam/
        ├── Wallpaper Engine/
        └── Outros/
~~~

A estrutura acima é apenas uma proposta de organização, não uma indicação de que o HDD atual seja confiável ou tenha espaço livre suficiente.

## Checklist

- [ ] Atualizar a leitura SMART do SSD e do HDD.
- [ ] Copiar documentos, imagens, vídeos e projetos.
- [ ] Conferir Área de Trabalho e Downloads.
- [ ] Exportar configurações importantes de aplicativos.
- [ ] Conferir Steam Cloud jogo a jogo.
- [ ] Fazer backup adicional de saves com Ludusavi.
- [ ] Preservar configurações importantes do Wallpaper Engine.
- [ ] Guardar chaves de recuperação do BitLocker, se aplicável, em local privado.
- [ ] Conferir os arquivos no destino após a cópia.
- [ ] Manter uma segunda cópia dos arquivos insubstituíveis em outro dispositivo/local.
- [ ] Testar a restauração de uma amostra dos arquivos.

**Não formatar nenhum disco até que o backup tenha sido verificado e uma restauração de teste tenha funcionado.** A letra atribuída ao HD pode mudar em outra instalação; identificar o disco pelo modelo e capacidade.
