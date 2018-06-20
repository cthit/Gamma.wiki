```javascript

dispatch(
  toastOpen({
    text: "You have deleted something",
    duration: 3000,
    actionHandler: () => {
      //Undo
    },
    actionText: "Undo"
  })
);

```

![Toast](https://i.imgur.com/b37gOLa.png)