## What is a card?
A card is something that comes from Material Design. It's basically content that feels like it's hovering or something, idk. It looks good though. This page explains some examples of cards. 

A GammaCard, which is what you will be using for the most part has three sub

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

## All functions GammaCard has

```html

<GammaCard absWidth="400px">
  <GammaCardHeader hasIcon hasSubTitle>
    <GammaCardIcon src="/digit18.png" />
    <GammaCardHeaderImage src="/digit18.png" />
    <GammaCardTitle>Skriv in information</GammaCardTitle>
    <GammaCardMenuContainer>
      <GammaCardMenu>
        <MenuItem>Some Action</MenuItem>
        <MenuItem>Another Action</MenuItem>
        <MenuDivider />
        <MenuItem disabled>Disabled Action</MenuItem>
        <MenuItem>Yet another action</MenuItem>
      </GammaCardMenu>
    </GammaCardMenuContainer>
    <GammaCardSubTitle>
      Detta för att skapa ditt IT-konto
    </GammaCardSubTitle>
  </GammaCardHeader>
  <GammaCardBody>
    <Text>
      Lorem Ipsum är en utfyllnadstext från tryck- och förlagsindustrin.
      Lorem ipsum har varit standard ända sedan 1500-talet, när en okänd
      boksättare tog att antal bokstäver och blandade dem för att göra
      ett provexemplar av en bok. Lorem ipsum har inte bara överlevt fem
    </Text>
  </GammaCardBody>
  <GammaCardButtons>
    <Button raised primary>
      Skicka
    </Button>
    <Button>Avbryt</Button>
  </GammaCardButtons>
</GammaCard>

```

Result:

![Card](https://i.imgur.com/zDTEVHE.png)

You can remove what ever you want, use what you need. However, if you want icon and subtitles, you'll need to provide the hasIcon and hasSubTitle to GammaCard.