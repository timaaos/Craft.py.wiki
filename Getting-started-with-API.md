In this tutorial you will make default Craft.py file!
Lets start from creating [texture.png](https://github.com/timaaos/Craft.py/blob/master/texture.png), [icon.png](https://github.com/timaaos/Craft.py/blob/master/icon.png), [break.mp3](https://github.com/timaaos/Craft.py/blob/master/break.mp3),[place.mp3](https://github.com/timaaos/Craft.py/blob/master/place.mp3) files in our mod directory  
We need import packages that we need:
```python
import api as mc
import pyglet
import sys,os
```
Now we need to get our textures:
```python
pathname = os.path.dirname(sys.argv[0])
texture = pathname + "\texture.png"
```
And we need to set our texture path:
```python
mc.TEXTURE_PATH = texture
```
Now we need to create object of our window:
```python
window = mc.Window(width=800, height=600, caption='CraftPy', resizable=True)
```
To change window name, you need to change caption, for example:
```
caption='MY FIRST MINECRAFT'
```
Now we need to create our player:
```python
model = mc.Model()
```
Now we need to init our player:
```python
model._initialize()
```
Now we need to set our player in window object:
```python
window.model = model
```
Now we need to setup object:
```python
mc.setup()
```
Now we need to run our app:
```python
pyglet.app.run()
```
You done! Try your own minecraft! In [next tutorial](https://github.com/timaaos/Craft.py/wiki/Changing-generator) you will change generator variables!

Full code:
```python
import api as mc
import pyglet
import sys,os
pathname = os.path.dirname(sys.argv[0])
texture = pathname + "\modtexture.png"
mc.TEXTURE_PATH = texture
window = mc.Window(width=800, height=600, caption='CraftPy', resizable=True)
model = mc.Model()
model._initialize()
window.model = model
mc.setup()
pyglet.app.run()
```