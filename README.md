# Notkollen

Läs noter i musik åk 4–6. Hur många slag får noten, vilken ton står det på notsystemet och hur många slag fattas i takten.

![Notkollen](public/kort.png)

**Spela:** https://notkollen.skolappar.org · **På Skolappar:** [skolappar.org/app/notkollen](https://www.skolappar.org/app/notkollen) · öppen källkod (MIT)

## Om appen

Notkollen tränar notläsning. En not ritas upp och eleven trycker på det av tre kort som stämmer. Frågan står skriven och läses också upp.

Tre nivåer, fem uppgifter i varje:
• Nivå 1 – Hur många slag får noten? Fjärdedelsnot (ett slag), halvnot (två slag), helnot (fyra slag), åttondelsnot (ett halvt slag) och prickad halvnot (tre slag).
• Nivå 2 – Vilken ton står det här? Noten läses av på G-klavens notsystem – linjer och mellanrum (E, G, A, H, C). Tonen hörs när svaret är rätt.
• Nivå 3 – Hur många slag fattas? En 4/4-takt står på tavlan med en eller flera noter, och eleven räknar ut hur många slag som fattas för att takten ska bli full.

Ett rätt svar ger en stjärna om det kom på första försöket; ett fel kostar ingen stjärna. Efter ett fel kommer en uppmaning att titta igen, efter två försök pulserar rätt kort. All text finns också skriven, så appen fungerar med ljudet avstängt.

Appen lär: att läsa enkla notvärden, att hitta en ton på notsystemet och att förstå hur en takt byggs upp.

## Läroplanen

Notkollen följer Lgr22 och tränar det här centrala innehållet:

- **Musik, åk 4–6 – Musikens verktyg:** Musiksymboler, grafisk notation, ackordbeteckningar och grundläggande notkännedom. (MU.4-6.2.5)

## Om Skolappar

Notkollen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Notkollen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
