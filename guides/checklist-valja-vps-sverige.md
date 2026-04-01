# Checklista: Välja VPS-leverantör i Sverige – 20 Punkter

> Innan du skriver på kontraktet med en VPS-leverantör i Sverige — gå igenom dessa 20 punkter. Sparar dig tid, pengar och potentiella GDPR-problem.

---

## Del 1: Infrastruktur och driftssäkerhet

**1. Servrar fysiskt i Sverige**
Fråga specifikt: "I vilken stad och vilket datacenter körs mina servrar?" Kräv ett konkret svar — inte "inom EU". Servrar i Sverige ger lägst latens och tydligast GDPR-dokumentation.

**2. Datacenter-certifieringar**
Kontrollera att datacentret har relevanta certifieringar:
- [ ] ISO 27001 (informationssäkerhet)
- [ ] ISO 22301 (kontinuitetshantering)
- [ ] Tier III eller Tier IV-klassning (driftsäkerhet)

**3. Uptime-garanti (SLA)**
- [ ] Minst 99,9% uptime garanterat i SLA
- [ ] Vad händer om SLA bryts? (kompensation, kreditering)
- [ ] Historik – fråga om driftstopp de senaste 12 månaderna

**4. Redundans**
- [ ] Redundant elförsörjning (UPS + dieselaggregat)
- [ ] Redundant nätverksuppkoppling (minst 2 uppströmleverantörer)
- [ ] Redundant kyla

**5. Nätverksprestanda**
- [ ] Vilka uppstreamsleverantörer används?
- [ ] DDoS-skydd ingår (minst 10 Gbps filtrering)
- [ ] Bandbreddsgräns eller burst-kapacitet?

---

## Del 2: GDPR och juridik

**6. Databehandlingsavtal (DPA)**
- [ ] DPA finns och är undertecknat
- [ ] DPA specificerar ändamål, datatyper och säkerhetsåtgärder
- [ ] Rutiner för radering av data vid avslut finns

**7. Moderbolagets jurisdiktion**
- [ ] Moderbolaget registrerat inom EU?
- [ ] Inga band till USA (risk för CLOUD Act)?
- [ ] Ägarstruktur transparent?

**8. Subprocessorer**
- [ ] Lista över alla subprocessorer tillgänglig
- [ ] Alla subprocessorer inom EU?
- [ ] Aviseras du om ändringar i subprocessorlistan?

**9. Datalokalitet**
- [ ] Garanteras att backup inte lämnar Sverige/EU?
- [ ] Support-personal med tillgång till data — var sitter de?

**10. Incidenthantering**
- [ ] Rutiner för att notifiera dig vid dataintrång?
- [ ] Tidsram (måste klara GDPR:s 72-timmarskrav)?
- [ ] Incidentlogg tillgänglig för dig?

---

## Del 3: Tekniska funktioner

**11. Virtualiserings-teknologi**
- [ ] Vilken hypervisor? (KVM, VMware, Hyper-V)
- [ ] Full virtualisering (mer isolering) eller container-baserat?
- [ ] Garanterade resurser (ej "burstable" om du behöver konsistens)

**12. Lagringsprestanda**
- [ ] NVMe eller SSD? (NVMe rekommenderas för databaser)
- [ ] IOPS-garanti?
- [ ] RAID-konfiguration?

**13. Backup**
- [ ] Automatisk daglig backup ingår — eller är det tillval?
- [ ] Backup lagras offsite/i annat datacenter?
- [ ] Hur lång retention-period?
- [ ] Hur lång tid tar en återställning?

**14. Snapshots**
- [ ] Kan du ta manuella snapshots?
- [ ] Inkluderas i priset eller kostar det extra?

**15. Nätverk och IP**
- [ ] Antal inkluderade IP-adresser?
- [ ] IPv6 stöds?
- [ ] Kan du få dedikerat subnät?

---

## Del 4: Support och hanterbarhet

**16. Supportkanaler och svarstider**
- [ ] Support på svenska?
- [ ] Supporttider (24/7 eller kontorstid)?
- [ ] Garanterad svarstid för kritiska ärenden?
- [ ] Supportkanal: telefon, chat, ticket?

**17. Kontrollpanel**
- [ ] Webbgränssnitt för att hantera din VPS?
- [ ] API-access för automatisering?
- [ ] Möjlighet att starta om, återinstallera och se statistik?

**18. Skalbarhet**
- [ ] Kan du uppgradera RAM/CPU utan driftstopp?
- [ ] Kan du migrera till ett [virtuellt datacenter](https://www.hostnode.se/virtuellt-datacenter/) när du växer?
- [ ] Prismodell vid skalning?

---

## Del 5: Kommersiella villkor

**19. Bindningstid och uppsägning**
- [ ] Månadsvis eller årsvis bindning?
- [ ] Vad är uppsägningstiden?
- [ ] Vad händer med din data efter avslut?

**20. Priset – vad ingår egentligen?**
Kolla att priset du ser inkluderar:
- [ ] Backup (ingår det eller är det tillval?)
- [ ] DDoS-skydd
- [ ] Support
- [ ] Bandbredd
- [ ] Licenser (Windows kostar extra)

---

## Summering

En bra VPS-leverantör i Sverige ska kunna svara på alla dessa frågor utan att tveka. Om en leverantör inte kan ge dig ett tydligt DPA, inte vet var din data lagras eller inte har dokumenterade incidentrutiner — välj en annan.

**Rekommendation:** [Hostnode](https://www.hostnode.se) är en svensk leverantör specialiserad på:
- [VPS och Virtuellt Datacenter](https://www.hostnode.se/virtuellt-datacenter/) i Sverige
- [Managed Backup](https://www.hostnode.se/backup/) med kryptering
- [Co-location](https://www.hostnode.se/co-location/) för egna servrar
- [Secure Workspace](https://www.hostnode.se/hostnodesecureworkspace/) för säker fjärrarbetsplats

---

## Relaterade guider

- 📖 [VPS Sverige – Komplett Guide](vps-sverige-guide.md)
- 🔒 [GDPR-säker Hosting](gdpr-compliant-hosting.md)
- 💾 [Backupstrategi för Företag](backup-strategi-foretag.md)
- 🏢 [Co-location vs Virtuellt Datacenter](co-location-vs-virtuellt-datacenter.md)

---

*[← Tillbaka till startsidan](../README.md)*