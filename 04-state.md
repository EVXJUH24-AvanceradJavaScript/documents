# State

De flesta webbplatser innehåller dynamisk information. Det betyder att innehållet på webbplatsen kan variera beroende på tid och händelser. Nyhetssidor behöver exempelvis uppdatera innehåll väldigt ofta. Med React så hanteras dynamiskt innehåll med states.

En state är ett värde i en komponent (som liknar en vanlig variabel) som kan uppdateras. När state värdet ändras så renderas komponenten om igen och uppdaterar innehållet. Med funktion-komponenter så hanteras states med "useState". Det klassiska exemplet för att visa states är Counter-komponenten, som kan se ut såhär:

```jsx
import { useState } from "react";

function Counter() {
  const [number, setNumber] = useState(0);
  return (
    <>
      <div>{number}div>
      <button onClick={()  setNumber(number + 1)}>Incrementbutton>
    </>
  );
}
```

Tanken bakom komponenten ovanför är att ha ett nummer som visas, och en knapp som kan öka numret med ett. För att uppnå detta används en state-variabel eftersom vanliga variabler inte fungerar. States är det enda sättet att automatiskt uppdatera information i en komponent (om man vill kunna göra ändringar). Vid ett anrop av funktionen så kommer hela komponenten att renderas om. useState returnerar en array med två värden: en referens till state- värdet och en funktion för att uppdatera värdet. Funktionen måste användas vid ändring; om man ändrar värdet direkt genom variabeln fungerar det inte. Eftersom useState alltid returnerar samma sak så används destructuring för att hjälpa till.

## Fetching

Vid användning av API:er och fetch kombineras states och livscyklar för att läsa in data. Det kan se ut som följande:

```jsx
import { useEffect, useState } from "react";

function FetchExample() {
  const [data, setData] = useState([]);

  useEffect(() => {
    fetch("https:jsonplaceholder.typicode.com/comments")
      .then((response) => response.json())
      .then(setData);
  });

  return (
    <div>
      {data === null ? <span>Loading...</span> : (
        data.map((value) => <div key={value.id}>{value.name}</div>)
      )}
    </div>
  );
}
```

`useEffect` kör en viss kod så fort komponenten laddas in en gång. Därefter fetchas data från ett API som laddas in i `data` state-variabeln. När det händer kommer React automatiskt ladda om komponenten för att visa den nyhämtade datan.
