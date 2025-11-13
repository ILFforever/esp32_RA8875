# LovyanGFX Sprite Quick Reference Guide

## What Are Sprites?

Sprites are **in-memory image buffers** that let you:
- Draw complex graphics off-screen
- Move images smoothly without flicker
- Layer graphics on top of each other
- Implement transparency
- Create animations efficiently

## Quick Start

### 1. Create a Sprite

```cpp
#include <LovyanGFX.hpp>

LGFX_Sprite sprite(&lcd);  // Create sprite object
sprite.createSprite(100, 100);  // Allocate 100x100 pixels
```

### 2. Draw Into the Sprite

```cpp
sprite.fillSprite(TFT_BLUE);           // Fill with color
sprite.drawCircle(50, 50, 40, TFT_RED);  // Draw shapes
sprite.setTextColor(TFT_WHITE);
sprite.drawString("Hello", 20, 40);     // Draw text
```

### 3. Display the Sprite

```cpp
sprite.pushSprite(100, 100);  // Draw at position (100, 100)
```

### 4. Clean Up

```cpp
sprite.deleteSprite();  // Free memory when done
```

---

## 7 Sprite Examples Included

The example file demonstrates:

### Example 1: Basic Sprite
- Create and display a simple sprite
- Move sprite to different positions
- Basic drawing operations

### Example 2: Transparent Sprite
- Use color keying for transparency
- Draw sprites over gradients
- Create see-through effects

### Example 3: Animated Sprite (Bouncing Ball)
- Real-time animation
- Collision detection
- Smooth movement

### Example 4: Multiple Sprite Layers
- Background tiles
- Player and enemy sprites
- Layer management

### Example 5: Sprite Rotation
- Rotate sprites at any angle
- Scale transformations
- `pushRotateZoom()` function

### Example 6: Double Buffering
- Full-screen sprite buffer
- Flicker-free animation
- Smooth scrolling effects

### Example 7: UI Elements
- Button sprites
- Icon sprites
- Status bars and menus

---

## Core Sprite Functions

### Creation & Management

```cpp
// Create sprite
sprite.createSprite(width, height);
sprite.createSprite(width, height, color_depth);  // 1, 8, 16, or 24-bit

// Delete sprite (free memory)
sprite.deleteSprite();

// Get sprite dimensions
int w = sprite.width();
int h = sprite.height();
```

### Drawing Functions

All normal LCD functions work on sprites:

```cpp
// Fill operations
sprite.fillSprite(color);
sprite.fillRect(x, y, w, h, color);
sprite.fillCircle(x, y, r, color);
sprite.fillTriangle(x0, y0, x1, y1, x2, y2, color);

// Draw operations
sprite.drawPixel(x, y, color);
sprite.drawLine(x0, y0, x1, y1, color);
sprite.drawRect(x, y, w, h, color);
sprite.drawCircle(x, y, r, color);
sprite.drawRoundRect(x, y, w, h, radius, color);

// Text
sprite.setTextColor(color);
sprite.setTextSize(size);
sprite.drawString("Text", x, y);
sprite.printf("Value: %d", value);
```

### Display Functions

```cpp
// Simple push (opaque)
sprite.pushSprite(x, y);

// Push with transparency
sprite.pushSprite(x, y, transparent_color);

// Push to another sprite
sprite.pushSprite(&targetSprite, x, y);

// Rotate and zoom
sprite.pushRotateZoom(x, y, angle, zoom_x, zoom_y);
sprite.pushRotateZoom(&targetSprite, x, y, angle, zoom_x, zoom_y, transparent_color);
```

### Advanced Functions

```cpp
// Scroll sprite contents
sprite.scroll(dx, dy);

// Get pixel color
uint16_t color = sprite.readPixel(x, y);

// Set color depth (saves memory for simple sprites)
sprite.setColorDepth(8);  // 1, 8, 16, or 24

// Create from image data
sprite.createFromBmp(bmp_data);
sprite.createFromJpeg(jpeg_data, jpeg_size);
```

---

## Transparency Techniques

### Method 1: Color Key Transparency

```cpp
sprite.fillSprite(TFT_BLACK);  // Set background color
sprite.fillCircle(50, 50, 40, TFT_RED);

// Push with TFT_BLACK as transparent
sprite.pushSprite(100, 100, TFT_BLACK);
```

### Method 2: Alpha Channel (24-bit sprites)

```cpp
sprite.createSprite(100, 100, 24);  // 24-bit color depth
sprite.fillSprite(0x00000000);  // ARGB: fully transparent
sprite.fillCircle(50, 50, 40, 0xFFFF0000);  // Fully opaque red
```

### Method 3: setPaletteColor for 8-bit sprites

```cpp
sprite.createSprite(100, 100, 8);  // 8-bit indexed color
sprite.setPaletteColor(0, TFT_BLACK);  // Index 0 = transparent
sprite.setPaletteColor(1, TFT_RED);
sprite.setPaletteColor(2, TFT_BLUE);
```

---

## Performance Tips

### 1. Choose Appropriate Color Depth

```cpp
// Use lower bit depth for simple graphics
sprite.createSprite(100, 100, 8);   // 8-bit: 100x100 = 10KB
sprite.createSprite(100, 100, 16);  // 16-bit: 100x100 = 20KB
```

### 2. Reuse Sprites

```cpp
// DON'T do this (creates/deletes repeatedly)
for (int i = 0; i < 100; i++) {
  lgfx::LGFX_Sprite temp(&lcd);
  temp.createSprite(50, 50);
  temp.fillSprite(TFT_RED);
  temp.pushSprite(i * 5, 100);
  temp.deleteSprite();  // Slow!
}

// DO this (reuse same sprite)
lgfx::LGFX_Sprite temp(&lcd);
temp.createSprite(50, 50);
for (int i = 0; i < 100; i++) {
  temp.fillSprite(TFT_RED);
  temp.pushSprite(i * 5, 100);
}
temp.deleteSprite();  // Once at end
```

### 3. Use Double Buffering for Smooth Animation

```cpp
// Create full-screen buffer
lgfx::LGFX_Sprite buffer(&lcd);
buffer.createSprite(800, 480);

// Animation loop
while (true) {
  buffer.fillSprite(TFT_BLACK);  // Clear buffer

  // Draw everything to buffer
  drawBackground(&buffer);
  drawPlayer(&buffer);
  drawEnemies(&buffer);
  drawUI(&buffer);

  // Push entire frame at once (no flicker!)
  buffer.pushSprite(0, 0);
}
```

### 4. Memory Considerations

**ESP32 has limited RAM!** Calculate sprite memory usage:

```cpp
// 16-bit color depth:
// Memory = width × height × 2 bytes

100×100 sprite  = 20,000 bytes (20KB)
200×200 sprite  = 80,000 bytes (80KB)
800×480 sprite  = 768,000 bytes (768KB) ⚠️ May fail on ESP32!
```

**Solution**: Use smaller sprites or 8-bit color depth

---

## Common Sprite Patterns

### Pattern 1: Moving Sprite

```cpp
lgfx::LGFX_Sprite player(&lcd);
player.createSprite(50, 50);
player.fillSprite(TFT_BLACK);
player.fillCircle(25, 25, 20, TFT_BLUE);

int x = 0, y = 100;
while (true) {
  player.pushSprite(x, y, TFT_BLACK);
  x += 5;
  if (x > 800) x = 0;
  delay(20);
}
```

### Pattern 2: Animated Character

```cpp
lgfx::LGFX_Sprite frames[4];  // 4 animation frames

// Create frames
for (int i = 0; i < 4; i++) {
  frames[i].createSprite(64, 64);
  drawCharacterFrame(&frames[i], i);
}

// Animate
int currentFrame = 0;
while (true) {
  frames[currentFrame].pushSprite(100, 100, TFT_BLACK);
  currentFrame = (currentFrame + 1) % 4;
  delay(100);
}
```

### Pattern 3: Particle System

```cpp
struct Particle {
  int x, y;
  int vx, vy;
  uint16_t color;
};

Particle particles[100];
lgfx::LGFX_Sprite particleSprite(&lcd);
particleSprite.createSprite(8, 8);

void updateParticles() {
  lcd.fillScreen(TFT_BLACK);
  for (int i = 0; i < 100; i++) {
    particles[i].x += particles[i].vx;
    particles[i].y += particles[i].vy;

    particleSprite.fillSprite(TFT_BLACK);
    particleSprite.fillCircle(4, 4, 3, particles[i].color);
    particleSprite.pushSprite(particles[i].x, particles[i].y, TFT_BLACK);
  }
}
```

---

## Comparison: ER_GFX vs LovyanGFX

| Feature | ER_GFX | LovyanGFX |
|---------|---------|-----------|
| **Basic Shapes** | ✅ Hardware accelerated | ✅ Hardware + Software |
| **Text** | ✅ ROM fonts only | ✅ ROM + TrueType fonts |
| **Bitmaps** | ✅ Basic drawBitmap() | ✅ Advanced with scaling |
| **Sprites** | ❌ Not supported | ✅ **Full support** |
| **Transparency** | ❌ Not supported | ✅ Color key + alpha |
| **Rotation** | ❌ Not supported | ✅ Any angle |
| **Double Buffer** | ❌ Not supported | ✅ Supported |
| **JPEG/PNG** | ❌ Not supported | ✅ Supported |
| **Touch** | ✅ Basic | ✅ Advanced + gestures |
| **Setup Difficulty** | Easy (works OOTB) | Medium (needs GPIOX fix) |

---

## How to Use This Code

### Option 1: Copy to main.cpp

```bash
# Replace your src/main.cpp with the example
cp docs/LovyanGFX_Sprite_Example.cpp src/main.cpp
```

### Option 2: Run Individual Examples

Copy the setup and one example function to your main.cpp:

```cpp
#include <LovyanGFX.hpp>

// ... (copy LGFX class definition) ...

static LGFX lcd;

void setup() {
  Serial.begin(115200);
  lcd.init();
  lcd.enableDisplay();  // CRITICAL!

  // Run just one example
  example1_basicSprite();
}

void loop() {
  delay(1000);
}
```

---

## Troubleshooting

### Problem: Display shows nothing
**Solution**: Make sure you call `lcd.enableDisplay()` after `lcd.init()`

```cpp
lcd.init();
lcd.enableDisplay();  // MUST call this for EastRising displays!
```

### Problem: Out of memory error
**Solution**: Reduce sprite size or use 8-bit color depth

```cpp
// Instead of:
sprite.createSprite(800, 480);  // 768KB!

// Use:
sprite.createSprite(400, 240, 8);  // Only 96KB
```

### Problem: Sprite not visible
**Solution**: Check transparency color

```cpp
// Make sure you're not using the same color for drawing and transparency
sprite.fillSprite(TFT_BLACK);
sprite.fillCircle(50, 50, 40, TFT_RED);
sprite.pushSprite(100, 100, TFT_BLACK);  // BLACK is transparent
```

### Problem: Animation is flickering
**Solution**: Use double buffering (Example 6)

---

## Next Steps

1. **Upload the example**: Copy to `src/main.cpp` and upload to ESP32
2. **Watch the examples**: All 7 examples will run automatically
3. **Modify and experiment**: Change colors, sizes, speeds
4. **Build your own**: Use the patterns as templates for your project

---

## Additional Resources

- **LovyanGFX Documentation**: https://github.com/lovyan03/LovyanGFX
- **RA8875 Datasheet**: For understanding hardware features
- **Your Analysis Document**: `RA8875_Analysis.md` for troubleshooting

---

**Ready to get started?**

```bash
# 1. Copy example to main.cpp
cp docs/LovyanGFX_Sprite_Example.cpp src/main.cpp

# 2. Build and upload
pio run --target upload

# 3. Watch the magic happen! ✨
```
