A `GammaButton` has the following props, bold is a required prop:

* **`onClick`**: The onClick listener, gets called when the button is pressed. 
* **`text`**: The text on the button.
* `primary`: Gives the button a primary color scheme.
* `secondary`: Gives the button a secondary color scheme.
* `raised`: Switches the colors of the background and text color. Also gives the button a 'paper' effect. 
* `disabled`: Disabled the button. If you press a disabled button, there won't be any effect nor will onClick be 
called.

## Example

```html
<GammaButton
  text="A primary and raised button"
  primary
  raised
  onClick={() => {
    console.log("Primary button has been pressed");
  }}
/>
<GammaButton
  text="A secondary button"
  secondary
  onClick={() => {
    console.log("Secondary button has been pressed");
  }}
/>
<GammaButton
  text="A normal button"
  onClick={() => {
    console.log("Normal button has been pressed");
  }}
/>
<GammaButton
  disabled
  text="A disabled button which you can't click :("
  onClick={() => {
    console.log("By the gods, this can't be happening!");
  }}
/>
```

![](https://i.imgur.com/NKstH2L.png)