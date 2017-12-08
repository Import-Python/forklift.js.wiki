![forklift.js](https://user-images.githubusercontent.com/13824197/31257099-af7bbeba-aa04-11e7-8a60-ea2cc96c9cee.png "forklift.js")

---

# PaletteLoader - Creating a new Palette

As shown on the last page, follow the file structure (recommended) 

Start by creating a JavaScript file at desired location. Call it the name of the palette that you are creating. 
For this example, I will be calling it `main.js`

### PaletteLoader
To begin, the PaletteLoader is the main class that loads anything that a palette might require. 
This class MUST be called `Palette` for loading reasons. You can copy and paste this into your JavaScript file if you want. 
```javascript
class Palette extends forklift.PaletteLoader {
    constructor(p) {
        super(p)
    }
}
```
Also forklift uses CommonJS 'require', you MUST export the file.

```javascript
module.exports = Palette 
```

#### Next: [Loading a Palette](http://google.com)

