# Context

Ibland behöver man ha många props som passeras ned flera nivåer av komponenter. I dessa fall kan context användas för att automatiskt få in en prop till flera komponenter, istället för att behöva hantera props för varje komponent.

Ta följande exempel (notera att det bara är för att visa context och har inte någon speciell funktion):

```jsx
function App() {
  return <Sub name="Ironman" />;
}

function Sub({ name }) {
  return <SubSub name={name} />;
}

function SubSub({ name }) {
  return <SubSubSub name={name} />;
}

function SubSubSub({ name }) {
  return <div>Hi, my name is {name}</div>;
}
```

I exemplet skickas samma prop ned i tre olika komponenter. Detta blir väldigt rörigt om flera props måste skickas ned, eller om det är ännu fler komponenter som behöver dem. Istället kan context användas som följande:

```jsx
import { createContext, useContext } from "react";

// Varje context har ett startvärde som anges här
const NameContext = createContext("");

function App() {
  // Här konfigurerar context. Alla barn till
  return (
    {/* Här konfigureras context. Alla barn härifrån kommer ha tillgång */}
    {/* Här skickar man in det nuvarande värdet för context, och man kan göra det till en state för att kunna ändra på värdet */}
    <NameContext.Provider value="Ironman">
      {/* Props behövs inte här längre */}
      <Sub />
    </NameContext.Provider>
  );
}

function Sub() {
  // Props behövs inte här längre
  return <SubSub />;
}

function SubSub() {
  // Props behövs inte här längre
  return <SubSubSub />;
}

function SubSubSub() {
  // Context kan hämtas här direkt
  const name = useContext(NameContext);
  return <div>Hi, my name is {name}</div>;
}
```

Det finns inte längre några props och det räcker med att använda en `useContext` hook i komponenten längst ned i hierarkiet eftersom det är den enda komponenten som faktiskt behöver värdet. Detta blir mycket enklare att hantera, och det spelar ingen roll hur många komponenter man har.

För att ändra värdet som skickas med context så ändras value (vilket i koden visas som "Ironman") i `NameContext.Provider`. Värdet där kan också vara en annan prop eller state.
