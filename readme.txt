# RABBIT HOLLOW CYBER LAB
## SPACE EDITION 2.0

**macOS | Apple Silicon & Intel**

Rabbit Hollow Cyber Lab je automatizační instalační skript, který připraví na macOS vlastní pracovní prostředí pro vývoj softwaru, kybernetickou bezpečnost, AI, síťovou analýzu, digitální forenziku a bezpečnostní výzkum.

Jeho cílem je vytvořit přehlednou základnu pro každodenní práci v kybernetickém světě bez nutnosti ručně vytvářet jednotlivé složky a instalovat základní vývojové nástroje.

---

## 1. CO PROGRAM DĚLÁ

Po spuštění skript automaticky:

- Vytvoří kompletní pracovní adresář Rabbit Hollow Cyber Lab na ploše.
- Připraví 17 tematicky rozdělených projektových složek.
- Zkontroluje verzi macOS a architekturu procesoru.
- Zkontroluje dostupnost Homebrew.
- Pokusí se nainstalovat dostupné vývojové a bezpečnostní nástroje.
- Připraví prostředí pro Node.js, TypeScript a Python.
- Vytvoří spouštěcí soubory pro vybrané aplikace.
- Připraví odkazy na bezpečnostní dokumentaci a vzdělávací platformy.
- Vygeneruje vlastní webový Command Center dashboard.
- Provede závěrečnou kontrolu dostupnosti nástrojů.
- Vytvoří instalační report a provozní log.

## 2. CO SE INSTALUJE

### Vývoj a programování
- Git
- GitHub CLI
- Node.js
- Python
- Go
- TypeScript
- TSX
- pnpm
- Vite
- ESLint
- Prettier

### Kybernetická bezpečnost a analýza
- Nmap
- Wireshark
- ShellCheck
- ripgrep
- jq
- yq

### Terminál a systémové nástroje
- tmux
- htop
- fd
- bat
- uv

### Grafické aplikace
- Visual Studio Code
- Wireshark
- Docker Desktop
- Postman

Instalace probíhá prostřednictvím Homebrew. Pokud Homebrew není dostupný, skript na tuto skutečnost upozorní a pokračuje podle dostupných možností.

## 3. JAK PROGRAM SPUSTIT

### Krok 1 – Uložení souboru

Ulož soubor:

rabbit-hollow-macos-space-edition-v2(1).sh

Například do složky Stažené soubory (Downloads).

### Krok 2 – Otevření terminálu

Na macOS otevři aplikaci Terminal.

Najdeš ji přes Spotlight:

Command (⌘) + mezerník → Terminal.

### Krok 3 – Přechod do složky

Pokud máš soubor ve Stažených souborech, zadej:

    cd ~/Downloads

### Krok 4 – Povolení spuštění

Zadej:

    chmod +x "rabbit-hollow-macos-space-edition-v2(1).sh"

Tím souboru přidělíš oprávnění ke spuštění.

### Krok 5 – Spuštění instalace

Zadej:

    ./rabbit-hollow-macos-space-edition-v2\(1\).sh

Alternativně můžeš použít:

    bash "rabbit-hollow-macos-space-edition-v2(1).sh"

Po spuštění se zobrazí Rabbit Hollow Cyber Lab – Space Edition 2.0.

Instalace a kontroly následně proběhnou automaticky.

**Poznámka:** Během instalace může Homebrew požadovat potvrzení nebo administrátorské oprávnění. Je nutné mít připojení k internetu.

## 4. KDE NAJDEŠ VÝSLEDEK

Po dokončení instalace bude kompletní prostředí umístěno na ploše:

    ~/Desktop/RabbitHollow Cyber Lab/

Hlavní součásti:

- 00 - COMMAND CENTER – hlavní ovládací dashboard.
- 01 - DEVELOPMENT – vývoj softwaru.
- 02 - TYPESCRIPT & JAVASCRIPT – JavaScript a TypeScript.
- 03 - TERMINAL & SHELL – terminál a shell scripting.
- 04 - PYTHON & AI – Python, AI a automatizace.
- 05 - KALI LINUX – prostor pro Kali Linux.
- 06 - WEB & API SECURITY – bezpečnost webových aplikací a API.
- 07 - NETWORK SECURITY – síťová bezpečnost.
- 08 - DIGITAL FORENSICS – digitální forenzika.
- 09 - DECEPTION & THREAT HUNTING – honeypoty a threat hunting.
- 10 - AI SECURITY – bezpečnost AI systémů.
- 11 - FRAMEWORKS – bezpečnostní standardy a metodiky.
- 12 - DOCUMENTATION – dokumentace a odborné zdroje.
- 13 - RESEARCH – výzkum a experimenty.
- 14 - REPORTS – výsledné reporty.
- 15 - LABS – experimentální laboratoře.
- 16 - LOGS – provozní záznamy.

## 5. COMMAND CENTER

Hlavní dashboard se nachází zde:

    00 - COMMAND CENTER/index.html

Po dokončení instalace se automaticky pokusí otevřít ve výchozím prohlížeči.

Jedná se o lokální HTML rozhraní, ze kterého lze přecházet do jednotlivých částí pracovního prostředí.

## 6. INSTALAČNÍ LOGY A REPORTY

Skript průběžně zaznamenává průběh instalace.

**Hlavní log:**

    ~/Desktop/RabbitHollow Cyber Lab/Logs/bootstrap.log

Obsahuje časové záznamy, informace o instalaci, varování a případné chyby.

**Instalační report:**

    ~/Desktop/RabbitHollow Cyber Lab/INSTALLATION-REPORT.txt

Obsahuje:
- Stav instalace.
- Verzi macOS.
- Architekturu procesoru.
- Kontrolu jednotlivých komponent.
- Počet úspěšných kontrol.
- Počet chyb a varování.
- Umístění hlavního logu.

Pokud instalace skončí neočekávanou chybou, skript se pokusí vytvořit report se stavem INTERRUPTED.

## 7. BEZPEČNOST A CHOVÁNÍ SKRIPTU

Rabbit Hollow Space Edition je navržen jako opakovatelný bootstrap instalační skript.

Důležité vlastnosti:

- Nepotřebuje měnit systémová nastavení Wiresharku.
- Nespouští automaticky síťové skenování.
- Nespouští Docker Engine.
- Neprovádí automatickou konfiguraci Kali Linuxu.
- Používá vlastní pracovní adresář.
- Zaznamenává průběh instalace.
- Kontroluje dostupnost instalovaných nástrojů.

Instalace softwaru prostřednictvím Homebrew přesto provádí změny v systému. Před spuštěním doporučujeme zkontrolovat obsah skriptu a instalovat pouze software, kterému důvěřuješ.

## 8. POŽADAVKY

- macOS.
- Apple Silicon nebo Intel.
- Doporučený systém macOS 13 nebo novější.
- Připojení k internetu.
- Homebrew (pokud není nainstalovaný, skript na to upozorní).
- Dostatek volného místa pro instalované aplikace a nástroje.

## 9. VERZE

**Projekt:** Rabbit Hollow Cyber Lab  
**Edice:** Space Edition  
**Verze:** 2.0.0  
**Platforma:** macOS  
**Architektury:** ARM64 / x86_64  
**Typ:** Automatizovaný bootstrap a konfigurace pracovního prostředí

---

RABBIT HOLLOW CYBER LAB  
DEVELOPMENT | SECURITY | AI | FORENSICS

*Build your own security workspace.*