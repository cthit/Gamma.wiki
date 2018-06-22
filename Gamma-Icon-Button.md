`GammaIconButton` has the following props, bold are required:

* **`onClick`**: This function will be called when the button is pressed.
* **`children`**: Must contain one icon. Preferable from @material-ui/icons. 
* `primary`: Gives the button a primary color scheme.
* `secondary`: Gives the button a secondary color scheme.
* `disabled`: If true, then you can't press the button. 

## Examples

```html
    <GammaIconButton
      onClick={() => {
        console.log("HeJ");
      }}
    >
      <Add />
    </GammaIconButton>
    <GammaIconButton
      primary
      onClick={() => {
        console.log("HeJ");
      }}
    >
      <Add />
    </GammaIconButton>
    <GammaIconButton
      secondary
      onClick={() => {
        console.log("HeJ");
      }}
    >
      <MoreVert />
    </GammaIconButton>
    <GammaIconButton
      disabled
      onClick={() => {
        console.log("HeJ");
      }}
    >
      <MoreVert />
    </GammaIconButton>
```

![](https://i.imgur.com/o9v23Ro.png)