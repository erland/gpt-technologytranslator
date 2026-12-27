# Migrering till GPT Byggaren 1.7.1

Källrevision: `338aa80750202e8ec1e9c50c2327241db9d27cc7` (main). Senaste tidigare GitHub-release v1.2.0; föreslagen projektversion 1.2.1. Projektets ID är redan technologytranslator utan gpt-prefix.

## Inventering och modell
Originalinstruktion, starters och två Knowledge-filer bevarade byte för byte. En skill, technology-explanation, är fortsatt lämplig: alla arbetslägen delar uppgift och målgrupp. Ingen startskill behövs för en enda skill. Lightweight behålls; inget persistent state eller exekverbart runtimeverktyg. Pythonfilerna är bygg-, validerings- och testkod; ingen projektspecifik Engine ZIP behövs. Webben är valfri.

## Motor och distributionsmål
Originalmotorns detektor och selftest PASS (63 filer, SHA-256, installation och sju ZIP-provbyggen). Säker kopieringsmigrering med upgrade-build lade till Claude Plugin, runtime_target_contract 2 och sex aktiva mål. Originalmotorns installerare ersatte aktuella motorfiler utan modifiering. Claude Plugin har en skill med båda referensfilerna. Projektets GitHub-workflow versionslåser nu motorn till v1.7.1 och förväntar nio releasefiler (sju ZIP, manifest, kontrollsummor).

## Verifiering
- Canonical lint: PASS 0 fel, 0 varningar i ren källkatalog.
- Tre regressionstester: PASS. Byteidentitet mot ursprungsbaslinjen.
- Canonical build, distributionsvalidator, verifiering av nio förväntade filer, explicit sexmålsparitet och generated delivery: PASS.
- SHA-256 för sju arkiv: PASS. CI:s lokala byggkommando kördes.
- Tidigare MODEL-ROBUSTNESS-001 kvarstår i 1.7.1: originalvalidatorn kräver explicit_state_machine även för lightweight. Ingen artificiell tillståndsmaskin eller ändring av motorn; avvikelsen är **inte ett godkänt test**.
- GitHub CI för denna version och fullständig funktionell värdmiljöacceptans ej verifierade.

## Filhygien
README, PROJECT, STATUS, strukturerad status, utvecklingsplan, projektversion, CI och regressionstester synkroniserade. Tidigare migrationsdokument markerade som historik; befintlig bygg- och testkod med projektspecifika funktioner behålls. Genererade build/dist/cache-filer ska inte checkas in. Projekt-ZIP och sex runtime-ZIP levereras från canonical build.

## Nästa steg
Granska PR och CI, kör acceptanstester i värdmiljöerna (inklusive Claude Plugin) och bedöm modellrobusthetsavvikelsen före releasegodkännande. Ingen release har publicerats.
