![forklift.js](https://user-images.githubusercontent.com/13824197/31257099-af7bbeba-aa04-11e7-8a60-ea2cc96c9cee.png "forklift.js")

---

# PaletteBox - Creating a new Palette

### PaletteBox
Now you want to make a new PaletteBox (which is just an Custom HTML Element with the forklift wrapper basically).
In the example below, there is a class called "RandomAnimal" which extends `PaletteBox`, it will fetch a random cat from random.cat and dogs from random.dog
```javascript
class RandomAnimal extends forklift.PaletteBox {
    constructor(p) {
        super(p)
        this.loadBox(...)
        this.loadContent(...)
    }
    onBoxLoad() {

    }
    onContentLoad() {

    }
}
```
Now we want to load a some html code into element. To do this there's two main method of achieving this. 
```javascript
this.loadBox(<html file>) //The shadow dom HTML
this.loadContents(<html file>) //The HTML inside the normal element
```
#### loadBox

With loadBox, this where you can style your PaletteBox (element), also this is where the `<slot>` tag will go too. The slot tag allows for oustside HTML to be shown, if you don't have a `<slot>` tag, loadContent will not work. Here is the bare bones code for a loadBox html file. All code must be encased in `<template>` tags.
```html
<template>
   <style>
       
   </style>
   <slot></slot>
</template>
```
This will call `onBoxLoad` method in your `PaletteBox` class when it complete the AJAX request.

#### loadContents

With loadBox, all code must be encased in `<template>` tags that you make. Its pretty strait forward. 
```html
<template>
   <!-- Your html code you want to display here -->
</template>
```
This will call `onContentLoad` method in your `PaletteBox` class when it complete the AJAX request.

#### Next: [Loading a Palette](http://google.com)

