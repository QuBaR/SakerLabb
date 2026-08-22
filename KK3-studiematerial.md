# KK3 – studiematerial baserat på din egen kod (SakerLabb Support)

*Byggt genom att läsa igenom hela `SakerLabb.Web` (Controllers, Data, Services, Components/Pages) plus `labbrapportmall.md` och git-historiken i din fork. Detta är övningsmaterial för det muntliga samtalet – skriv själva reflektionen och dina svar med egna ord. Läraren märker skillnaden mellan din egen förståelse och något inlärt utantill.*

---

## 0. Läget just nu — läs det här först

Jag gick igenom hela koden och git-loggen. Just nu (22 augusti) finns **ingen färdig, fungerande säkerhetsfunktion** i `SakerLabb.Web` att visa som Kodavsnitt A – appen är, precis som README säger, medvetet trasig rakt igenom. Din branch `SafetyAnalysis` innehåller hittills bara text i `labbrapportmall.md` (fynd 1: SQL-injektion i `UserRepository.cs:99`), inga kodändringar än.

Det betyder att du behöver **implementera minst en riktig åtgärd i koden innan den 2 september** för att ha ett äkta Kodavsnitt A. Det är inte ett problem – det är egentligen en fördel: du hinner koppla ihop KK2 (åtgärda minst tre fynd) med KK3 (visa en fungerande säkerhetsfunktion) genom att fixa **samma fynd du redan analyserat**.

**Min rekommendation, som binder ihop allt:**

| | Fil | Vad | Varför just detta |
|---|---|---|---|
| **Kodavsnitt A** | `Data/UserRepository.cs`, metoden `Delete` (rad 95–101) | Parametrisera SQL-frågan | Det är exakt det fynd du redan dokumenterat i `labbrapportmall.md` med CodeQL Show Paths – du har redan gjort analysarbetet |
| **Kodavsnitt B** | `Data/TicketRepository.cs`, metoden `Search` (rad 16–32) | Lämna orörd | Samma sårbarhetsklass (strängkonkatenerad SQL) som du *inte* hunnit fixa än, plus ett andra, orelaterat fynd i samma metod (se nedan) |

Det ger dig en sammanhängande berättelse: "jag hittade det här mönstret på flera ställen, fixade det där det gjorde mest skada, och lämnar kvar ett exempel till där jag kan visa att jag känner igen samma mönster och vet vad som återstår." Det är precis den nivå av resonemang som skiljer G från VG i lärarens egna exempel.

Om du hellre vill välja andra avsnitt finns fler kandidater i avsnitt 4 – men A/B-paret ovan är det jag rekommenderar givet vad som redan finns i din kod och din branch.

---

## 1. Kodavsnitt A – fixet du bör implementera

**Fil:** `SakerLabb.Web/Data/UserRepository.cs`, rad 95–101 (metoden `Delete`)

### Så här ser den ut idag (sårbar)

```csharp
public void Delete(string userId)
{
    using var connection = _db.Open();
    var command = connection.CreateCommand();
    command.CommandText = "DELETE FROM Users WHERE Id = " + userId;
    command.ExecuteNonQuery();
}
```

`userId` kommer rakt från `AccountController.DeleteUser`, alltså direkt från ett formulärfält en anropare styr helt själv. Det är precis fyndet du redan skrivit upp: CodeQL `cs/sql-injection`, CWE-89, hög allvarlighetsgrad eftersom det är en `DELETE` – lyckad injektion kan radera godtyckliga rader, inte bara läcka data.

### Så här bör den se ut (åtgärdad)

```csharp
public void Delete(string userId)
{
    using var connection = _db.Open();
    var command = connection.CreateCommand();
    command.CommandText = "DELETE FROM Users WHERE Id = $id";
    command.Parameters.AddWithValue("$id", userId);
    command.ExecuteNonQuery();
}
```

Notera att `Db.cs` redan använder exakt det här mönstret i `AddUser`/`AddTicket`/`AddComment` (rad 88–99) – du inför inget nytt verktyg, du gör bara samma sak konsekvent även i de metoder som tar emot data från en riktig användare.

### Manus att öva på (steg 1–4)

**Steg 1 – syfte och användningsområde:**
"Det här är `Delete`-metoden i `UserRepository`, den tar bort en användare ur SQLite-databasen. Den anropas från `/account/delete`, ett formulär på admin-sidan. Den hanterar alltså kontodata – användarnamn, lösenordshash, personnummer – och är i praktiken nåbar för vem som helst eftersom endpointen saknar inloggningskrav, vilket är en separat brist jag återkommer till."

**Steg 2 – risk och allvarlighetsgrad (om läraren pekar här före fixet):**
"Här byggs SQL-satsen genom strängkonkatenering. Om `userId` innehåller till exempel `1 OR 1=1` raderas hela tabellen i stället för en rad. Jag bedömer det som högt eftersom det är en `DELETE`, alltså en skrivande operation – en lyckad injektion är inte bara ett dataläckage utan permanent dataförlust, och kombinerat med att endpointen saknar behörighetskontroll kan i princip vem som helst utlösa den."

**Steg 3 – vald åtgärd och alternativ:**
"Jag parametriserade frågan med `SqliteCommand.Parameters`, samma mönster som redan används i `Db.cs` för seed-datan. Alternativet hade varit att byta till en ORM som EF Core, vilket löser det generellt över hela appen men är ett större omtag än vad den här labben motiverar just nu. Jag övervägde också att bara validera att `userId` är ett heltal innan frågan byggs – det stoppar den här specifika injektionen, men parametrisering är den lösning som stänger hela sårbarhetsklassen oavsett vilken indata som kommer in, så jag valde det före enbart validering."

**Steg 4 – vad fixet INTE löser (bra att säga proaktivt, det visar VG-nivå):**
"Det här löser SQL-injektionen, men inte att endpointen helt saknar behörighetskontroll – precis som den ligger nu kan en oinloggad besökare fortfarande anropa `/account/delete` och ta bort valfri användare, bara utan att kunna manipulera själva SQL-satsen. Det är least privilege som brister där: kontrollen "får den här anroparen göra det här" saknas helt, oavsett hur säker frågan är."

---

## 2. Kodavsnitt B – lämna kvar som brist

**Fil:** `SakerLabb.Web/Data/TicketRepository.cs`, rad 16–32 (metoden `Search`)

```csharp
public List<Ticket> Search(string? search, string? sort)
{
    using var connection = _db.Open();
    var command = connection.CreateCommand();

    var order = string.IsNullOrWhiteSpace(sort) ? "t.Id DESC" : sort;
    var where = string.IsNullOrWhiteSpace(search)
        ? "1=1"
        : "(t.Title LIKE '%" + search + "%' OR t.Body LIKE '%" + search + "%')";

    command.CommandText = "SELECT t.Id, t.Title, t.Body, t.Status, t.Priority, t.OwnerId, t.Internal, t.Created, u.Username "
        + "FROM Tickets t JOIN Users u ON u.Id = t.OwnerId WHERE " + where + " ORDER BY " + order;

    _logger.LogInformation("Ärendesökning utförd med fritext {Search} och sortering {Sort}", search, order);

    return Read(command);
}
```

Den här metoden bär faktiskt **två separata brister**, vilket gör den ovanligt bra att prata om:

1. **SQL-injektion (CWE-89)**, samma klass som du fixade i Kodavsnitt A – både `search` och `sort` klistras rakt in i frågan. `sort`-parametern är extra intressant att lyfta: den kommer från en `<select>` i UI:t så det ser ut som "bara en sorteringsordning", men eftersom värdet aldrig kontrolleras mot en tillåtlista kan vem som helst skicka ett eget `sort=`-värde i URL:en och bygga om hela `ORDER BY`-satsen, till exempel för att koppla på en `UNION SELECT` och läsa ut andra tabeller.
2. **Bristande behörighetskontroll på ärenderadsnivå (CWE-862)** – metoden filtrerar aldrig bort ärenden märkta `Internal`. I `AuthService.cs` finns en metod `CanSeeInternal()` som är byggd exakt för det här ändamålet – men den anropas ingenstans i hela koden (jag sökte igenom både `Data/` och `Components/`). Resultatet: `/tickets` visar ärende 4, "INTERNT: lösenordsrotation domänkonton", med texten "Servicekontot svc_backup har kvar lösenordet Vinter2019" – till en helt oinloggad besökare, utan att någon injektion ens behövs.

Det andra fyndet är det jag skulle lyfta fram mest i samtalet – det är lätt att visa (`http://localhost:5080/tickets`, ingen inloggning), lätt att förklara, och har en konkret, allvarlig konsekvens (ett riktigt lösenord i klartext, om än ett testlösenord i den här labbmiljön).

### Manus att öva på

**Steg 1 – syfte:**
"`Search` bygger listan på `/tickets`-sidan – fritextsökning i ärendetitel och -text, med en sorteringsväljare. Den anropas utan inloggning eftersom varken kontroller eller Blazor-sidan kräver session, och den returnerar data från både `Tickets`- och `Users`-tabellen."

**Steg 2 – risk och allvarlighetsgrad:**
"Jag ser två risker här. Den ena är SQL-injektion genom `search` och `sort`, samma mönster som i mitt A-avsnitt – allvarlighet hög, av samma skäl. Den andra är mer intressant: metoden filtrerar aldrig på `Internal`-flaggan, trots att `AuthService` har en färdig metod, `CanSeeInternal()`, som verkar vara byggd exakt för det – den anropas bara aldrig. Konsekvensen är att interna ärenden, som ett med ett domänkontos lösenord i klartext, visas för precis vem som helst som öppnar sidan. Jag bedömer den risken som hög: den kräver noll teknisk skicklighet att utnyttja, exponeringen är total – sidan kräver ingen inloggning – och konsekvensen är ett riktigt läckt lösenord."

**Steg 3 – om läraren frågar "hade du kunnat fixa det här enkelt":**
"Ja, kortsiktigt hade jag kunnat lägga till `AND t.Internal = 0` i frågan när `CanSeeInternal()` är falskt, och parametrisera `search` samma sätt som i mitt A-avsnitt. `sort` är lite klurigare eftersom kolumnnamn inte går att parametrisera på samma sätt – där hade jag behövt en tillåtlista, till exempel en `switch` som mappar ett fåtal godkända sorteringsvärden till den faktiska SQL-strängen, i stället för att lita på klientens indata rakt av."

**Steg 4 – förbättringsförslag kopplat till princip:**
"Mitt förslag är att koppla in `CanSeeInternal()` i `Search` och filtrera bort interna ärenden för alla som inte är inloggade som agent eller admin. Det är secure by default – metoden finns redan, den bara aldrig anropas, så det säkra beteendet borde ha varit det som gällde utan att någon extra behövde tänka på det. Som ett andra lager skulle jag dessutom lägga en behörighetskontroll längre ut, i controllern eller som ett `[Authorize]`-liknande filter innan frågan ens körs – det är defense in depth: om någon glömmer ett filter till i databaslagret nästa gång, står kontrollen i lagret ovanför kvar. Kostnaden är låg, uppskattningsvis en till två timmar inklusive tester, eftersom `CanSeeInternal()` redan finns skriven."

---

## 3. Sannolika följdfrågor – generella, öva på alla

Läraren kan peka på en rad du inte förberett. Öva att svara på dessa i realtid, inte bara på ditt valda avsnitt:

- **"Vad händer om du kör om den här koden med en helt annan indata – testade du det?"** Ha ett konkret exempel redo: för `Delete`, `userId = "1 OR 1=1"` raderar alla rader. För `Search`, `sort = "t.Id; DROP TABLE Users;--"` (även om SQLite ibland stoppar multipla satser i samma anrop – nämn det som en nyans om du känner dig säker, annars räcker UNION-baserad läckage som exempel).
- **"Är det här verkligen utnyttjningsbart, eller bara teoretiskt?"** Svara med hur du skulle verifiera det: CodeQL "Show paths" visar dataflödet från HTTP-anropet till SQL-satsen; ZAP:s aktiva skanning mot samma endpoint bekräftar det dynamiskt. Nämn gärna att du (eller planerar att) kör om verktyget efter fixet för att se att larmet försvinner – det är precis kravet i labbrapportmallen.
- **"Skulle en webbapplikationsbrandvägg (WAF) räcka som skydd här?"** Bra tillfälle att nämna defense in depth: en WAF är ett extra lager, inte en ersättning för att fixa koden – den kan missa varianter av samma injektion, och du vill inte att hela ditt skydd vilar på ett verktyg utanför koden du faktiskt äger.
- **"Vem äger databasanvändaren appen kör som – vilka rättigheter har den?"** SQLite-filen öppnas med samma OS-rättigheter som processen (ingen separat DB-inloggning), så here är ett bra ställe att nämna least privilege som ett förbättringsförslag snarare än ett redan implementerat skydd: i en riktig databas (t.ex. Postgres) hade du gett applikationens konto enbart de rättigheter som krävs, inte `DROP`/`ALTER`.
- **"Varför inte bara validera indata i stället för att parametrisera?"** Validering (t.ex. att `userId` måste vara siffror) är ett bra extra lager men löser inte grundproblemet generellt – nästa fält någon glömmer validera är sårbart igen. Parametrisering separerar kod från data på databasnivå och stänger hela klassen av fel oavsett vad som glöms i framtiden.
- **"Har du övervägt att inte åtgärda något fynd?"** Om du vill visa VG-nivå kan du nämna ett medvetet bortval från labbrapportmallens avsnitt 5 (t.ex. att du inte hann fixa `Search`s SQL-injektion före inlämning) och koppla det till en kompenserande kontroll eller ett omprövningsdatum.

---

## 4. Fler brister i koden – för djupare beredskap

Läraren kan peka var som helst, inte bara i dina två inlämnade avsnitt. Här är en karta över allt jag hittade, så du känner igen mönstret oavsett var frågan landar. Du behöver inte kunna alla i detalj, men bläddra igenom så inget kommer som en total överraskning.

| Fil / plats | Brist | Typ (CWE) | Allvarlighet | Motivering (kort) |
|---|---|---|---|---|
| `Services/AuthService.cs` rad 21–32 (`SignIn`) | Sessions-"cookien" är bara `Base64(användarnamn\|roll\|id)`, osignerad, `HttpOnly=false`, `Secure=false`, `SameSite=None` | CWE-287, CWE-1004 | Hög | Vem som helst kan skapa en giltig admin-cookie själv i webbläsarens devtools – ingen inloggning krävs alls för att bli admin |
| `Services/AuthService.cs` rad 65–77 (`IsAdmin`) | `catch`-blocket returnerar `true` vid fel, i stället för `false` | CWE-636 ("fail insecure") | Hög (om metoden någonsin används) | Läroboksexempel på motsatsen till fail secure – ett fel ska stänga dörren, inte öppna den |
| `Controllers/AccountController.cs` (hela filen) + `Components/Pages/Admin.razor` | Ingen behörighetskontroll alls på `/account/role`, `/account/delete` eller `/admin`-sidan | CWE-862 | Hög | Precis som Kodavsnitt B – funktionen `IsAdmin()` finns men anropas ingenstans i hela koden |
| `Components/Pages/TicketDetail.razor` rad 24, 32; `Tickets.razor` rad 21; `Login.razor` rad 10 | `@((MarkupString)...)` på användarstyrd text | CWE-79 (XSS, lagrad och reflekterad) | Hög | Kommentarer kan läggas till anonymt (`_auth.Current()?.Username ?? "anonym"`), och cookien är inte `HttpOnly` – stulen cookie ger direkt åtkomst |
| `Controllers/ApiController.cs` rad 61–67 (`Echo`) | Query-parameter `q` skrivs rakt in i HTML-svaret | CWE-79 (reflekterad XSS) | Medel–hög | Klassisk reflekterad XSS, kräver att offret klickar en länk |
| `Services/FileService.cs` rad 15–20 (`ReadDocument`) + `ApiController.cs` rad 69–74 (`Attachment`) | `Path.Combine(root, name)` utan sanering av `name` | CWE-22 (path traversal) | Hög | `name=../../appsettings.json` eller liknande läser filer utanför den avsedda mappen |
| `Program.cs` rad 44–49 (`UseDirectoryBrowser`) | Kataloglistning påslagen på `/files` | CWE-548 | Hög | `wwwroot/files/driftinstruktion.txt` innehåller riktiga (test-)lösenord för servicekonton, synligt för alla utan inloggning |
| `Services/ImportService.cs` rad 50–68 (`Ping`) | `host`-parametern skickas rakt in i `cmd.exe /c ping -n 2 {host}` | CWE-78 (OS-kommandoinjektion) | Kritisk | Fullständig kommandokörning på servern, t.ex. `host=localhost & whoami` |
| `Services/ImportService.cs` rad 18–31 (`ImportXml`) | `DtdProcessing.Parse` + `XmlUrlResolver` | CWE-611 (XXE) | Hög | Extern entitet kan läsa lokala filer eller trigga SSRF |
| `Services/ImportService.cs` rad 33–41 (`ImportJson`) | `TypeNameHandling.All` i Newtonsoft.Json | CWE-502 (osäker deserialisering) | Kritisk | Känt mönster för RCE via gadget-kedjor i .NET (t.ex. ysoserial.net) |
| `Controllers/ApiController.cs` rad 76–81, 83–87 (`Preview`, `Diag`) | Servern hämtar/pingar en URL/host som klienten anger fritt | CWE-918 (SSRF) | Medel–hög | Kan användas för att nå interna tjänster som annars inte är nåbara utifrån |
| `Services/CryptoService.cs` rad 15–19 (`HashPassword`) | Osaltad MD5 för lösenord | CWE-916 | Medel–hög | Trivialt att knäcka med rainbow tables, särskilt korta lösenord som `admin123` |
| `Services/CryptoService.cs` rad 21–45 | DES i ECB-läge med hårdkodad nyckel `"S4kerL4b"` | CWE-327, CWE-798 | Hög | Både föråldrad algoritm, farligt driftläge (ECB avslöjar mönster) och hårdkodad nyckel i källkoden |
| `appsettings.json` + `CryptoService.cs` rad 8–11, 57–65; nåbar via `ApiController.cs` rad 101–112 (`/api/config`) | SMTP-lösenord och partner-API-nyckel i klartext, dessutom exponerade via ett öppet API | CWE-798, CWE-200 | Hög | En enda oautentiserad GET-förfrågan läcker alla integrationshemligheter |
| `Data/UserRepository.cs` rad 58–76 (`StartPasswordReset`) | Statisk säkerhetsfråga + 6-siffrig kod från `new Random()`, koden visas direkt på sidan i stället för att mejlas | CWE-640, CWE-330 | Hög | Ingen hastighetsbegränsning, förutsägbar slumpkälla, och koden delas aldrig ut via en separat kanal – hela flödet går i en och samma webbsession |
| `Data/UserRepository.cs` rad 28 (`Authenticate`) | Loggar lösenordet i klartext vid lyckad inloggning | CWE-532 | Medel | Bryter mot dataminimering, farligt om loggar exponeras eller skickas vidare |
| `Controllers/ApiController.cs` rad 114–127 (`Report`) | `catch`-block returnerar `exception.ToString()` till klienten | CWE-209 | Medel | Läcker stack trace, filsökvägar och interna typnamn till en anropare |
| `Program.cs` rad 20–26 (CORS) | `AllowAnyOrigin().AllowAnyHeader().AllowAnyMethod()` | CWE-942 | Medel | Ingen begränsning av vilka webbplatser som får anropa API:t |
| `Program.cs` rad 32, 37–40; `appsettings.json` (`DetailedErrors`) | `UseDeveloperExceptionPage()` alltid på, samt anpassade svarshuvuden som avslöjar appversion och maskinnamn | CWE-1295, CWE-200 | Låg–medel | Underlättar för en angripare att kartlägga miljön innan ett riktigt angrepp |

Om läraren pekar på något av dessa och du inte hunnit gå igenom det i detalj: fall tillbaka på grundmetoden från steg 2 i modulen ovan – **vad kan hända, vem drabbas, hur lätt är det, och varför landar du i låg/medel/hög** – snarare än att försöka minnas ett facit.

---

## 5. Reflektionsmall — struktur att fylla i själv

Skriv inte av manuset ovan rakt in i reflektionen – omformulera det med egna ord, annars märks det i samtalet när läraren ber dig utveckla ett resonemang du inte själv formulerat. Använd punkterna nedan som checklista, inte som färdig text.

**1. Kodens syfte och användningsområde**
Väv in: ärendehanteringssystem i Blazor, kunder + intern drift + agenter som användare, hanterar ärendetext/kommentarer/kontodata inklusive personnummer, körs lokalt i labbmiljön men saknar i praktiken inloggningsspärr på de flesta vägar in.

**2. Identifierade risker med bedömd allvarlighetsgrad**
Minst två. Använd SQL-injektionen i `Delete`/`Search` som den ena, och antingen den saknade `Internal`-filtreringen eller den förfalskningsbara cookien som den andra – de är redan fullt motiverade ovan, omformulera med egna ord.

**3. Vald åtgärd med motivering**
Parametrisering i `Delete`. Nämn alternativen du övervägde (ORM, ren indatavalidering) och varför du valde bort dem – texten i avsnitt 1 ovan ger dig råmaterialet.

**4. Förbättringsförslag kopplat till en princip**
Koppla `CanSeeInternal()` in i `Search` → secure by default. Nämn gärna defense in depth som ett andra lager (behörighetskontroll även utanför databaslagret). Uppskatta kostnaden (1–2 timmar).

---

## 6. Snabbfakta att ha i bakhuvudet

- **App:** SakerLabb Support, Blazor Web App (statisk server-rendering), .NET 10, SQLite via `Microsoft.Data.Sqlite`.
- **Testkonton:** `admin`/`admin123` (Admin), `mohamed`/`Sommar2026!` (Agent), `lina`/`lina` (Agent), `peter`/`Passw0rd` (User), `sara`/`hejhej` (User).
- **Verktyg i KK2:** CodeQL (default setup, C#) för statisk analys, OWASP ZAP mot `http://localhost:5080` för dynamisk analys – *inte* mot Juice Shop.
- **Din branch:** `SafetyAnalysis`, hittills bara text i `labbrapportmall.md` (fynd 1 av 5 ifyllt). Inga kodändringar committade än.
- **Innan du lämnar in:** committa den faktiska fixen i `UserRepository.cs`, kör om CodeQL/ZAP så du har "bevis efter" till labbrapporten också – det är samma commit som ger dig underlag till både KK2 och KK3.

---

## 7. Checklista specifik för den här koden

- [ ] Implementera och committa fixet i `UserRepository.Delete` (avsnitt 1)
- [ ] Klipp ut de två snippen (fil + rad, ≤60 rader, behåll kommentarer) till PDF:en
- [ ] Skriv reflektionen med egna ord utifrån strukturen i avsnitt 5
- [ ] Öva att svara högt på minst tre av frågorna i avsnitt 3, utan att titta i det här dokumentet
- [ ] Bläddra igenom tabellen i avsnitt 4 en gång till kvällen innan, som repetition
- [ ] Ha `SakerLabb.Web` uppe och körbar (eller åtminstone koden öppen) på skärmen till samtalet
