In this tutorial you will make default Craft.py file!
Lets start from importing:
```python
import api as mc
import pyglet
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
window = mc.Window(width=800, height=600, caption='CraftPy', resizable=True)
model = mc.Model()
model._initialize()
window.model = model
mc.setup()
pyglet.app.run()
```