`GammaMenu` has the following props, bold are required props:

* **onClick**: This function will be called when an item inside the menu is called. The first and only parameter is the value of the item clicked.
* **valueToTextMap**: A simple object with value: text pairs. See example below to understand more clearly. Text is what the users see, value is what the programmer actually uses.

## Examples

```html
          <GammaMenu
            onClick={value => {
              console.log(value + " has been selected");
            }}
            valueToTextMap={{
              first_option: "First option",
              second_option: "Second option"
            }}
          />
```
### Before clicking the button

![](https://i.imgur.com/5Fc75bs.png)

### After the button has been clicked

![](https://i.imgur.com/syaR2tr.png)

