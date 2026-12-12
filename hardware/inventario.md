# Inventário físico e lógico do computador

**Última atualização:** 11/12/2026  
**Status:** inventário parcialmente identificado; itens sem confirmação estão marcados como pendentes.

Este documento registra informações verificadas por identificação do proprietário, Windows/PowerShell ou HWiNFO. Leituras de sensores e saúde dos discos são registros pontuais, não monitoramento em tempo real.

## Componentes principais

| Componente | Fabricante | Modelo / especificação | Estado / observações |
|---|---|---|---|
| Processador | AMD | Ryzen 9 5900X — 12 núcleos / 24 threads; base 3,7 GHz; boost até 4,95 GHz | Identificado |
| Placa-mãe | Gigabyte | B550M DS3H AC R2, AM4, chipset B550; revisão reportada como x.x | Identificada |
| BIOS | American Megatrends International | F1; data reportada 01/08/2025 | Identificada |
| Memória RAM | Kingston | 16 GB DDR4; 2 × 8 GB; KF3200C16D4/8GX; dual-channel | Identificada; configurada em 2400 MT/s na coleta, embora os módulos sejam DDR4-3200 |
| Placa de vídeo | Gigabyte | GeForce RTX 4070 WINDFORCE OC 12G; GV-N4070WF3OC-12GD; 12 GB GDDR6X | Identificada |
| SSD | Western Digital | WD Green SN350 NVMe, 1 TB nominal, PCIe 3.0 x4 | Identificado; firmware 33006000 na coleta |
| HDD | Western Digital | WDC WD10EADS-00L5B1, 1 TB nominal, SATA 3 Gb/s | Identificado |
| Fonte | Pendente | Fabricante, modelo, potência e certificação não identificados | Pendente; não abrir a fonte |
| Gabinete | Thermaltake | View 27 Mid Tower | Modelo confirmado pelo proprietário; SKU completo não confirmado |
| Cooler CPU | AMD | Cooler AMD com ventoinha | Fabricante informado pelo proprietário; modelo exato pendente |
| Ventoinhas do gabinete | Pendente | Quantidade, dimensões, modelos e orientação não confirmados | Pendente |

## Monitores

| Monitor | Modelo | Resolução / taxa | Estado |
|---|---|---|---|
| LG | UltraGear 27GS60F-B, 27", IPS | 1920 × 1080; até 180 Hz | Modelo confirmado pelo proprietário |
| Dell | 2208WFP | 1680 × 1050; até 75 Hz | Identificado pelo Windows |

A posição física de cada monitor e qual está definido como principal não foram registradas.

## Periféricos

| Tipo | Fabricante | Modelo / conexão | Estado |
|---|---|---|---|
| Mouse | Logitech | G305 LIGHTSPEED, sem fio 2,4 GHz com receptor USB | Confirmado pelo proprietário |
| Teclado | Acer Predator | Aethon 303 | Confirmado pelo proprietário |
| Headset | HyperX | Cloud Stinger 2, com fio P2 | Confirmado pelo proprietário; não confundir com Stinger 3 |
| Fone Bluetooth | Samsung | Galaxy Buds FE | Identificado |

O Windows apresenta várias interfaces HID e dispositivos compostos. A quantidade de entradas no Gerenciador de Dispositivos não representa necessariamente a quantidade de periféricos físicos.

## Sistema, firmware e conectividade

| Item | Informação observada |
|---|---|
| Sistema operacional | Windows 10 Pro 64 bits, versão 10.0.19045 (build 19045) |
| Instalação do Windows | 17/06/2025 (data reportada pelo WMI) |
| Inicialização | UEFI |
| Secure Boot | Habilitado na coleta |
| TPM | TPM 2.0 reportado pela plataforma |
| Wi-Fi | Realtek RTL8821CE Wireless LAN 802.11ac PCI-E |
| Ethernet | Realtek RTL8168/8111 PCI-E Gigabit Ethernet; link reportado de 1 Gbps |
| Áudio integrado | Realtek ALC1220 |
| Áudio da GPU | NVIDIA HDMI/DisplayPort Audio |
| Driver NVIDIA | 32.0.16.2101 na coleta |
| Re-Size BAR | Suportado pela GPU; HWiNFO indicou desabilitado na coleta |

Letras de unidade podem mudar após reinstalação ou alteração dos discos. Identificar discos pelo modelo e capacidade antes de qualquer operação.

## Leituras de armazenamento na coleta

| Unidade | Informação observada | Observação |
|---|---|---|
| WD Green SN350 | Saúde reportada em 93%; 0 erros de mídia; 9.100 horas; 134 desligamentos inseguros; 41 °C | Valores registrados na data da coleta; reavaliar antes de diagnóstico |
| WDC WD10EADS | 27.745 horas de funcionamento; 39 °C | Contadores SMART apresentados sem indicação de realocação, setores pendentes ou incorrigíveis |

Esses dados não substituem uma nova leitura SMART. Desligamentos inseguros não significam, isoladamente, que o SSD esteja defeituoso.

## Leituras térmicas preliminares

Amostra HWiNFO de apenas quatro registros, com intervalo aproximado de dois segundos, durante navegação/baixa utilização:

- CPU Ryzen 9 5900X: Tctl/Tdie entre 74,6 °C e 80,8 °C; utilização total entre 2,7% e 6,5%; potência do pacote entre 53 W e 69,2 W.
- Ventoinha do CPU: aproximadamente 2.586–2.596 RPM.
- GPU RTX 4070: aproximadamente 42,3–42,4 °C; hotspot 48,2–48,3 °C; ventoinhas paradas na amostra.
- VRM MOS: aproximadamente 55–56 °C; chipset: aproximadamente 46 °C.

**Atenção:** a temperatura da CPU parece elevada para a utilização observada, mas quatro amostras curtas não permitem concluir que exista defeito ou identificar a causa. Fazer nova coleta após reinicialização, com HWiNFO Sensors e intervalo de 1 segundo por pelo menos 10 minutos, antes de qualquer intervenção. A parada das ventoinhas da GPU pode ser comportamento normal de fan-stop.

## Itens ainda pendentes

- [ ] Identificar fonte de alimentação (marca, modelo, potência e certificação) pela etiqueta externa. Não abrir a fonte.
- [ ] Identificar o modelo exato do cooler AMD.
- [ ] Confirmar quantidade, tamanho, modelo e orientação das ventoinhas do gabinete.
- [ ] Confirmar a revisão física da placa-mãe, se necessário para procedimentos específicos.
- [ ] Verificar no BIOS se XMP está disponível/ativo e por que a RAM está operando a 2400 MT/s.
- [ ] Fazer nova coleta térmica prolongada da CPU.
- [ ] Atualizar leituras SMART dos dois discos.
- [ ] Registrar posição dos monitores e monitor principal.
- [ ] Registrar versões dos drivers de chipset, rede, áudio e demais dispositivos, se necessário para reinstalação.

## Segurança e privacidade

- Não publicar números de série, UUID, endereços MAC, identificadores de conta, chaves de recuperação ou logs brutos.
- Relatórios HWiNFO e saídas de diagnóstico podem conter identificadores únicos. Sanitizar antes de anexar ao repositório.
- Não abrir a fonte de alimentação.
- Não alterar XMP, Re-Size BAR, BIOS, partições ou bootloader sem registrar o estado atual e avaliar riscos.
- Antes de desmontar, consultar o manual exato do componente e desligar/desconectar o computador da energia.
