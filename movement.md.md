# 移動  


## 目標を追いかけて移動する 

```python
import pyxel
pyxel.init(128, 128)
pyxel.mouse(True)

x = y = 0
k = 0.05

def update():
    global x,y
    dx = pyxel.mouse_x - x
    dy = pyxel.mouse_y - y
    distance = pyxel.sqrt(dx**2 + dy**2)
    if distance > 3 :
        x += dx * k
        y += dy * k
    return

def draw():
    pyxel.cls(1)
    pyxel.circ(x, y, 2, 10)
    return

pyxel.run(update, draw)
```