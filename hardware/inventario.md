# Inventário físico e lógico do computador

**Última atualização:** 26/12/2026  
**Status:** inventário parcialmente identificado; itens sem confirmação estão marcados como pendentes.

Este documento registra informações verificadas por identificação do proprietário, Windows/PowerShell, HWiNFO ou documentação oficial. Leituras de sensores e saúde dos discos são registros pontuais, não monitoramento em tempo real.

## Componentes principais

| Componente | Fabricante | Modelo / especificação | Estado / observações |
|---|---|---|---|
| Processador | AMD | Ryzen 9 5900X — 12 núcleos / 24 threads; base 3,7 GHz; boost oficial até 4,8 GHz; 64 MB L3; TDP 105 W | Identificado |
| Placa-mãe | Gigabyte | B550M DS3H AC R2, soquete AM4, chipset B550 | Modelo identificado; revisão física da PCB ainda não confirmada |
| BIOS | American Megatrends International | F1; data reportada 01/08/2025 | Identificada |
| Memória RAM | Kingston | 16 GB DDR4; 2 × 8 GB; KF3200C16D4/8GX; dual-channel | Operando a 3200 MT/s após correção informada pelo proprietário em 26/12/2026 |
| Placa de vídeo | Gigabyte | GeForce RTX 4070 WINDFORCE OC 12G; GV-N4070WF3OC-12GD; 12 GB GDDR6X | Modelo identificado; revisão da placa ainda pendente |
| SSD | Western Digital | WD Green SN350 NVMe, 1 TB nominal, PCIe 3.0 x4 | Identificado; firmware 33006000 na coleta |
| HDD | Western Digital | WDC WD10EADS-00L5B1, 1 TB nominal, SATA 3 Gb/s | Identificado; horas de funcionamento elevadas na coleta |
| Fonte | Pendente | Fabricante, modelo, potência e certificação não identificados | Pendente; não abrir a fonte |
| Gabinete | Thermaltake | View 27 Mid Tower | Modelo confirmado pelo proprietário; SKU completo não confirmado |
| Cooler CPU | AMD | Cooler AMD com ventoinha | Presença informada pelo proprietário; modelo exato e origem pendentes |
| Ventoinhas do gabinete | Pendente | Quantidade, dimensões, modelos e orientação não confirmados | Pendente |

### Observações importantes sobre revisões e compatibilidade

- **Placa-mãe:** o identificador retornado pelo WMI como versão x.x não confirma a revisão física impressa na PCB. A Gigabyte mantém páginas de suporte separadas por revisão (por exemplo, Rev. 1.0 e Rev. 1.2). Confirmar a revisão física antes de baixar BIOS, drivers ou seguir um manual específico.
- **GPU:** a Gigabyte publica revisões distintas do modelo GV-N4070WF3OC-12GD. As páginas oficiais consultadas mostram conectores de alimentação diferentes entre Rev. 1.0 e Rev. 1.1. Não comprar cabo/adaptador, remover a placa ou orientar conexão de energia com base apenas no nome do modelo. Identificar a revisão física primeiro.
- **Fonte:** a página da GPU recomenda fonte de 650 W. Isso é requisito recomendado pelo fabricante da placa, não uma confirmação da potência ou qualidade da fonte instalada.
- **Cooler:** a AMD informa que o Ryzen 9 5900X boxed não inclui solução térmica e recomenda cooler líquido para desempenho ideal. O cooler AMD com ventoinha relatado pelo proprietário deve ser identificado separadamente; não presumir que seja o cooler original do processador.

## Monitores

| Monitor | Modelo | Resolução / taxa | Estado |
|---|---|---|---|
| LG | UltraGear 27GS60F-B, 27", IPS | 1920 × 1080; até 180 Hz | Modelo confirmado pelo proprietário |
| Dell | 2208WFP | 1680 × 1050; até 75 Hz | Identificado pelo Windows |

A posição física de cada monitor e qual está definido como principal não foram registradas.

## Periféricos

| Tipo | Fabricante | Modelo / conexão |
|---|---|---|
| Mouse | Logitech | G305 LIGHTSPEED, sem fio 2,4 GHz com receptor USB |
| Mouse Reserva | Corsair | G305 LIGHTSPEED, sem fio 2,4 GHz com receptor USB |
| Teclado | Acer Predator | Aethon 303 |
| Headset | Corsair | VOID Wireless V2 |
| Headset Reserva | HyperX | Cloud Stinger 2, com fio P2 |
| Fone Bluetooth | Samsung | Galaxy Buds FE |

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

O HDD WD10EADS tem muitas horas de funcionamento registradas. Mesmo sem alertas SMART na amostra, não deve ser tratado como única cópia de arquivos importantes. Atualizar o SMART e manter cópia adicional em outro dispositivo/local.

Esses dados não substituem uma nova leitura SMART. Desligamentos inseguros não significam, isoladamente, que o SSD esteja defeituoso.

## Leituras térmicas preliminares

Amostra HWiNFO de apenas quatro registros, com intervalo aproximado de dois segundos, durante navegação/baixa utilização:

- CPU Ryzen 9 5900X: Tctl/Tdie entre 74,6 °C e 80,8 °C; utilização total entre 2,7% e 6,5%; potência do pacote entre 53 W e 69,2 W.
- Ventoinha do CPU: aproximadamente 2.586–2.596 RPM.
- GPU RTX 4070: aproximadamente 42,3–42,4 °C; hotspot 48,2–48,3 °C; ventoinhas paradas na amostra.
- VRM MOS: aproximadamente 55–56 °C; chipset: aproximadamente 46 °C.

A AMD especifica Tjmax de 90 °C para o Ryzen 9 5900X. A amostra observada ficou abaixo desse limite, mas a temperatura da CPU parece elevada para a utilização registrada. Quatro amostras curtas não permitem concluir que exista defeito ou identificar a causa. Fazer nova coleta após reinicialização, com HWiNFO Sensors e intervalo de 1 segundo por pelo menos 10 minutos, antes de qualquer intervenção. A parada das ventoinhas da GPU pode ser comportamento normal de fan-stop.

## Configuração atual da memória RAM

O proprietário informou em 26/12/2026 que corrigiu a configuração da memória e que os módulos agora operam a **3200 MT/s**. O registro anterior de 2400 MT/s está desatualizado e não representa o estado atual informado. O mecanismo usado para atingir essa frequência (por exemplo, XMP/DOCP ou ajuste manual), os timings e a tensão não foram informados; portanto, não são presumidos neste inventário. Não há mais uma pendência para corrigir a frequência da RAM.

## Itens ainda pendentes

- [ ] Identificar fonte de alimentação (marca, modelo, potência e certificação) pela etiqueta externa. Não abrir a fonte.
- [ ] Identificar a revisão física da placa-mãe e da placa de vídeo.
- [ ] Identificar o modelo exato e a origem do cooler AMD.
- [ ] Confirmar quantidade, tamanho, modelo e orientação das ventoinhas do gabinete.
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

## Referências do fabricante

- [AMD Ryzen 9 5900X — especificações oficiais](https://www.amd.com/pt/products/processors/desktops/ryzen/5000-series/amd-ryzen-9-5900x.html)
- [Gigabyte B550M DS3H AC R2 — suporte Rev. 1.0](https://www.gigabyte.com/br/Motherboard/B550M-DS3H-AC-R2-rev-10/support)
- [Gigabyte B550M DS3H AC R2 — suporte Rev. 1.2](https://www.gigabyte.com/br/Motherboard/B550M-DS3H-AC-R2-rev-12/support)
- [Gigabyte RTX 4070 WINDFORCE OC 12G — Rev. 1.0](https://www.gigabyte.com/br/Graphics-Card/GV-N4070WF3OC-12GD-rev-10/sp)
- [Gigabyte RTX 4070 WINDFORCE OC 12G — Rev. 1.1](https://www.gigabyte.com/Graphics-Card/GV-N4070WF3OC-12GD-rev-11/sp)
