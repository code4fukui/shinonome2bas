# shinonome2bas
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

This project provides a JavaScript class to load and use the Shinonome font, and an example HTML page that demonstrates its usage.

## Demo
The [example HTML page](https://code4fukui.github.io/shinonome2bas/) allows you to preview the Shinonome font and generate BAS code for the IchigoJam system.

## Features
- Loads the Shinonome font from a remote URL
- Provides a `ShinonomeFont` class to access the font's character bitmaps
- Includes an example HTML page that demonstrates the font usage

## Requirements
- A modern web browser that supports the Fetch API

## Usage
To use the Shinonome font in your own project, follow these steps:

1. Import the `ShinonomeFont` class from the `ShinonomeFont.js` file.
2. Call the `create()` method to load the font of a specific size and font family.
3. Use the `getBitPattern()` method to retrieve the bitmap pattern for a character.

Here's an example:

```javascript
import { ShinonomeFont } from "./ShinonomeFont.js";

const font = await ShinonomeFont.create(16, "kanjic");
const bitPattern = font.getBitPattern("福");
```

## License
This project is licensed under the [MIT License](LICENSE).
