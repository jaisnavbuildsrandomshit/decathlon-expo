# Decathlon · Principles of Management · Expo deck

A Principles of Management group project on Decathlon (India and Singapore), presented as a 3D scrolling deck: the slides ride a slanted runway over a 3D model of Decathlon Andheri West, built from our store visits on 21 October and 29 November 2026.

Group: Dhruv, Dhriti, Eshika, Drashti and Divyansh. This is a student project; it is not affiliated with or endorsed by Decathlon.

## Controls

- **Scroll** or swipe to glide along the runway; **← →**, **Space** or **Page Up / Down** step one slide.
- **Shift + ~** or **ENTER STORE** steps into the full 3D store walkthrough; **Shift + ~**, **Esc** or **Back to the deck** returns.
- **F** fullscreen. Links such as `#5` open a slide.

## Running it locally

The 3D store loads as a module, so serve the folder rather than opening the file directly:

```
npx http-server . -p 5173
```

## Credits

- Store photos: our own visits to Decathlon Andheri West. Sources for each claim are on the slides.
- Fonts: Archivo, Inter and JetBrains Mono (SIL Open Font License).
- 3D: [three.js](https://threejs.org) r160 (MIT). People are the three.js example models: a Ready Player Me avatar, and Mixamo's Michelle and X Bot.
