Välj språk: [English](README.md) | [Svenska](README_sv_SE.md)

# DMS Assets

DMS Assets är ett Maven-baserat projekt med flera moduler inom organisationen [DMS 3.0 Diarium](https://github.com/dms30-diarium). Projektet skiljer mellan grundläggande resurser och innehåll för paketering.

> **Projektstatus:** Den här README-filen beskriver den projektstruktur som är synlig på GitHub. Krav på körmiljö, målmiljöer för driftsättning och rutiner för releaser behöver verifieras mot modulernas POM-filer och projektets förvaltare innan lösningen används i produktion.

## Projektstruktur

```text
dms-assets/
├── pom.xml                  # Överordnat Maven-projekt
├── dms-assets-core/         # Grundläggande resurser och modulkonfiguration
│   ├── pom.xml
│   └── src/main/resources/
└── dms-assets-package/      # Modul för paketering
    ├── pom.xml
    └── src/main/
```

- **`dms-assets-core`** innehåller projektets grundläggande resurser.
- **`dms-assets-package`** innehåller modulen för paketering.
- **`pom.xml` i rotkatalogen** definierar det överordnade Maven-bygget.

## Förutsättningar

- Git
- En JDK-version som är kompatibel med versions- och kompilatorinställningarna i `pom.xml`
- Apache Maven i en version som är kompatibel med projektets Maven-pluginer
- Åtkomst till de artefaktförråd som eventuellt anges i POM-filerna

Kontrollera POM-filerna för exakta versionskrav och ytterligare förutsättningar för bygget.

## Kom igång

Klona projektet:

```bash
git clone https://github.com/dms30-diarium/dms-assets.git
cd dms-assets
```

Bygg modulerna från projektets rotkatalog:

```bash
mvn clean verify
```

Installera de byggda artefakterna i ditt lokala Maven-förråd:

```bash
mvn clean install
```

Bygg en specifik modul och dess nödvändiga beroenden inom Maven-projektet:

```bash
mvn -pl dms-assets-core -am verify
```

Detta är standardkommandon för Maven. Om bygget lyckas beror på projektets konfigurerade beroenden, pluginer och miljö.

## Utveckling

1. Skapa en ny gren från `main`.
2. Gör avgränsade ändringar i rätt modul.
3. Kör `mvn clean verify` och eventuella projektspecifika kontroller.
4. Granska genererade artefakter och undvik att checka in byggresultat eller hemligheter.
5. Skapa en pull request som beskriver ändringen, varför den behövs och hur den har verifierats.

Se till att ändringar i resurser och paketering är samordnade. Om en ändring påverkar konsumenter eller distribution ska konsekvenserna dokumenteras i pull requesten.

## Testning

Kör Mavens verifieringsfas:

```bash
mvn verify
```

Kommandot utför de kontroller som är konfigurerade i Maven-projektet. Det innebär inte att en viss testsvit eller nivå av testtäckning finns. Lägg till eller uppdatera tester när beteenden ändras och dokumentera eventuell manuell verifiering av paketerade resurser.

## Konfiguration och paketering

- Granska `pom.xml` och varje moduls `pom.xml` för byggelegenskaper, profiler, beroenden och inställningar för paketering.
- Håll miljöspecifika värden och inloggningsuppgifter utanför versionshanteringen.
- Kontrollera genererade filer i modulernas `target/`-kataloger efter ett lyckat bygge.
- Följ den konsumerande applikationens driftsättningsinstruktioner när de framställda artefakterna integreras.

## Bidra till projektet

Bidrag välkomnas via GitHub Issues och pull requests, med förbehåll för projektförvaltarnas granskning.

Innan du skickar en pull request:

- Beskriv problemet och den föreslagna lösningen.
- Håll ändringarna små och tydligt avgränsade.
- Inkludera tester eller information om genomförd verifiering när det är relevant.
- Uppdatera dokumentationen vid ändringar som påverkar användare eller byggprocessen.
- Säkerställ att inga inloggningsuppgifter, personuppgifter eller genererade byggartefakter följer med.

Använd projektets sida för [Issues](https://github.com/dms30-diarium/dms-assets/issues) för felrapporter och förbättringsförslag. Använd [Pull requests](https://github.com/dms30-diarium/dms-assets/pulls) för kodbidrag.

## Säkerhet

Publicera inte hemligheter eller känsliga uppgifter i issues eller pull requests. Vid misstänkta sårbarheter ska projektförvaltarna kontaktas privat via en godkänd kanal, i stället för att exploateringsdetaljer publiceras i ett öppet ärende.

## Licens

Den här README-filen fastställer inga licensvillkor. Kontrollera om projektet innehåller en tillämplig `LICENSE`-fil eller kontakta projektförvaltarna innan kod eller resurser återanvänds eller distribueras vidare. Att ett GitHub-projekt är publikt innebär inte i sig att det har en öppen källkodslicens.

## Projektlänkar

- [Projekt](https://github.com/dms30-diarium/dms-assets)
- [Issues](https://github.com/dms30-diarium/dms-assets/issues)
- [Pull requests](https://github.com/dms30-diarium/dms-assets/pulls)
