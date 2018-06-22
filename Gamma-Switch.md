`GammaSwitch` has the following props, bold are required:

* **`onChange`**: Will be called when GammaSwitch has been clicked. The first and only parameter is the new value of the switch. 
* `label`: The label that will be next to the GammaSwitch.
* `primary`: Gives the button a primary color scheme.
* `secondary`: Gives the button a secondary color scheme.
* `disabled`: If true, the you can't flip the switch. 
* `startValue`: The start value of the switch. 

## Examples

```html
<GammaSwitch
  primary
  startValue={true}
  label="1"
  onChange={value => {
    console.log("New  value: " + value);
  }}
/>
<GammaSwitch
  secondary
  startValue={true}
  label="2"
  onChange={value => {
    console.log("New  value: " + value);
  }}
/>
<GammaSwitch
  startValue={true}
  label="3"
  onChange={value => {
    console.log("New  value: " + value);
  }}
/>
<GammaSwitch
  label="4"
  onChange={value => {
    console.log("New  value: " + value);
  }}
/>
<GammaSwitch
  disabled
  label="5"
  onChange={value => {
    console.log("New  value: " + value);
  }}
/>

```

![](https://i.imgur.com/9nvkSUP.png)
