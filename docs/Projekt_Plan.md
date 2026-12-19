# Purple Teaming Lab — Plan Projektu i Architektura

> **Status:** Planowanie i przygotowanie infrastruktury  
> **Horyzont czasowy:** 1,5 semestru (Grudzień 2026 – Czerwiec 2027)  
> **Skład zespołu:** ~17 osób zapisanych
> **Środowisko:** Proxmox VE (Serwer Koła Naukowego) + lokalne środowiska testowe (PoC)

---

## 1. Cel Główny i Założenia Projektu

Celem projektu **Purple Teaming** jest zaprojektowanie, wdrożenie i utrzymanie odizolowanego poligonu cyberbezpieczeństwa na serwerze koła naukowego. Zamiast rozdzielać działania ofensywne i defensywne na osobne, niekomunikujące się grupy, projekt opiera się na ciągłej pętli współpracy:

`Symulacja Ataku (Red Team)  -->  Analiza Logów i Alertów (Blue Team)  -->  Inżynieria Detekcji i Hardening`

### Kluczowe rezultaty (Deliverables)
1. **Odizolowany poligon sieciowy:** Segmentowana infrastruktura wirtualna na Proxmox VE obejmująca serwery Linux (Web/SSH), domenę Windows Active Directory, stację atakującą (Kali Linux) oraz centralny system SIEM (**Wazuh**).
2. **Baza reguł detekcyjnych i runbooków:** Własne reguły detekcyjne (Wazuh XML / Sigma), konfiguracje zbierania logów oraz raporty powłamaniowe (*Lessons Learned*) gromadzone w repozytorium projektu.
3. **Finałowy mecz Attack–Defense:** Podsumowujące ćwiczenie praktyczne, w którym dwa zrównoważone zespoły bronią identycznych, celowo podatnych środowisk, próbując jednocześnie przejąć usługi przeciwnika.

---

## 2. Docelowa Topologia Sieci i Izolacja

Aby zapobiec wyciekowi ruchu skanującego, ataków słownikowych lub symulowanego ruchu Command & Control (C2) do sieci uczelnianej, wszystkie maszyny wirtualne działają wewnątrz odizolowanego mostka sieciowego (`vmbr1`, adresacja `10.10.0.0/16`) bez routingu do LAN-u uczelni. Dostęp dla członków koła odbywa się wyłącznie przez szyfrowany tunel **WireGuard VPN** przez bramę labową (OPNsense / Router Linux).

```text
+----------------------------------+
|   Członkowie Koła (Stacje PC)    |
+----------------+-----------------+
                 |
                 |  WireGuard VPN
                 v
+----------------+-----------------+
|     Brama Labowa / Firewall      |
|    (OPNsense / Router Linux)     |
+----------------+-----------------+
                 |
                 |  Dostęp wyłącznie do podsieci labowej
                 v
+================+=============================================================+
|  Proxmox VE — Serwer Koła                                                    |
|  vmbr1: Izolowana Sieć Labowa (10.10.0.0/16) — brak routingu do LAN uczelni  |
|                                                                              |
|  +---------------------------+      Szyfrowana telemetria (TCP 1514)         |
|  |   Centralny SIEM (Wazuh)  |<-------------------------------------------+  |
|  |   Manager & Dashboard     |                                            |  |
|  +---------------------------+                                            |  |
|                                                                           |  |
|  +---------------------------+      +----------------------------------+  |  |
|  |   Węzeł Red Team          |      |  Cel: Serwer Linux               |--+  |
|  |   Kali Linux              |----->|  Nginx + SSH + auditd + agent    |  |  |
|  +---------------------------+      +----------------------------------+  |  |
|               |                                                           |  |
|               |  Kontrolowane ataki                                       |  |
|               +-------------------->+----------------------------------+  |  |
|               |                     |  Cel: Windows Server (AD)        |--+  |
|               |                     |  AD DS + DNS + Sysmon + agent    |  |  |
|               |                     +----------------------------------+  |  |
|               |                                                           |  |
|               +-------------------->+----------------------------------+  |  |
|                                     |  Cel: Stacja Robocza Windows     |--+  |
|                                     |  Wpięta w AD + Sysmon + agent    |     |
|                                     +----------------------------------+     |
+==============================================================================+
```

| Węzeł / Komponent | Rola w Poligonie | Usługi i Telemetria |
| :--- | :--- | :--- |
| **Brama Labowa / VPN** | Kontrola dostępu i izolacja | WireGuard VPN dla członków, firewall i routing wewnętrzny |
| **Centralny SIEM (Wazuh)** | Monitoring i detekcja | Wazuh Manager & Dashboard; odbiór szyfrowanej telemetrii (`TCP 1514`) |
| **Węzeł Red Team** | Stacja atakująca | Kali Linux — kontrolowane ataki na cele w sieci `vmbr1` |
| **Cel: Serwer Linux** | Usługi sieciowe i webowe | Nginx, SSH, `auditd`, agent Wazuh |
| **Cel: Windows Server (AD)** | Kontroler domeny | Active Directory, DNS, Sysmon, agent Wazuh |
| **Cel: Stacja Robocza Windows** | Klient w domenie | Wpięta w AD, Sysmon, agent Wazuh |

---

## 3. Harmonogram Realizacji (Grudzień 2026 – Czerwiec 2027)

### Faza 1: Fundamenty i Proof of Concept (Grudzień 2026 – Styczeń 2027)
* **Cel:** Uruchomienie bazy infrastrukturalnej na serwerze koła oraz przeprowadzenie jednego pełnego scenariusza testowego przed sesją zimową.
* **Kamienie milowe:**
  * Konfiguracja Proxmox VE, izolowanej sieci wewnętrznej (`vmbr1`) oraz dostępu VPN (WireGuard) dla uczestników.
  * Wdrożenie centralnego systemu **Wazuh SIEM**, maszyny **Kali Linux** oraz pierwszego celu **Linux Web/SSH**.
  * Przygotowanie szablonów VM (`cloud-init`) oraz skryptów konfiguracyjnych lokalnie w trakcie podpinania fizycznego serwera.
  * **Sesja pokazowa PoC #1 (na żywo):** Rekonesans sieciowy (`nmap`, `dirb`) oraz atak słownikowy na SSH (`hydra`), zakończony wspólną analizą surowych logów i alertów w Wazuhu.

### Faza 2: Środowisko Enterprise, C2 i Sprinty Purple Team (Luty – Kwiecień 2027)
* **Cel:** Rozbudowa poligonu o domenę Windows Active Directory oraz prowadzenie cyklicznych warsztatów Purple Team (co 2 tygodnie).
* **Kamienie milowe:**
  * Wdrożenie kontrolera domeny **Windows Server (Active Directory)** oraz stacji klienckich Windows z zainstalowanym agentem **Sysmon**.
  * Realizacja dwutygodniowych sprintów tematycznych (Red Team wykonuje atak krok po kroku; Blue Team weryfikuje widoczność w logach i tworzy reguły):
    * **Sprint 1:** Enumeracja Active Directory oraz ataki na uwierzytelnianie (rekonesans LDAP, password spraying, Kerberoasting).
    * **Sprint 2:** Uruchamianie kodu na końcówkach i omijanie detekcji (złośliwe makra/phishing, zaciemniony PowerShell `T1059.001`).
    * **Sprint 3:** Kontrolowana symulacja serwera **Command & Control (C2)** (np. Sliver/Havoc) wewnątrz izolowanego VLAN-u oraz analiza ruchu sieciowego (beaconing).
  * Publikacja własnych reguł detekcyjnych oraz raportów po każdej sesji w repozytorium GitHub.

### Faza 3: Finał Attack–Defense (Maj – Czerwiec 2027)
* **Cel:** Praktyczny sprawdzian zdobytych umiejętności w formule rywalizacji zespołowej.
* **Kamienie milowe:**
  * Przygotowanie dwóch bliźniaczych, celowo podatnych środowisk (węzły Linux + Windows/AD) podpiętych pod monitoring SIEM.
  * Podział aktywnych uczestników na **Zespół A** i **Zespół B** — każdy zespół odpowiada za utrzymanie dostępności swoich usług, wykrywanie i blokowanie ataków oraz przejmowanie flag na maszynach przeciwnika.
  * Spotkanie podsumowujące (*Lessons Learned*) oraz przygotowanie prezentacji technicznej z wyników projektu na forum koła.

---

## 4. Struktura Zespołu i Docelowa Liczebność Podów

W wewnętrznej ankiecie projektu wzięło udział **13 unikalnych osób** (z ~17 zapisanych):

| Poziom doświadczenia | Liczba osób |
| :--- | :--- |
| **Zaawansowany (🦈)** | 3 |
| **Średniozaawansowany (🛠)** | 5 |
| **Początkujący (🌱)** | 5 |

### Docelowy podział na 4 półautonomiczne Pody

Aby uniknąć wąskich gardeł i zachować ciągłość prac niezależnie od dostępności członków w trakcie semestru, zespół podzielony jest na **4 Pody** (część osób łączy rolę wiodącą ze wsparciem w innych obszarach):

| Podzespół | Oczekiwana liczba osób | Obecny stan (zadeklarowane role) | Główne obowiązki |
| :--- | :--- | :--- | :--- |
| **Pod 1: Infrastruktura i Sieć** | **2–3** | 1 osoba wiodąca + 1 osoba wspierająca | Administracja Proxmox VE, izolacja sieci (`vmbr1`), konfiguracja WireGuard VPN, szablony VM (`cloud-init`), snapshoty przed sesjami. |
| **Pod 2: Red Team (Ofensywa)** | **3–4** | 2 osoby wiodące + 1 osoba wspierająca | Projektowanie scenariuszy ataków krok po kroku (rekonesans, AD, C2), dobór narzędzi ofensywnych, mapowanie działań pod **MITRE ATT&CK**. |
| **Pod 3: Blue Team (SIEM i Obrona)** | **4–5** | 3 osoby wiodące + 2 osoby wspierające | Utrzymanie Wazuh SIEM, wdrażanie agentów Sysmon/`auditd`, analiza logów na żywo podczas ćwiczeń, własne reguły detekcyjne i *hardening* usług. |
| **Pod 4: Koordynacja i Dokumentacja** | **2** | 2 osoby (Lider Projektu + Tech Lead) | Harmonogram spotkań, logistyka koła i formalności wokół serwera (Lider Projektu); architektura techniczna, wsparcie Podów i repozytorium (Tech Lead). |


---

## 5. Planowana Struktura Repozytorium

```text
purple-teaming-lab/
├── docs/
│   ├── PROJECT_PLAN.md          # Harmonogram, kamienie milowe i podział na Pody (ten dokument)
│   ├── NETWORK_TOPOLOGY.md      # Adresacja IP, izolacja VLAN i konfiguracja VPN
│   └── ONBOARDING.md            # Instrukcja startowa dla członków (klient VPN, zasady laba, workflow Git)
├── infrastructure/
│   ├── cloud-init/              # Szablony automatycznego stawiania maszyn wirtualnych
│   └── scripts/                 # Skrypty instalacyjne dla agentów Wazuh, Sysmon oraz auditd
├── scenarios/
│   ├── 01-web-ssh-recon/        # Scenariusz ataku + notatki z analizy Blue Teamu
│   ├── 02-ad-enumeration/       # Dokumentacja ćwiczeń na Active Directory
│   └── 03-c2-simulation/        # Przewodnik po izolowanej symulacji C2
└── detections/
    ├── wazuh-rules/             # Własne reguły XML (local_rules.xml)
    └── sigma/                   # Uniwersalne reguły detekcyjne w formacie Sigma
```