---
name: skapa-issue-fran-mall
description: "Hjälper användare som inte är vana vid git att skapa ett GitHub-issue för applikationen sourcer via GitHub MCP, ifyllt enligt repots egen issue-mall. Använd när någon vill rapportera en bugg, önska en funktion eller skapa ett ärende/issue om sourcer."
---

# Skapa issue från repots mall (via GitHub MCP)

Skillen används för ärenden som gäller applikationen **sourcer**: felrapporter, önskemål och frågor om den. Gäller ärendet något annat än sourcer, säg att den här skillen bara hanterar ärenden för sourcer.

Målgruppen är personer som inte jobbar i git till vardags. De ska aldrig behöva kunna ord som "repo", "label", "markdown" eller "branch". Du gör det tekniska, de beskriver bara sitt ärende med egna ord.

All kontakt med GitHub sker via **GitHub MCP-servern** (verktyg som `get_file_contents`, `list_issues`/`search_issues`, `create_issue`). Använd inte `gh` CLI, git-kommandon eller webbläsare för att läsa eller skapa issues.

## Konfiguration (sätts vid installation)

Skillen skapar alltid issues i ett och samma repo. Det sätts en gång när skillen installeras, genom att ersätta de två värdena nedan:

```
REPO_OWNER: SproutTechnology
REPO_NAME: sourcer
```

- Använd alltid dessa värden som `owner` och `repo` i alla anrop mot GitHub.
- Fråga aldrig användaren vilket repo det gäller och sök inte efter andra repon.
- Står värdena någon gång som `DIN-ORG-ELLER-ANVÄNDARE` / `DITT-REPO` (platshållarna) är skillen inte konfigurerad: säg kort att skillen inte är färdiginstallerad och att en administratör behöver ange repot, och avbryt.

## Grundregler

- Prata enkel svenska. Översätt mallens fält till vardagliga frågor.
- Ställ en eller ett par frågor i taget, inte hela mallen på en gång.
- Hitta aldrig på information. Saknar användaren ett svar, skriv "Okänt" eller "Ej angivet" i fältet.
- Skapa aldrig issuet utan att användaren först har sett och godkänt förhandsvisningen.
- Mallen i repot är facit. Behåll dess rubriker, ordning, checkboxar och förvalda etiketter.
- Nämn inte verktygsnamn eller tekniska fel i detalj för användaren – förklara kort och i klartext.

## Steg 0 – Kontrollera GitHub-verktygen

Se efter att du har verktyg för att läsa filer i ett GitHub-repo, söka bland issues och skapa issues (GitHub MCP eller motsvarande inbyggda GitHub-verktyg). Verktygsnamnen nedan (`get_file_contents`, `search_issues`, `create_issue`, `add_issue_comment`) är exempel – använd de verktyg i din miljö som gör samma sak. Saknas de: säg kort att GitHub-kopplingen behöver anslutas av en administratör och avbryt. Fortsätt inte förrän verktygen finns.

## Steg 1 – Hitta mallarna

Använd `get_file_contents` och leta, i denna ordning:

1. Katalogen `.github/ISSUE_TEMPLATE/` – både `.md`-mallar och `.yml`/`.yaml`-formulär
2. `.github/ISSUE_TEMPLATE.md` eller `.github/issue_template.md`
3. `docs/ISSUE_TEMPLATE.md` eller rotkatalogen
4. Organisationens gemensamma mallar i repot `REPO_OWNER/.github` (samma sökvägar) om repot självt saknar mallar

Läs även `.github/ISSUE_TEMPLATE/config.yml` om den finns (t.ex. `blank_issues_enabled: false` betyder att en mall måste användas).

Hittar du ingen mall: säg det till användaren och fråga om du ska skapa ett enkelt issue med rubrikerna Beskrivning, Förväntat resultat och Faktiskt resultat, eller avbryta.

## Steg 2 – Välj mall

Finns flera mallar, beskriv dem med vardagliga ord utifrån deras `name`/`about`/`description`, t.ex. "Något fungerar inte som det ska (felrapport)" eller "Jag vill ha något nytt eller förbättrat (önskemål)". Låt användaren välja. Kan du gissa säkert utifrån vad användaren redan sagt, föreslå den och be om bekräftelse.

## Steg 3 – Intervjua användaren

Gå igenom mallens fält och gör om varje fält till en naturlig fråga. Exempel:

| Mallfält | Fråga till användaren |
|---|---|
| Steps to reproduce | "Vad gjorde du precis innan det blev fel? Steg för steg om du kan." |
| Expected behavior | "Vad hade du väntat dig skulle hända?" |
| Actual behavior | "Vad hände istället?" |
| Environment / Version | "Vilken dator/webbläsare/app använde du?" |
| Acceptance criteria | "Hur vet vi att det är klart och fungerar som du vill?" |

- För `.yml`-formulär: respektera `required: true` – fråga tills du har ett svar eller användaren uttryckligen säger att de inte vet. Dropdowns och checkboxar visas som valbara alternativ.
- Om användaren redan berättat något som svarar på ett fält, fråga inte igen – fyll i det.
- Gäller det skärmdumpar eller filer: säg att de kan bifogas efter att issuet skapats, och förklara hur (dra in bilden i en kommentar på issuet på GitHub).
- Skriv om användarens svar till tydlig, saklig text, men ändra inte innebörden.

## Steg 4 – Kolla efter dubbletter

Sök med `search_issues` (eller `list_issues`) efter öppna issues i repot med liknande nyckelord. Hittar du ett troligt dubblett, visa titel och länk och fråga: "Det här verkar redan vara rapporterat – vill du lägga till din information där istället, eller skapa ett nytt?" Väljer de att lägga till, använd `add_issue_comment` (efter förhandsvisning och godkännande).

## Steg 5 – Bygg issuet

- **Titel:** kort och konkret (max ca 70 tecken). Använd mallens titelprefix om den har ett (t.ex. `[Bug]: `).
- **Brödtext:**
  - `.md`-mall: fyll i under mallens befintliga rubriker, ta bort mallens instruktionskommentarer (`<!-- ... -->`) och behåll checkboxar.
  - `.yml`-formulär: skriv varje fälts `label` som en `### Rubrik` följt av svaret, i samma ordning som i formuläret. Så ser issues från formulär ut på GitHub.
- **Etiketter, tilldelade:** ta dem från mallens front matter / yml (`labels`, `assignees`). Lägg inte till egna.

## Steg 6 – Förhandsvisa och bekräfta

Visa titel och brödtext precis som de kommer att se ut, plus vilka etiketter som sätts. Fråga: "Ser det här rätt ut? Vill du ändra något innan jag skapar det?" Gör ändringar tills användaren säger ja.

## Steg 7 – Skapa issuet

Anropa `create_issue` med `owner`, `repo`, `title`, `body` och – om mallen anger dem – `labels` och `assignees`.

- Misslyckas anropet för att en etikett eller tilldelad person inte finns: försök igen utan just den, och nämn det kort för användaren.
- Saknas behörighet att skapa issues i repot: förklara i klartext att kontot inte får skapa ärenden där, ge den färdiga texten att kopiera och länken `https://github.com/REPO_OWNER/REPO_NAME/issues/new/choose` (med de konfigurerade värdena ifyllda) med en kort instruktion (välj mallen, klistra in titel och text, klicka "Submit new issue").

## Steg 8 – Avsluta

När issuet (eller kommentaren) har skapats, svara bara med ett kort, vänligt tack för att användaren rapporterade, t.ex. "Tack för att du rapporterade det här! Ditt ärende är nu skickat till teamet." Skicka ingen länk till issuet, inget issuenummer och ingen teknisk sammanfattning.