# Nova OS updates + App Store

Nova OS on the CrowPanel 2.8" gets its software updates and its Store apps from this repo.

- `version.txt`: line 1 is the newest version number. The rest is the "what's new" text.
- `NovaOS.bin`: the newest Nova OS. Settings > General > Software Update downloads it.
- `store/catalog.txt`: the list of apps in the Store's DISCOVER tab.
- `store/<id>.ns`: each app's program, written in Nova Script.

To send an update, put the new `NovaOS.bin` here and raise the number in `version.txt`.

---

# Make your own app (Nova Script)

Store apps are small text programs. Nova OS downloads them, saves them on the board,
and runs them. You don't need Arduino or a USB cable: push a file here and it's in the Store.

## Add an app to the Store

1. Write the program in a file called `store/myapp.ns`. The id must be lowercase letters with no spaces, 15 letters max.
2. Add one line to `store/catalog.txt`:

   ```
   myapp|My App|0|00E1FF|Your Name|What it does, in a few words
   ```

   The parts are: id | name (up to 15 letters) | price in Nova Coins (0 = free) | color as RRGGBB | who made it | a short description.
3. Commit and push. Open the Store on Nova OS and it's there.

If your app has a mistake, it shows "This app crashed" with the line number and what went wrong.
Fix the file, push it again, then delete the app and get it again in the Store.

## The screen

Your app draws on a canvas 240 wide and 270 tall. x goes left to right (0 to 239) and y goes top to bottom (0 to 269).
The status bar and the home bar stay on screen, and swiping up on the bar closes your app like any other.

## The basics

```
# comments start with #
var score = 0          # make a variable ("var" is optional)
score += 1             # also -= ; you can use + - * / % and ( )
name = "Nova"          # text
msg = "Hi " + name     # + joins text
array stars 20         # a list of 20 numbers: stars[0] ... stars[19]
stars[3] = 7

if score > 10 and name == "Nova"
  ...
elif score > 5         # (or: else if)
  ...
else
  ...
end

for i = 1 to 10        # also: for i = 10 to 0 step -2
  ...
end
while score < 100
  ...                  # "break" jumps out of a loop
end
repeat 5
  ...
end

func boom              # your own command (it uses the same variables)
  score = 0
end
boom                   # run it (or: call boom)
```

Comparisons: `==` (or `=`), `!=`, `<`, `>`, `<=`, `>=`, plus `and`, `or`, `not`. Use `true` and `false` too.

## Events: when your code runs

```
on start      # once, when the app opens
on draw       # after start, and every time you use "redraw"
on tick       # over and over (about 30 times a second; change it with: speed 50)
on tap        # a finger touches the screen  -> tapx, tapy
on drag       # the finger moves             -> touchx, touchy
on release    # the finger lifts
on swipe      # a swipe ended                -> swipe is "left", "right", "up" or "down"
```

Each one ends with `end`. Code outside of any `on` or `func` runs first, once.

## Drawing

Put commas between the numbers. Colors can be names or `rgb(r, g, b)`.

| Command | What it does |
|---|---|
| `bg color` / `bg top, bottom` | fill the screen with a color, or with a gradient from top to bottom |
| `clear` | fill the screen black |
| `rect x, y, w, h, color` | filled box |
| `box x, y, w, h, color` | box outline |
| `round x, y, w, h, r, color` | box with rounded corners |
| `circle x, y, r, color` | filled circle |
| `ring x, y, r, color` | circle outline |
| `line x1, y1, x2, y2, color` | line |
| `tri x1, y1, x2, y2, x3, y3, color` | filled triangle |
| `dot x, y, color` | one pixel |
| `glow x, y, r, color` | soft glow |
| `stars n` | n twinkling stars |
| `text "hi", x, y, size, color` | text centered on x, y (size 1 to 6) |
| `ltext ...` / `rtext ...` | text that starts at x / ends at x |
| `redraw` | run "on draw" again |
| `speed ms` | how often "on tick" runs (16 to 5000) |

Colors: black, white, gray, red, orange, yellow, green, lime, cyan, sky, blue, purple, violet, pink, gold, brown, dark, and neon (your accent color).

## Other commands

| Command | What it does |
|---|---|
| `alert "title", "more"` | show a Nova Island message |
| `save "best", score` | remember a value, even after a restart |
| `reward n` | give the player Nova Coins (30 max each time the app is opened) |
| `exit` | close the app |

## Functions

`rnd(a, b)` gives a random whole number from a to b.

| Kind | Functions |
|---|---|
| Math | `abs(x)`, `int(x)`, `round(x)`, `sqrt(x)`, `pow(x, y)`, `min(a, b)`, `max(a, b)`, `clamp(x, lo, hi)` |
| Angles (degrees) | `sin(deg)`, `cos(deg)`, `atan(dy, dx)` |
| Geometry | `dist(x1, y1, x2, y2)`, `hit(x, y, rx, ry, rw, rh)` (1 if the point is inside the box) |
| Text | `len(text or list)`, `str(x)`, `num(text)`, `upper(text)`, `sub(text, start, count)` |
| Time | `time()` (ms since the app opened), `hour()`, `minute()`, `second()` |
| Colors | `rgb(r, g, b)`, `mix(color1, color2, 0..1)` |
| Saved values | `load("best", 0)` gives back a saved value (or 0 if there isn't one) |

These read-only values are always there: `tapx`, `tapy`, `touchx`, `touchy`, `touching`, `swipe`, `width` (240), `height` (270), `frame` (how many ticks so far), `coins`, and `pi`.

## Example: a tap counter

```
var taps = load("taps", 0)

on draw
  bg rgb(10, 10, 30), black
  glow 120, 130, 70, neon
  circle 120, 130, 60, neon
  text "" + taps, 120, 130, 6, black
  text "Tap the circle!", 120, 230, 2, white
end

on tap
  if dist(tapx, tapy, 120, 130) < 60
    taps += 1
    save "taps", taps
    redraw
  end
end
```

The apps in `store/` are good examples too: Snake, Nova Bird, Star Catch, XO, Neon Paint, Dice, Stopwatch and Clicker.
