# 🎨 Customization Guide

Make the butterfly your own! This guide shows you how to customize colors, sizes, speeds, and even the mathematical formula.

## Quick Customizations

### Change the Color

**Location**: Line 24

```python
# Original
pen.color("#ff69b4")  # Hot pink

# Try these: 
pen.color("#00ffff")  # Cyan
pen.color("#ff0000")  # Red
pen.color("#00ff00")  # Green
pen.color("#ffff00")  # Yellow
pen.color("#9400d3")  # Purple
pen.color("white")    # White
```

### Change the Background

**Location**: Line 18

```python
# Original
screen.bgcolor("black")

# Try these:
screen.bgcolor("#1a1a2e")  # Dark blue
screen.bgcolor("#0f0f0f")  # Almost black
screen.bgcolor("navy")     # Navy blue
screen. bgcolor("#2d2d2d")  # Dark gray
```

### Change the Line Thickness

**Location**: Line 25

```python
# Original
pen.pensize(2)

# Try these:
pen.pensize(1)   # Thin, delicate
pen.pensize(3)   # Thick
pen.pensize(5)   # Very thick
```

### Change the Window Size

**Location**: Line 20

```python
# Original
screen.setup(width=900, height=900)

# Try these:
screen.setup(width=1200, height=1200)  # Larger
screen.setup(width=600, height=600)    # Smaller
screen.setup(width=1600, height=900)   # Widescreen (will distort!)
```

**Note**: Use equal width and height to avoid distortion!

---

## Speed and Animation

### Drawing Speed

**Location**: Lines 34-37

```python
# Original
UPDATE_EVERY = 8
DELAY_SECONDS = 0.002

# Faster (less smooth to watch):
UPDATE_EVERY = 50
DELAY_SECONDS = 0.001

# Slower (more meditative):
UPDATE_EVERY = 1
DELAY_SECONDS = 0.01

# Instant (no animation):
UPDATE_EVERY = 5000  # Update only at the end
DELAY_SECONDS = 0
```

### Number of Points

**Location**: Line 27

```python
# Original
POINTS = 5000

# Smoother (slower to draw):
POINTS = 10000

# Faster (less smooth):
POINTS = 2000

# Very detailed (slow):
POINTS = 20000
```

---

## Mathematical Customizations

### Change the Size

**Location**: Line 28

```python
# Original
STEP_DIVISOR = 50

# Larger butterfly:
STEP_DIVISOR = 30

# Smaller butterfly: 
STEP_DIVISOR = 80

# Tiny butterfly:
STEP_DIVISOR = 150
```

### Modify the Formula

**Location**: Line 56

#### Original Formula
```python
r = math.exp(math.cos(t)) - 2 * math.cos(4 * t) - (math.sin(t / 12)) ** 5
```

#### Variation 1: Triple-Lobed Butterfly
```python
r = math.exp(math.cos(t)) - 2 * math.cos(3 * t) - (math.sin(t / 12)) ** 5
```

#### Variation 2: Six-Lobed Butterfly
```python
r = math.exp(math.cos(t)) - 2 * math.cos(6 * t) - (math.sin(t / 12)) ** 5
```

#### Variation 3: Larger Wings
```python
r = math.exp(math.cos(t)) - 3 * math.cos(4 * t) - (math.sin(t / 12)) ** 5
```

#### Variation 4: Smaller Wings
```python
r = math.exp(math.cos(t)) - 1 * math.cos(4 * t) - (math.sin(t / 12)) ** 5
```

#### Variation 5: Different Details
```python
r = math.exp(math.cos(t)) - 2 * math.cos(4 * t) - (math.sin(t / 24)) ** 3
```

#### Variation 6: Simplified Butterfly
```python
r = math.exp(math.cos(t)) - 2 * math.cos(4 * t)
```

### Change the Margin

**Location**: Line 29

```python
# Original (88% of screen used)
MARGIN = 0.88

# Use more space (less border):
MARGIN = 0.95

# Use less space (more border):
MARGIN = 0.75
```

---

## Advanced Customizations

### Gradient Color Effect

Replace line 24 with color-changing code:

```python
# Remove:  pen.color("#ff69b4")

# Add after line 89 (in the drawing loop):
for k, (x0, y0) in enumerate(raw_points, start=1):
    # Change color based on position
    hue = k / POINTS  # 0 to 1
    pen.color((hue, 0.5, 1.0))  # HSV color
    
    pen.goto((x0 - cx) * scale, (y0 - cy) * scale)
    if k % UPDATE_EVERY == 0:
        screen.update()
        time.sleep(DELAY_SECONDS)
```

**Note**: This uses RGB values from 0 to 1.

### Fill the Butterfly

Add filling: 

```python
# After line 89 (pen.pendown()), add:
pen.begin_fill()

# After line 97 (before screen.update()), add:
pen.end_fill()
```

### Multiple Butterflies

Draw multiple butterflies with different colors:

```python
colors = ["#ff69b4", "#00ffff", "#ffff00"]
offsets = [(-200, 0), (0, 0), (200, 0)]

for color, (offset_x, offset_y) in zip(colors, offsets):
    pen.color(color)
    pen.penup()
    first_x, first_y = raw_points[0]
    pen.goto((first_x - cx) * scale + offset_x, (first_y - cy) * scale + offset_y)
    pen.pendown()
    
    for x0, y0 in raw_points:
        pen.goto((x0 - cx) * scale + offset_x, (y0 - cy) * scale + offset_y)
    
    screen.update()
```

### Add a Title on Screen

After line 20: 

```python
screen.setup(width=900, height=900)

# Add title text
title_pen = turtle.Turtle(visible=False)
title_pen.penup()
title_pen.color("white")
title_pen.goto(0, 400)
title_pen.write("Butterfly Curve", align="center", font=("Arial", 24, "bold"))
```

---

## Color Schemes

### Scheme 1: Neon on Black
```python
screen.bgcolor("black")
pen.color("#00ff00")  # Neon green
```

### Scheme 2: Pastel Dream
```python
screen.bgcolor("#f0e6ef")  # Light lavender
pen.color("#ff99cc")       # Pastel pink
```

### Scheme 3: Ocean
```python
screen.bgcolor("#001f3f")  # Deep blue
pen.color("#7fdbff")       # Sky blue
```

### Scheme 4: Sunset
```python
screen.bgcolor("#2c3e50")  # Dark blue-gray
pen.color("#e74c3c")       # Red-orange
```

### Scheme 5: Matrix
```python
screen.bgcolor("black")
pen.color("#00ff00")  # Green
```

### Scheme 6: Gold on Navy
```python
screen.bgcolor("#000080")  # Navy
pen.color("#ffd700")       # Gold
```

---

## Complete Custom Example

Here's a complete customization - a **Rainbow Butterfly**:

```python
import turtle
import math
import time
import colorsys

screen = turtle.Screen()
screen.bgcolor("#0a0a0a")  # Almost black
screen.title("Rainbow Butterfly")
screen.setup(width=1200, height=1200)

pen = turtle.Turtle(visible=False)
pen.speed(0)
pen.pensize(3)

POINTS = 8000
STEP_DIVISOR = 40
MARGIN = 0.90
UPDATE_EVERY = 10
DELAY_SECONDS = 0.001

screen.tracer(0, 0)

raw_points = []
min_x = float("inf")
max_x = float("-inf")
min_y = float("inf")
max_y = float("-inf")

for k in range(POINTS):
    t = k / STEP_DIVISOR
    r = math.exp(math.cos(t)) - 2. 5 * math.cos(4 * t) - (math.sin(t / 12)) ** 5
    x0 = math.sin(t) * r
    y0 = math.cos(t) * r
    raw_points.append((x0, y0))
    if x0 < min_x:  min_x = x0
    if x0 > max_x: max_x = x0
    if y0 < min_y: min_y = y0
    if y0 > max_y: max_y = y0

width = max_x - min_x
height = max_y - min_y
usable_w = screen.window_width() * MARGIN
usable_h = screen.window_height() * MARGIN
scale = min(usable_w / width, usable_h / height)
cx = (min_x + max_x) / 2
cy = (min_y + max_y) / 2

pen.penup()
first_x, first_y = raw_points[0]
pen. goto((first_x - cx) * scale, (first_y - cy) * scale)
pen.pendown()

for k, (x0, y0) in enumerate(raw_points, start=1):
    # Rainbow color
    hue = (k / POINTS) % 1.0
    rgb = colorsys.hsv_to_rgb(hue, 1.0, 1.0)
    pen.color(rgb)
    
    pen.goto((x0 - cx) * scale, (y0 - cy) * scale)
    if k % UPDATE_EVERY == 0:
        screen.update()
        time.sleep(DELAY_SECONDS)

screen.update()
turtle.done()
```

---

## Tips for Experimentation

1. **Change one thing at a time** - easier to see the effect
2. **Save your favorites** - copy the file with a new name
3. **Start with small changes** - don't change everything at once
4. **Comment your changes** - add notes about what you modified
5. **Share your creations** - post screenshots in the repo! 

---

## Challenge Ideas

🎯 Create a butterfly in your favorite team's colors  
🎯 Make the tiniest butterfly possible  
🎯 Make the smoothest, most detailed butterfly  
🎯 Create a 3-lobed or 5-lobed variation  
🎯 Design a two-tone butterfly  
🎯 Make a butterfly that changes color as it draws  

---

**Having issues?  Check [Troubleshooting](Troubleshooting)!** 🦋