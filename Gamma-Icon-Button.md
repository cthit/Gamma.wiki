`GammaIconButton` has the following props, bold are required:

* **`onClick`**: This function will be called when the button is pressed.
* **`component`**: Must contain one icon. Preferable from @material-ui/icons. 
* `primary`: Gives the button a primary color scheme.
* `secondary`: Gives the button a secondary color scheme.
* `disabled`: If true, then you can't press the button. 
* `submit`: Enables the type submit. 

## Examples

```html
    <GammaIconButton
      onClick={() => {
        console.log("HeJ");
      }}
      component={Add}
    />
    <GammaIconButton
      primary
      onClick={() => {
        console.log("HeJ");
      }}
      component={Add}
    />

    <GammaIconButton
      secondary
      onClick={() => {
        console.log("HeJ");
      }}
      component={MoreVert}
    />
    <GammaIconButton
      disabled
      onClick={() => {
        console.log("HeJ");
      }}
      component={MoreVert}
    />
```

![](https://i.imgur.com/o9v23Ro.png)