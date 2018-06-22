Use [[Redux]] and send an action. The toast will be showed automatically. If a toast A is already shown, and Gamma Toast receives information about a new toast. Then toast A will close, and the new toast will be shown immediately.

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