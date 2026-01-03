# 📖 Code Explanation

This page provides a comprehensive breakdown of the butterfly. py code. 

## Code Structure Overview

The code is organized into these main sections:

1. **Imports** - Required libraries
2. **Screen Setup** - Window configuration
3. **Pen Setup** - Drawing tool configuration
4. **Parameters** - Constants for the drawing
5. **Point Pre-computation** - Calculate all coordinates
6. **Scaling** - Fit the butterfly to the screen
7. **Drawing** - Render the butterfly
8. **Cleanup** - Finalize and keep window open

---

## Section 1: Imports (Lines 12-14)

```python
import turtle
import math
import time
```

### What Each Import Does

| Library | Purpose | Key Functions Used |
|---------|---------|-------------------|
| `turtle` | Graphics drawing | `Screen()`, `Turtle()`, `goto()`, `update()` |
| `math` | Mathematical operations | `sin()`, `cos()`, `exp()` |
| `time` | Add delays | `sleep()` |

---

## Section 2: Screen Setup (Lines 17-20)

```python
screen = turtle.Screen()
screen.bgcolor("black")
screen.title("Big Butterfly")
screen.setup(width=900, height=900)
```

### Breakdown

- **`turtle.Screen()`** - Creates the drawing window
- **`bgcolor("black")`** - Sets background to black for contrast
- **`title("Big Butterfly")`** - Window title
- **`setup(width=900, height=900)`** - 900x900 pixel canvas

### Why These Choices?

- Black background makes the pink butterfly pop
- Square canvas (900x900) ensures no distortion
- Size is large enough to see details but fits most screens

---

## Section 3: Pen Setup (Lines 22-25)

```python
pen = turtle.Turtle(visible=False)
pen.speed(0)
pen.color("#ff69b4")
pen.pensize(2)
```

### Breakdown

| Setting | Value | Explanation |
|---------|-------|-------------|
| `visible` | `False` | Hides the turtle cursor (we only see the line) |
| `speed` | `0` | Fastest drawing speed |
| `color` | `"#ff69b4"` | Hot pink (hex color code) |
| `pensize` | `2` | 2-pixel thick line |

---

## Section 4: Parameters (Lines 27-37)

```python
POINTS = 5000
STEP_DIVISOR = 50
MARGIN = 0.88

UPDATE_EVERY = 8
DELAY_SECONDS = 0.002
```

### Parameter Guide

| Parameter | Value | What It Controls |
|-----------|-------|------------------|
| `POINTS` | 5000 | Number of points to plot (higher = smoother) |
| `STEP_DIVISOR` | 50 | Controls how fast we step through angles |
| `MARGIN` | 0.88 | Use 88% of screen (12% border) |
| `UPDATE_EVERY` | 8 | Update screen every 8 points |
| `DELAY_SECONDS` | 0.002 | 2ms pause between updates |

### How POINTS and STEP_DIVISOR Work Together

```python
t = k / STEP_DIVISOR  # where k ranges from 0 to POINTS-1
```

- With 5000 points ÷ 50 = t ranges from 0 to ~100
- More points = smoother curve but slower drawing
- Larger divisor = smaller t range = different butterfly size

---

## Section 5: Manual Screen Control (Line 42)

```python
screen.tracer(0, 0)
```

### What This Does

Turns OFF automatic screen updates.  This allows us to: 
- Control exactly when the screen refreshes
- Draw multiple points before updating (faster)
- Create smooth animations

Without this, the screen would flicker as each point is drawn.

---

## Section 6: Pre-computing Points (Lines 45-67)

```python
raw_points = []
min_x = float("inf")
max_x = float("-inf")
min_y = float("inf")
max_y = float("-inf")

for k in range(POINTS):
    t = k / STEP_DIVISOR
    r = math.exp(math.cos(t)) - 2 * math.cos(4 * t) - (math.sin(t / 12)) ** 5
    x0 = math.sin(t) * r
    y0 = math.cos(t) * r
    raw_points.append((x0, y0))
    
    if x0 < min_x:  min_x = x0
    if x0 > max_x: max_x = x0
    if y0 < min_y: min_y = y0
    if y0 > max_y: max_y = y0
```

### The Algorithm

1. **Initialize tracking variables**
   - `raw_points` stores all coordinates
   - `min_x, max_x, min_y, max_y` track boundaries

2. **Loop through each point**
   - Calculate angle `t`
   - Apply butterfly formula to get radius `r`
   - Convert polar (r, t) to Cartesian (x, y)
   - Store the point
   - Update min/max values

### The Butterfly Formula Explained

```python
r = math.exp(math.cos(t)) - 2 * math.cos(4 * t) - (math.sin(t / 12)) ** 5
```

Breaking it down:
- `math.exp(math.cos(t))` - Exponential oscillation
- `- 2 * math.cos(4 * t)` - Creates the wing patterns (frequency of 4)
- `- (math.sin(t / 12)) ** 5` - Adds fine details (slow oscillation)

### Why Use Infinity? 

```python
min_x = float("inf")  # Positive infinity
max_x = float("-inf") # Negative infinity
```

This ensures ANY real number will be smaller than `min_x` initially and larger than `max_x` initially, guaranteeing correct min/max tracking.

---

## Section 7: Scaling Calculations (Lines 74-84)

```python
width = max_x - min_x
height = max_y - min_y

usable_w = screen.window_width() * MARGIN
usable_h = screen.window_height() * MARGIN

scale = min(usable_w / width, usable_h / height)

cx = (min_x + max_x) / 2
cy = (min_y + max_y) / 2
```

### The Scaling Algorithm

**Step 1: Find butterfly dimensions**
```python
width = max_x - min_x   # Butterfly's actual width
height = max_y - min_y  # Butterfly's actual height
```

**Step 2: Calculate usable screen space**
```python
usable_w = 900 * 0.88 = 792 pixels
usable_h = 900 * 0.88 = 792 pixels
```

**Step 3: Calculate scale factor**
```python
scale = min(792 / width, 792 / height)
```

Using `min()` ensures the butterfly fits in BOTH dimensions! 

**Step 4: Find center point**
```python
cx = (min_x + max_x) / 2  # Midpoint of x-range
cy = (min_y + max_y) / 2  # Midpoint of y-range
```

---

## Section 8: Drawing the Butterfly (Lines 86-97)

```python
pen.penup()
first_x, first_y = raw_points[0]
pen.goto((first_x - cx) * scale, (first_y - cy) * scale)
pen.pendown()

for k, (x0, y0) in enumerate(raw_points, start=1):
    pen.goto((x0 - cx) * scale, (y0 - cy) * scale)
    if k % UPDATE_EVERY == 0:
        screen.update()
        time.sleep(DELAY_SECONDS)
```

### The Drawing Process

**Initialize (Lines 86-89)**
1. `pen.penup()` - Lift pen (don't draw while moving to start)
2. Get first point from our list
3. Move to that point (centered and scaled)
4. `pen.pendown()` - Lower pen to start drawing

**Main Loop (Lines 93-97)**

```python
for k, (x0, y0) in enumerate(raw_points, start=1):
```
- `enumerate()` gives us index `k` and point `(x0, y0)`
- `start=1` makes k start at 1 instead of 0

```python
pen.goto((x0 - cx) * scale, (y0 - cy) * scale)
```
- Transform each point: center it (`- cx`) then scale it (`* scale`)

```python
if k % UPDATE_EVERY == 0:
    screen.update()
    time.sleep(DELAY_SECONDS)
```
- Every 8th point (`k % 8 == 0`), update the screen
- Pause for 2 milliseconds so we can see the animation

---

## Section 9: Cleanup (Lines 99-100)

```python
screen.update()
turtle.done()
```

- **`screen.update()`** - Final update to show any remaining points
- **`turtle.done()`** - Keeps window open; waits for user to close

Without `turtle.done()`, the window would close immediately! 

---

## Key Programming Concepts Used

### 1. Constants
```python
POINTS = 5000  # ALL_CAPS for constants
```

### 2. List Comprehension Alternative
```python
raw_points.append((x0, y0))  # Building list in loop
```

### 3. Tuple Unpacking
```python
for k, (x0, y0) in enumerate(raw_points, start=1):
```

### 4. Modulo for Periodic Actions
```python
if k % UPDATE_EVERY == 0:  # Every 8th iteration
```

### 5. Coordinate Transformation
```python
screen_x = (world_x - center_x) * scale
```

---

## Optimization Techniques

1. **Pre-computation** - Calculate all points before drawing
2. **Batched updates** - Update screen every 8 points, not every point
3. **Manual tracer** - Control when screen refreshes
4. **Fastest speed** - `pen.speed(0)`

---

**Next:  Learn about the [Mathematical Background](Mathematical-Background)** 🦋