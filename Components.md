## Components
How the heck are we going to break down these components? What defines a component? What is component? What component? What?

### Jons mega example
I _think_ I like this approach, my only worry is the ginormous amount of simple stateless components we'll be building/storing. Will our components folder have 80 simple components?
```js
<Wrapper>
  <HorizontalChildren> // 'but only on desktop'
    <RedText>
      {props.children}
    </RedText>
   </HorizontalChildren>
</Wrapper>
```
And how do we handle responsive layout changes? `<Wrapper />` is great and all, but what if we want all its properties apart from padding at the tablet breakpoint?