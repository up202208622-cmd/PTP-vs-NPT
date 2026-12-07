# CLAUDE.md — Projeto SD: PTP vs NTP com servo-clock

Este ficheiro diz ao Claude Code o que fazer neste repositório. Lê-o por inteiro antes de escrever código.
O projeto é de grupo (3 pessoas) para a cadeira de Sistemas Distribuídos (M.EEC, FEUP). A pessoa que te
está a usar é o **Rafael**. As secções "Regras comuns" e "Contratos" valem para o grupo todo; a secção
"A parte do Rafael" é o que tens de fazer. Não implementes as partes do Gonçalo nem do Miguel.

## 1. Objetivo do projeto

Comparar a sincronização **PTP (IEEE 1588)** e **NTP** com **clientes nossos, em Python**, que corrigem um
**relógio virtual** com um **servo PI**, contra **servidores reais** (`ptp4l` do linuxptp e `chronyd`).
Medir como o erro varia com Kp, Ki, jitter, assimetria, período de sincronização, drift, perda de pacotes
e (E9) carimbos de tempo em hardware vs software.

Abordagem:
- Servidores reais: `ptp4l` (PTP) e `chronyd` (NTP), num namespace de rede `srv`.
- Clientes nossos: `ntp_client.py` e `ptp_client.py`, num namespace `cli`.
- `netem` na veth entre os namespaces injeta atraso, jitter e perda.
- O relógio virtual dá-nos a verdade: `erro_real = t_virtual − t_real`.
- Tudo numa só máquina Linux. A E9 é a única que usa duas máquinas físicas com PTP em hardware.

## 2. Ambiente e segurança (lê antes de correr comandos)

- Precisas de **Linux** (Ubuntu em VM ou WSL2). Se estiveres em Windows nativo, **pára e avisa o Rafael**:
  não tentes correr `ip netns`, `tc`, `ptp4l` ou `chronyd` em Windows.
- Python 3.10 ou superior. Dependências permitidas: biblioteca padrão, `pyyaml`, `pytest`; para análise
  (não é a tua parte): `numpy`, `pandas`, `matplotlib`. **Não uses `ntplib`**: o cliente NTP é feito por nós.
- Os comandos `ip netns`, `tc`, `chronyd`, `ptp4l` e `tcpdump` precisam de `sudo`. **Pede confirmação ao
  Rafael antes do primeiro `sudo` de cada sessão** e mostra-lhe o comando.
- **Nunca** apliques `tc netem` na interface real da máquina nem em `lo` do namespace principal sem avisar
  (rompe a ligação). Só nas veths dos namespaces `srv` e `cli`.
- **Nunca** alteres o relógio do sistema (`clock_settime`, `date -s`, `chronyd` sem `-x`). O relógio virtual
  é só uma classe em Python.
- Nenhum script apaga ficheiros fora de `results/` e `/tmp`. Os scripts de setup têm de ser idempotentes
  (correr duas vezes não pode dar erro) e ter um `teardown` que remove os namespaces.

## 3. Regras comuns (contrato do grupo — não mudes sem avisar)

**Carimbos.** Cada cliente devolve `(t1, t2, t3, t4)` como inteiros em nanosegundos (`time.time_ns()`).

**Sinal do offset.** `theta = relógio do cliente − relógio do servidor`. Os papéis dos carimbos diferem:

| | t1 | t2 | t3 | t4 | theta |
| --- | --- | --- | --- | --- | --- |
| NTP | cliente envia | servidor recebe | servidor envia | cliente recebe | ((t1 − t2) + (t4 − t3)) / 2 |
| PTP | master envia Sync | escravo recebe Sync | escravo envia Delay_Req | master recebe Delay_Req | ((t2 − t1) − (t4 − t3)) / 2 |

Atraso de ida nos dois: `d = ((t2 − t1) + (t4 − t3)) / 2` (assume simetria).

**Servo (Gonçalo implementa).** `delta_f_k = −( Kp·theta_k + Ki·T·Σ_{j≤k} theta_j )`, com step inicial quando
`|theta|` passa um limiar e anti-windup. `theta` em segundos, `delta_f` adimensional (mostrar em ppm).

**CSV** (uma linha por sincronização), colunas fixas:
`t_real, t_virtual, offset_medido, delay, erro_real, saida_servo, protocolo, T, Kp, Ki, experiencia, repeticao`

**Comparação justa.** Em cada par PTP/NTP: mesmo servo, mesmo T, mesmos ganhos, mesmo filtro de amostras
(por exemplo, usar a de menor atraso das últimas 8) e mesmo oscilador simulado com a mesma semente.

## 4. Estrutura do repositório e donos

```
ptp-ntp-servo/
  README.md                 # Rafael: como correr tudo, comando a comando
  setup/                    # Rafael: netns.sh, netem.sh, teardown.sh, ptp4l.conf, chrony.conf
  src/
    clock.py   servo.py     # Gonçalo
    ntp_client.py           # Rafael
    ptp_client.py           # Miguel
    logger.py               # Miguel
  experiments/
    configs/*.yaml          # Rafael
    run_experiment.py       # Rafael
  analysis/
    metrics.py              # Gonçalo
    plots.py                # todos
  tests/                    # cada um testa os seus módulos
  results/                  # CSVs e figuras (não editar à mão)
  report/                   # LaTeX, formato IEEE
```

## 5. Contratos entre módulos

| Módulo | Função | Devolve |
| --- | --- | --- |
| `ntp_client.medir(servidor, porta=123)` | uma troca NTP | `(t1, t2, t3, t4)` em ns |
| `ptp_client.medir()` | uma troca PTP completa | `(t1, t2, t3, t4)` em ns |
| `servo.PIServo(kp, ki, T, limiar_step, limite).update(theta, now)` | um passo do PI | `("step", delta)` ou `("freq", df)` |
| `clock.VirtualClock(offset0, drift_ppm)` | relógio virtual | `.now()`, `.adjust(df)`, `.step(delta)` |
| `logger.escrever(linha)` | uma linha do CSV | nada |

Se `clock.py`, `servo.py`, `ptp_client.py` ou `logger.py` ainda não existirem, **não os escrevas em `src/`**.
Cria versões mínimas em `tests/stubs/` com a mesma interface, para poderes testar a tua parte, e diz ao
Rafael que são provisórias.

## 6. A parte do Rafael (o que tens de fazer)

Faz por esta ordem. Só passas ao passo seguinte quando o critério de "feito" do anterior se cumpre.

### 6.1 Verificar o ambiente
- Confirma que és Linux. Corre `sudo tc qdisc add dev lo root netem delay 10ms` e depois
  `sudo tc qdisc del dev lo root` (com confirmação do Rafael) para ver se o `netem` existe.
- Se o `netem` falhar (por exemplo no WSL2), **pára e diz-o**: o grupo depende disto.

### 6.2 `setup/netns.sh`, `setup/netem.sh`, `setup/teardown.sh`
Cria dois namespaces `srv` e `cli` ligados por uma veth, com IPs `10.0.0.1/24` (srv) e `10.0.0.2/24` (cli):

```
sudo ip netns add srv; sudo ip netns add cli
sudo ip link add veth-srv type veth peer name veth-cli
sudo ip link set veth-srv netns srv; sudo ip link set veth-cli netns cli
sudo ip -n srv addr add 10.0.0.1/24 dev veth-srv
sudo ip -n cli addr add 10.0.0.2/24 dev veth-cli
sudo ip -n srv link set veth-srv up; sudo ip -n cli link set veth-cli up
```

`netem.sh <atraso_ms> <jitter_ms> [perda_pct] [atraso_extra_ms]` aplica o `netem` nas duas pontas. Cada
ponta atrasa o que envia, por isso o atraso de ida é o configurado. A assimetria (E4) é um atraso
diferente em cada ponta:

```
sudo ip netns exec srv tc qdisc replace dev veth-srv root netem delay 5ms 1ms
sudo ip netns exec cli tc qdisc replace dev veth-cli root netem delay 5ms 1ms
```

**Feito quando:** `ping` entre `10.0.0.1` e `10.0.0.2` mostra o RTT esperado (cerca de 2 × atraso) e o
`teardown.sh` deixa o sistema como estava.

### 6.3 `chronyd` no namespace `srv`
`setup/chrony.conf` com `local stratum 10` e `allow 10.0.0.0/24`. Arranque:
`sudo ip netns exec srv chronyd -x -d -f setup/chrony.conf`. O `-x` impede que mexa no relógio do sistema.
**Feito quando:** o `ntp_client.py` (passo seguinte) recebe resposta.

### 6.4 `src/ntp_client.py` (SNTP à mão, sem `ntplib`)
- Pacote de 48 bytes por UDP 123, a partir do namespace `cli`.
- Byte 0 = `0x23` (versão 4, modo cliente). Escreve **t1** no *Transmit Timestamp* (bytes 40 a 47).
- Na resposta: *Receive Timestamp* (bytes 32 a 39) = **t2**; *Transmit Timestamp* (bytes 40 a 47) = **t3**;
  confirma que o *Originate Timestamp* (bytes 24 a 31) repete o t1 (senão, descarta a resposta).
- **t4** = instante de chegada (`time.time_ns()` logo a seguir ao `recvfrom`).
- Tempos NTP: 32 bits de segundos desde 1900 mais 32 bits de fração. Converte para ns desde 1970
  (diferença de 2 208 988 800 s).
- Timeout configurável e tratamento de pacote perdido (devolve `None`, sem exceção; o `run_experiment`
  conta a perda).
- Funções puras para empacotar e desempacotar, para testar sem rede.

**Feito quando:** os testes unitários de pack/unpack e de conversão de tempos passam, e uma corrida real
contra o `chronyd` devolve `(t1, t2, t3, t4)` com `theta` próximo de zero e `d` próximo do atraso do `netem`.

### 6.5 `experiments/run_experiment.py` e `experiments/configs/*.yaml`
Lê um YAML, aplica o `netem`, arranca os servidores, corre **um cliente de cada vez** (NTP e depois PTP, com
a mesma semente do oscilador), usa `VirtualClock` e `PIServo` e escreve o CSV em `results/`. Esquema de
arranque (valores a afinar, não são definitivos):

```yaml
nome: E1
protocolos: [ntp, ptp]
duracao_s: 300
T_s: 1.0
kp: 0.1
ki: 0.01
netem: {atraso_ms: 5, jitter_ms: 1, perda_pct: 0, assimetria_ms: 0}
oscilador: {offset0_ms: 50, drift_ppm: 50, semente: 1}
repeticoes: 3
```

- Valida o YAML (campos obrigatórios, tipos) e falha com mensagem clara.
- Cada repetição usa uma semente derivada; a mesma semente dá o mesmo CSV.
- Escreve o CSV com as colunas das regras comuns e **nunca** mistura corridas no mesmo ficheiro.
- Um `--dry-run` mostra o que faria sem aplicar `netem` nem arrancar servidores.
- Cria os configs YAML das experiências E1 a E8 (ver tabela abaixo), sem os correr todos.

**Feito quando:** `python experiments/run_experiment.py experiments/configs/E1.yaml` corre do zero
(cria os namespaces, corre, grava o CSV) e o README documenta o comando exato.

### 6.6 `README.md`
Comandos todos, do zero, por ordem: instalação, `netns.sh`, `chronyd`, `ptp4l`, correr uma experiência,
`teardown.sh`. Cada comando num bloco de código, com o que esperar na saída.

### 6.7 Experiências do Rafael
E3, E4, E7 e E9. Preparas os YAML e os scripts; **só corres as experiências quando o Rafael o pedir**.

## 7. Experiências (E1 a E9)

| # | Experiência | O que varia | Onde |
| --- | --- | --- | --- |
| E1 | Base | Kp, Ki de referência; netem 5 ms ± 1 ms; T = 1 s | namespaces |
| E2 | Varrimento do servo | grelha Kp × Ki (por exemplo 4 × 4) | namespaces |
| E3 | Jitter | 0, 1, 5, 10 ms, com o mesmo atraso médio | namespaces |
| E4 | Assimetria | atraso só num sentido | namespaces |
| E5 | Período de sincronização | T = 0,5 s, 1 s, 4 s, 16 s | namespaces |
| E6 | Drift | 10, 50, 100 ppm | namespaces |
| E7 | Perda e tráfego de fundo | `netem loss`, `iperf3` em paralelo | namespaces |
| E8 | Offset inicial e reinício do servidor | offset grande; servidor reiniciado a meio | namespaces |
| E9 | Carimbos em hardware vs software | `ptp4l -H` contra `ptp4l -S` | duas máquinas físicas |

**E9 (preparar, não correr sozinho).** Duas máquinas Linux com Ethernet e carimbos em hardware (por
exemplo duas Raspberry Pi 4 ou 5), ligadas por cabo direto. Em cada uma, `ethtool -T eth0` tem de mostrar
`hardware-transmit`, `hardware-receive` e `PTP Hardware Clock` com um número. Corridas: servidor
`sudo ptp4l -i eth0 -H -m`, cliente `sudo ptp4l -i eth0 -H -m -s`, depois igual com `-S`; cada uma com e
sem tráfego (`iperf3`). Escreve um script `analysis/e9_parse.py` que lê os logs do `ptp4l`, extrai
`master offset` e `path delay` em regime estacionário e calcula o desvio padrão e o RMS de cada corrida.
Limitação a documentar: não há verdade absoluta entre duas máquinas reais, a E9 compara dispersões
(offset e atraso do `ptp4l`), não um erro real, e o servo é o do `ptp4l`.

## 8. Testes de aceitação

Antes de uma experiência contar, cada cliente tem de passar:
1. Sem `netem` e com relógios iguais, `theta` é aproximadamente zero.
2. Com o relógio virtual 50 ms adiantado, o `theta` medido é +50 ms (sinal certo) nos dois protocolos e o
   `erro_real` converge para zero.
3. Com 5 ms em cada sentido, o `delay` medido é aproximadamente 5 ms.
4. Com a mesma semente, duas corridas dão o mesmo CSV.

Escreve os testes com `pytest` em `tests/`. Os que dependem de rede ficam marcados (`@pytest.mark.rede`)
e não correm por omissão.

## 9. Como trabalhar

- Um ramo por tarefa (`raf/ntp`, `raf/netns`, `raf/run-experiment`). Não faças push direto no `main`.
- Commits pequenos, mensagem em português ou inglês, no imperativo. Não commits de CSV provisórios.
- Não mudes ficheiros que não são teus; se um contrato precisa de mudar, **pára e pergunta ao Rafael**.
- Se uma decisão técnica não está neste ficheiro (nome de campo, formato), pergunta antes de inventar.
- No fim de cada passo, diz em duas linhas o que fizeste, como testaste e o que falta.
- Se algo falhar duas vezes seguidas por razões de ambiente (permissões, `netem`, WSL2), pára e explica.

## 10. Coisas que ainda não se sabem

Data de entrega, formato do relatório e se há duas máquinas com PTP em hardware para a E9 estão por
confirmar com o professor. Não assumas nenhuma delas.
