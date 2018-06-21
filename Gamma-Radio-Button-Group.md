GammaRadioButtonGroup has the following props, bold are required props:

* **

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

![](https://i.imgur.com/JjnrVl7.png)

![](https://i.imgur.com/vXZJi7V.png)

![](https://i.imgur.com/caHjH0w.png)

![](https://i.imgur.com/NvGPHr4.png)