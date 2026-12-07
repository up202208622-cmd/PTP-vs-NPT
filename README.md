# PTP vs NTP com servo-clock

Projeto de grupo de Sistemas Distribuídos (M.EEC, FEUP, 2026/27).

Comparamos dois protocolos de sincronização de relógios, o PTP (Precision Time Protocol) e o NTP
(Network Time Protocol). Os clientes são nossos, escritos em Python, e corrigem um relógio virtual
com um controlador proporcional-integral (o "servo"). Os servidores são os reais: `ptp4l` e `chronyd`.

Para saber o que cada pessoa faz, as regras comuns e as experiências, ler o guia de trabalho do grupo.
As instruções para o Claude Code estão em `CLAUDE.md`.

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| `setup/` | scripts que criam a rede virtual e configuram os servidores |
| `src/` | relógio virtual, servo e clientes NTP e PTP |
| `experiments/` | configurações das experiências e o programa que as corre |
| `analysis/` | métricas e gráficos |
| `tests/` | testes de cada módulo |
| `results/` | CSV e figuras finais |
| `report/` | relatório em LaTeX |

## Como correr

Precisa de Linux (VM Ubuntu ou WSL2). Esta secção é preenchida à medida que os scripts existirem.

```
pip install -r requirements.txt
pytest
```
