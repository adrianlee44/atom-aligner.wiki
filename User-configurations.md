## Vertical align supports user custom configuration

## Supported options:
- Pad either left or right of character
- If an extra whitespace should be added to the left and/or right of the character

## Available options:
- Left space for '=' (true, false)
- Right space for '=' (true, false)
- Padding for '=' (left, right)
- Left space for ':' (true, false)
- Right space for ':' (true, false)
- Padding for ':' (left, right)
- Left space for ',' (true, false)
- Right space for ',' (true, false)
- Padding for ',' (left, right)

### Example
If you want to align `=`,
from
```coffeescript
foo = "bar"
test = "notest"
hello = "world"
```
to
```coffeescript
foo =   "bar"
test =  "notest"
hello = "world"
```
Change `Padding for '='` to `right`

***

from
```coffeescript
foo = "bar"
test = "notest"
hello = "world"
```
to
```coffeescript
foo   = "bar"
test  = "notest"
hello = "world"
```
Change `Padding for '='` to `left`

***

If you want to align `:`,
from
```coffeescript
random =
  troll: "internet"
  foo: "bar"
  bar: "beer"
```
to
```coffeescript
random =
  troll: "internet"
  foo:   "bar"
  bar:   "beer"
```
Change `Padding for ':'` to `right` and `Right space for ':'` to `true`

***

from
```coffeescript
random =
  troll: "internet"
  foo: "bar"
  bar: "beer"
```
to
```coffeescript
random =
  troll : "internet"
  foo   : "bar"
  bar   : "beer"
```
Change `Padding for ':'` to `right`, `Right space for ':'` to `true` and `Left space for ':'` to `true`