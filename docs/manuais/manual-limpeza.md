# Manual de Limpeza — desmontagem e montagem

**Objetivo:** registrar a ordem de remoção e reinstalação das peças e mostrar onde cada cabo/conector deve ser ligado.

**Escopo:** este manual é um roteiro de desmontagem e remontagem. Não substitui os manuais dos fabricantes nem descreve técnicas detalhadas de limpeza.

**Status:** mapa específico de conexões ainda pendente de validação física.

## Antes de desmontar

- Desligar o sistema operacional.
- Desligar a chave da fonte, se houver.
- Retirar o cabo de energia da tomada.
- Desconectar periféricos externos.
- Pressionar o botão de ligar por alguns segundos depois de retirar a energia.
- Fotografar o interior e as conexões antes de remover qualquer cabo.
- Etiquetar cabos que possam ser confundidos.
- Consultar os manuais da revisão exata da placa-mãe, GPU, gabinete, cooler e fonte.

**Não abrir a fonte de alimentação.** Não forçar conectores nem puxar fios; segurar o corpo do conector e liberar a trava quando houver.

## Etapa 1 — Desmontagem

A ordem abaixo é uma sequência de referência. Remova somente as peças necessárias para a limpeza planejada.

1. **Cabos externos:** desconectar energia, monitor, USB, rede, áudio e demais periféricos.
2. **Placa de vídeo:** fotografar a conexão de alimentação; liberar a trava do conector sem puxar pelos fios; retirar os parafusos de fixação; liberar a trava do slot PCIe e remover a GPU apoiando a placa.
3. **Armazenamento SATA:** se o HDD for removido, desconectar o cabo SATA de dados na unidade e na placa-mãe e o cabo SATA de alimentação da fonte. O SSD WD Green SN350 é M.2 NVMe e não usa cabos SATA.
4. **Ventoinhas do gabinete:** identificar cada cabo e de onde vem. Desconectar do header SYS_FAN correspondente ou do hub/controlador utilizado. Não puxar pelo fio.
5. **Ventoinha do cooler:** desconectar o cabo da ventoinha do header CPU_FAN. Não remover o bloco/dissipador do processador apenas para uma limpeza simples.
6. **Memória RAM:** se precisar removê-la, liberar as travas do slot e retirar o módulo pelas bordas. Anotar em quais slots cada módulo estava instalado.
7. **Cabos da placa-mãe:** somente se for necessário remover a placa-mãe, fotografar e desconectar ATX 24 pinos, EPS/CPU, painel frontal, USB frontal, áudio frontal e demais cabos conectados.
8. **Placa-mãe e cooler:** remover apenas se necessário e seguindo os manuais exatos. Se o cooler for removido do processador, a reinstalação exige limpeza das superfícies e aplicação de pasta térmica nova, seguindo as instruções do fabricante.

## Etapa 2 — Referência de cabos e conectores

A tabela identifica o tipo e o destino lógico do cabo. A posição física dos headers e o pinout precisam ser conferidos no manual da revisão da placa-mãe instalada.

| Cabo/conector | Origem | Destino |
|---|---|---|
| ATX 24 pinos | Fonte de alimentação | Conector ATX principal da placa-mãe |
| EPS/CPU 4+4 ou 8 pinos | Fonte de alimentação | Conector de alimentação CPU/ATX12V da placa-mãe |
| Alimentação da GPU | Cabo específico da fonte | Conector de alimentação presente na revisão exata da RTX 4070 |
| SATA Power | Fonte de alimentação | Conector de energia do HDD |
| SATA Data | HDD | Uma porta SATA da placa-mãe |
| M.2 NVMe | SSD WD Green SN350 | Slot M.2 da placa-mãe; não utiliza cabo de energia ou dados |
| CPU_FAN | Cabo da ventoinha do cooler | Header CPU_FAN da placa-mãe |
| SYS_FAN | Cabo de cada ventoinha do gabinete | Header SYS_FAN ou hub/controlador correspondente |
| F_PANEL | Cabos Power SW, Reset SW, Power LED e HDD LED do gabinete | Header F_PANEL; respeitar o pinout do manual |
| USB frontal | Cabo do gabinete | Header USB correspondente na placa-mãe |
| HD_AUDIO | Cabo de áudio frontal do gabinete | Header F_AUDIO/HD_AUDIO da placa-mãe |

**Atenção:** cabos EPS/CPU e PCIe/GPU não são intercambiáveis. Não conectar por semelhança física. Não presumir o conector de alimentação da RTX 4070: a revisão física da placa ainda precisa ser confirmada. Também não presumir o modelo, a quantidade ou a orientação das ventoinhas nem a existência de hub.

## Etapa 3 — Montagem

A montagem segue a sequência inversa de remoção, observando as dependências dos componentes:

1. **Placa-mãe:** se removida, reinstalar nos espaçadores corretos do gabinete e seguir o manual da placa-mãe/gabinete.
2. **CPU e cooler:** reinstalar o cooler conforme o manual exato. Se o cooler foi removido, aplicar pasta térmica nova e ligar a ventoinha ao CPU_FAN.
3. **RAM:** instalar os módulos nos slots recomendados pelo manual da placa-mãe para a configuração utilizada. Não presumir os slots sem consultar o manual.
4. **SSD M.2:** instalar o SN350 no slot M.2 correto, fixando-o conforme o manual. Não há cabos SATA ou de alimentação para esse SSD.
5. **HDD:** fixar a unidade e conectar SATA Data ao HDD e à placa-mãe; conectar SATA Power vindo da fonte.
6. **Alimentação da placa-mãe:** conectar ATX 24 pinos e EPS/CPU ao header correspondente. Confirmar as etiquetas dos cabos antes de conectar.
7. **Ventoinhas:** conectar a ventoinha do cooler ao CPU_FAN e as ventoinhas do gabinete aos SYS_FAN ou ao hub original, conforme o registro/fotografias.
8. **Painel frontal e headers:** reconectar F_PANEL, USB frontal e HD_AUDIO conforme o pinout do manual da revisão exata da placa-mãe.
9. **GPU:** inserir a placa no slot PCIe principal, travar o slot, fixar ao gabinete e conectar somente o cabo de alimentação correspondente à revisão exata da GPU e à fonte instalada.
10. **Inspeção final:** conferir travas, parafusos, cabos, ventoinhas e ausência de ferramentas ou objetos soltos antes de fechar o gabinete.
11. **Cabos externos:** reconectar monitor, teclado, mouse, rede e energia.

## Dados que faltam para validar o mapa deste computador

- Revisão física da placa-mãe Gigabyte B550M DS3H AC R2.
- Revisão física da Gigabyte RTX 4070 WINDFORCE OC 12G.
- Marca e modelo da fonte de alimentação.
- Modelo exato do cooler instalado.
- Quantidade, modelo, posição e ligação das ventoinhas.
- Confirmação de uso de hub/controlador de ventoinhas ou iluminação.

Até confirmar esses itens, esta tabela é apenas uma referência de tipos de conexão, não um mapa de pinos pronto para execução.

## Referências do repositório

- [Inventário do computador](../../hardware/inventario.md)
- [Ferramentas e segurança](../../hardware/ferramentas-e-seguranca.md)
- [Limpeza preventiva](../../hardware/limpeza.md)
- [Teste após montagem](../../hardware/teste-pos-montagem.md)

## Documentação oficial dos componentes identificados

- [AMD Ryzen 9 5900X — especificações](https://www.amd.com/pt/products/processors/desktops/ryzen/5000-series/amd-ryzen-9-5900x.html)
- [Gigabyte B550M DS3H AC R2 — suporte Rev. 1.0](https://www.gigabyte.com/br/Motherboard/B550M-DS3H-AC-R2-rev-10/support)
- [Gigabyte B550M DS3H AC R2 — suporte Rev. 1.2](https://www.gigabyte.com/br/Motherboard/B550M-DS3H-AC-R2-rev-12/support)
- [Gigabyte RTX 4070 WINDFORCE OC 12G — Rev. 1.0](https://www.gigabyte.com/br/Graphics-Card/GV-N4070WF3OC-12GD-rev-10/sp)
- [Gigabyte RTX 4070 WINDFORCE OC 12G — Rev. 1.1](https://www.gigabyte.com/Graphics-Card/GV-N4070WF3OC-12GD-rev-11/sp)

**Atenção:** as revisões físicas da placa-mãe e da GPU ainda precisam ser identificadas. Consulte a página correspondente à revisão impressa no componente. Não escolha BIOS, conector, cabo ou procedimento apenas pelo nome comercial.
