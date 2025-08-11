# Lifecycles

Livscyklar är funktioner som automatiskt anropas när komponenter laddas in och laddas ut. I React finns funktionen `useEffect` för detta. Föreställ dig exempelvis att du behöver ladda in lite data från ett API. En första tanke ger:

```jsx
import { useEffect } from "react";

function App() {
  fetchDataFromAPI();
  return <>...</>;
}
```

Det finns ett stort problem med detta sätt: varenda gång App komponenten behöver uppdateras, på grund av en state exempelvis, kommer koden att köras om. Men oftast behöver datan från API:et endast laddas in en gång, typiskt sätt när webbsidan laddas in. För att undvika att API:et anropas varje gång används `useEffect`:

```jsx
import { useEffect } from "react";

function App() {
  useEffect(() => {
    console.log(
      "This will run as soon as the App component loads, and only once",
    );
    fetchDataFromAPI();
  }, []);

  return <>...</>;
}
```

Nu, även om en state uppdateras, sker inget API anrop och datan hade hämtats en enda gång. Notera även att `useEffect` tar in två argument: först funktionen som skall anropas en gång, och sedan en array med "dependencies". Detta beskrivs inte här då det sällan används.

## Ett exempel att leka runt med

Följande exempel visar hur livscyklar fungerar tillsammans med (eller utan) states. Kopiera gärna exemplet och testa själv.

```jsx
function LifecycleExample() {
  useEffect(() => {
    console.log("Opened");
  }, []);

  return <div>Showing</div>;
}

function App() {
  const [open, setOpen] = useState(false);

  return (
    <>
      {open ? <LifecycleExample /> : null}
      <button onClick={() => setOpen(!open)}>Open</button>
    </>
  );
}
```
