[Visualize Data with Deck.gl & Google Maps](https://www.youtube.com/watch?v=e_5W-JF_E2U)
- need an API key from Google Maps or Mapbox
- This tutorial showed an example of rendering "toolkit" (popup box) on hovering, and a redirect to another website upon clicking

[deck.gl docs - Adding Interactivity](https://deck.gl/docs/developer-guide/interactivity)
- there are two ways you can display a tooltip for a hovered/clicked object
- if you are using the Deck class(?) object from `'@deck.gl/core'`, Deck automatically can render a tooltip if you include the `getTooltip` callback inside of the layer description
- if you are using React, you can add onHover or onClick to the layer and in the return statement you can use JSX/HTML to specify what you want the tooltip to look like
