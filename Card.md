## What is a card?
A card is something that comes from Material Design. It's basically content that feels like it's hovering or something, idk. It looks good though. This page explains some examples of cards. 

![Card](https://i.imgur.com/xQfM47T.png)

## Simple card example
```html
<GammaCard absWidth="300px" absHeight="300px">
  <GammaCardTitle>Börja skapa ditt IT-konto</GammaCardTitle>
  <GammaCardBody>
    <Center>
      <CIDTextfield
        onChange={e =>
          this.setState({
            ...this.state,
            cid: e.target.value
          })
        }
        label="CID"
      />
    </Center>
  </GammaCardBody>
  <GammaCardButtons>
    <Button
       onClick={() => {
         console.log(this.state.cid);
         this.props.sendCid(this.state.cid);
       }}
       colored
     >
    Skicka cid
    </Button>
  </GammaCardButtons>
</GammaCard>
```

This will give the following result: 

![Card](https://i.imgur.com/xQfM47T.png)
