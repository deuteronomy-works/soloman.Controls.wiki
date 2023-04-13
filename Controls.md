# Controls


## SButton

### background
* color - background color of the button
* hoverColor - background color when button is hovered
* pressedColor - background color when button is pressed
* radius: int - radius of the border of the background
* borderColor: color - color of the border
* borderWidth: int - size of the border

### text

* textColor - color of the text
* textHoverColor - color when text is hovered
* textPressedColor - color when text is pressed

### Example
```qml
SButton {
    text: "Click Me"
    color: "dodgerblue"
    textColor: "white"
    radius: 3
}
```

## SDatePicker
Gives a selectable date

### Value
`selectedDate`

```qml
SDatePicker {
    id: datePicker
}

SButton {
    onClicked: {
        print(datePicker.selectedDate)
    }
}

```
