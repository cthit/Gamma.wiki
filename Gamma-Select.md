`GammaSelect` has the following props, bold are required props:

* **`onChange`**: Gets called when a new selection has been made. The first and only parameter is the new value.
* **`valueToTextMap`**: A simple object with value: text pairs. See example below to understand more clearly. Text is what the users see, value is what the programmer actually uses. 
* `disabled`: If true, you can't make a new selection
* `allowToChooseNone`: If true, there's a selection to select nothing. 
* `upperLabel`: A string which is shown on the top of the select.
* `lowerLabel`: A string which is shown on the bottom of the select. 
* `startValue`: The `startValue` which the select pre selects, note that the `startValue` must exist in `valueToTextMap`. 
* `reverse`: If true, then the list of items will be reversed. 

## Examples

```html
    <IcecreamFlavorSelect
      onChange={value => {
        console.log(value);
      }}
      upperLabel="Favorite Icecream flavor"
      lowerLabel="Choose the best flavor"
      valueToTextMap={{
        chocolate: "Chocolate",
        vanilla: "Vanilla",
        strawberry: "Strawberry"
      }}
      allowToChooseNone
    />

    <IcecreamFlavorSelect
      onChange={value => {
        console.log(value);
      }}
      lowerLabel="Choose the best flavor"
      valueToTextMap={{
        chocolate: "Chocolate",
        vanilla: "Vanilla",
        strawberry: "Strawberry"
      }}
      startValue="vanilla"
    />

    <IcecreamFlavorSelect
      onChange={value => {
        console.log(value);
      }}
      upperLabel="Favorite Icecream flavor"
      valueToTextMap={{
        chocolate: "Chocolate",
        vanilla: "Vanilla",
        strawberry: "Strawberry"
      }}
      disabled
    /> 
```

```javascript
    const IcecreamFlavorSelect = styled(GammaSelect)`
      width: 500px;
    `;
```

![](https://i.imgur.com/Ihz9dAm.png)