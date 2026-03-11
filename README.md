<!-- logo här -->

> ⚠️ ApplyPilot är det ursprungliga öppna projektet, skapat av [Pickle-Pixel](https://github.com/Pickle-Pixel) och publicerat på GitHub den **17 februari 2026**. Vi har ingen koppling till applypilot.app, useapplypilot.com eller andra kommersiella sajter som använder namnet. Den här forken riktar sig till den svenska arbetsmarknaden.

# ApplyPilot (Sverige)

**Automatiserar svenska jobbsökningar – från bevakning till färdiga ansökningar.**

- Fem svenska jobbsajter + LinkedIn, Indeed och Workday-portaler.
- Bedömning mot ditt CV enligt svensk rekryteringspraxis (kort CV, tydliga meriter, inga "cover letters" på amerikanskt sätt).
- Skräddarsyr CV och personligt brev på svenska eller engelska beroende på rollen.
- Fyller i ansökningar automatiskt via Claude Code + Playwright MCP – även formulär med BankID-förslag eller svenska adressfält.

---

## Snabbstart

```bash
pip install applypilot
pip install --no-deps python-jobspy && pip install pydantic tls-client requests markdownify regex
applypilot init            # skapar profil, svenska sökningar och .env
applypilot doctor          # kontrollerar Chrome, Claude Code och API-nycklar
applypilot run             # discover → enrich → score → tailor → cover letter (svenska defaults)
applypilot apply           # öppnar Chrome och skickar in ansökningar
```

> `python-jobspy` kräver `--no-deps` eftersom paketet låser en äldre numpy-version. Efteråt installeras beroendena separat.

---

## Varför en svensk fork?

- **Jobbkällor**: Arbetsförmedlingen/Platsbanken, Blocket Jobb, Jobbsafari, Metrojobb och StepStone kräver andra sökparametrar än US/CA-boardar.
- **Språk & format**: Svenska CV:n är kortare, konkreta och saknar personliga sammanfattningar i amerikansk stil. Tailorn håller sig till max två sidor, använder rubriker som "Erfarenhet" och "Utbildning" och bevarar personnummer/födelseår endast om du bett om det.
- **Lön & kollektivavtal**: Löneintervall skrivs i SEK/mån med referens till Unionen/Almega spann. Scorern tar hänsyn till "fast tjänst", "tillsvidare" och hybridkrav.
- **Ansökningssystem**: Förkonfigurerade Workday-portaler för Volvo, Ericsson, IKEA, Northvolt m.fl. samt svenska direktportaler med egna CSS-selectors.

---

## Pipeline

| Steg | Vad som händer |
|------|-----------------|
| **1. Upptäck (Discover)** | Hämtar jobb från Arbetsförmedlingen, Blocket Jobb, Jobbsafari, StepStone Sverige, Metrojobb, Indeed.se, LinkedIn samt 40+ svenska Workday-portaler. |
| **2. Berika (Enrich)** | Extraherar fullständig annons via JSON-LD, svenska CSS-mallar eller AI-extraktion – hanterar även annonstexter bakom cookie-väggar. |
| **3. Poängsätt (Score)** | Gemini/OpenAI/LLM jämför mot din profil. Svenska nyckelord ("tillsvidare", "agilt", "produktbolag") väger tyngre. |
| **4. Anpassa CV** | Skriver om CV:t i svensk layout: rubrikerna Erfarenhet, Kompetenser, Utbildning, Referenser (valbart) och kort kompetenssammanfattning. Bibehåller `resume_facts`. |
| **5. Personligt brev** | Genererar ett kort personligt brev (max 250 ord) enligt svensk ton – inga "To whom it may concern". |
| **6. Auto-apply** | Claude Code + Chrome navigerar svenska formulär (Workday, Teamtailor, Lever, Recruitee, ReachMee), laddar upp CV/PB, svarar på screeningfrågor och markerar resultat i dashboarden.

Varje steg kan köras separat: `applypilot run discover`, `applypilot run score`, `applypilot apply --dry-run` osv.

---

## Förkonfigurerade källor (urval)

**Jobbportaler**
- Arbetsförmedlingen / Platsbanken
- Blocket Jobb
- Jobbsafari
- StepStone Sverige
- Metrojobb
- Teknikjobb.se
- LinkedIn Jobs (SE)
- Indeed.se

**Workday-portaler (38 st i `config/employers.yaml`)**
- Volvo Group & Volvo Cars
- Ericsson
- IKEA
- H&M Group
- Northvolt
- Scania
- SKF
- Tetra Pak
- Vattenfall
- Atlas Copco
- ABB
- Spotify m.fl.

**Direkta karriärsidor**
- Academic Work
- Ants Tech Recruiters
- Framtiden
- TNG Group
- Ada Digital
- We Select-portaler

Listan uppdateras löpande; lägg till egna genom att redigera YAML-filerna.

---

## Svensk ansökningsstil

- **CV**: Tailorn skriver rubrikerna "Profil", "Erfarenhet", "Utbildning", "Kompetenser" och "Språk". Valbar sektion för "Certifikat".
- **Personligt brev**: Tre korta stycken (varför bolaget, vad du bidrar med, avslutning). Hälsning "Hej" + rekryterare/bolag.
- **Lön**: `salary_expectation` anges i SEK/mån. Scorern sätter kontext (t.ex. "mål 55 000 kr/mån enligt Unionen nivå 3").
- **Hybrid/distans**: Location-filtret förstår "Distans", "Hybrid", "På plats" och svenska ortnamn.

---

## Konfiguration

Allt skapas av `applypilot init`:

### `profile.json`
Svenskt exempel med personnummer (valfritt), adressformat, län och språknivåer. Används för auto-fill och tailoring.

### `searches.yaml`
Fördefinierade sökningar för "mjukvaruingenjör", "backendutvecklare", "ml-ingenjör" i Stockholm/Göteborg/Malmö + Distans. `country: Sweden`, `location_accept` fylld med svenska orter.

### `.env`
LLM-inställningar (`GEMINI_API_KEY`, `LLM_MODEL`). Lägg till `CAPSOLVER_API_KEY` för svenska CAPTCHA-lösningar.

### Paketkonfig (`src/applypilot/config/`)
- `employers.yaml` – Workday-portaler i Sverige (Volvo, Northvolt, Tetra Pak ...)
- `sites.yaml` – direktlänkar till svenska jobbsidor + blockerade ATS-domäner
- `searches.example.yaml` – kan kopieras in om du vill börja om

---

## CLI – vanliga kommandon

```
applypilot init                         # svensk uppsättning
applypilot doctor                       # kontroll av miljö och beroenden
applypilot run discover                 # endast sökningar
applypilot run enrich                   # hämta fullständiga annonser
applypilot run score --min-score 7      # svensk scoring
applypilot run tailor                   # skapa CV/Personligt brev
applypilot apply --workers 3            # tre parallella Chrome-fönster
applypilot apply --dry-run              # öva formulär utan att skicka in
applypilot status                       # statistik (svenska källor)
applypilot dashboard                    # interaktiv översikt på svenska
```

---

## Bidra

Pull requests välkomnas – särskilt för fler svenska portaler, ATS-mallar eller förbättrade språkprompter. Följ riktlinjerna i [CONTRIBUTING.md](CONTRIBUTING.md) och öppna gärna ett issue innan större förändringar.

## Licens

AGPL-3.0 – om du driver din egen tjänst med forken måste källkoden publiceras.
