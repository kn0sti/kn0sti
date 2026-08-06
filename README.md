<div align="center">

# Konsti · `kn0sti`

**Ich baue kleine Werkzeuge, die echte Probleme lösen — und hoste sie selbst.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)

</div>

```console
$ whoami --verbose

    ┌────────────────────────┐   kn0sti@github
    │ [::::::::]   (o)   vps │   ─────────────────────────────────────────
    ├────────────────────────┤   Name ......  Konsti
    │ [::::::::]   (o)   pve │   Sprachen ..  Python · TypeScript · C# · Kotlin · Bash
    ├────────────────────────┤   Editor ....  VS Code + Claude Code im Terminal
    │ [::::::::]   (o) esp32 │   Läuft auf .  1× Ubuntu-VPS · 1× Proxmox-Heimserver
    └────────────────────────┘   Nebenbei ..  ESP32, Breadboard, Lötkolben

$ echo $MOTTO
"Läuft es nach einem Reboot immer noch? Dann ist es fertig."
```

---

## `systemctl status kn0sti.projects`

| | Projekt | Was es tut | Stack |
|---|---|---|---|
| 🟢 | **PreisChecker** | Telegram-Bot: Einkaufsliste reinschicken, pro Artikel kommt der günstigste Discounter der Woche zurück — inklusive „alles bei einem Markt"-Vergleich und Mengenrechnung. | Python · systemd · LLM |
| 🟢 | **ServerChecker** | Meldet Serverstörungen sofort per Telegram, dazu ein Gesundheitsbericht jeden Morgen um 08:00. Reines Bash über systemd-Timer — kein Dauerprozess, 0 MB im Leerlauf. | Bash · systemd |
| 🟡 | **PCB Workbench** | Browser-Werkzeug für Mehrplatinen-Systeme: Platine fotografieren, Bauteile per Vision-Modell erkennen lassen, Netze verdrahten, Doku fällt hinten raus. | SvelteKit · TypeScript |
| 🟢 | **Lagerbox** | Inventarsystem für Lagerboxen und Elektronikkram, mit Fuzzy-Suche, die Tippfehler und Synonyme verzeiht. | React · Express · Prisma |
| 🟢 | **SpassPlätze** | REST-API + Android-App zum Finden von Spielplätzen und Freizeitorten. Schulprojekt — aber eins, das wirklich deployt ist und läuft. | .NET 9 · C# · Kotlin · MariaDB |
| 🟢 | **Orivan** | Fünf Vhosts auf einer 1,8-GB-Kiste: API, Landingpage, Friseurseite, Fitness-Spring-Boot-App — alle mit TLS und reboot-fest. | nginx · certbot · systemd |
| ⚪ | **Kleinkram** | Lampen-Inventur, [Crawler_Remote](https://github.com/kn0sti/Crawler_Remote), kwsoftware, Code-Challenges in Python. Nicht jedes Projekt muss groß sein. | verschiedenes |

> Die meisten dieser Repos sind privat. Wenn dich eins davon interessiert — frag einfach.

---

## `uptime` — wo das alles läuft

**VPS · Ubuntu 24.04, 2 vCPU, 1,8 GB RAM**
nginx + certbot, systemd-Units statt pm2, MariaDB, .NET, PHP-FPM, fail2ban.
Nach einer gründlichen Aufräumaktion: freier RAM von 654 auf 1021 MB, journald von 3,9 GB auf 200 MB gedeckelt, alle acht Dienste kommen nach einem Reboot von allein wieder hoch.

**Heimserver „pve" · Proxmox VE auf einem i5-4570**
Unprivilegierte LXC-Container für AdGuard Home (netzweiter DNS-Filter, IPv6 inklusive) und Uptime Kuma. Angebunden über WLAN, weil kein Kabel liegt — also NAT-Bridge plus eigenes Portforwarding-Skript statt der einfachen Lösung.

Was mich dabei Stunden gekostet hat, steht als Notiz in den Repos: dass Express 5 `req.body` als `undefined` liefert statt als leeres Objekt. Dass `OnFailure=` sehr wohl feuert, auch bei `Restart=always`. Dass WLAN-Stromsparmodus aus 2 ms Latenz 100 ms macht. Dass OpenSSH bei `PasswordAuthentication` die **erste** Fundstelle gewinnen lässt, nicht die letzte.

---

## `cat ~/.toolbox` — KI gehört bei mir dazu

**[Claude](https://claude.com/claude-code)** ist mein Hauptwerkzeug beim Bauen — Claude Code direkt im Terminal, für Refactorings, Deploys und lange Debug-Sessions. Nicht als Autopilot, sondern als jemand, der mitdenkt und dem ich auf die Finger schaue.

**GLM** läuft produktiv mit: `glm-4.6` zerlegt im PreisChecker Freitext-Einkaufslisten in saubere Suchbegriffe („fettarme Milch" → „Milch"), `glm-4.6v` übernimmt in PCB Workbench die Bauteilerkennung auf Platinenfotos.

Kein Blindflug dabei: Tests grün, Deploy geprüft, danach `systemctl is-active`. Ein Modell schreibt Code — verantworten muss ich ihn.

---

## `git log --stat` — Sprachen über alle 17 Repos (auch die privaten)

```text
TypeScript   43.0 %  ██████████████████████
Svelte       17.5 %  █████████
Python       10.2 %  █████
HTML          7.8 %  ████
Kotlin        6.6 %  ███
C#            4.4 %  ██
CSS           3.7 %  ██
PHP           2.9 %  █
Shell         2.0 %  █
JavaScript    1.8 %  █
```

**734 Beiträge im letzten Jahr** — 635 Commits, 46 Pull Requests, 36 Issues, 17 neue Repos.

---

## Achievements

<div align="center">

<img src="https://github.githubassets.com/images/modules/profile/achievements/pull-shark-default.png" width="78" alt="Pull Shark" />&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.githubassets.com/images/modules/profile/achievements/pair-extraordinaire-default.png" width="78" alt="Pair Extraordinaire" />&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://github.githubassets.com/images/modules/profile/achievements/yolo-default.png" width="78" alt="YOLO" />

**Pull Shark** · **Pair Extraordinaire** · **YOLO**

<sub><i>Ja, auch YOLO. Manchmal muss es eben abends um elf noch auf den Server.</i></sub>

</div>

---

## `ls ~/hobbys`

🔌 **ESP32 & Breadboard** — bei Software zuhause, bei Hardware Anfänger und genau deshalb neugierig
🔧 **Platinen, Löten, verstehen wollen, was da eigentlich passiert**
🖥️ **Homelab & Selfhosting** — lieber auf eigenem Blech als in fremder Cloud
🤖 **Automatisieren, was zweimal passiert** — meistens landet es als systemd-Timer
🛒 **Preise vergleichen**, bis ein Bot es besser kann als ich

---

<div align="center">
<sub>Gebaut mit Neugier, Kaffee und zu vielen offenen Terminal-Tabs.</sub>
</div>
