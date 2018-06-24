`GammaStepper` has the following required props:

* **`finishedElement`**: The element which is shown when all the steps has been completed
* **`steps`**: Array of objects, where each object has the property text and element. 

`GammaStepper` also have the following public methods:

* setStep(number): Sets the active step for the stepper.
* previousStep(): If possible, goes back one step.
* nextStep(): If possible, goes forward one step.

## Example

```html
<GammaStepper
  ref={this.gammaStepperRef}
  steps={[
    {
      text: "1",
      element: <h2>asdf</h2>
    },
    {
      text: "Det andra steget",
      element: <h2>second</h2>
    },
    {
      text: "Step 3",
      element: <h3>asdffdas</h3>
    }
  ]}
  finishedElement={<h1>Done</h1>}
/>
<GammaButton
  text="Förgående steg"
  onClick={() => {
    this.gammaStepperRef.current.previousStep();
  }}
/>
<GammaButton
  text="Nästa steg"
  onClick={() => {
    this.gammaStepperRef.current.nextStep();
  }}
/>
```

![](https://i.imgur.com/DoglSCm.png)

![](https://i.imgur.com/qib4TZo.png)

![](https://i.imgur.com/6dWlIAW.png)

![](https://i.imgur.com/AYTogZI.png)