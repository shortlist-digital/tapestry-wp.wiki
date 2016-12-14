## CSS-in-JS
There are a bunch of libraries and techniques that we're testing out, [Aphrodite](https://github.com/Khan/aphrodite), [Glamor](https://github.com/threepointone/glamor) and [styled-components](https://github.com/styled-components/styled-components) are all in the mix.

### Requirements
- Server-rendering
- Support for _all_ CSS
- Performant (obvs)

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
    verticalAlign: 'top'
  },
  media(specialBreakpoint, {
    width: '50%'
  }),
  media(specialBreakpoint, nthChild('2n + 1', {
    paddingRight: '4px'
  }))
)

export default ListItem = (props) =>
  <div className={styles}
    <img src={props.image.url} />
    <p>{props.text}</p>
  </div>
```