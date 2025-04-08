# API Reference

## Animate(element, options)

### Options
| Option       | Type     | Description |
|--------------|----------|-------------|
| duration     | number   | Animation duration in ms |
| easing       | string   | Easing type (e.g., Easing.EaseInOut) |
| fill         | string   | Fill mode |
| direction    | string   | Animation direction |
| delay        | number   | Delay before animation starts |
| iterations   | number   | Number of times to repeat |

### Methods
- `.from(object)`
- `.to(object)`
- `.start()`
- `.cancel()`
- `.onCompleted(callback)`
- `.onStatus(callback, interval)`
