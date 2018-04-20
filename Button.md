# **Button**

* Method1
```
button = Button('BlueJeans')
# This Will Change All Color
button.Color = BlueJeans
button.show()
```

* Method2
```
button = Button('Color')
# Only Change Background Color
button.backgroundColor = BlueJeans
# Or
# button.backgroundColor = 'red'
# button.backgroundColor = '#ff00ff'
# button.backgroundColor = QColor()
# button.backgroundColor = 100
# button.backgroundColor = (255, 255, 255)
# button.backgroundColor = [255, 255, 255, 255]
button.show()
```

* Method3
```
button = Button('Color')
button.setStyleSheet("""
qproperty-backgroundColor: red;
qproperty-textColor: green;
""")
button.show()
```

# ScreenShot

![Button.gif](https://github.com/892768447/QFlat/blob/master/ScreenShot/Button.gif)