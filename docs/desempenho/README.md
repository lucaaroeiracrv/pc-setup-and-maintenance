# Desempenho do computador

**Status:** planejamento — hardware principal identificado; medições de referência e detalhes pendentes.

Objetivos: estabilidade, frame time consistente, bons 1% lows, baixa latência, temperaturas adequadas e confiabilidade.

## Hardware de referência

- CPU: AMD Ryzen 9 5900X (12 núcleos / 24 threads; boost oficial até 4,8 GHz; Tjmax 90 °C).
- Placa-mãe: Gigabyte B550M DS3H AC R2; revisão física ainda pendente.
- GPU: Gigabyte GeForce RTX 4070 WINDFORCE OC 12G; revisão física ainda pendente.
- RAM: 16 GB DDR4 Kingston, 2 × 8 GB, dual-channel; operava a 2400 MT/s na coleta, embora os módulos sejam DDR4-3200.
- Monitores: LG UltraGear 27GS60F-B Full HD até 180 Hz e Dell 2208WFP 1680 × 1050 até 75 Hz.
- Fonte e cooler: modelos exatos ainda não identificados.

## Sistemas no escopo

- Windows 11 — sistema Windows de destino para a próxima instalação.
- Linux Mint, Ubuntu, Arch Linux e Bazzite — avaliar desempenho e compatibilidade de acordo com a distribuição e o driver NVIDIA disponível.

O sistema atualmente registrado na coleta de inventário é Windows 10 Pro. Atualizar essa informação depois da reinstalação.

## Pontos que precisam de uma linha de base

A amostra HWiNFO anterior teve somente quatro registros, durante navegação/baixa utilização. A CPU apresentou Tctl/Tdie de 74,6–80,8 °C, com utilização total de 2,7–6,5%. Essa medição é curta e não permite diagnóstico.

Antes de alterar BIOS, curva de ventoinhas, voltagem ou perfil de energia:

1. Repetir a coleta de sensores por pelo menos 10 minutos após reinicialização, com intervalo de 1 segundo.
2. Registrar temperatura, frequência, utilização e potência da CPU e GPU.
3. Confirmar cooler, fonte e ventoinhas instaladas.
4. Verificar XMP/DOCP da memória; não ativar antes de registrar a configuração atual e confirmar estabilidade.
5. Registrar a configuração atual de Re-Size BAR antes de qualquer alteração.

## Escopo de desempenho

- Drivers NVIDIA para RTX 4070.
- Drivers de chipset e recursos da plataforma AMD B550 / Ryzen 9 5900X.
- BIOS e memória RAM.
- Monitor, resolução, taxa de atualização e periféricos.
- Temperatura, frequências, consumo e estabilidade.
- Comparação antes/depois com métricas repetíveis.

Não incluir configurações internas de CS2, VALORANT ou outros jogos.

Não recomendar overclock, alterações de voltagem, desativação de serviços ou ajustes de temporizadores sem diagnóstico e documentação específica.

Medir antes e depois, alterando uma variável por vez.
