Mapbox gl (general mapbox library Katelyn first attempted) proved to not work well with a react app, even per their documentation guidance. 

SO, we are going to use **react map gl** —  it will act as a “wrapper” so that we can use mapbox more easily in our react app. 

**dotenv** — this is super small package we’ll use to hide our map access token. 
* Just install the package, create a .env file and put our access token in that file. 
* require('dotenv').config() --> have to add this super early in the app, so it’s in our index.js file below where we require express

Attempts to re-add in administrative layers into our component have failed. :(

NOW, we are going to create two separate mapbox styles as add a ternary to switch styles based on whether that checkbox has been selected.

**Mapbox styles**
* Basic: is the style with nothing except land and water — this is the default.
* Basic-copy: is the style with all the administrative crap :) (roads, parks, POI, etc)



GUYS. I found the solution to not making the continuous firebase calls inside of useEffect. UseEffect is run every time state changes. SO, if we are updating State by using the setState function we declare INSIDE of useEffect, it creates an endless loop. Luckily React solved this problem for us — we can add a second argument to useEffect, just an empty array. That basically tells useEffect to only run this shit once. You can also pass in more detailed arguments, but the empty array works great for our purposes now.
React Documentation (See Tip: Optimizing Performance by Skipping Effects)
Other helpful article explanation

reactjs.orgreactjs.org
Using the Effect Hook – React
A JavaScript library for building user interfaces (11 kB)
https://reactjs.org/logo-og.png

Andreas ReitererAndreas Reiterer
Why is my useEffect Hook executed in an endless loop? » Andreas Reiterer
Learn how your component using the useEffect Hook can end up re-rendering itself in a loop and how the power of dependencies can stop it.
Written by
Andreas Reiterer
Est. reading time
2 minutes
Feb 12th, 2019 (48 kB)

