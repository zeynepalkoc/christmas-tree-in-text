# A Christmas Tree in Text

[Play with the live Christmas tree](https://christmas-tree-in-text.naytmail.chatgpt.site)

An interactive holiday installation built from live text in Canvas 2D. [Pretext](https://github.com/chenglou/pretext) reflows thousands of characters around tinsel and baubles as you move them.

- Draw or reposition tinsel and place ornaments with the bottom toolbar. Choose round, star, heart, snowflake, gift, bell, or candy cane ornaments from the shape selector; each can be moved and removed just like a bauble. The shaped ornaments have their own festive colours; round baubles use the selected palette colour.
- Shake the tree with the shake button, or drag the branches with no decoration tool selected.
- Click the star or press **P** to turn on the lights. Press **R** to replay the opening.
- Switch between six colour themes without losing your decorations.
- Open **How to play** for a quick guide, and use **Save image** to download the tree as a PNG.

## Hand tracking

Select the hand icon and allow camera access. Camera frames are processed locally in the browser.

- Pinch with your left hand and move to draw tinsel. Pinch and release with your right hand to place a bauble.
- Point at a decoration and pause to pick it up. Move your finger, then stop pointing to release it.
- Sweep an open palm to shake loose letters. Close and open a fist to collapse and rebuild the tree.
- Touch your index fingertips together and your thumbs together to cast the lights spiral. Hold up a peace sign to switch themes.
- Press **H** to toggle the clean recording view with the portrait camera and gesture label.

## Run locally

Use Node.js 20 or later.

```sh
npm ci
npm run dev
```

Run `npm run build` to check TypeScript and create the production build in `dist/`.

## About this version

This version adds an in-app guide and PNG export to the project supplied as “A Christmas Tree in Text”. The original project’s Instagram credit and live link are retained above and in the app. No license file was included in the supplied archive; check the original project’s terms before redistributing it publicly.
