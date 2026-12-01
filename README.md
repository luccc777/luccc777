<p align="center">
  <img src="assets/banner.jpeg" alt="Lucas Camargo de Souza, Computer Engineering" width="100%">
</p>

<h1 align="center">Hi, I'm Lucas 👋</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=2800&pause=900&color=2F81F7&center=true&vCenter=true&width=640&lines=Systems+Analyst+%40+Enerlab;Running+an+IoT+fleet+of+1%2C000%2B+edge+Linux+devices;Python+%C2%B7+GCP+%C2%B7+Terraform+%C2%B7+Docker;Deep+reinforcement+learning+research+%40+FIAP" alt="Systems Analyst at Enerlab · IoT fleet of 1,000+ edge Linux devices · Python, GCP, Terraform, Docker · Deep RL research at FIAP">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lucas-camargo-de-souza-6ba25b219/"><img src="https://img.shields.io/badge/LinkedIn-Lucas_Camargo_de_Souza-0A66C2?style=flat-square" alt="LinkedIn"></a>
  <a href="mailto:lucsouza7@gmail.com"><img src="https://img.shields.io/badge/Email-lucsouza7%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/S%C3%A3o_Paulo-Brazil-009739?style=flat-square" alt="São Paulo, Brazil">
</p>

---

### 🧑‍💻 About me

I'm a **Systems Analyst at Enerlab**, an energy-efficiency company in São Paulo, where I run the IoT platform behind **1,000+ edge Linux devices** that connect commercial buildings to the cloud. I'm also a **Computer Engineering student at FIAP** (GPA 9.59/10, graduating Dec 2027).

I like infrastructure that fixes itself, automation that removes manual work, and machine learning results that hold up after an audit.

- 🔭 **Now:** IoT platform on Google Cloud with Terraform, TimescaleDB and building protocols (BACnet, Modbus, LoRaWAN, MQTT)
- 🔬 **Research:** deep reinforcement learning for traffic-light control ([SmartTraffic](https://github.com/luccc777/smart-traffic-feira))
- 🤖 **Daily:** coding with AI agents and custom skills
- 🌱 **Learning:** Kubernetes and AWS
- 🌎 **Languages:** Portuguese (native), English (advanced, B2), Spanish (basic)
- ♟️ **Off the keyboard:** chess

---

### 💼 Experience

**Systems Analyst I** · Enerlab, energy efficiency · *Oct 2026 – present* · São Paulo (hybrid)
- Own the architecture and operations of the IoT platform: 1,000+ edge Linux devices (Raspberry Pi, balenaOS, ThingsBoard Gateway) that connect commercial buildings to the cloud.
- Provision infrastructure as code with Terraform on Google Cloud (Cloud Run, Pub/Sub, BigQuery, Cloud SQL) and monitor the fleet with Grafana dashboards.
- Model energy-meter time series in TimescaleDB (PostgreSQL) and integrate building equipment over BACnet, Modbus, LoRaWAN and MQTT.
- Run the platform's architecture review together with the tech lead, documenting each step.

**Development & DevOps Intern** · Enerlab · *Sep 2025 – Sep 2026*
- Built the GitHub Actions CI/CD pipeline that deploys every Docker Compose change to the fleet automatically, ending manual deploys.
- Designed the **Troubleshooting Container** (TypeScript/Bun, SQLite): a monitoring and auto-recovery daemon, running across the fleet, that spots failing gateways from their logs, brings them back and alerts the team on Slack.
- Wrote Python CLIs and infrastructure emulators to automate operations and testing.

**IT Infrastructure Intern** · FIAP · *Jul 2023 – May 2025*
- Automated lab maintenance with Python, PowerShell and VBScript, and supported students and staff (Active Directory, hardware, software).

---

### 🚀 Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/luccc777/smart-traffic-feira"><img src="assets/smarttraffic.png" alt="SmartTraffic at the fair: the neural network against a fixed timer on 12 traffic lights"></a>
      <h4>🚦 SmartTraffic: traffic lights run by deep RL</h4>
      <p>Undergraduate research at FIAP, as technical lead of a five-person team. A Double DQN with a graph attention network, written from scratch in PyTorch (no RL library) and trained in the SUMO traffic simulator.</p>
      <ul>
        <li><b>46.9% shorter queues</b> and 16.7% less time in the system than a coordinated green-wave plan, on 12 scenarios never seen in training (12 of 12, paired test p &lt; 0.001).</li>
        <li>Scaled to <b>70 traffic lights</b> in Vila Olímpia and Faria Lima (OpenStreetMap): 18.1% shorter network queue than fixed timing on 6 of 6 seeds, measured after auditing the simulator and fixing an artifact that inflated results.</li>
        <li>Live FastAPI + WebSocket dashboard and a physical scale model with floor projection, shown to the public at FIAP NEXT 2026.</li>
      </ul>
      <code>Python</code> <code>PyTorch</code> <code>SUMO</code> <code>FastAPI</code> <code>pandas</code> <code>SciPy</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/luccc777/decoy-desk"><img src="assets/decoy-desk.png" alt="Decoy Desk giving a red verdict for a trap repository"></a>
      <h4>🛡️ Decoy Desk: check the "take-home test" before you run it</h4>
      <p>Built for the Vultr Agent Rush hackathon. Fake recruiters send developers repos that steal keys the moment they are opened or installed. Decoy Desk checks who sent it, reads the code without running it, and returns a red, yellow or green verdict with the evidence.</p>
      <ul>
        <li>Sender checks from free public records: domain age and seizures (RDAP), Wayback Machine, DNS, Wikidata and the company's official job board.</li>
        <li>Language models trace suspicious code across files, but a fixed rules table decides the color, and every finding must quote code that really is in the repo.</li>
        <li>Hash-chained receipt log for every verdict; gVisor decoy sandbox behind an allowlisting proxy (in progress).</li>
      </ul>
      <code>Python</code> <code>FastAPI</code> <code>LLMs</code> <code>gVisor</code> <code>Vultr</code>
    </td>
  </tr>
</table>

**🌍 Open source:** [thingsboard/thingsboard-gateway#2099](https://github.com/thingsboard/thingsboard-gateway/pull/2099). Reading the code, I found the root cause of a race condition that duplicated telemetry in the gateway's SQLite storage under concurrency; the fix was merged by the maintainer.

---

### 🛠️ Tech stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=py,java,ts,bash,powershell,cpp&perline=10" alt="Python, Java, TypeScript, Bash, PowerShell, C++"></td>
  </tr>
  <tr>
    <td><b>Cloud & DevOps</b></td>
    <td><img src="https://skillicons.dev/icons?i=gcp,terraform,docker,githubactions,linux,grafana,raspberrypi,git&perline=10" alt="Google Cloud, Terraform, Docker, GitHub Actions, Linux, Grafana, Raspberry Pi, Git"></td>
  </tr>
  <tr>
    <td><b>Data & AI</b></td>
    <td><img src="https://skillicons.dev/icons?i=pytorch,postgres,sqlite,fastapi,flask,bun&perline=10" alt="PyTorch, PostgreSQL, SQLite, FastAPI, Flask, Bun"></td>
  </tr>
  <tr>
    <td><b>Learning</b></td>
    <td><img src="https://skillicons.dev/icons?i=kubernetes,aws&perline=10" alt="Kubernetes, AWS"></td>
  </tr>
</table>

Also: balenaOS · ThingsBoard · TimescaleDB · BigQuery · Cloud Run · Pub/Sub · MQTT · BACnet · Modbus · LoRaWAN · pandas · SciPy · SUMO

---

### 📫 Let's connect

<p>
  <a href="https://www.linkedin.com/in/lucas-camargo-de-souza-6ba25b219/"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn" height="40"></a>&nbsp;
  <a href="mailto:lucsouza7@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" alt="Email" height="40"></a>
</p>

Happy to talk about DevOps, IoT platforms, or deep RL.
