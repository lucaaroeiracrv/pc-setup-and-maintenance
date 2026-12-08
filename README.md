# PC Setup and Maintenance

Manual pessoal para instalação de sistemas operacionais, dual boot, montagem e manutenção física, backup, recuperação de dados e otimização do computador.

> **Status:** estrutura inicial criada. Os procedimentos específicos de hardware permanecem pendentes até a identificação dos modelos exatos.

## Computador — informações conhecidas

| Componente | Informação | Estado |
|---|---|---|
| GPU | NVIDIA GeForce RTX 4070 | Modelo do fabricante pendente |
| CPU | AMD Ryzen 7, provável série 5000 | Modelo exato pendente |
| RAM | 16 GB | Módulos, frequência e canais pendentes |
| Placa-mãe | Não identificada | Pendente |
| Fonte | Não identificada | Pendente |
| Gabinete | Não identificado | Pendente |
| Cooler | Não identificado | Pendente |
| SSD | Disco atual do sistema | Modelo/capacidade pendentes |
| HD | Destinado a arquivos pessoais e backups | Modelo/capacidade pendentes |
| Monitor | 144 Hz ou 180 Hz (a confirmar) | Modelo/resolução pendentes |
| Sistema atual | Windows 10 | Confirmado pelo proprietário |
| Sistemas desejados | Windows 11, Windows 10, Linux Mint, Ubuntu, Arch Linux e Bazzite | Em planejamento |

**Regra de documentação:** não presumir modelos ou especificações ausentes. Usar `PENDENTE DE IDENTIFICAÇÃO` até obter informações verificáveis.

## Escopo

- Instalação limpa: Windows 11 e Windows 10.
- Linux: Linux Mint, Ubuntu, Arch Linux e Bazzite.
- Dual boot entre Windows e distribuições Linux, respeitando limitações documentadas de cada projeto.
- Inventário, desmontagem, limpeza e remontagem do hardware específico.
- Backup de documentos, saves e configurações; reinstalação de programas.
- Otimização do sistema operacional, BIOS, drivers, GPU, RAM, monitor e periféricos.
- Diagnóstico e testes de estabilidade.

**Fora do escopo:** configurações internas de CS2, VALORANT ou outros jogos.

## Estrutura

```text
README.md
FONTES.md
CHANGELOG.md
CONTRIBUTING.md
.gitignore

docs/
  sistemas-operacionais/
  dual-boot/
  backup-e-recuperacao/
  instalacao-de-programas/
  desempenho/
  diagnostico/

hardware/
  inventario.md
  ferramentas-e-seguranca.md
  desmontagem.md
  limpeza.md
  montagem.md
  teste-pos-montagem.md
  fotos/ (somente imagens sem números de série ou dados privados)

scripts/
  windows/
  linux/

config/
  programas-windows.json.example
  hardware.md
```

## Comece por aqui

1. Leia [`docs/roadmap.md`](docs/roadmap.md).
2. Preencha [`hardware/inventario.md`](hardware/inventario.md) quando tiver acesso ao computador.
3. Antes de qualquer formatação, leia [`docs/backup-e-recuperacao/preparacao.md`](docs/backup-e-recuperacao/preparacao.md).
4. Não execute procedimentos de particionamento, formatação, BIOS ou desmontagem até que os modelos relevantes estejam identificados e o backup conferido.

## Segurança

- Faça backup verificado antes de particionar, formatar ou redimensionar discos.
- Identifique discos por modelo e capacidade; nunca confie apenas em letras como `C:` ou `D:`.
- Não envie saves, documentos, logs privados, números de série, chaves de recuperação ou dados pessoais ao GitHub.
- Não abra a fonte de alimentação.
- Não use scripts de otimização agressivos nem comandos destrutivos sem revisão e confirmação explícita.
- Consulte o manual exato de cada componente antes de desmontar ou reconectar cabos.

## Estado do projeto

Consulte [`docs/roadmap.md`](docs/roadmap.md) para acompanhar o que pode ser feito agora e o que depende da identificação do hardware.
