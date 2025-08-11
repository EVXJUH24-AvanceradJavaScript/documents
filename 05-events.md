# Events

React låter oss lägga till event handlers genom attribut såsom `onClick`, `onChange` och `onSubmit` för att hantera händelser. I dessa attribut kopplas funktioner som anropas vid passande händelser. Ett exempel med en knapp och `onClick` kan se ut som följande:

```jsx
function CustomButton() {
  return (
    <button onClick={() => console.log("Button was clicked")}>Click Me</button>
  );
}
```

Funktionen kan också delas upp:

```jsx
function CustomButton() {
  const whenClicked = () => {
    console.log("Button was clicked");
  };

  return <button onClick={whenClicked}>Click Me</button>;
}
```

Event-handling funktioner kan också passeras som props vid behov:

```jsx
function CustomButton({ onButtonClicked, title }) {
  return <button onClick={onButtonClicked}>{title}</button>;
}

function App() {
  return (
    <>
      <CustomButton onButtonClicked={() => alert("Hello!")} title="A button" />
    </>
  );
}
```

## Parametrar

Event parametrar fungerar likt vanlig JavaScript:

```jsx
function CustomButton() {
  const whenClicked = (event) => {
    console.log("Element clicked: ", event.target);
  };

  return <button onClick={whenClicked}>Click Me</button>;
}
```

## Events, states och input fält

För att hantera input fält används events och states tillsammans:

```jsx
import { useState } from "react";

function MyInputs() {
  const [input, setInput] = useState("");

  return (
    <>
      <input value={input} onChange={(event) => setInput(event.target.value)} />
      <p>Du skrev: {input}</p>
    </>
  );
}
```
