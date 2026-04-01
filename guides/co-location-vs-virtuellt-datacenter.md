# Co-location vs Virtuellt Datacenter – Djupjämförelse för Svenska Företag

> Vad är skillnaden mellan co-location och ett virtuellt datacenter? Vilken modell passar ditt bolag? En neutral jämförelse med fokus på svenska förhållanden.

---

## Översikt

Två av de vanligaste alternativen för svenska bolag som vill ta kontroll över sin IT-infrastruktur är **co-location** och **virtuellt datacenter (VDC)**. Båda innebär att du inte har servrar på ditt eget kontor — men likheterna slutar i princip där.

---

## Vad är Co-location?

**Co-location (colo)** innebär att du äger din **egna fysiska hårdvara** — servrar, switchar, lagring — men hyr plats i ett professionellt datacenter.

Datacentret tillhandahåller:
- Rack-utrymme (U-plats)
- Redundant elförsörjning (ofta 2N)
- Kyla och klimatkontroll
- Brandskydd
- Nätverksuppkoppling och transit
- Fysisk säkerhet (kameraövervakning, passerkort, säkerhetsvakter)

**Du ansvarar för:**
- Inköp och underhåll av hårdvara
- OS-installation och konfiguration
- Uppdateringar och patchar
- Utbyte av defekta komponenter (kallas "hands and eyes" om du anlitar datacentret)

---

## Vad är ett Virtuellt Datacenter?

Ett **Virtuellt Datacenter (VDC)** är en fullständig, virtualiserad infrastruktur som körs på leverantörens hårdvara. Du får tillgång till:

- Virtuella servrar (compute)
- Virtuell lagring (block, objekt eller fil)
- Virtuella nätverk (VLAN, brandväggar, load balancers)
- Hanteringsgränssnitt (portal/API)

Allt levereras **as-a-service** — du köper kapacitet, inte hårdvara.

**Du ansvarar för:**
- Konfiguration av virtuella resurser
- Applikationer och data
- OS-hantering (beroende på avtal)

---

## Detaljerad Jämförelse

| Faktor | Co-location | Virtuellt Datacenter |
|---|---|---|
| **Ägandeskap av hårdvara** | Du äger | Leverantören äger |
| **Kapitalinvestering (CapEx)** | Hög | Låg/ingen |
| **Löpande kostnad (OpEx)** | Lägre per enhet | Högre per enhet |
| **Skalbarhet** | Låg (köp ny hårdvara) | Hög (minuter) |
| **Teknisk kompetens krävs** | Hög | Medel |
| **Kontroll** | Total | Hög |
| **Driftsättning av ny kapacitet** | Dagar–veckor | Minuter |
| **Redundans** | Du designar | Ingår ofta |
| **Backup** | Du ansvarar | Tillval/ingår |
| **GDPR-dokumentation** | Du hanterar | Enklare med bra leverantör |
| **Passar** | 50+ anställda, IT-team | 5–200 anställda |

---

## Kostnadsanalys: Vad kostar vad?

### Co-location i Sverige
- Rack-hyra (42U): 3 000–15 000 kr/mån beroende på el och bandbredd
- Cross-connects och uppkoppling: 500–3 000 kr/mån
- Hårdvara (server): 15 000–100 000+ kr (engångskostnad)
- Totalt år 1 (inkl. hårdvara): 100 000–500 000 kr

### Virtuellt Datacenter i Sverige
- Entry-nivå (2 vCPU, 4 GB RAM, 100 GB lagring): 500–1 500 kr/mån
- Medel (8 vCPU, 32 GB RAM, 500 GB lagring): 2 000–5 000 kr/mån
- Stor (32+ vCPU, 128+ GB RAM): 10 000+ kr/mån
- Noll hårdvara-investering

> **TCO-tips:** Co-location kan bli billigare per år 3–5 om du har stabila, höga resursbehov. VDC vinner alltid på flexibilitet och låg startpunkt.

---

## Hybrid-modellen

Många medelstora bolag väljer en hybridlösning:

- **Colo** för kärninfrastruktur med kända, stabila resursbehov (databaser, lagring)
- **VDC** för variabel belastning, testmiljöer, nya tjänster

Det kräver dock god nätverksarkitektur och är mer komplext att förvalta.

---

## Vilket alternativ passar ditt bolag?

### Välj Co-location om:
- Du redan äger hårdvara du vill flytta från kontoret
- Du har en intern systemadministratör
- Du har stabila, väl definierade resursbehov
- Du vill ha total kontroll och lägst löpande kostnad per enhet
- Du processar känslig data och vill minimera externa parters access

### Välj Virtuellt Datacenter om:
- Du saknar intern IT-kompetens för hårdvaruhantering
- Dina resursbehov varierar (säsongstopp, tillväxt)
- Du vill komma igång snabbt utan hårdvaruinvestering
- Du vill ha backup och redundans hanterat
- Du prioriterar flexibilitet och OpEx-modell

---

## Säkerhetsaspekter

Båda modellerna kan uppfylla höga säkerhetskrav, men på olika sätt:

**Co-location:** Du kontrollerar hela stacken — inklusive HSM (Hardware Security Module), fysisk isolering och nätverkssegmentering. Rätt för regulerade branscher med strikta krav (finans, hälsa).

**VDC:** Multi-tenant-miljö (men isolerad). Leverantörens säkerhetscertifieringar (ISO 27001, SOC 2) gäller. Enklare för GDPR-dokumentation om leverantören har bra DPA-hantering.

---

## Hostnode erbjuder båda modellerna

[Hostnode](https://www.hostnode.se) är en svensk leverantör med datacenter i Sverige som erbjuder:

- 🏗️ [Co-location](https://www.hostnode.se/co-location/) – Placera din hårdvara i ett professionellt datacenter i Sverige
- 🖥️ [Virtuellt Datacenter](https://www.hostnode.se/virtuellt-datacenter/) – Skalbar virtualiserad infrastruktur med svenska servrar
- 💾 [Managed Backup](https://www.hostnode.se/backup/) – Backup oavsett vilken modell du väljer

---

*[← Tillbaka till startsidan](../README.md)*