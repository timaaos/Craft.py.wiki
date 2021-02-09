In this tutorial you will add your own block to craft.py!  
We need to draw texture of this block, i will draw wilber(GIMP wolf)  
![](https://github.com/timaaos/Craft.py/blob/master/tutorialmod/modtexture.png)  
Now we need to create variable of our block:
```python
WILBER_BLOCK = mc.tex_coords((2,2),(2,2),(2,2))
```
Now we need to add to inventory our block:
```python
window.addToInventory(WILBER_BLOCK,"Wilber",5)
```  
You need add block to inventory before ```mc.setup()```  
"Wilber" is name of block in inventory  
5 is default quantity of block  
![](https://github.com/timaaos/Craft.py/blob/master/screenshots/img.png)  
Full code:
```python
import api as mc
import pyglet
import sys, os
pathname = os.path.dirname(sys.argv[0])
texture = pathname + "\texture.png"
mc.TEXTURE_PATH = texture
WILBER_BLOCK = mc.tex_coords((2,2),(2,2),(2,2))
window = mc.Window(width=800, height=600, caption='CraftPy', resizable=True)
window.addToInventory(WILBER_BLOCK,"Wilber",5)
model = mc.Model()
model._initialize()
window.model = model
mc.setup()
pyglet.app.run()
```