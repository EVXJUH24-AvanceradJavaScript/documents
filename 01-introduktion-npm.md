# Introduktion till NPM

Node Package Manager, förtkortat 'NPM', är pakethanteraren för NodeJS. NodeJS är plattformen som React skrivs i. NPM kan användas för att enkelt installera bibliotek, ramverk och paket (som React exempelvis).

NPM består av ett register med paket ([npmjs.com](https://www.npmjs.com/)) och en CLI för att interagera med registret (installera & avinstallera paket).

Vid installation av NodeJS kommer NPM med och därefter kan CLI-verktyget användas, exempelvis:

```bash
npm search react
```

## package.json

`package.json` är "hjärtat" i ett NodeJS projekt, och det kan se ut såhär:

```json
{
  "name": "mitt-projekt",
  "version": "1.0.0",
  "description": "Ett exempel projekt",
  "main": "index.js",
  "dependencies": {
    "react": "^18.2.0"
  },
  "devDependencies": {
    "vite": "^4.0.0"
  }
}
```

`package.json` håller koll på vilka paket som har installerats med deras versioner, och även andra inställningar som projektets namn, version, beskrivning, ägare och skapare, skript och mer. I de flesta fall genereras denna automatiskt med all nödvändig information, och den behöver sällan modifieras manuellt.

## Skapa ett nytt projekt

För denna React kurs är det oviktigt att veta hur ett nytt NodeJS projekt skapas manuellt, men såhär kan det se ut:

```bash
# Skapa ny mapp och navigera dit
mkdir mitt-projekt
cd mitt-projekt

# Initiera NPM projekt
npm init

# Eller snabbt med standardvärden
npm init -y
```

Detta ger en helt tom grund utan några paket. För att skapa ett React projekt kan vi använda [vite.dev](https://vite.dev/) istället. Det kan se ut såhär efter installation:

```bash
npm create vite@latest
```

Därefter kan man välja inställningar som bibliotek (React) och språk (JavaScript).

## Installera paket (release)

För att installera fler NPM paket används `npm install`. Dessa används i applikationen vid "release" mode, eller med andra ord alltid.

```bash
# Installera ett paket
npm install react

# Kortversion
npm i react

# Installera specifik version
npm install react@18.2.0
```

## Installera paket (development)

Man kan även installera "development" paket med `npm -D install`. Dessa kommer endast användas under utveckling men ignoreras vid "release" mode. Det kan vara användbart för debugging-verktyg exempelvis, eftersom de endast behöver medans man utvecklar.

```bash
# Endast för utveckling
npm install --save-dev vite
npm install -D vite

# Installera globalt
npm install -g create-react-app
```

## package-lock.json

I NodeJS projekt finns även en `package-lock.json` fil som håller koll på olika saker. Det är en automatiskt genererad fil och ska inte modifieras alls. Den:

- Låser exakta versioner av alla beroenden
- Säkerställer samma versioner i alla miljöer
- **Ska alltid** committas till version control (Git)

## node_modules mappen

Tillsammans med `package.json` och `package-lock.json` finns det en `node_modules` mapp i ett NodeJS projekt. I denna mapp ligger koden för alla installerade paket, exempelvis React om det är installerat. Den ska inte modifieras och genereras automatiskt vid installation av paket. Om strul uppstår med något paket kan man radera hela mappen och köra:

```bash
# Installerar om alla paket
npm install
```

Notera att `node_modules` kan bli väldigt stor och **SKA INTE** committas till version control (Git). Lägg med andra ord till den i `.gitignore`.

## Återinstallera beroenden

```bash
# Om du klonar ett projekt eller node_modules saknas
npm install

# Installerar alla beroenden från package.json
# Använder package-lock.json för exakta versioner
```

## Avinstallera paket

```bash
# Ta bort ett paket
npm uninstall react
npm remove react
npm rm react

# Ta bort utvecklingsberoende
npm uninstall --save-dev vite
npm uninstall -D vite
```
