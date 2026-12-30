<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <img src="assets/header-light.svg" alt="Syed Muqriz, industrial automation: Siemens PLC, SCADA and industrial networks" width="100%" />
</picture>

<br />

**Automation student at UniMAP · CGPA 3.96 · 2 years in machine maintenance at Carsem**

**Looking for a 12-month industrial internship in automation engineering**

## Featured work

<table width="100%">
<tr>
<td width="33%"><a href="https://github.com/syedmuqriz/factoryio-scene-solutions/tree/main/21-automated-warehouse"><img src="assets/clip-warehouse.gif" alt="Stacker crane storing pallets in a rack" width="100%" /></a></td>
<td width="33%"><a href="https://github.com/syedmuqriz/factoryio-scene-solutions/tree/main/16-pick-and-place-xyz"><img src="assets/clip-pick-place.gif" alt="Three-axis arm placing boxes on pallets" width="100%" /></a></td>
<td width="33%"><a href="https://github.com/syedmuqriz/factoryio-scene-solutions/tree/main/20-production-line"><img src="assets/clip-machining.gif" alt="Two robots loading two machining centers" width="100%" /></a></td>
</tr>
<tr>
<td align="center"><b>Automated warehouse</b><br />Stacker crane, first in first out</td>
<td align="center"><b>Pick and place XYZ</b><br />Three analog axes</td>
<td align="center"><b>Production line</b><br />Two machines in parallel</td>
</tr>
</table>

**[21 Factory I/O scenes in ladder logic](https://github.com/syedmuqriz/factoryio-scene-solutions)** · 469 networks · 133 live tests

## More projects

- **Festo MPS 203 line** · three stations with a live dashboard
- **Smart table tennis bat** · Gold, Ekspo Rekacipta UniMAP 2026
- **ASTRA go-kart centre** · network and dashboard design

## Tools

`TIA Portal` `S7-1500` `LAD` `S7-GRAPH` `SCL` `WinCC` `Factory I/O` `PLCSIM Advanced` `PROFINET` `Node-RED` `Packet Tracer` `C++` `Python` `JavaScript` `SQL`

<details>
<summary><b>How I stop a stacker crane, and my programming rules</b></summary>

<br />

The crane gets a cell number and drives there by itself. If the program only stops its own steps, the crane still drives on to its cell after Stop. Target 0 means "stay where you are", so one network sends 0 while the scene is stopped:

```text
Network 30: Hold the crane after a stop

[/"sRun"] ----- ( "sStep" == 15, 60, 100, 110 or 150 ) ----- [ MOVE 0 -> "TargetPosition" ]
```

After Start, the active step sends the cell number again and the crane finishes its trip. [See the full program](https://github.com/syedmuqriz/factoryio-scene-solutions/tree/main/21-automated-warehouse)

- **One writer for each output.** If a motor runs, there is one place to look.
- **A stop needs a new Start.** Releasing the E-stop moves nothing.
- **Reset clears the fault, never moves the machine.**
- **A fault has a code, a cause and an action** in the documentation.

</details>

<details>
<summary><b>Experience, education and training</b></summary>

<br />

**Production Line Technician, Carsem (M-Site), Ipoh** · Sep 2022 to Sep 2024<br />
Preventive and corrective maintenance, troubleshooting of mechanical, electrical and pneumatic faults, machine setup and calibration.

**B.Tech (Hons) Industrial Electronic Automation, UniMAP** · Oct 2024 to present<br />
CGPA 3.96, Dean's List for 4 semesters.

**Diploma in Electronic Technology, Kolej Vokasional Seri Manjung** · Oct 2020 to Sep 2022<br />
CGPA 3.79.

**Siemens and Festo training, in progress or waiting for the certificate**

- Siemens: TIA-PRO1, TIA-SERVE1, TIA-SERVE2, TIA-WCCS (WinCC SCADA), DI-INTROC
- Festo: Applied PLC Programming of I4.0 Learning System, Modular PLC Programming of MPS 203

</details>

---

**Contact:** [LinkedIn](https://www.linkedin.com/in/syeddmuqriz-work/) · [syeddmuqriz@gmail.com](mailto:syeddmuqriz@gmail.com)
