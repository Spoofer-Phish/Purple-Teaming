# Purple Teaming Lab

Odizolowany poligon cyberbezpieczeństwa koła naukowego zbudowany na **Proxmox VE**. Projekt łączy działania ofensywne (Red Team) i defensywne (Blue Team) w jednej pętli współpracy:

```text
Symulacja ataku (Red Team) -> Analiza logów i alertów (Blue Team) -> Reguły detekcyjne i hardening
```

> **Status:** Planowanie i przygotowanie infrastruktury (horyzont: grudzień 2026 – czerwiec 2027)

## O projekcie

Celem projektu jest postawienie od zera segmentowanego środowiska laboratoryjnego na serwerze koła naukowego oraz praktyczne przećwiczenie pełnego cyklu wykrywania i obsługi incydentów — od prostego rekonesansu, przez ataki na Active Directory i symulację C2, aż po finałowe ćwiczenie **Attack–Defense** między dwoma zespołami.

### Główne elementy środowiska

* **Wirtualizacja i sieć:** Proxmox VE, odizolowany mostek sieciowy (`vmbr1`, `10.10.0.0/16`) bez routingu do sieci uczelnianej oraz dostęp przez **WireGuard VPN**.
* **Monitoring (SIEM):** Centralny **Wazuh** (Manager + Dashboard) zbierający szyfrowaną telemetrię (`TCP 1514`).
* **Węzły docelowe:** Serwer Linux (`Nginx`, `SSH`, `auditd`), kontroler domeny **Windows Server** (Active Directory, DNS, `Sysmon`) oraz stacja robocza Windows wpięta w domenę (`Sysmon`).
* **Węzeł ofensywny:** Maszyna **Kali Linux** wykorzystywana do kontrolowanych symulacji ataków.

## Harmonogram (1,5 semestru)

| Faza                                 | Okres                        | Główny cel                                                                                                                         |
| :----------------------------------- | :--------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| **Faza 1: Fundamenty i PoC**         | Grudzień 2026 – Styczeń 2027 | Proxmox, izolacja sieci, VPN, Wazuh, cel Linux + Kali i pierwsza sesja pokazowa (recon + brute-force SSH).                         |
| **Faza 2: Enterprise, C2 i sprinty** | Luty – Kwiecień 2027         | Dodanie Active Directory i Sysmona oraz dwutygodniowe sprinty Purple Team (AD, PowerShell, izolowane C2).                          |
| **Faza 3: Finał Attack–Defense**     | Maj – Czerwiec 2027          | Rywalizacja dwóch zespołów na bliźniaczych, celowo podatnych środowiskach z monitoringiem SIEM i podsumowanie (*Lessons Learned*). |

## Podział zespołu

Zespół podzielony jest na 4 półautonomiczne podzespoły (Pody), aby utrzymać ciągłość prac niezależnie od wahań dostępności w trakcie semestru:

* **Pod 1: Infrastruktura i Sieć** (2–3 osoby) — Proxmox VE, izolacja `vmbr1`, WireGuard VPN, szablony `cloud-init`, snapshoty.
* **Pod 2: Red Team** (3–4 osoby) — scenariusze ataków, narzędzia ofensywne, symulacja C2, mapowanie pod MITRE ATT&CK.
* **Pod 3: Blue Team / SIEM** (3–4 osoby) — Wazuh, agenty Sysmon/auditd, analiza logów, reguły detekcyjne i *hardening*.
* **Pod 4: Koordynacja i Dokumentacja** (2 osoby) — organizacja prac, formalności wokół serwera oraz spójność techniczna repozytorium.

## Dokumentacja i planowana struktura repozytorium

* **[`docs/PROJECT_PLAN.md`](docs/PROJECT_PLAN.md)** — szczegółowy harmonogram, architektura i podział zadań.
* `docs/NETWORK_TOPOLOGY.md` *(planowane)* — adresacja IP, izolacja sieci i konfiguracja WireGuard VPN.
* `docs/ONBOARDING.md` *(planowane)* — instrukcja startowa dla członków koła.

```text
purple-teaming-lab/
├── README.md
├── docs/
│   ├── PROJECT_PLAN.md
│   ├── NETWORK_TOPOLOGY.md
│   └── ONBOARDING.md
├── infrastructure/
│   ├── cloud-init/              # Szablony automatycznego stawiania VM
│   └── scripts/                 # Skrypty instalacyjne (Wazuh, Sysmon, auditd)
├── scenarios/
│   ├── 01-web-ssh-recon/        # Scenariusz ataku + analiza Blue Teamu
│   ├── 02-ad-enumeration/       # Ćwiczenia na Active Directory
│   └── 03-c2-simulation/        # Izolowana symulacja C2
└── detections/
    ├── wazuh-rules/             # Własne reguły XML (local_rules.xml)
    └── sigma/                   # Reguły detekcyjne w formacie Sigma
```

## Zasady bezpieczeństwa

Wszystkie scenariusze ofensywne, skany oraz symulacje C2 są wykonywane wyłącznie wewnątrz odizolowanej sieci laboratoryjnej (`vmbr1`) na potrzeby dydaktyczne koła naukowego. Wszelkie testy poza wyznaczonym środowiskiem lub bez jawnej zgody właściciela infrastruktury są niedozwolone.