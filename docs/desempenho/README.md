# Desempenho e diagnóstico

> **Documento temporário de planejamento.** Este arquivo organiza o que será desenvolvido nesta área do projeto. Ainda não representa um procedimento de otimização validado nem um diagnóstico definitivo do computador.

**Objetivo:** diagnosticar problemas, estabelecer uma linha de base de desempenho e, somente depois, testar otimizações de forma controlada. O foco é obter estabilidade, temperaturas adequadas, frametimes consistentes, bons 1% lows e baixa latência, sem sacrificar a confiabilidade do computador.

A regra principal será: **medir antes, alterar uma variável por vez e medir novamente.** Não aplicar ajustes genéricos encontrados na internet apenas porque prometem mais FPS.

## 1. Escopo e princípios

A seção deverá cobrir:

- Diagnóstico de CPU, GPU, memória RAM, armazenamento, refrigeração e alimentação.
- Monitoramento de temperaturas, frequências, utilização, consumo e possíveis limitações.
- Testes de estabilidade e benchmarks repetíveis.
- Desempenho do Windows 11 e das distribuições Linux consideradas no projeto.
- Desempenho em jogos, com foco em FPS, 1% lows, frametime e latência do computador.
- Registro de resultados e comparação antes/depois das alterações.

### O que fica fora do escopo

- Configurações internas de CS2, VALORANT ou outros jogos. Os jogos poderão ser utilizados como cenários de benchmark, mas suas opções gráficas e de gameplay não serão o tema dos guias.
- Overclock, undervolt, alterações de tensão e ajustes agressivos de energia sem diagnóstico prévio.
- Desativação indiscriminada de serviços, processos ou recursos do sistema.
- Scripts de otimização genéricos que façam várias alterações sem explicar seus efeitos.
- Alterações de BIOS/UEFI sem registrar a configuração original, consultar a documentação do componente e ter um motivo técnico.

## 2. Hardware de referência

As informações abaixo vêm do último inventário registrado em [hardware/inventario.md](../../hardware/inventario.md). Elas devem ser reconfirmadas quando houver acesso físico ao computador.

| Componente | Informação registrada | Pendências |
|---|---|---|
| Processador | AMD Ryzen 9 5900X, 12 núcleos / 24 threads | Confirmar comportamento térmico e frequências efetivas em nova coleta. |
| Placa-mãe | Gigabyte B550M DS3H AC R2, chipset B550 | Revisão física da PCB ainda não confirmada. |
| Placa de vídeo | Gigabyte GeForce RTX 4070 WINDFORCE OC 12G, 12 GB GDDR6X | Revisão física ainda pendente. |
| Memória RAM | Kingston, 16 GB DDR4, 2 × 8 GB, dual-channel; módulos DDR4-3200 | Operando a 3200 MT/s após correção informada pelo proprietário em 26/12/2026. Frequência ainda não reconferida por nova leitura independente nesta atualização. |
| SSD | WD Green SN350 NVMe, 1 TB | Atualizar dados SMART, temperatura, firmware e espaço livre. |
| HDD | WDC WD10EADS, 1 TB | Atualizar SMART; possui muitas horas de uso registradas e não deve ser a única cópia de dados importantes. |
| Fonte | Modelo, potência e certificação não identificados | Identificar pela etiqueta externa. Nunca abrir a fonte. |
| Cooler da CPU | Cooler AMD com ventoinha, modelo exato pendente | Identificar marca/modelo, montagem e condição. |
| Ventoinhas do gabinete | Quantidade, modelos e orientação não confirmados | Registrar quantidade, tamanho, posição, sentido do fluxo de ar e conexões. |
| Monitor principal | LG UltraGear 27GS60F-B, Full HD, até 180 Hz | Confirmar conexão, taxa ativa e configuração principal. |
| Monitor secundário | Dell 2208WFP, 1680 × 1050, até 75 Hz | Confirmar posição e taxa ativa. |

### Sistemas operacionais no escopo

- **Windows 11:** sistema Windows pretendido para a próxima instalação. O último inventário ainda registra Windows 10 Pro 64 bits, build 19045; atualizar essa informação após a reinstalação.
- **Linux Mint, Ubuntu, Kubuntu e Xubuntu:** avaliar desempenho e compatibilidade usando a base Ubuntu e os drivers disponibilizados para cada edição.
- **Arch Linux:** avaliar kernel, pacotes e drivers conforme a documentação da distribuição.
- **Bazzite:** avaliar os mecanismos próprios da distribuição e sua configuração de jogos.

Não presumir que os resultados de uma distribuição Linux se aplicam automaticamente às outras. Registrar sempre a versão e o ambiente utilizado.

## 3. Pontos de atenção já identificados

Estes itens são hipóteses de investigação, não diagnósticos concluídos.

### 3.1. Memória RAM — frequência corrigida

A coleta antiga registrava 2400 MT/s, abaixo da especificação DDR4-3200 dos módulos. Em 26/12/2026, o proprietário informou que corrigiu a configuração e que a memória agora opera a **3200 MT/s**. O registro antigo de 2400 MT/s deve ser tratado como histórico, não como problema atual.

Não foi informado se a correção foi feita por XMP/DOCP ou ajuste manual. Também não foram fornecidos timings, tensão ou uma nova captura independente. Portanto:
- Não há mais uma pendência para elevar a frequência da RAM.
- Não presumir que XMP/DOCP esteja ativo.
- Se houver instabilidade ou erros de memória, registrar frequência, timings e tensão atuais e executar um teste de memória apropriado.
- Em uma futura coleta de referência, confirmar os 3200 MT/s com HWiNFO, CPU-Z ou ferramenta equivalente.

### 3.2. Temperatura da CPU em repouso

A amostra HWiNFO anterior teve somente quatro registros, com intervalo aproximado de dois segundos, durante navegação/baixa utilização. Foram registrados:

- Temperatura Tctl/Tdie: aproximadamente 74,6–80,8 °C.
- Utilização total: aproximadamente 2,7–6,5%.
- Potência do pacote: aproximadamente 53–69,2 W.

A amostra é curta e não permite concluir que exista defeito ou identificar a causa. Repetir a medição após reinicialização, com o sistema estabilizado e registro contínuo por pelo menos 10 minutos. Verificar processos em segundo plano, frequência efetiva, potência, cooler, montagem e fluxo de ar antes de qualquer intervenção.

A AMD especifica Tjmax de 90 °C para o Ryzen 9 5900X. Esse valor não substitui a análise do comportamento térmico em repouso e sob carga.

### 3.3. Fonte, cooler e ventoinhas ainda não identificados

Antes de testes de estresse prolongados ou combinados, identificar a fonte, o cooler e as ventoinhas. Sem esses dados, não recomendar overclock, alterações de tensão ou testes agressivos de consumo.

A fonte deve ser identificada pela etiqueta externa. **Nunca abrir a fonte de alimentação.**

### 3.4. Re-Size BAR

A coleta anterior indicou suporte da GPU, mas o recurso aparecia desabilitado. Verificar o estado atual na UEFI/BIOS, o suporte da plataforma e a configuração do driver. Registrar a situação original e testar o impacto somente depois de criar a linha de base.

Não presumir que habilitar o recurso aumentará o desempenho em todos os jogos ou aplicações.

### 3.5. Armazenamento

Atualizar as leituras SMART do SSD e do HDD antes de utilizar os discos como referência de desempenho ou de backup. Registrar temperatura, saúde reportada, erros, horas de uso e espaço livre.

Os valores de saúde e horas registrados anteriormente são históricos e não representam o estado atual das unidades.

### 3.6. Ventoinhas da placa de vídeo

A coleta anterior mostrou as ventoinhas da RTX 4070 paradas durante baixa carga. Isso pode ser comportamento normal de fan-stop. Verificar a rotação durante carga controlada e observar temperatura e ruído antes de considerar que existe uma falha.

## 4. Ferramentas planejadas

A seleção abaixo é uma proposta inicial. Não é necessário instalar todas as ferramentas ao mesmo tempo. A ferramenta escolhida deve corresponder à pergunta que o diagnóstico precisa responder.

### 4.1. Monitoramento e diagnóstico de hardware

| Ferramenta | Plataforma | Uso planejado |
|---|---|---|
| HWiNFO64 | Windows | Ferramenta principal para sensores, temperaturas, frequências, consumo e registro CSV. |
| OCCT | Windows | Testes controlados de CPU, GPU, memória e estabilidade, depois de identificar fonte e refrigeração. |
| MemTest86 | Inicialização por USB | Investigação de erros de memória fora do sistema operacional. |
| CrystalDiskInfo | Windows | Consulta visual dos dados SMART de SSDs e HDDs. |
| smartmontools / smartctl | Linux e outros sistemas compatíveis | Consulta SMART e autotestes suportados pelas unidades. |

### 4.2. Captura de desempenho e benchmarks

| Ferramenta | Plataforma | Uso planejado |
|---|---|---|
| CapFrameX | Windows | Capturar FPS, frametime, 1% lows e comparar sessões de jogos. |
| PresentMon | Windows | Captura e análise de eventos de apresentação de quadros, como base para métricas de frame pacing. |
| NVIDIA App | Windows | Monitoramento rápido durante jogos e consulta de métricas disponibilizadas pela NVIDIA. |
| MangoHud | Linux | Overlay de FPS, frametime, utilização, frequência e sensores disponíveis. |
| Phoronix Test Suite | Principalmente Linux; há testes multiplataforma | Benchmarks padronizados complementares de CPU, memória, armazenamento e outros componentes. |

Links oficiais para consulta:

- [HWiNFO](https://www.hwinfo.com/download/)
- [OCCT](https://www.ocbase.com/)
- [MemTest86](https://www.memtest86.com/)
- [CrystalDiskInfo](https://crystalmark.info/en/software/crystaldiskinfo/)
- [smartmontools](https://www.smartmontools.org/)
- [CapFrameX](https://github.com/CXWorld/CapFrameX)
- [PresentMon](https://github.com/GameTechDev/PresentMon)
- [NVIDIA App](https://www.nvidia.com/pt-br/software/nvidia-app/)
- [MangoHud](https://github.com/flightlessmango/MangoHud)
- [Phoronix Test Suite](https://www.phoronix-test-suite.com/)

## 5. Métricas que serão registradas

| Métrica | O que informa | Observações |
|---|---|---|
| FPS médio | Média de quadros por segundo | Não deve ser analisado isoladamente. |
| 1% low | Desempenho nos momentos mais lentos | Ajuda a identificar quedas e inconsistência. |
| Frametime | Tempo necessário para apresentar cada quadro | Registrar em ms e observar picos e variações. |
| Temperatura | Comportamento térmico de CPU, GPU, memória e discos | Registrar sensor, unidade e condição do teste. |
| Frequência efetiva | Frequência realmente mantida pelo componente | Distinguir frequência solicitada, reportada e efetiva quando a ferramenta disponibilizar. |
| Utilização | Carga de CPU, GPU, RAM e VRAM | Avaliar junto de frequência, potência e frametime. |
| Potência e energia | Consumo reportado pelos sensores | Os valores dos sensores não equivalem necessariamente à medição na tomada. |
| Latência | Resposta do sistema e, separadamente, da rede | Não misturar latência de renderização com ping/latência de rede. |
| Saúde e desempenho de armazenamento | SMART, temperatura, erros e resultados de leitura/escrita | Não executar benchmarks de escrita destrutivos em unidades com dados sem backup. |

## 6. Protocolo padronizado de testes

O protocolo deverá permitir comparar resultados sem confundir uma mudança de configuração com variações de temperatura, processos em segundo plano ou versões diferentes de drivers.

### 6.1. Registrar o ambiente

Antes de cada rodada, registrar:

- Sistema operacional, edição, versão e kernel/build.
- Versão do driver NVIDIA e do driver de chipset.
- Versão da BIOS/UEFI.
- Configuração de memória, incluindo frequência, timings e dual-channel.
- Resolução, taxa de atualização, conexão e número de monitores ativos.
- Versão do benchmark e do jogo utilizado.
- Configuração de teste fixa, sem alterar opções entre as rodadas que serão comparadas.
- Temperatura ambiente aproximada, quando possível.
- Processos em segundo plano relevantes.

### 6.2. Teste em repouso

1. Reiniciar o computador.
2. Entrar no sistema e aguardar a conclusão de atualizações e tarefas de inicialização.
3. Aguardar a estabilização do uso de CPU e disco.
4. Registrar sensores por pelo menos 10 minutos, com intervalo de 1 segundo quando a ferramenta permitir.
5. Salvar o CSV ou relatório e registrar observações sobre ruído, ventoinhas e processos ativos.

### 6.3. Testes individuais

Executar separadamente e de forma controlada os testes aplicáveis:

1. **CPU:** frequência efetiva, utilização, temperatura, potência e estabilidade.
2. **GPU:** utilização, frequência, temperatura, hotspot, VRAM, potência e estabilidade.
3. **RAM:** capacidade reconhecida, dual-channel, configuração e verificação de erros.
4. **Armazenamento:** SMART, temperatura, espaço livre e benchmark não destrutivo.
5. **Sistema:** inicialização, responsividade, erros e comportamento após suspensão/retomada.

Testes prolongados ou combinados de CPU e GPU só devem ser considerados depois de identificar fonte e refrigeração. Interromper o teste diante de erros, travamentos, desligamentos inesperados, artefatos ou comportamento térmico anormal.

### 6.4. Testes de jogos

1. Selecionar uma cena, benchmark interno ou percurso repetível.
2. Manter a resolução, taxa de atualização e opções do jogo fixas durante a comparação.
3. Fechar ou registrar aplicativos em segundo plano.
4. Capturar FPS, 1% lows e frametime com a ferramenta apropriada.
5. Registrar sensores de CPU e GPU durante a mesma sessão.
6. Repetir cada cenário pelo menos três vezes.
7. Comparar mediana, variação e eventuais picos; não escolher apenas o melhor resultado.

As configurações internas dos jogos não serão otimizadas nesta seção. Elas serão mantidas constantes para que os resultados reflitam as diferenças do sistema e das alterações testadas.

### 6.5. Comparação antes/depois

- Alterar uma variável por vez.
- Registrar exatamente o que foi alterado e por quê.
- Repetir os mesmos testes e condições.
- Reverter a alteração se houver instabilidade, piora consistente ou benefício não demonstrado.
- Manter o resultado original como referência.

Não comparar números obtidos com versões diferentes de benchmark, drivers, sistemas ou cenários sem registrar essas diferenças.

## 7. Otimização do Windows 11

O futuro arquivo `windows.md` deverá tratar os tópicos abaixo, sempre depois de existir uma linha de base:

### 7.1. Drivers e plataforma

- Driver do chipset AMD B550 e componentes da plataforma Ryzen 9 5900X.
- Driver NVIDIA para a RTX 4070.
- Drivers de rede, Wi-Fi, Bluetooth e áudio.
- Conferência de dispositivos com erro no Gerenciador de Dispositivos.
- BIOS/UEFI somente quando houver motivo, documentação e identificação da revisão exata da placa-mãe.

### 7.2. Sistema operacional

- Windows Update e atualizações opcionais.
- Aplicativos de inicialização e processos em segundo plano.
- Plano de energia e comportamento de suspensão.
- Espaço livre e manutenção do armazenamento.
- Segurança e confiabilidade do sistema.

Não desativar serviços, segurança ou recursos do Windows por listas genéricas de otimização.

### 7.3. Memória e BIOS

- Registrar a configuração atual informada de 3200 MT/s, incluindo timings e tensão quando disponíveis.
- Confirmar dual-channel e executar teste de memória se houver instabilidade; não alterar XMP/DOCP sem necessidade.
- Conferir Re-Size BAR e configurações relacionadas, sem alterar várias opções ao mesmo tempo.
- Registrar valores originais antes de qualquer modificação.

### 7.4. Jogos e latência do sistema

- Driver NVIDIA e recursos suportados.
- Configuração de resolução, taxa de atualização e monitores do Windows.
- Captura de FPS, frametime e 1% lows.
- Aplicativos e sobreposições que possam interferir na medição.
- Comparação de resultados em cenários repetíveis.

Não incluir configurações internas de CS2, VALORANT ou outros títulos.

## 8. Otimização do Linux

O futuro arquivo `linux.md` deverá tratar dos elementos comuns e das diferenças entre as distribuições.

### 8.1. Drivers e kernel

- NVIDIA e módulos compatíveis com o kernel utilizado.
- Atualizações do kernel e dos drivers por mecanismos próprios da distribuição.
- Microcódigo da CPU e firmware.
- Conferência de logs e módulos quando houver falha de driver.

### 8.2. Energia e desempenho

- Governança de CPU e comportamento de frequência.
- Ferramentas de gerenciamento de energia suportadas pela distribuição.
- GameMode como recurso opcional para solicitar ajustes temporários durante jogos.
- Comparação de comportamento em repouso e sob carga.

Não manter perfis agressivos permanentemente sem comprovar benefício e estabilidade.

### 8.3. Jogos e monitoramento

- Steam e Proton.
- MangoHud para métricas de FPS, frametime, CPU e GPU.
- GameMode para integração com jogos compatíveis.
- Compatibilidade de launchers e anti-cheats.
- Diferenças entre jogos nativos e executados por Proton/Wine.

### 8.4. Particularidades das distribuições

| Distribuição | Orientação |
|---|---|
| Linux Mint | Utilizar o Gerenciador de Drivers e os mecanismos de atualização do Mint. |
| Ubuntu | Utilizar os pacotes e mecanismos de drivers recomendados pela Canonical. |
| Kubuntu | Seguir a base Ubuntu, validando a integração com KDE Plasma e Discover. |
| Xubuntu | Seguir a base Ubuntu, validando a integração com Xfce e suas ferramentas. |
| Arch Linux | Consultar ArchWiki antes de atualizar kernel, drivers e módulos NVIDIA; nunca fazer atualização parcial. |
| Bazzite | Priorizar drivers, atualizações, Portal, rollback e mecanismos nativos da imagem; evitar alterações desnecessárias no sistema base. |

## 9. Ordem de execução do projeto

O desenvolvimento será dividido em fases para separar o que pode ser documentado agora das tarefas que exigem acesso ao computador.

### Fase 1 — Preparar a documentação

<badge color="success">Pode ser feita sem acesso ao PC</badge>

- [x] Definir os objetivos e os limites da seção.
- [x] Identificar as principais ferramentas candidatas.
- [x] Definir as métricas e o protocolo inicial.
- [x] Registrar as pendências conhecidas do hardware.
- [ ] Criar os guias individuais de diagnóstico, testes, Windows e Linux.
- [ ] Definir um modelo padronizado para registrar resultados.

### Fase 2 — Diagnosticar o hardware

<badge color="warning">Depende de acesso ao computador</badge>

1. Identificar a fonte pela etiqueta externa.
2. Identificar o modelo exato do cooler e das ventoinhas.
3. Confirmar as revisões físicas da placa-mãe e da GPU.
4. Fazer nova coleta HWiNFO em repouso e sob cargas controladas.
5. A RAM já foi corrigida para 3200 MT/s, sem pendência de ajuste. Registrar frequência, timings e tensão em uma futura coleta de linha de base; testar estabilidade se surgirem indícios de erro.
6. Atualizar as leituras SMART do SSD e HDD.
7. Conferir BIOS/UEFI, Re-Size BAR e versões de drivers.

### Fase 3 — Estabelecer a linha de base

<badge color="warning">Depende do sistema instalado</badge>

1. Registrar o estado do Windows 11 após a instalação e as atualizações.
2. Executar testes de CPU, GPU, memória e armazenamento.
3. Capturar cenários de jogos com métricas repetíveis.
4. Guardar logs, CSVs e resultados em local organizado.
5. Registrar a configuração exata utilizada em cada teste.
6. Depois, repetir a metodologia nos sistemas Linux que forem efetivamente instalados.

### Fase 4 — Otimizar e comparar

<badge color="warning">Depende das fases anteriores</badge>

1. Escolher um problema ou hipótese de melhoria com base nas medições.
2. Pesquisar a documentação do fabricante e da distribuição.
3. Aplicar uma única mudança por rodada.
4. Repetir o teste nas mesmas condições.
5. Comparar desempenho, temperaturas, estabilidade e consumo.
6. Manter somente as mudanças que demonstrarem benefício real sem introduzir problemas.
7. Documentar a configuração final e as condições em que ela foi validada.

## 10. Registro de resultados

Os resultados deverão ser registrados com data, sistema, configuração e ferramenta. Não publicar identificadores pessoais, números de série, UUIDs, endereços MAC, chaves, tokens ou relatórios brutos que revelem informações privadas.

Modelo de tabela para cada rodada:

| Campo | Valor |
|---|---|
| Data e horário | A preencher |
| Sistema / versão | A preencher |
| Driver NVIDIA | A preencher |
| Driver chipset / kernel | A preencher |
| BIOS/UEFI | A preencher |
| RAM: frequência / timings | A preencher |
| Cenário / ferramenta | A preencher |
| Duração e número de repetições | A preencher |
| FPS médio / 1% low / frametime | A preencher |
| Temperaturas CPU / GPU | A preencher |
| Frequências e utilização | A preencher |
| Resultado / observações | A preencher |
| Alteração testada | A preencher |

Manter os resultados originais separados dos resultados após otimização. Não substituir a linha de base por uma medição mais recente.

## 11. Critérios de segurança

- Identificar fonte, cooler e ventoinhas antes de testes prolongados ou combinados de consumo.
- Não abrir a fonte de alimentação.
- Não alterar tensão, frequência, limites de potência ou curvas de ventoinhas sem necessidade demonstrada.
- Não atualizar BIOS apenas por existir uma versão mais nova; consultar mudanças, compatibilidade, revisão exata da placa e procedimento do fabricante.
- Não alterar várias opções de BIOS ao mesmo tempo.
- Não executar benchmarks de escrita destrutivos em discos com dados sem backup.
- Interromper testes diante de erros, artefatos, travamentos, desligamentos inesperados ou comportamento térmico anormal.
- Fazer backup antes de alterações relevantes em partições, firmware ou configuração de armazenamento.
- Registrar a configuração anterior para permitir reversão.

## 12. Próximos documentos planejados

A estrutura futura desta pasta deverá ser enxuta e dividida por finalidade:

| Arquivo planejado | Conteúdo |
|---|---|
| `README.md` | Índice, visão geral, hardware de referência e fluxo de trabalho. Este documento temporário será evoluído para essa função. |
| `diagnostico.md` | Procedimentos de diagnóstico de CPU, GPU, RAM, discos, refrigeração, energia e sistema. |
| `testes-e-metricas.md` | Ferramentas, benchmarks, protocolo, métricas e modelo de registro. |
| `windows.md` | Diagnóstico e otimização do Windows 11. |
| `linux.md` | Diagnóstico, drivers e otimização nas distribuições Linux do projeto. |

Não criar os arquivos planejados até que o conteúdo e a ordem de desenvolvimento estejam definidos. Evitar duplicar instruções já existentes nos guias de instalação dos sistemas operacionais.

## Referências para consulta

- [AMD Ryzen 9 5900X — especificações](https://www.amd.com/pt/products/processors/desktops/ryzen/5000-series/amd-ryzen-9-5900x.html)
- [AMD — drivers e suporte](https://www.amd.com/pt/support)
- [Gigabyte — suporte da placa-mãe B550M DS3H AC R2](https://www.gigabyte.com/br/Motherboard/B550M-DS3H-AC-R2-rev-10/support)
- [Gigabyte — RTX 4070 WINDFORCE OC 12G](https://www.gigabyte.com/br/Graphics-Card/GV-N4070WF3OC-12GD-rev-10/sp)
- [NVIDIA — drivers GeForce](https://www.nvidia.com/Download/index.aspx)
- [ArchWiki — NVIDIA](https://wiki.archlinux.org/title/NVIDIA)
- [Bazzite — documentação](https://docs.bazzite.gg/)
- [GameMode — projeto oficial](https://github.com/FeralInteractive/gamemode)
