# マウス操作関連

## クリック

* クリックのたびに状態がオンオフが切り替わる（トグル）

```python
import pyxel
pyxel.init(64, 64)

toggle = False
def update():
    global toggle
    if pyxel.btnp(pyxel.MOUSE_BUTTON_LEFT):
        toggle = not(toggle)
    return

def draw():
    pyxel.cls(1)
    pyxel.text(1,1,str(toggle),7)
    if toggle:
        pyxel.rect(10,10,44,44,10)
    else:
        pyxel.rectb(10,10,44,44,10)
    return

pyxel.run(update, draw)
```
