`GammaRadioButtonGroup` has the following props, bold are required props:

* **onChange**: This function will call when a new radio button has been selected. The first and only parameter is the value of the latest selected radio button. 
* **radioButtonMap**: This map has multiple properties. Every property is a radio button, the key is the value. The object for a radiobutton can have a label, primary, secondary and disabled. 
* upperLabel: Sort of a header on top of all radio buttons.
* lowerLabel: Sort of bottom label under all radio buttons.

## Examples

```html
<GammaRadioButtonGroup
  onChange={value => {
    console.log(value);
  }}
  startValue="5000"
  upperLabel="Upperlabel"
  lowerLabel="Lowerlabel"
  radioButtonMap={{
    "5000": {
      primary: true,
      label: "Primary"
    },
    "4000": {
      secondary: true,
      label: "Secondary"
    },
    "3000": {
      label: "Default"
    },
    "2000": {
      disabled: true,
      label: "Disabled"
    }
  }}
/>
```

Note that the divider thing isn't showed when using `GammaRadioButtonGroup`.


![](https://i.imgur.com/JjnrVl7.png)

![](https://i.imgur.com/vXZJi7V.png)

![](https://i.imgur.com/caHjH0w.png)

![](https://i.imgur.com/NvGPHr4.png)