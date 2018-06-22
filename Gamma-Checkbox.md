`GammaCheckbox` has the following props, bold are required props:

* **`onChange`**: Gets called when the checkbox is clicked. The first and only paramter is if the checkbox is checked or not. 
* **`label`**: A label next to the checkbox describing what the checkbox actually means.
* `startValue`: A boolean, sets the initial value of the checkbox. By default it's false.
* `primary`: Gives the checkbox a primary color scheme.
* `secondary`: Gives the checkbox a secondary color scheme.
* `disabled`: If disabled, then you can't change the checkbox value. 

## Example

```html
<GammaCheckbox
  label="First checkbox; primary"
  primary
  startValue={true}
  onChange={checked => {
    console.log("This checkbox has been checked = " + checked);
  }}
/>
<GammaCheckbox
  label="second checkbox; secondary"
  secondary
  startValue={true}
  onChange={checked => {
    console.log("This checkbox has been checked = " + checked);
  }}
/>
<GammaCheckbox
  label="third checkbox; secondary"
  secondary
  onChange={checked => {
    console.log("This checkbox has been checked = " + checked);
  }}
/>
<GammaCheckbox
  label="fourth checkbox; disabled"
  disabled
  startValue={true}
  onChange={checked => {
    console.log("This checkbox has been checked = " + checked);
  }}
/>
<GammaCheckbox
  label="fifth checkbox; primary and disabled"
  primary
  disabled
  onChange={checked => {
    console.log("This checkbox has been checked = " + checked);
  }}
/>
```

![](https://i.imgur.com/XGxaUcv.png)