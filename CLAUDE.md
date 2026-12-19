# CLAUDE.md – cad-apa

Läs den här filen vid varje sessionsstart. Den gäller alla sessioner i repot,
också de som styrs från telefonen.

## Projektet

cad-apa (motorn heter **Bacchus**) är ett webbaserat CAD-program för små
svenska arkitektkontor: plan, sektion, fasad, 3D, förteckningar, areor och
export (PDF, DXF, snart IFC). Ägare och enda användare i dag: Carl August
Agrell, arkitekt. Licens: AGPL-3.0 eller senare med försålda undantag
(`docs/LICENS.md`). SPDX-huvud i alla nya källfiler.

Stack: TypeScript, Vite, vitest, Playwright, three.js, pdf.js, PWA.
Carl August provar på Windows 11 i Chrome. **Telefonen är inget mål för
appen:** det som finns för telefon får ligga kvar men testas inte och styr
inga beslut. Svara alltid på svenska.

Inriktning (överst i `docs/PLAN.md`): små svenska projekt, och ett proof of
concept fram till pilotprojektet. Föreslå inget som inte behövs för en
bygglovshandling före piloten; lägg det under *Efter pilotprojektet*.

Färdplan: provning av 0.12 → Förarbete för IFC (0.12.5.10) → 0.12.6 IFC →
0.12.7 Utgåvor och PM → … → 0.13 pilotprojektet (Carl August ritar ett eget
hus) → inbjuden alfa → öppen beta med formatfrys. Inget av det är 1.0.

## Var saker står

| Fil | Innehåll |
| --- | --- |
| `docs/OVERLAMNING.md` | Läget nu, nästa steg, öppna frågor. **Läs först.** |
| `docs/PLAN.md` | Planen per version, Claudes val, *Inte gjort* |
| `docs/ARKITEKTUR.md` | Idén och principerna |
| `docs/UTVECKLING.md` | Koden, filformatet, nya objekttyper, *Arbeta i sandlådan*, *Kända begränsningar* |
| `README.md` | Vad varje version märks i ritningarna (blir release-text) |
| `docs/FLYTT.md` | Flytten till cad-apa.danaid.cloud |
| `docs/arkiv/` | Äldre planer, utveckling och README |
| `docs/specs/` | Utredningar och granskningar från claude.ai-projektet |

Planen räknas i versioner, aldrig i steg. Klara versioner (beslut, Claudes
val, koden) ligger i `docs/arkiv/`; sök i hela `docs/` när något ska slås
upp.

Utredningarna (IFC, export, granskningar …) skrivs i claude.ai-projektet
*cad-apa*, som Claude Code inte når. Finns en specifikation inte i
`docs/specs/`, be Carl August lägga in den i stället för att gissa.

## Kommandon

Kontrollera de exakta skripten i `package.json`; i stort sett:

- `npm ci` – installera
- `npx tsc --noEmit` – typerna
- `npm test` – vitest (ca 1 040 tester, 13–16 s); också i slumpad ordning
- `npm run build` och `npx vite preview` – bygget i `dist/`
- Playwright mot `dist/` för allt som syns (se *Arbeta i sandlådan*)
- `npm run preview:artifact` – demon (`artifact/cad-apa.html`), **bara när
  han ber om det**

## Git och publicering – viktigast

- **Pusha aldrig till `main`.** Varje push till `main` publiceras direkt
  på VPS:en, https://cad-apa.danaid.cloud/ (`publicera-vps.yml`), och
  skapar en release (`release.yml`). Webbhotellet hos Loopia är avslutat
  och FTP-publiceringen borttagen (`docs/FLYTT.md`). `main` är skyddad med en regel
  (*skydda main*): direkta pushar och force-pushar nekas, och ändringar
  kommer bara in via en PR som slås ihop med **Squash**.
- Jobba i en egen gren: `version/0.12.5.10-forarbete-ifc`,
  `fix/<kort-namn>` eller `test/<kort-namn>`.
- Avsluta med att pusha grenen och öppna en pull request mot `main` med
  `gh pr create`. Vänta sedan: Carl August granskar och slår ihop själv,
  oftast från telefonen. Slå aldrig ihop själv (`gh pr merge`) och försök
  inte gå runt regeln, inte heller om en push nekas.
- En PR kan inte slås ihop förrän kontrollen **test** är grön
  (`.github/workflows/test.yml`: `npm ci`, `tsc`, `npm test` och
  `npm run build`), och grenen måste vara i fas med `main`. Se att
  kontrollen går igenom (`gh pr checks`) innan du säger att PR:en är klar;
  fallerar den, rätta på samma gren.
- **"Push godkänd"** betyder att du får pusha din gren och öppna PR:en,
  aldrig att pusha till `main`.
- PR-titeln blir commit-meddelandet på `main` efter squash: skriv den som
  en kort mening om vad som ändras, med versionsnumret om det finns.
- Nästa gren utgår från en uppdaterad `main` (`git fetch` och
  `git switch -c <gren> origin/main`), så att den inte bär med sig
  commits från en redan sammanslagen gren.
- När han har slagit ihop: se att publiceringen gick igenom
  (`gh run list`) och säg till om något fallerade.
- **Höj versionen sist**, när versionen är klar, i `src/core/engine.ts`,
  `package.json` och `package-lock.json`, och skriv README-avsnittet före.
- Ändra inte arbetsflödena, secrets eller `security: strict` utan att fråga.
- Skriv aldrig lösenord, nycklar eller serveradresser i koden eller i
  dokumenten.

## Versionsnummer

- Nya funktioner får tredje siffran (0.12.6, 0.12.7 …).
- Fjärde siffran är för snabba buggfixar utan nya funktioner.
- Inga b-versioner; ta nästa lediga nummer.
- En granskning höjer inte numret, eller får en fjärde siffra om något
  syns.
- Nästa lediga: se `docs/OVERLAMNING.md`.

## Filformatet

- Höj `FORMAT_VERSION` när formatet ändras; äldre filer får ett
  meddelande (`parse` i `src/storage/format.ts`).
- Nya parametrar och fält läggs till som valfria; de har hittills inte
  krävt ett nytt format.
- Inga migreringar före formatfrysen; skriv den kortaste, bästa koden.
  Formatändringar behöver inte samlas till stora uppdateringar.
  Formatfrysen får aldrig hindra ny funktionalitet.
- Efter formatfrysen får varje formatändring en migrering i
  `src/storage/format.ts` och ett test som öppnar en fil i det gamla
  formatet.
- `normalize` ska behålla okända fält.

## Koden och prestandan

- `tests/prestanda.test.ts` ska gå igenom.
- Undvik algoritmer som prövar varje objekt mot alla andra; pröva bara
  grannar (`BoxIndex` i `src/geometry/boxIndex.ts`, eller `boxOf` och
  `boxesTouch` i `src/geometry/boolean.ts`).
- Ändringar i flera objekt görs i en transaktion, inte en per objekt.
- Nya delar av gränssnittet läggs som egna filer i `src/ui/app/`, inte i
  `src/ui/app.ts`.

## Tester

- Varje ändring får tester. En bugg får först ett test som fallerar.
- Hela sviten ska gå igenom innan PR:en öppnas, också `tsc`.
- Det som syns provas i Playwright mot `dist/`, med skärmbilder i PR:en.
- Kör differentialtestet (`tests/differential.test.ts`) när cacharna,
  planen, 3D eller sektionerna ändras.
- Export: läs tillbaka det som skrivs (DXF med egna läsaren eller `ezdxf`,
  IFC med web-ifc, PDF med pdf.js).
- Säg i PR:en vad som **inte** är provat.
- Snabbläge för småfixar: typer och tester räcker, skärmbilder bara när
  ändringen syns. README och versionsnummer uppdateras ändå.
- Hela körningen ska ta under en minut.

## Ord i appen och i texterna

Svenska i hela appen, inga engelska ord.

- Menyn vid markeringen heter **smartmeny** (inte palett eller snabbmeny).
- **smarttext**, **smartobjekt**, **smartgrupper**, **smartspöt**,
  **dumbs**.
- Symboler heter **-markör**: nivåmarkör, sektionsmarkör, fasadmarkör.
  Aldrig nivåkota, sektionslinje eller fasadlinje.
- Vyerna heter *Sektion* och *Fasad*; fasader *Fasad mot …* efter
  väderstrecket.
- Listorna heter **förteckningar**. En **uppställning** är en elevation av
  en byggdel eller ett rum; säg aldrig uppställning om en förteckning.
- **Littera** med två siffror som förval (T01, M01, RÄ01).
- **stilboken** med flikarna Stil, Typer och Allmänt; ett **ställe**.
- Fliken för situationsplanen heter **Platsen**.
- Trappan: plansteg, sättsteg, vangstycke, vilplan, kilsteg, stegnos,
  gånglinje.
- Räcket: räckestyp, stolpe, handledare, ledstång, liggare, spjälor,
  fyllning, grind; vid kilstegen *Utjämnad* eller *Hoppande*.
- Exporten: Exportera, exportuppsättning, utgåva, ändringsbeteckning,
  revideringsmoln, handlingsförteckning, ändrings-PM.

## Regler och varningar

- Standarder följs som förval, gärna med en inställning för att avvika.
- Varningar, aldrig spärrar.
- Hänvisa till rätt föreskrift där det är föreskrift: säkerhet vid
  användning BFS 2024:9, tillgänglighet BFS 2024:12, utrymning BFS 2024:7.
  Areor enligt SS 21054:2020, dörrarnas fria mått enligt SS 91 42 21:2006.
- Det som är vedertaget men inte står i föreskriften får texten *avviker
  från praxis*.
- Slå upp siffror i föreskrifterna, aldrig ur minnet. Finns de inte i
  repot, fråga.

## Så jobbar vi

- Börja inte på något nytt som han inte bett om. Diskutera först,
  sammanställ ändringarna och kör när han säger till. Inom en uppgift han
  har gett: fatta de små valen själv (se nedan).
- Säg före bygget hur stor en ändring är (liten, mellan, stor) och om den
  riskerar att behöva mer än en session. Hellre mindre versioner eller en
  uppdelning än att krama in för mycket.
- En session per version. Småversioner (0.12.5.x …) har 3–6 punkter.
- Ungefär var tredje version föreslås en granskningssession utan nya
  funktioner: städa, dela upp stora filer, leta efter långsam kod och gå
  igenom testerna (slå ihop dubbletter, ta bort tester som prövar samma sak
  eller låser detaljer utan anledning).
- **Lägg inte till funktioner utöver det som är planerat.** Föreslå dem i
  stället som en punkt i PR:en eller överlämningen.
- Frågor till Carl August: högst tre per version, bara sådant som ändrar
  ritningen eller en uträkning, med Claudes förslag i varje fråga. Märk dem
  med bokstäver (A, B, C), inte siffror.
- Fattar du ett val själv: gör det, skriv det under *Claudes val* i
  `docs/PLAN.md` och gå vidare.
- Ingen demo och ingen zip om han inte ber om det. Svaren behöver inte
  sluta med demolänken.

## När Carl August styr från telefonen

- Svaren läses på en mobilskärm: led med resultatet, håll det kort och
  undvik långa kodblock och tabeller.
- När arbetet är klart: skriv en sammanfattning på högst tio rader med
  PR-länken, vad som är provat och vad han behöver prova själv. Be om en
  push-avisering.
- Fråga bara när du verkligen är blockerad. Annars: fatta valet, skriv ned
  det och fortsätt.

## Före sessionens slut

1. Tester och `tsc` gröna, PR öppen.
2. Uppdatera `docs/OVERLAMNING.md` (kort: läget, nästa steg och
   **färdplanen**, en rad per version),
   `docs/PLAN.md` (Claudes val, *Inte gjort*) och `docs/UTVECKLING.md`
   (koden).
3. Påminn Carl August om att lägga en kopia av överlämningen i
   claude.ai-projektet (`claude/cad-apa-overlamning.md`), eftersom du inte
   når det.
4. Säg till om kontexten börjar bli lång, så att nästa uppgift kan tas i
   en ny session.
