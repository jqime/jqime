<h1 align="center">Jaime Muñoz Sánchez</h1>

<p align="center">
  <strong>Cloud &amp; DevOps · Linux, Automation &amp; Security</strong><br>
  Madrid, Spain
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jaime-mu%C3%B1oz-0780032b4/">LinkedIn</a> ·
  <a href="https://app.notion.com/p/Jaime-Mu-oz-S-nchez-13edfd61a87280e3bb64c6231fe66f37">Portfolio</a> ·
  <a href="mailto:jaimemunz03@gmail.com">Email</a> ·
  <a href="https://www.credly.com/users/jaime-munoz-sanchez">Credly</a>
</p>

My background is in systems and network administration. I worked on Linux security and automation during my internship at **CDS, an HPE Company**. I hold the **Microsoft Azure Fundamentals** certification and am currently studying multicloud engineering and DevOps at **Tajamar**. My personal project focuses on monitoring and data recovery on ARM64 hardware.

## [Edge Security Agent](https://github.com/jqime/edge-sec-agent)

![Single-board computer, monitoring signal and database recovery](assets/edge-systems.svg)

I built and deployed this **Python and Bash** agent on an **Orange Pi Zero 3** with 4 GB of RAM running DietPi. I use it to monitor a single Linux host and recover its local history. It tracks failed SSH logins, listening ports, CPU temperature and memory use.

- **Automation.** I run the agent as a systemd service. Timers trigger a health check every two minutes and a backup every hour.
- **Observability.** The Flask API exposes Prometheus metrics. Separate probes check whether the web process responds and whether SQLite is ready.
- **Recovery.** A restore can stop after replacing the reports but before updating SQLite. A maintenance lock and a persistent marker keep the agent from reading mismatched data.
- **Testing.** The [recovery tests](https://github.com/jqime/edge-sec-agent/blob/main/tests/test_maintenance.py) interrupt a restore and check the recovered rows and files. GitHub Actions runs them on x86_64 and ARM64.

[Quick start](https://github.com/jqime/edge-sec-agent#quick-start) · [Architecture&nbsp;(ES)](https://github.com/jqime/edge-sec-agent/blob/main/docs/ARCHITECTURE.md) · [Recovery&nbsp;(ES)](https://github.com/jqime/edge-sec-agent/blob/main/docs/RECOVERY_RUNBOOK.md) · [CI runs](https://github.com/jqime/edge-sec-agent/actions/workflows/ci.yml)

## SecOps & Infrastructure Internship

**CDS, an HPE Company** · CDS RACE Experience<br>
Las Rozas de Madrid, Spain · Mar–May 2026

- Automated Debian 13 server hardening tasks with **Ansible and AWX**.
- Configured firewall rules in **OPNsense** and inspected traffic with Suricata IPS.
- Used UFW, Fail2Ban and auditd to harden Linux hosts and audit system activity.
- Helped maintain and monitor **Kubernetes (K3s)** clusters with Traefik Ingress.
- Worked with distributed telemetry systems over 5G.

## Education & Credentials

**Tajamar** · September 2026–present<br>
Máster de Ingeniería MultiCloud & DevOps<br>
Training programme supported by a scholarship from **Fundación Alfonso Martín Escudero**.

**DigitechFP** · 2024–2026<br>
Técnico Superior en Administración de Sistemas Informáticos en Red (ASIR), a higher vocational qualification in systems and network administration.

- **Certification earned** · Microsoft Certified: Azure Fundamentals (AZ-900)
- **Certificate programmes** · Google Cybersecurity Professional Certificate and IBM SkillsBuild Cybersecurity Certificate
- **Lab tools** · Wireshark and the Elastic Stack
- **Current focus** · Microsoft Azure administration
