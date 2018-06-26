`GammaFABButton` has the following props, bold props are required:

* **`component`**: This must be one icon of some sort. @material-ui/icons. 
* `onClick`: This function will be called when the button is pressed.
* `disabled`: If true, then you can't press the button.
* `primary`: Gives the button a primary color scheme.
* `secondary`: Gives the button a secondary color scheme.
* `submit`: Enables the type submit.

## Examples

```html
    <GammaFABButton
      primary
      onClick={() => {
        console.log("clicked");
      }}
      component={Add}
    >
      <Add />
    </GammaFABButton>
    <GammaFABButton
      secondary
      onClick={() => {
        console.log("clicked");
      }}
      component={Add}
    />
    <GammaFABButton
      onClick={() => {
        console.log("clicked");
      }}
      component={Add}
    />
    <GammaFABButton
      disabled
      onClick={() => {
        console.log("clicked");
      }}
      component={Add}
    />
```

### Primary

![](https://i.imgur.com/3cD0U4a.png)

### Secondary

![](https://i.imgur.com/QxAoHfT.png)

### Normal

![](https://i.imgur.com/lKORbvc.png)

### Disabled

![](https://i.imgur.com/CZcpN0v.png)