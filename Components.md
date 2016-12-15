## Components
How the heck are we going to break down these components, what defines a component? What is component? What component? Component?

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