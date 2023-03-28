# マウス操作関連

## クリック

* クリックのたびに状態がオンオフが切り替わる（トグル）

```python
import pyxel
pyxel.init(64, 64)

toggle = 0
def update():
    global toggle
    if pyxel.btnp(pyxel.MOUSE_BUTTON_LEFT):
        toggle = 1 - toggle
    return

def draw():
    pyxel.cls(1)
    pyxel.rectb(2,2,60,60,10)
    pyxel.text(8,28,"Hello world!",7)
    if toggle:
        pyxel.pal(1,7)
        pyxel.pal(7,1)
    else:
        pyxel.pal()
    return

pyxel.run(update, draw)
```