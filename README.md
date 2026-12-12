# Bildverkstan

Bildverkstan is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://bildverkstan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/bildverkstan

> Bygg en bild som följer en kompositionsregel: spegelvänd kring mitten, största formen i mitten, tre lika på rad med rött mot blått. Bild åk 7–9.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Bygg en bild som följer en kompositionsregel: spegelvänd kring mitten, största formen i mitten, tre lika på rad med rött mot blått. Bild åk 7–9.

![Bildverkstan](public/kort.png)

**Spela:** https://bildverkstan.skolappar.org · **På Skolappar:** [skolappar.org/app/bildverkstan](https://www.skolappar.org/app/bildverkstan) · öppen källkod (MIT)

## Om appen

Bildverkstan tränar bildkomposition och formers och färgers betydelsebärande egenskaper i bild åk 7–9 (BL.7-9.2.1). Eleven trycker på en form och en färg i bricklådan och sedan på en ruta i bilden – två tryck, ingen dragning. Ett tryck på en lagd form tar bort den.

Varje uppdrag ger en regel i taget och kriterierna bockas av live medan bilden byggs. Nivå 1 – symmetri: varje form ska ha en tvilling på andra sidan mittenlinjen, så bilden blir spegelvänd. Nivå 2 – fokus: den största formen ska ligga i bildens mittfält, där blicken landar först. Nivå 3 – rytm och kontrast: tre lika former på rad skapar rytm, och rött som möter blått skapar kontrast.

Fel kostar ingenting: en form som bryter regeln räknas bara inte, kriteriet förblir obockat och eleven kan flytta eller ta bort den. Efter nio sekunder utan framsteg pulserar en ledtråd som visar var nästa form passar. När alla kriterier sitter skrivs regeln ut och läses upp – till exempel ”Spegelbild: varje form har en tvilling på andra sidan mitten.” – och eleven får en stjärna.

Efter varje nivå jämför eleven sin egen bild med en omkastad variant och väljer vilken som känns lugnast. Båda svaren accepteras, och appen berättar vad skillnaden förmedlar: den ordnade bilden känns ofta lugn, den lekfulla har mer rörelse. Det är den betydelsebärande delen av kunskapskravet – att form, färg och placering styr vad en bild säger.

15 uppdrag i tre nivåer, 15 stjärnor, ingen tid och inga liv. Allt som sägs finns också som färdig svensk röstfil och står skrivet, så appen fungerar med ljudet avstängt. Allt ryms på en skärm utan scroll, alla tryckytor är minst 44 px, och inget hämtas från andra webbplatser. Ingen inloggning, ingen reklam, inga länkar ut och inga uppgifter om barn sparas.

## Läroplanen

Bildverkstan följer Lgr22 och tränar det här centrala innehållet:

- **Bild, åk 7–9 – Tekniker, verktyg och material:** Former, färger och bildkompositioner samt deras betydelsebärande egenskaper och hur dessa kan användas i bildskapande arbete. (BL.7-9.2.1)

## Om Skolappar

Bildverkstan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Bildverkstan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
