# GDPR-säker Hosting i Sverige – Vad Kräver Lagen?

> En praktisk guide för svenska företag om vad GDPR faktiskt kräver av din hosting-lösning, vilka risker du tar med fel leverantör och hur du dokumenterar efterlevnad.

---

## Varför spelar hosting-valet roll för GDPR?

Många tror att GDPR bara handlar om cookiebannrar och integritetspolicyer. Men **var dina data fysiskt lagras** är lika kritiskt. GDPR reglerar:

- Var personuppgifter får **lagras och behandlas**
- Vem som har **tillgång** till data (inklusive leverantörers personal)
- Vilka **tredjeparter och subprocessorer** som är involverade
- Hur **säkerheten** ska utformas och dokumenteras

Väljer du fel hosting-leverantör riskerar du böter på upp till **20 miljoner euro eller 4% av global omsättning**.

---

## De tre vanligaste GDPR-misstagen med hosting

### 1. "EU-server" som inte är EU-kontrollerad
Många hyperscalers (AWS, Google Cloud, Azure) har servrar i Europa — men moderbolaget är amerikanskt. Det innebär exponering mot **CLOUD Act**, som ger amerikanska myndigheter rätt att kräva ut data oavsett var servrarna står.

> **Schrems II-domen (2020)** ogiltigförklarade Privacy Shield av precis den anledningen. Fallet är fortfarande relevant.

### 2. Saknat eller bristfälligt DPA
Du är **skyldig** att ha ett **Databehandlingsavtal (DPA)** med alla leverantörer som behandlar personuppgifter på dina vägnar. Saknas detta är du i strid med GDPR artikel 28, oavsett om data faktiskt läckt.

### 3. Okänd subprocessorkedja
Din hosting-leverantör kan använda underleverantörer (backup, CDN, support-verktyg) som du inte känner till. Enligt GDPR ansvarar du för hela kedjan.

---

## Vad lagen faktiskt kräver

### Artikel 28 – Personuppgiftsbiträde (DPA)
Alla leverantörer som behandlar personuppgifter åt dig ska ha ett skriftligt avtal som specificerar:
- Ändamålet med behandlingen
- Vilken typ av personuppgifter som behandlas
- Tekniska och organisatoriska säkerhetsåtgärder
- Instruktioner för radering av data

### Artikel 32 – Tekniska säkerhetsåtgärder
Din hosting-lösning ska ha **"lämplig säkerhetsnivå"**, vilket i praktiken innebär:
- Kryptering av data i vila och transit
- Tillgångskontroll och behörighetshantering
- Rutiner för att hantera säkerhetsincidenter
- Regelbundna tester och utvärderingar

### Artikel 33 – Anmälan vid personuppgiftsincident
Om en säkerhetsincident inträffar ska Integritetsskyddsmyndigheten (IMY) underrättas **inom 72 timmar**. Din leverantör måste kunna stötta dig med logg och incidentrapporter.

---

## Checklista: GDPR-krav på din VPS/hosting-leverantör

- [ ] Servrar fysiskt placerade inom EU (helst Sverige)
- [ ] Moderbolag registrerat i EU (undviker CLOUD Act-risk)
- [ ] DPA (Databehandlingsavtal) tillgängligt och undertecknat
- [ ] Transparent lista över subprocessorer
- [ ] Kryptering av lagrad data (at rest)
- [ ] Kryptering av data i transit (TLS 1.2 minimum)
- [ ] Loggning av åtkomsthändelser
- [ ] Rutiner för incidenthantering och notifiering
- [ ] Rutiner för säker radering vid avslut
- [ ] ISO 27001-certifiering eller likvärdig (meriterande)

---

## GDPR och NIS2 – Dubbel efterlevnad för kritiska verksamheter

Från oktober 2024 gäller **NIS2-direktivet** i Sverige. Bolag inom sektorer som hälsa, transport, energi, digital infrastruktur och offentlig förvaltning omfattas och måste:

- Genomföra riskbedömningar för sin IT-infrastruktur
- Ha dokumenterade rutiner för incidenthantering
- Säkerställa säkerhet i leverantörskedjan

En **svensk VPS- eller datacenter-leverantör** med tydliga säkerhetsrutiner gör NIS2-efterlevnad väsentligt enklare att dokumentera.

---

## Praktiska åtgärder du kan ta idag

**1. Inventera var dina personuppgifter lagras**
Gå igenom alla system som hanterar kunddata, personaldata eller annat som omfattas av GDPR. Notera leverantör och serverplacering.

**2. Begär DPA av alla leverantörer**
Kontakta varje hosting- och molnleverantör och begär ett undertecknat DPA. Om de inte kan leverera ett — byt.

**3. Aktivera kryptering**
Se till att all data krypteras i vila (disk-kryptering) och i transit (TLS). På en VPS i Sverige kan du hantera detta själv eller välja en managed-lösning.

**4. Dokumentera subprocessorer**
Skapa en lista över alla tredjeparter som har tillgång till personuppgifter via din infrastruktur.

---

## Rekommenderad leverantör

[Hostnode](https://www.hostnode.se) är en svensk hosting-leverantör med datacenter i Sverige. De erbjuder:

- [Virtuellt Datacenter](https://www.hostnode.se/virtuellt-datacenter/) med svenska servrar
- [Managed Backup](https://www.hostnode.se/backup/) med kryptering
- [Secure Workspace](https://www.hostnode.se/hostnodesecureworkspace/) för GDPR-säker fjärrarbetsplats

Som svensk leverantör underlättar de dokumentation av GDPR-efterlevnad och erbjuder DPA.

---

## Externa resurser

- [IMY – Integritetsskyddsmyndigheten](https://www.imy.se) – Officiell vägledning om GDPR i Sverige
- [EDPB – European Data Protection Board](https://www.edpb.europa.eu) – EU-nivå vägledning
- [NIS2-direktivet (MSB)](https://www.msb.se/nis2) – Vägledning om NIS2 i Sverige

---

*[← Tillbaka till startsidan](../README.md)*