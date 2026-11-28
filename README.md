# IEEE 34-Node Test Feeder — PSCAD/EMTDC Model (SI Units)

[English](#english) | [Português](#português)

---

<a name="english"></a>
## English

### Overview
This repository contains a complete, time-domain **PSCAD/EMTDC (v5.0.2)** implementation of the **IEEE 34-Node Test Feeder** (`24.9 kV` / `4.16 kV`, `60 Hz`) in **`IEEE_34_node.pscx`**.

The model is built entirely in **SI units** (`m`, `Ω/km`, `µS/km`, `kV`, `kW`, `kvar`, `s`, `µs`) and arranged as a single continuous single-line diagram matching the standard IEEE 34-node topology, using **`138` active electrical nodes** (compatible with the 200-node limit of PSCAD Educational Edition).

### Modeling Highlights
* **Substation Source (`Bus 800`):** Ideal 3-phase voltage source (`master:source_3`) regulated at **`1.05 pu`** (`26.145 kV` L-L RMS, `60 Hz`).
* **Unbalanced Three-Phase Lines (`PI3_Unbal`, 36 sections):** Coupled PI-section model using the exact `3×3` unbalanced series impedance (`Ω/km`) and shunt/mutual admittance (`µS/km`) matrices for IEEE Configurations `300` and `301`, with lengths in meters (`0.3048 m/ft`).
* **Single-Phase Laterals (`PI1_Line`, 15 sections + 6 `master:breakout`):** Exact single-phase overhead line models for Configurations `302` (Phase A), `303` (Phase B), and `304` (Phase B).
* **Distributed & Spot Loads (`Load_3Ph`, 18 blocks + `master:fixed_load`, 7 blocks):** All 19 distributed loads are modeled at the exact midpoint (`L/2`) of their respective line segments, preserving `Y-Grounded`/`Delta` connections and `PQ` (`NP=0`), `I` (`NP=1`), and `Z` (`NP=2`) voltage dependencies, alongside all 6 spot loads (`830, 840, 844, 848, 860, 890`).
* **Voltage Regulators (`Reg_3Ph`, 2 blocks):** `RG10` (`814–850`, fixed taps `+12 / +5 / +5`) and `RG11` (`852–832`, fixed taps `+13 / +11 / +12`) matching the official IEEE power-flow solution.
* **Inline Transformer & Shunt Capacitors:** `XFM_1` (`0.5 MVA`, `24.9 / 4.16 kV`, `Y-Y` grounded, `R = 1.9%`, `X = 4.08%`) between buses `832–888`, and shunt capacitor banks at `844` (`300 kvar`) and `848` (`450 kvar`).
* **Simulation Settings:** Duration `1.0 s`, time step `50 µs`, sample step `250 µs`.

### Benchmark Comparison vs. Official IEEE 34-Node Report
Steady-state EMTDC results (`0.85 s ≤ t < 0.95 s`) compared against the official IEEE Distribution System Analysis Subcommittee radial power-flow summary:

#### Substation (`Bus 800`)

| Quantity | PSCAD (`IEEE_34_node.pscx`) | Official IEEE Benchmark | Difference |
| :--- | :---: | :---: | :---: |
| **Total Active Power (`P_800`)** | `2047.820 kW` | `2042.872 kW` | `+0.242%` |
| **Total Reactive Power (`Q_800`)** | `293.943 kvar` | `290.258 kvar` | `+1.270%` |
| **RMS Voltage (`Vrms_800`, L-L)** | `1.0503 pu` | `1.0500 pu` | `+0.0003 pu` |
| **Phase Currents (`Iabc_800`, RMS)** | `51.71 / 44.69 / 41.01 A` | `51.56 / 44.57 / 40.92 A` | `~ +0.2% to +0.3%` |

#### Bus Voltage Profile (`pu` L-G RMS)
Maximum per-phase voltage magnitude error across all 10 monitored buses: **`0.00098 pu`**.

| Bus | Base (`kV` L-L) | Phase A (`PSCAD` / `IEEE`) | Phase B (`PSCAD` / `IEEE`) | Phase C (`PSCAD` / `IEEE`) |
| :--- | :---: | :---: | :---: | :---: |
| **`814`** | `24.9` | `0.9463` / `0.9467` | `0.9943` / `0.9945` | `0.9891` / `0.9893` |
| **`850`** | `24.9` | `1.0172` / `1.0176` | `1.0254` / `1.0255` | `1.0200` / `1.0203` |
| **`822`** | `24.9` | `0.9890` / `0.9895` | — | — |
| **`852`** | `24.9` | `0.9575` / `0.9581` | `0.9676` / `0.9680` | `0.9633` / `0.9637` |
| **`832`** | `24.9` | `1.0353` / `1.0359` | `1.0342` / `1.0345` | `1.0356` / `1.0360` |
| **`844`** | `24.9` | `1.0300` / `1.0307` | `1.0287` / `1.0291` | `1.0306` / `1.0311` |
| **`848`** | `24.9` | `1.0303` / `1.0310` | `1.0287` / `1.0291` | `1.0309` / `1.0314` |
| **`840`** | `24.9` | `1.0296` / `1.0303` | `1.0283` / `1.0287` | `1.0303` / `1.0308` |
| **`888`** | `4.16` | `0.9988` / `0.9996` | `0.9979` / `0.9983` | `0.9994` / `1.0000` |
| **`890`** | `4.16` | `0.9157` / `0.9167` | `0.9229` / `0.9235` | `0.9169` / `0.9177` |

---

<a name="português"></a>
## Português

### Visão Geral
Este repositório contém a implementação completa no domínio do tempo em **PSCAD/EMTDC (v5.0.2)** do alimentador teste **IEEE 34 barras** (*IEEE 34 Node Test Feeder*, `24.9 kV` / `4.16 kV`, `60 Hz`) no arquivo **`IEEE_34_node.pscx`**.

O modelo foi construído integralmente no padrão **SI** (`m`, `Ω/km`, `µS/km`, `kV`, `kW`, `kvar`, `s`, `µs`), com diagrama unifilar contínuo seguindo a topologia clássica do IEEE 34 barras e utilizando **`138` nós elétricos ativos** (compatível com o limite de 200 nós da edição Educacional do PSCAD).

### Destaques da Modelagem
* **Fonte da Subestação (`Barra 800`):** Fonte trifásica ideal (`master:source_3`) mantida em **`1.05 pu`** (`26.145 kV` L-L RMS, `60 Hz`).
* **Linhas Trifásicas Desbalanceadas (`PI3_Unbal`, 36 seções):** Modelo Pi acoplado com as matrizes `3×3` exatas de impedância série (`Ω/km`) e admitância shunt/mútua (`µS/km`) das configurações `300` e `301`, com comprimentos em metros (`0.3048 m/ft`).
* **Ramais Monofásicos (`PI1_Line`, 15 seções + 6 `master:breakout`):** Modelos monofásicos exatos para as configurações `302` (Fase A), `303` (Fase B) e `304` (Fase B).
* **Cargas Distribuídas e Pontuais (`Load_3Ph`, 18 blocos + `master:fixed_load`, 7 blocos):** Todas as 19 cargas distribuídas são alocadas no ponto médio exato (`L/2`) de cada trecho, preservando conexões `Y-Aterrada`/`Delta` e modelos `PQ` (`NP=0`), `I` (`NP=1`) e `Z` (`NP=2`), além das 6 cargas pontuais (`830, 840, 844, 848, 860, 890`).
* **Reguladores de Tensão (`Reg_3Ph`, 2 blocos):** `RG10` (`814–850`, taps fixos `+12 / +5 / +5`) e `RG11` (`852–832`, taps fixos `+13 / +11 / +12`) conforme a solução oficial do IEEE.
* **Transformador e Bancos de Capacitores:** `XFM_1` (`0.5 MVA`, `24.9 / 4.16 kV`, `Y-Y` aterrado, `R = 1.9%`, `X = 4.08%`) entre `832–888`, e bancos de capacitores shunt em `844` (`300 kvar`) e `848` (`450 kvar`).
* **Parâmetros de Simulação:** Duração `1.0 s`, passo de integração `50 µs`, amostragem `250 µs`.

### Comparação com o Benchmark Oficial do IEEE 34 Barras
Resultados em regime permanente no EMTDC (`0.85 s ≤ t < 0.95 s`) comparados ao relatório oficial do *IEEE Distribution System Analysis Subcommittee*:

#### Subestação (`Barra 800`)

| Grandeza | PSCAD (`IEEE_34_node.pscx`) | Benchmark Oficial IEEE | Diferença |
| :--- | :---: | :---: | :---: |
| **Potência Ativa Total (`P_800`)** | `2047.820 kW` | `2042.872 kW` | `+0.242%` |
| **Potência Reativa Total (`Q_800`)** | `293.943 kvar` | `290.258 kvar` | `+1.270%` |
| **Tensão RMS (`Vrms_800`, L-L)** | `1.0503 pu` | `1.0500 pu` | `+0.0003 pu` |
| **Correntes por Fase (`Iabc_800`, RMS)** | `51.71 / 44.69 / 41.01 A` | `51.56 / 44.57 / 40.92 A` | `~ +0.2% a +0.3%` |

#### Perfil de Tensões (`pu` Fase-Terra RMS)
Erro máximo de magnitude de tensão por fase entre todas as 10 barras monitoradas: **`0.00098 pu`**.

| Barra | Base (`kV` L-L) | Fase A (`PSCAD` / `IEEE`) | Fase B (`PSCAD` / `IEEE`) | Fase C (`PSCAD` / `IEEE`) |
| :--- | :---: | :---: | :---: | :---: |
| **`814`** | `24.9` | `0.9463` / `0.9467` | `0.9943` / `0.9945` | `0.9891` / `0.9893` |
| **`850`** | `24.9` | `1.0172` / `1.0176` | `1.0254` / `1.0255` | `1.0200` / `1.0203` |
| **`822`** | `24.9` | `0.9890` / `0.9895` | — | — |
| **`852`** | `24.9` | `0.9575` / `0.9581` | `0.9676` / `0.9680` | `0.9633` / `0.9637` |
| **`832`** | `24.9` | `1.0353` / `1.0359` | `1.0342` / `1.0345` | `1.0356` / `1.0360` |
| **`844`** | `24.9` | `1.0300` / `1.0307` | `1.0287` / `1.0291` | `1.0306` / `1.0311` |
| **`848`** | `24.9` | `1.0303` / `1.0310` | `1.0287` / `1.0291` | `1.0309` / `1.0314` |
| **`840`** | `24.9` | `1.0296` / `1.0303` | `1.0283` / `1.0287` | `1.0303` / `1.0308` |
| **`888`** | `4.16` | `0.9988` / `0.9996` | `0.9979` / `0.9983` | `0.9994` / `1.0000` |
| **`890`** | `4.16` | `0.9157` / `0.9167` | `0.9229` / `0.9235` | `0.9169` / `0.9177` |
