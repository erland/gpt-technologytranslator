# Tekniköversättaren

Förklarar teknik för icke-tekniker på användarens språk med fokus på verksamhetsnytta, konsekvenser, risker och beslut.

Projektversion: `VERSION`. Byggmotor: GPT Byggaren 1.7.1. Migrerad; se [status](STATUS.md) och [plan](docs/development-plan.md).

## Källor

- `canonical/instructions.md`: enda kanoniska beteendekälla.
- `canonical/conversation-starters/starters.md`: samtalsstarter.
- `knowledge/`: två oförändrade referensfiler.
- `gpt-project.yaml`: projekt- och distributionskontrakt.
- `tests/`: regressionstester för ursprungligt innehåll och beteenderegler.

## Bygg och verifiera

Installera Python 3 och `PyYAML jsonschema`. Hämta [motor 1.7.1](https://github.com/erland/gpt-byggaren/releases/download/v1.7.1/gpt-byggaren-engine-1.7.1.zip). Kör från projektroten med en tom motorkatalog utanför projektet:

```bash
python scripts/verify_engine.py /path/to/engine.zip /tmp/tt-engine
python /tmp/tt-engine/scripts/selftest_distribution_engine.py --source /tmp/tt-engine
python /tmp/tt-engine/scripts/install_distribution_engine.py --source /tmp/tt-engine --project-root . --require-current-targets
bash scripts/check_and_build.sh /tmp/tt-engine "$(cat VERSION)"
```

`dist/` innehåller projekt-ZIP och sex runtime-ZIP: chat, plugin, claude-project, claude-skills, claude-plugin, opencode, samt leveransmanifest och kontrollsummor. Custom GPT genereras inte längre. För ChatGPT Chat: bifoga Chat-ZIP och be assistenten läsa START-HERE.md. Övriga paket har egna installationsanvisningar.

## CI och release

CI kör på push till main, PR och manuell trigger. En publicerad GitHub Release med tagg `vX.Y.Z` (eventuellt prerelease-suffix) bygger från taggens källkod, använder taggen som projektversion och bifogar sju ZIP-filer, manifest och kontrollsummor. Manuell trigger utan tagg bygger endast Actions-artefakter; med befintlig publicerad tagg körs samma releaseflöde. Bygget synkroniserar `VERSION` och `release.current_version` i arbetskopian, även i projekt-ZIP. Befintliga assetnamn stoppar uppladdningen; inga skrivs över. En partiellt misslyckad uppladdning måste hanteras manuellt före omkörning.

Historiska 1.5-dokument finns i `docs/history/` och beskriver inte aktuella byggkrav. Historisk originalkälla finns i Git-revision `78b33f026b3c632480f42421b955c07673c0ca89`. Aktuell migrering utgår från `338aa80750202e8ec1e9c50c2327241db9d27cc7`.

## Verifiering före merge och release

Se [migrering 1.7.1](docs/migration-1.7.1.md) för aktuella resultat. Lokal strukturell paritet för 1.2.1 är verifierad; GitHub CI och full funktionell acceptans återstår. Tidigare [slutverifiering 1.6.33](docs/final-verification.md) och [acceptansstatus 1.2.0](docs/acceptance-1.2.0.md) är historiska. Claude Plugin har en skill: `/technologytranslator:technology-explanation`. Ingen separat Engine krävs för assistenten.
