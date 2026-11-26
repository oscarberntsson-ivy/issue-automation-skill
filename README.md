# skapa-issue-fran-mall

En skill (Agent Skills-format, för Claude, GitHub Copilot m.fl.) som hjälper personer som inte är vana vid git att skapa GitHub-issues. Claude ställer enkla frågor på svenska, fyller i repots egen issue-mall, visar en förhandsvisning och skapar issuet via GitHub MCP när användaren godkänt. Användaren får ett kort tack som svar.

## Vad skillen gör

1. Använder det repo som sattes vid installation. Användaren behöver aldrig ange eller veta vilket det är.
2. Läser repots issue-mallar (`.github/ISSUE_TEMPLATE/`, även `.yml`-formulär). Saknar repot mallar används organisationens `.github`-repo.
3. Låter användaren välja typ av ärende med vardagliga ord (t.ex. "något fungerar inte" eller "jag vill ha något nytt").
4. Ställer en fråga i taget utifrån mallens fält. Hittar aldrig på svar.
5. Letar efter liknande öppna issues för att undvika dubbletter.
6. Visar en förhandsvisning och skapar issuet först efter godkännande, med mallens etiketter.
7. Avslutar med ett kort tack.

## Förutsättningar

| Vad | Varför |
|---|---|
| GitHub MCP ansluten i Claude | All kontakt med GitHub går via den |
| Repot angivet i `SKILL.md` | Skillen skapar alltid issues i ett fast repo |
| Ett GitHub-konto per användare | Issues skapas i användarens namn |
| Åtkomst till repot (minst läs för privata repon) | Krävs för att kunna skapa issues |
| Issue-mallar i repot | Skillen fyller i dem (finns inga erbjuds en enkel standardmall) |

## Installation

### 1. Anslut GitHub MCP

Lägg till GitHubs hostade MCP-server som en anpassad koppling (custom connector) i Claude:

- **URL:** `https://api.githubcopilot.com/mcp/`
- **Inloggning:** OAuth – varje användare loggar in med sitt eget GitHub-konto första gången.

Använd hela adressen ovan (inte `/x/issues`), eftersom skillen också läser mallfiler och söker efter repon. På Team- och Enterprise-planer läggs kopplingen oftast till av en administratör för hela organisationen.

> GitHub Enterprise Server stöds inte av den hostade servern. Där behöver GitHub MCP-servern köras lokalt.

### 2. Ange vilket repo issues ska skapas i

Repot är fast och sätts en gång, innan skillen paketeras eller kopieras. Öppna `skapa-issue-fran-mall/SKILL.md` och ersätt de två värdena under rubriken **Konfiguration**:

```
REPO_OWNER: DIN-ORG-ELLER-ANVÄNDARE
REPO_NAME: DITT-REPO
```

Varför två värden? Ett reponamn är bara unikt tillsammans med ägaren, eftersom många konton kan ha ett repo som heter `min-app`. GitHub kräver därför både ägare (`REPO_OWNER`) och reponamn (`REPO_NAME`) för att veta exakt var issuet ska skapas. Båda finns i repots adress: `github.com/<REPO_OWNER>/<REPO_NAME>`. Ägaren är den organisation eller det konto som repot ligger under.

Exempel för `https://github.com/IvyTechSE/min-app`:

```
REPO_OWNER: IvyTechSE
REPO_NAME: min-app
```

Skillen triggas av ärenden som gäller applikationen **sourcer** (se `description` överst i `SKILL.md`). Ska den användas för en annan applikation, byt namnet i `description` och i inledningen av `SKILL.md`.

Skillen i det här repot är redan inställd på `SproutTechnology/sourcer`. Ändra värdena bara om den ska användas för ett annat repo.

Om värdena ersätts med platshållarna `DIN-ORG-ELLER-ANVÄNDARE` / `DITT-REPO` svarar skillen att den inte är färdiginstallerad och skapar inget issue.

### 3. Installera skillen

**I Claude-appen (claude.ai / desktop):**

1. Ladda ner mappen `skapa-issue-fran-mall/` (den som innehåller `SKILL.md`) och packa den som zip:
   ```bash
   zip -r skapa-issue-fran-mall.zip skapa-issue-fran-mall
   ```
2. Ladda upp zip-filen under Skills i Claudes inställningar och slå på den.
3. För att hela teamet ska få skillen: dela den eller låt en administratör lägga till den för organisationen.

**I Claude Code:**

```bash
# För dig själv, i alla projekt
mkdir -p ~/.claude/skills
cp -r skapa-issue-fran-mall ~/.claude/skills/

# Eller bara för ett projekt (checkas in i projektets repo)
mkdir -p .claude/skills
cp -r skapa-issue-fran-mall .claude/skills/
```

**I GitHub Copilot (och andra agenter som stöder Agent Skills):**

Skillen följer den öppna standarden Agent Skills (en mapp med `SKILL.md`), så samma mapp fungerar utan ändringar. Copilot hittar skills i `.github/skills/` och `.claude/skills/` i ett repo, eller i `~/.copilot/skills/` för personliga skills:

```bash
# Per projekt (checkas in i repot)
mkdir -p .github/skills
cp -r skapa-issue-fran-mall .github/skills/

# Eller personligt, för alla projekt
mkdir -p ~/.copilot/skills
cp -r skapa-issue-fran-mall ~/.copilot/skills/
```

Skills stöds i Copilot CLI, Copilot cloud agent och agentläget i VS Code, Visual Studio och JetBrains (stödet beror på version). Kontrollera i Copilot CLI med `/skills info skapa-issue-fran-mall`.

Att tänka på med Copilot:

- GitHub MCP eller Copilots inbyggda GitHub-verktyg måste vara aktiverade. Verktygsnamnen kan skilja sig från exemplen i skillen, men agenten använder de som gör motsvarande sak.
- Skillen bygger på en dialog med en fråga i taget och ett godkännande före skapande. Det fungerar bäst i chatten i Copilot CLI eller IDE, inte i Copilot cloud agent som arbetar självständigt.
- Repot (`REPO_OWNER`/`REPO_NAME`) sätts på samma sätt som i steg 2.

### 4. Lägg upp issue-mallar i repot

Skillen använder mallarna som redan finns i repot, t.ex.:

```
.github/
└── ISSUE_TEMPLATE/
    ├── config.yml
    ├── felrapport.yml
    └── onskemal.md
```

I mappen [`exempel/ISSUE_TEMPLATE/`](exempel/ISSUE_TEMPLATE/) finns två färdiga mallar som du kan kopiera till `.github/ISSUE_TEMPLATE/` i ert repo och anpassa:

| Fil | Typ | Passar för |
|---|---|---|
| [`felrapport.yml`](exempel/ISSUE_TEMPLATE/felrapport.yml) | Formulär (`.yml`) med obligatoriska fält och en dropdown | "Något fungerar inte som det ska" |
| [`onskemal.md`](exempel/ISSUE_TEMPLATE/onskemal.md) | Markdown-mall (`.md`) med rubriker och checkboxar | "Jag vill ha något nytt eller förbättrat" |

De visar de två malltyper som skillen hanterar. Mallarna sätter etiketterna `bug` och `enhancement`. Finns de inte i repot hoppar skillen över dem och säger det kort. Ändra eller ta bort etiketterna om ni använder andra namn.

## Användning

Skriv bara vad som hänt, till exempel (ingen behöver ange repo):

- "Jag vill rapportera ett fel i sourcer"
- "Kan du skapa ett ärende om att exportknappen i sourcer inte fungerar?"
- "Jag har ett önskemål till sourcer"

Claude tar det därifrån.

## Struktur

```
.
├── README.md
├── exempel/
│   └── ISSUE_TEMPLATE/
│       ├── felrapport.yml
│       └── onskemal.md
└── skapa-issue-fran-mall/
    └── SKILL.md
```
