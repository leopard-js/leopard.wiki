Once you’ve imported your sprites and your stage, you can add initial properties in the same index.mjs file.  To set the stage properties, define the stage as a constant variable `stage`.  

```javascript
const stage = new Stage({
	costumeNumber: 1
})
```
The variable costumeNumber can be changed to the number of any costume in the costumes folder in the stage’s folder.  To set the sprite properties , define the sprites with a constant array.  

```javascript
const sprites = [
	new Sprite({
		x: -100,
		y: 0,
		direction: 90,
		costumeNumber: 1,
		size: 100,
		visible: true,
		penDown: false
})
]
```
Replace `Sprite` with the name of your sprite.
