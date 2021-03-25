GUYS. I found the solution to not making the continuous firebase calls inside of useEffect. UseEffect is run every time state changes. SO, if we are updating State by using the setState function we declare INSIDE of useEffect, it creates an endless loop. Luckily React solved this problem for us — we can add a second argument to useEffect, just an empty array. That basically tells useEffect to only run this shit once. You can also pass in more detailed arguments, but the empty array works great for our purposes now.

**React Documentation (See Tip: Optimizing Performance by Skipping Effects)**
https://reactjs.org/docs/hooks-effect.html

**Other helpful article explanation**
https://www.andreasreiterer.at/react-useeffect-hook-loop/#:~:text=Unlike%20componentDidMount%20%2C%20useEffect%20is%20not,causes%20the%20execution%20of%20useEffect%20.
