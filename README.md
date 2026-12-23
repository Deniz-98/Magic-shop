# Magic Shop

Det här är min e-handel för Magic: The Gathering. Jag spelar själv och tänkte att det
vore roligt att bygga en butik som säljer singelkort, boosters, boxar och Commander-deck.

Projektet är gjort i kursen Utveckling mot E-handelsplattformar.

Butiken: https://magic-shop-roipthuq.myshopify.com
(Den är lösenordsskyddad eftersom det är en development store, lösenordet skickar jag med i inlämningen.)

## Plattform

Jag valde Shopify. Alla produkter, priser, lagersaldon och produkttyper lägger jag in och
ändrar i Shopify admin, inte i koden.

## Temat

Jag utgick från Shopifys Skeleton-tema eftersom det är väldigt avskalat, så att jag kunde
bygga det mesta själv. Det jag har gjort:

- `sections/hero.liquid` – bannern på startsidan med de fem manafärgerna
- `sections/product-grid.liquid` – rutnätet med produkter på startsidan
- `sections/product.liquid` – produktsidan, byggd om från grunden
- `sections/collection.liquid` – sidan med alla produkter
- `sections/scryfall-card.liquid` – kortinfon från Scryfall (mer om den nedan)
- `assets/magic-theme.css` – mina globala stilar, färger, knappar osv.

Jag har lagt till inställningar i schemat på sectionerna så att man kan ändra t.ex. rubriker,
knapptext och antal produkter direkt i Shopifys temaeditor.

## Min egen funktion – kortinfo från Scryfall

När man säljer singelkort vill kunden ofta veta mer om kortet innan man köper, t.ex. vad
det gör, vilka format det är lagligt i och vad det brukar kosta. Därför kopplade jag
produktsidan till Scryfalls API.

Så här funkar det:
1. Om produkten har produkttypen `singelkort` visas sectionen på produktsidan
2. JavaScript tar produktens titel och gör en `fetch` mot Scryfall
3. Svaret används för att visa kortbild, regeltext, set, marknadspris och vilka format kortet är lagligt i

Boosters och boxar har andra produkttyper så där visas ingen kortinfo.
Jag escapar texten från API:t innan den läggs in i HTML:en så att inget konstigt kan köras som kod.

## Google Analytics

Google Tag Manager ligger i `snippets/gtm.liquid` och laddas i `layout/theme.liquid`
(en del i head och en del direkt efter body). Själva GA4 har jag sedan lagt in som en tagg
inne i GTM, så om jag vill lägga till fler spårningar behöver jag inte röra koden.

## Köra projektet lokalt

1. `npm install -g @shopify/cli@latest`
2. Klona repot och gå in i mappen
3. `shopify theme dev --store magic-shop-roipthuq.myshopify.com`
4. Öppna http://127.0.0.1:9292

## Deploy

Temat är uppladdat med `shopify theme push` och publicerat som butikens aktiva tema.