This page only shows the design of Gamma, if you want examples, see [[Design examples]].

Gamma follows material design, using the a binding of [Material Design Lite](getmdl.io) called [Styled-MDL](https://github.com/isogon/styled-mdl), which is built with Styled components. 

## Navigation
The following image shows the main navigation of Gamma. The nav drawer gets hidden if on mobile to save space. The nav drawer should be the main way to navigate between primary pages, where each primary page is an use-case. Subpages may instead be navigated through the content area.  

![Main navigation](https://i.imgur.com/exLfzCq.png)

## Content
Other than the header and nav drawer, there's the content area. You should always work with [[cards|Card]]. If a screen only has one [[Card]], it should be centralised. The following is an example of what to do, and what not to do.

### What to do
Here you can see a single [[Card]] centralised in the content. Note that it is centralised relative to the content container, not to the screen. Note that the content inside the [[Card]] also only has one textfield. Because of this, the textfield is also centralised. 

![Card center on screen](https://i.imgur.com/wPHufYZ.png) 

### What to not do

Here you can see two problems: First, there's no [[Card]]. Secondly, since there should be a [[Card]], it should also be centralised. 

![Some stuff in the corner, not good](https://i.imgur.com/kD6WcxW.png)