## CSS-in-JS
There are a bunch of libraries and techniques that we're testing out, [Aphrodite](https://github.com/Khan/aphrodite), [Glamor](https://github.com/threepointone/glamor) and [styled-components](https://github.com/styled-components/styled-components) are all in the mix. Making the move to purely JS controlled styles is a _big_ step so we need to make sure it's not too jarring, some libraries look properly crazy so the closer we can keep our component styles to actual CSS, the better.

### Requirements
- Server-rendering
- Support for _all_ CSS
- Performant and small file size

### Implementation
???
```js
export const listitem = css({
    backgroundColor: grey.light,
    display: 'inline-block',
    paddingBottom: '4px',
    verticalAlign: 'top',
    '@supports (display: flex)': {
      display: 'flex'
    }
  },
  media(`(min-width: ${breakpoint.small}) and (max-width: 899px), (min-width: ${breakpoint.large})`, {
    width: '50%'
  }),
  media(`(min-width: ${breakpoint.small}) and (max-width: 899px), (min-width: ${breakpoint.large})`, nthChild('2n + 1', {
    paddingRight: '4px'
  }))
)
```

orrr

```js
export const listItem = css`
  background-color: ${grey.light};
  display: inline-block;
  paddingBottom: 4px;
  verticalAlign: top;
  @supports (display: flex) {
    display: flex;
  }
  @media (min-width: ${breakpoint.small}) and (max-width: 899px), (min-width: ${breakpoint.large}) {
    width: 50%;
    & nth-child(2n + 1) {
      padding-right: 4px;
    }
  }
`
```

maybeee


```js
const specialBreakpoint = `(min-width: ${breakpoint.small}) and (max-width: 899px), (min-width: ${breakpoint.large})`

const styles = css({
    backgroundColor: grey.light,
    display: 'inline-block',
    paddingBottom: '4px',
    verticalAlign: 'top',
    '@supports (display: flex)': {
      display: 'flex'
    }
  },
  media(specialBreakpoint, {
    width: '50%'
  }),
  media(specialBreakpoint, nthChild('2n + 1', {
    paddingRight: '4px'
  }))
)
```

I still have reservations with the object syntax, during the test build of Shortlist Studio I stalled a number of times as I struggled to implement a simple CSS feature. The mixture of integers, strings, template literals and variable references is a bit nasty. Handling `media`, `nth-child`, `supports` and other CSS stuff is inconsistent. These sort of issues create a fairly steep learning curve for anyone who hasn't worked with the code-base or a similar library.

I _really_ like the tagged template literal syntax, we can write actual CSS. All `@media`, `@supports`, `nth-child`, `::before`s and the like can be written consistently. It still allows us to call variables/tokens from the design system in an `${expression}`.