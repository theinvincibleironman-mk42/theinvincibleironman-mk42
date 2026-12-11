### 💻 About Me

![](https://komarev.com/ghpvc/?username=logictinkerer&label=PROFILE+VIEWS)

```python

from dataclasses import dataclass
from enum import Enum, auto
from typing import Final


class SystemStatus(Enum):
    ONLINE = auto()
    IN_DEVELOPMENT = auto()
    CLASSIFIED = auto()


@dataclass(frozen=True)
class Project:
    designation: str
    codename: str
    status: SystemStatus
    repository: str


class IronUnlimited:
    """
    IRON UNLIMITED
    Advanced Research & Development
    Personnel: Gareth // MK42
    """

    GITHUB: Final = (
        "https://github.com/theinvincibleironman-mk42/"
    )

    def __init__(self):
        self.identity = {
            "name": "Gareth",
            "alias": "The Invincible Iron Man",
            "designation": "MK42",
            "division": "Advanced Research & Development",
            "clearance": "LEVEL 7",
        }

        self.expertise = (
            "Computer Networking",
            "Network Security",
            "Network Operations",
            "Network Automation",
        )

        self.directives = (
            "Engineer beyond conventional limitations.",
            "Automate what shouldn't require human intervention.",
            "Secure everything. Assume nothing.",
            "If it doesn't exist, build it.",
        )

        self.arc_reactor = {
            "power_source": "Python",
            "intelligence": "Engineering",
            "operating_mode": "Continuous Innovation",
            "limitations": None,
        }

        self.projects = (
            Project(
                "MK-I",
                "ARENA",
                SystemStatus.ONLINE,
                "Arena-Chat-App",
            ),
            Project(
                "MK-II",
                "STELLAR STREAM",
                SystemStatus.ONLINE,
                "Stellar-Stream",
            ),
            Project(
                "MK-III",
                "EXTREMIS",
                SystemStatus.IN_DEVELOPMENT,
                "Extremis",
            ),
        )

    def initialize(self) -> None:
        print("=" * 62)
        print("             I R O N   U N L I M I T E D")
        print("             ADVANCED RESEARCH & DEVELOPMENT")
        print("=" * 62)

        print("\n[ PERSONNEL IDENTIFICATION ]")

        for key, value in self.identity.items():
            print(f"{key.upper():<16} :: {value}")

        print("\n[ PERSONAL LOG ]")
        print(
            "Well, hello there. I'm Gareth.\n"
            "The Invincible Iron Man, if we're being formal.\n\n"
            "I have a habit of turning complicated problems "
            "into interesting engineering projects.\n"
            "Networks, security, automation. You know, "
            "the usual Tuesday afternoon.\n\n"
            "They call it overengineering.\n"
            "I call it having standards."
        )

    def run_diagnostics(self) -> None:
        print("\n[ ARC REACTOR // SYSTEM DIAGNOSTICS ]")

        for system, value in self.arc_reactor.items():
            status = value if value is not None else "UNDEFINED"
            print(f"{system.upper():<20} :: {status}")

        print("\n[ TECHNICAL SPECIALIZATIONS ]")

        for skill in self.expertise:
            print(f"  [+] {skill}")

    def display_directives(self) -> None:
        print("\n[ PRIMARY DIRECTIVES ]")

        for index, directive in enumerate(
            self.directives, start=1
        ):
            print(f"  {index:02d}. {directive}")

    def access_lab(self) -> None:
        print("\n[ IRON UNLIMITED // PROJECT ARCHIVE ]")

        for project in self.projects:
            print(
                f"\n  DESIGNATION : {project.designation}"
                f"\n  CODENAME    : {project.codename}"
                f"\n  STATUS      : {project.status.name}"
                f"\n  SOURCE      : "
                f"{self.GITHUB}{project.repository}"
            )

    def activate_helen(self) -> None:
        print("\n[ HELEN // ARTIFICIAL INTELLIGENCE ]")
        print("HELEN: Good morning, sir.")
        print("HELEN: All systems are operational.")
        print("HELEN: Three projects are on your radar.")
        print("GARETH: Only three? I'm losing my touch.")
        print("HELEN: Shall I be concerned, sir?")
        print("GARETH: Not even slightly.")

    def execute(self) -> None:
        self.initialize()
        self.run_diagnostics()
        self.display_directives()
        self.access_lab()
        self.activate_helen()

        print("\n" + "=" * 62)
        print("HELEN  : All systems nominal, sir.")
        print("GARETH : Naturally.")
        print("STATUS : INVENTION IN PROGRESS.")
        print("=" * 62)


if __name__ == "__main__":
    iron_man = IronUnlimited()
    iron_man.execute()

```
## 🐍 I am a Pythonista and a Pythoneer

<div align="center">
    <img src="https://techstack-generator.vercel.app/python-icon.svg" alt="Python Logo" width="65" height="65" />
</div>

Python is just another tool in the workshop. The real fun begins when you start building things nobody thought possible.
I don't chase perfection. I engineer it. And if something breaks? Well, that's just an opportunity for an upgrade. 💻


## 🛠️ Computational Core 

### Network Infrastructure
![SonicWall](https://img.shields.io/badge/SonicWall-005BAC?style=for-the-badge&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Juniper](https://img.shields.io/badge/Juniper-003366?style=for-the-badge&logo=juniper&logoColor=white)
![F5 Networks](https://img.shields.io/badge/F5-FF0000?style=for-the-badge)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Load Balancing](https://img.shields.io/badge/Load_Balancing-4B9DEA?style=for-the-badge)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)


### Network Configuration Tools
![Netcat](https://img.shields.io/badge/Netcat-000000?style=for-the-badge&logoColor=white)
![CMD](https://img.shields.io/badge/CMD-0078D6?style=for-the-badge&logo=windows-terminal&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-012456?style=for-the-badge&logo=powershell&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Putty](https://img.shields.io/badge/PuTTY-000000?style=for-the-badge&logo=putty&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet_Tracers-0078D7?style=for-the-badge&logo=cisco&logoColor=white)
![Notepad++](https://img.shields.io/badge/Notepad++-90E59C?style=for-the-badge&logo=notepadplusplus&logoColor=black)
![Clonezilla](https://img.shields.io/badge/Clonezilla-000000?style=for-the-badge&logoColor=white)
![Fiddler](https://img.shields.io/badge/Fiddler-FF5722?style=for-the-badge&logoColor=white)


### Network Security
![Fortinet](https://img.shields.io/badge/Fortinet-EE3124?style=for-the-badge&logo=fortinet&logoColor=white)
![Palo Alto Networks](https://img.shields.io/badge/Palo_Alto_Networks-FF6C00?style=for-the-badge)
![SonicWall](https://img.shields.io/badge/SonicWall-007ACC?style=for-the-badge&logoColor=white)
![pfSense](https://img.shields.io/badge/pfSense-4B7BBF?style=for-the-badge)
![OpenVPN](https://img.shields.io/badge/OpenVPN-005C85?style=for-the-badge)
![WireGuard](https://img.shields.io/badge/WireGuard-8CC84B?style=for-the-badge)


### Network Monitoring & Analysis
![Wireshark](https://img.shields.io/badge/Wireshark-0062AC?style=for-the-badge&logo=wireshark&logoColor=white)
![Nagios](https://img.shields.io/badge/Nagios-6F0F3D?style=for-the-badge)
![Zabbix](https://img.shields.io/badge/Zabbix-EC1C24?style=for-the-badge)
![Nmap](https://img.shields.io/badge/Nmap-9B0000?style=for-the-badge)
![SolarWinds](https://img.shields.io/badge/SolarWinds-FF7A00?style=for-the-badge&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=for-the-badge&logo=datadog&logoColor=white)


### Protocols & DNS
![DNS](https://img.shields.io/badge/DNS-Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![TCP](https://img.shields.io/badge/TCP-000000?style=for-the-badge)
![BGP](https://img.shields.io/badge/BGP-003366?style=for-the-badge&logoColor=white)
![OSPF](https://img.shields.io/badge/OSPF-0073CF?style=for-the-badge&logoColor=white)
![EIGRP](https://img.shields.io/badge/EIGRP-FF6F00?style=for-the-badge&logoColor=white)


### Programming Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=java&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Assembly x86 - MASM](https://img.shields.io/badge/x86_Assembly-MASM-000000?style=for-the-badge)


### Machine Learning
![NLTK](https://img.shields.io/badge/NTLK-000000?style=for-the-badge&logo=nltk&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit_learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)


### GUI Development
![Tkinter](https://img.shields.io/badge/Tkinter-4B8BBE?style=for-the-badge&logo=python&logoColor=white)
![PyQt](https://img.shields.io/badge/PyQt-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Turtle](https://img.shields.io/badge/Turtle-0089D6?style=for-the-badge&logo=python&logoColor=white)
![Kivy](https://img.shields.io/badge/Kivy-7A7A7A?style=for-the-badge&logo=kivy&logoColor=white)


### Database Management
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Microsoft SQL Server](https://img.shields.io/badge/Microsoft_SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)


### Embedded Systems and IoT
![Arduino IDE](https://img.shields.io/badge/Arduino_IDE-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Tinkercad](https://img.shields.io/badge/Tinkercad-01BC88?style=for-the-badge&logo=tinkercad&logoColor=white)
![Fritzing](https://img.shields.io/badge/Fritzing-7B0042?style=for-the-badge&logo=fritzing&logoColor=white)


### Web Development Frameworks
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)





