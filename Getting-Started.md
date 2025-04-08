# Getting Started

Titanium Animate is a lightweight and powerful JavaScript animation framework built on top of the Web Animations API.

## Installation

### Via NPM
```bash
npm install titanium-animate
```

### CDN
```html
<script type="module" src="https://unpkg.com/titanium-animate"></script>
```

## Usage
```js
import { Animate, Easing, Fill } from "titanium-animate";

Animate(document.querySelector(".box"), {
  duration: 1000,
  easing: Easing.EaseInOut,
  fill: Fill.Forwards,
})
  .from({ left: "0px" })
  .to({ left: "300px" })
  .start();
```
