<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <img src="assets/header-light.svg" alt="Syed Muqriz, industrial automation: Siemens PLC, SCADA and industrial networks" width="100%" />
</picture>

<br />

I build control programs for Siemens S7-1500 and test what happens when things go wrong: a stop in the middle of a movement, a jammed part, a blocked sensor.

Industrial Electronic Automation student at UniMAP, CGPA 3.96. Before that, two years of machine maintenance in semiconductor production at Carsem.

**Looking for a 12-month industrial internship in automation engineering.** [LinkedIn](https://www.linkedin.com/in/syeddmuqriz-work/) · [sdmqrz@gmail.com](mailto:sdmqrz@gmail.com)

## Selected work: 21 factory scenes in ladder logic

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

**[factoryio-scene-solutions](https://github.com/syedmuqriz/factoryio-scene-solutions)** has a PLC program for every built-in scene of Factory I/O, from one conveyor to this warehouse. It holds 469 ladder networks and 133 live tests, all with written results. The clips play at 3 times the real speed.

### One detail: stopping a stacker crane

The crane gets a cell number and drives there by itself. If the program only stops its own steps, the crane still drives on to its cell after Stop. Target 0 means "stay where you are", so one network sends 0 while the scene is stopped:

```text
Network 30: Hold the crane after a stop

[/"sRun"] ----- ( "sStep" == 15, 60, 100, 110 or 150 ) ----- [ MOVE 0 -> "TargetPosition" ]
```

After Start, the active step sends the cell number again and the crane finishes its trip. [See the full program](https://github.com/syedmuqriz/factoryio-scene-solutions/tree/main/21-automated-warehouse)

## Rules in these programs

- **One writer for each output.** If a motor runs, there is one place to look.
- **A stop needs a new Start.** Releasing the E-stop moves nothing.
- **Reset clears the fault, never moves the machine.**
- **A fault has a code, a cause and an action** in the documentation.

## More projects

| Project | What it does | Built with |
| :--- | :--- | :--- |
| **Festo MPS 203 line** | Three stations work as one line: distributing, joining, sorting. Live dashboard for counts and faults. Started as a lab exercise. | S7-1500, S7-GRAPH, PROFINET, Node-RED |
| **Smart table tennis bat** | Recognises forehand, backhand and smash on the bat itself. Team of two. **Gold, Ekspo Rekacipta UniMAP 2026.** | Arduino Nano 33 BLE, Edge Impulse, C++ |
| **ASTRA go-kart centre** | Network and dashboard design with VLANs, routing, firewall and RFID. | Cisco Packet Tracer, JavaScript |

## Tools

**Control** TIA Portal V16, S7-1500, LAD, S7-GRAPH, SCL, WinCC<br />
**Simulation** Factory I/O, S7-PLCSIM Advanced<br />
**Networks and IIoT** PROFINET, Node-RED, RFID, Cisco Packet Tracer<br />
**Software** C++, Python, JavaScript, SQL, Git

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
