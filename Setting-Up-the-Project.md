There are several scripts that need to go at the beginning of your ScratchJS project, and they will only work if your library is set up correctly as seen in Setting Up ScratchJS.  These scripts will need to be placed in the index.mjs file in the project directory.  First, you need to import the project structure.  

```javascript
import { Project } from '../scratch-js/index.mjs'
```

Next, you need to import the stage and its backdrops.  

```javascript
import Stage from './Stage/Stage.mjs'
```

Finally, you need to import all sprites in your project.  

```javascript 
import Sprite from './Sprite/Sprite.mjs'` 
```

 In this case, you need to replace the word `Sprite`  with the name of the sprite you’re trying to import.  You will most likely have multiple of these imports in one project.  
