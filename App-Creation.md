![forklift.js](https://user-images.githubusercontent.com/13824197/31257099-af7bbeba-aa04-11e7-8a60-ea2cc96c9cee.png "forklift.js")

---

# App Creation

### File Structure (example)
This is the standard file structure that is recommenced if forklift is being used. 
```
> app
  - explorer.html
  - project.html 
  > common
    > palettes
      > [a palette name]
         > elements
           - [palette name].js (PALETTE File)
           > [box element name]
              > [name].shadow.html (This is the SHADOW Dom, of the Custom HTML Element)
              > [name].html (This is content inside the Custom HTML Element)
    > units
      > [a unit name]
        - [name].js (UNIT File)

 
```
# Loading forklift.js 
To load forklift.js, it simple as:
```html (
<script src="./node_modules/forklift.js/forklift.js"></script>
```
The source attribute might need to be changed based on your project configuration 

---

#### Next: [Loading a Palette](http://google.com)

