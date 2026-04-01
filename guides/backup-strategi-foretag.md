# Backupstrategi för Företag – Komplett Guide

> Hur du bygger en professionell backup-strategi för din server och VPS-miljö i Sverige. Täcker 3-2-1-regeln, RTO/RPO, automatisering och GDPR-krav på säkerhetskopiering.

---

## Varför de flesta backuplösningar är otillräckliga

Att ha en backup är inte samma sak som att ha en **fungerande** backup. De vanligaste felen:

- Backup lagras på **samma server** som den ursprungliga datan
- Backup testas **aldrig** — tills katastrofen inträffar
- Kryptering saknas — backupen är ett säkerhetshål i sig
- Retention (historik) är för kort för att täcka ransomware-attacker
- Ingen dokumenterad **återställningsplan**

Statistik: Upp till **60% av SME-bolag** som drabbas av allvarlig dataförlust lägger ned inom 6 månader.

---

## 3-2-1-regeln – Branschstandarden

Den enklaste och mest beprövade modellen för backupstrategi:

```
3 kopior av all data
2 olika lagringsmedier
1 kopia offsite (geografiskt separat)
```

**Praktiskt exempel:**
- Kopia 1: Primär server/VPS (live-data)
- Kopia 2: Backup på separat lokal lagring (NAS, extern disk)
- Kopia 3: Offsite backup i annat datacenter eller molntjänst

> För extra säkerhet mot ransomware: lägg till en **"air-gapped"** kopia (frånkopplad från nätverket) — detta kallas ibland 3-2-1-1-regeln.

---

## RTO och RPO – De två viktigaste måtten

Innan du väljer backuplösning måste du definiera:

### RPO – Recovery Point Objective
**"Hur gammal får datan vara vid en återställning?"**

- RPO = 24h → Du accepterar att förlora upp till ett dygns arbete
- RPO = 1h → Du behöver backup varje timme
- RPO = 0 → Du behöver realtidsreplikering (dyrt)

### RTO – Recovery Time Objective
**"Hur lång tid får återställningen ta?"**

- RTO = 4h → Du behöver kunna vara igång igen inom 4 timmar
- RTO = 24h → Du accepterar en dags driftstopp
- RTO = 15 min → Du behöver en hot-standby-lösning

> **Tips:** Prata med verksamhetsledningen om vad ett driftstopp faktiskt kostar per timme. Det motiverar rätt backupinvestering.

---

## Backuptyper – Vad passar dig?

| Typ | Hur det fungerar | Lagringsbehov | Återställningstid |
|---|---|---|---|
| **Full backup** | Kopierar allt varje gång | Stor | Snabb |
| **Inkrementell** | Kopierar bara ändringar sedan senaste backup | Liten | Längre |
| **Differentiell** | Kopierar ändringar sedan senaste FULLA backup | Medel | Medel |
| **Snapshot** | Ögonblicksbild av hela systemet | Varierar | Mycket snabb |

**Rekommendation för SME:** Daglig inkrementell backup + veckovis full backup + månadsvis arkivering.

---

## Backup och GDPR

Glöm inte att dina backuper innehåller personuppgifter och därmed lyder under GDPR. Det innebär:

- **Kryptering** av all backup-data (AES-256 minimum)
- **Åtkomstkontroll** – vem kan se och återställa backuper?
- **Retention-policy** – backuper ska inte sparas längre än nödvändigt
- **Rätt till radering** – om en kund begär att deras data raderas gäller det även backuper
- **Geografisk begränsning** – offsite backup bör också lagras inom EU

---

## Automatisering – Backup som faktiskt körs

Manuell backup körs sällan. Automatisera med:

### Linux/VPS (cron + rsync)
```bash
# Daglig inkrementell backup med rsync
0 2 * * * rsync -avz --delete /var/www/ backup@backup-server:/backups/$(date +%Y-%m-%d)/
```

### Databas-backup (MySQL/MariaDB)
```bash
# MySQL-dump med komprimering
0 1 * * * mysqldump -u root -p[lösenord] --all-databases | gzip > /backup/mysql-$(date +%Y%m%d).sql.gz
```

### WordPress-backup
Använd plugins som UpdraftPlus eller BackWPup med automatisk offsite-lagring till krypterat molnlager.

---

## Testa din backup – Det kritiska steget

En backup du aldrig testat är som ett brandsläckare du aldrig kollat. Schema för testning:

- **Månadsvis:** Återställ en enstaka fil och verifiera innehållet
- **Kvartalsvis:** Återställ en hel databas i testmiljö
- **Årsvis:** Genomför full disaster recovery-övning (återställ hela servern)

Dokumentera varje test: datum, vad som testades, tid det tog, eventuella problem.

---

## Checklista: Backup för VPS och server i Sverige

- [ ] Backup-policy dokumenterad med definierat RPO och RTO
- [ ] 3-2-1-regeln implementerad
- [ ] Offsite backup lagras i Sverige/EU
- [ ] All backup-data krypteras (AES-256)
- [ ] Automatisering konfigurerad – ingen manuell backup
- [ ] Retention-policy definierad (t.ex. 30 dagar daglig, 12 månader månadsvis)
- [ ] Backup-logg övervakas och larmar vid fel
- [ ] Återställning testats och dokumenterats
- [ ] GDPR-DPA med backup-leverantören finns
- [ ] Rutiner för radering av personuppgifter i backup finns

---

## Managed Backup – När du inte vill sköta det själv

Om du vill ha professionell backup utan att hantera infrastrukturen själv erbjuder [Hostnode Managed Backup](https://www.hostnode.se/backup/) en färdig lösning med:

- Automatisk daglig backup med svenska servrar
- Kryptering och åtkomstkontroll
- Enkel återställning via webbgränssnitt
- GDPR-DPA ingår
- Kompatibelt med deras [Virtuella Datacenter](https://www.hostnode.se/virtuellt-datacenter/)

---

## Externa resurser

- [ENISA – Backup best practices](https://www.enisa.europa.eu) – EU:s cybersäkerhetsbyrå
- [MSB – Informationssäkerhet](https://www.msb.se) – Myndigheten för samhällsskydd och beredskap
- [3-2-1-1-0 Backup Rule](https://www.veeam.com/blog/321-backup-rule.html) – Veeam's moderna variant av 3-2-1

---

*[← Tillbaka till startsidan](../README.md)*