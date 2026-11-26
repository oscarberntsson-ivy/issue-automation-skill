# skapa-issue-fran-mall

En Claude-skill som hjälper personer som inte är vana vid git att skapa GitHub-issues. Claude ställer enkla frågor på svenska, fyller i repots egen issue-mall, visar en förhandsvisning och skapar issuet via GitHub MCP när användaren godkänt. Användaren får ett kort tack som svar.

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

Om värdena lämnas orörda svarar skillen att den inte är färdiginstallerad och skapar inget issue.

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

### 4. Lägg upp issue-mallar i repot

Skillen använder mallarna som redan finns i repot, t.ex.:

```
.github/
└── ISSUE_TEMPLATE/
    ├── config.yml
    ├── felrapport.yml
    └── onskemal.md
```

## Användning

Skriv bara vad som hänt, till exempel (ingen behöver ange repo):

- "Jag vill rapportera ett fel i fakturasystemet"
- "Kan du skapa ett ärende om att exportknappen inte fungerar?"
- "Jag har ett önskemål till intranätet"

Claude tar det därifrån.

## Struktur

```
.
├── README.md
└── skapa-issue-fran-mall/
    └── SKILL.md
```
