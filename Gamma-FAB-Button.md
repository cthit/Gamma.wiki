`GammaFABButton` has the following props, bold props are required:

* **`onClick`**: This function will be called when the button is pressed.
* **`children`**: This must be one icon of some sort. @material-ui/icons. 
* `disabled`: If true, then you can't press the button.
* `primary`: Gives the button a primary color scheme.
* `secondary`: Gives the button a secondary color scheme.

## Examples

```html
    <GammaFABButton
      primary
      onClick={() => {
        console.log("clicked");
      }}
    >
      <Add />
    </GammaFABButton>
    <GammaFABButton
      secondary
      onClick={() => {
        console.log("clicked");
      }}
    >
      <Add />
    </GammaFABButton>
    <GammaFABButton
      onClick={() => {
        console.log("clicked");
      }}
    >
      <Add />
    </GammaFABButton>
    <GammaFABButton
      disabled
      onClick={() => {
        console.log("clicked");
      }}
    >
      <Add />
    </GammaFABButton>
```

### Primary

![](https://i.imgur.com/3cD0U4a.png)

### Secondary

![](https://i.imgur.com/QxAoHfT.png)

### Normal

![](https://i.imgur.com/lKORbvc.png)

### Disabled

![](https://i.imgur.com/CZcpN0v.png)