A `GammaTextField` has the following props, bold are required props:

* **`onChange`**: Called when the text fields value changes. The first and only parameter is the new value. 
* `startValue`: A string which sets the start value for the text field.
* `upperLabel`: A string which sets the label on the top of the text field.
* `lowerLabel`: A string which sets the label on the bottom of the text field. Setting `lowerLabel` when `lowerLabelReflectLength` will have no effect. 
* `numbersOnly`: If true, you can only enter numbers into the text field. 
* `password`: If true, all characters will be replaced by the classic password starts or what you now call them.
* `validate`: A function which must return a boolean. If you return false, the error look and feel will be activated for the text field. Its first and only parameter is the new value
* `promptText`: Prompt text for the text field. 
* `maxLength`: Text field will not have more characters than what `maxLength` is set to. 
* `lowerLabelReflectLength`: If true, the `lowerLabel` will be set automatically in this fashion: 
`currentSize/maxLength`

## Example

```html
<GammaTextField
  onChange={newValue => {
    console.log("New value: " + newValue);
  }}
  startValue="Hej"
  upperLabel="Hello lowerLabel"
  lowerLabel="Why hello upperLabel"
/>
<GammaTextField
  onChange={newValue => {
    console.log("New value: " + newValue);
  }}
  promptText="AwesomeUsername123"
  maxLength={20}
  upperLabel="Your username"
  lowerLabelReflectLength
/>
<GammaTextField
  onChange={newValue => {
    console.log("New value: " + newValue);
  }}
  startValue="Hej"
  upperLabel="Don't write a T"
  lowerLabel="Please dont"
  validate={value => {
    return !value.includes("T");
  }}
/>
<GammaTextField
  onChange={newValue => {
    console.log("New value: " + newValue);
  }}
  startValue="Hej"
  lowerLabel="Why hello upperLabel"
  disabled
/>
<GammaTextField
  onChange={newValue => {
    console.log("New value: " + newValue);
  }}
  upperLabel="Your supersecret password"
  lowerLabel="Very secret"
  password
/>
<GammaTextField
  onChange={newValue => {
    console.log("New value: " + newValue);
  }}
  startValue="123"
  upperLabel="Only numbers"
  numbersOnly
/>
```

![](https://i.imgur.com/hmNm77P.png)