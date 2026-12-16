<h1 align="center">
@amodx/elm
</h1>

<p align="center">
<b>A small, light weight way to build HTML in TypeScript.</b>
</p>

<p align="center">
<a href="https://www.npmjs.com/package/@amodx/elm"><img src="https://img.shields.io/npm/v/@amodx/elm?color=8A2BE2&label=@amodx/elm" alt="npm version"></a>
<a href="./LICENSE.md"><img src="https://img.shields.io/badge/license-MIT-8A2BE2" alt="license"></a>
</p>

---

Elm is not a framework with a virtual DOM. `elm` just creates real DOM elements
with typed props, so you get type checking on everything without a build step
or JSX. Components are plain functions that return elements. When something
needs to change you use a signal to update the element directly.

## Install

```console
npm install @amodx/elm
```

## Creating Elements

```ts
import { elm } from "@amodx/elm";

//tag, props, and then children
const title = elm("h1", { className: "title" }, "Hello World");

//passing a string as props sets the class name
const box = elm("div", "box", elm("p", null, "Some text"));

document.body.append(title, box);
```

Props are the element's own properties so they are fully typed, plus a few extras:

```ts
elm(
  "button",
  {
    className: "play-button",
    onclick: () => startGame(),
    style: { backgroundColor: "purple" },
    dataset: { menu: "main" },
    attributes: { "aria-label": "Play" },
  },
  "Play"
);
```

## Components

```ts
import { elm, frag } from "@amodx/elm";

function MenuButton(text: string, onClick: () => void) {
  return elm("button", { className: "menu-button", onclick: onClick }, text);
}

function MainMenu() {
  return frag(
    elm("h1", null, "My Game"),
    MenuButton("Play", () => startGame()),
    MenuButton("Options", () => openOptions())
  );
}

document.body.append(MainMenu());
```

## Refs

```ts
import { elm, useRef } from "@amodx/elm";

const inputRef = useRef<HTMLInputElement>();

const form = elm(
  "div",
  null,
  elm("input", { ref: inputRef, placeholder: "Name" }),
  elm("button", { onclick: () => console.log(inputRef.current!.value) }, "Save")
);
```

## Signals

A signal holds a value. Elements can listen to it and update themselves when the
value changes.

```ts
import { elm, useSignal } from "@amodx/elm";

function Counter() {
  const count = useSignal(0);

  return elm(
    "div",
    null,
    elm("p", {
      textContent: "0",
      signal: count.add((elm) => (elm.textContent = String(count.value))),
    }),
    elm("button", { onclick: () => count.value++ }, "Add")
  );
}
```

Setting `count.value` to a new value runs every listener. You can also call
`count.broadcast()` to run them without changing the value.

## Hooks

```ts
elm("div", {
  hooks: {
    afterRender: (element) => console.log("created", element),
    mount: () => console.log("added to the page"),
    unmount: () => console.log("removed from the page"),
  },
});
```

## Other Helpers

- `elm.svg(tag, props, ...children)` creates SVG elements.
- `elm.css(cssString)` adds a style sheet to the page.
- `elm.animate(element, keyframes, options)` runs a Web Animation.
- `elm.appendChildren(parent, children)` appends children the same way `elm` does.

---

Part of the [Amodx](https://github.com/Amodx/Libraries) libraries. You can get
all of them at once with [@amodx/suite](https://www.npmjs.com/package/@amodx/suite).
