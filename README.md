# VapeDisplay
Thr library was made by Claude (i'm lazy)

An Arduino library for a pretty popular in cheap vapes 6-pin charlieplexed LED vape display with two digits, four bars, a four-piece frame, a percent icon and a charging icon.

It shows numbers from 0 to 99, a 0-4 bar level, and lets you control every one of the 24 segments individually.

## Hardware

- Arduino Uno (or compatible)
- The display, with its 6 pins connected to 6 Arduino pins
- One resistor on each of the 6 lines (1k works but is dim, 330 ohm is brighter, do not go below about 150 ohm)

The library uses charlieplexing: only one segment is lit at a time, and the library cycles through them fast enough that they look lit together. Because of this you must call `update()` constantly (see below).

## Installation

1. Download `VapeDisplay.zip` and do not unzip it.
2. In the Arduino IDE go to **Sketch > Include Library > Add .ZIP Library...**
3. Select the zip file.
4. Examples appear under **File > Examples > VapeDisplay**.

Manual install: copy the `VapeDisplay` folder into your Arduino `libraries` folder and restart the IDE.

## Quick start

```cpp
#include <VapeDisplay.h>

VapeDisplay display(2, 3, 4, 5, 6, 7);  // Arduino pins for display pins 0-5

void setup() {
  display.begin();
  display.showNumber(42);
}

void loop() {
  display.update();   // must run constantly
}
```

The six numbers in the constructor are the Arduino pins connected to display pins 0 to 5, in that order.

## Rules

- Call `begin()` once in `setup()`.
- Call `update()` in every pass of `loop()`. Nothing is shown without it.
- Never use `delay()` in `loop()`. It pauses `update()` and the display flickers. Use `millis()` for timing.
- The setter functions only change the stored state. The display changes the next time `update()` runs.

## Segment numbers

| Segments | Part |
|---|---|
| 1-7 | First digit: 1 top, 2 top-left, 3 top-right, 4 middle, 5 bottom-left, 6 bottom-right, 7 bottom |
| 8-14 | Second digit: 8 top, 9 top-left, 10 top-right, 11 middle, 12 bottom-left, 13 bottom-right, 14 bottom |
| 15 | Charging icon |
| 16 | Percent icon |
| 17-20 | Frame |
| 21-24 | Bars (21 top, 24 bottom) |

## Functions

### Setup and drawing

| Function | Description |
|---|---|
| `VapeDisplay(p0, p1, p2, p3, p4, p5)` | Constructor. Takes the six Arduino pins. |
| `begin()` | Initializes the pins and clears the display. Call once in `setup()`. |
| `update()` | Draws the display. Call as often as possible in `loop()`. |
| `setSegmentTime(us)` | Time each segment stays lit, in microseconds. Default 400. Smaller is a faster refresh but dimmer. |

### Numbers

| Function | Description |
|---|---|
| `showNumber(n)` | Shows 0-99. Values outside the range are clamped. |
| `clearNumber()` | Blanks both digits. |
| `setLeadingZero(bool)` | `true` shows `07`, `false` shows ` 7`. Default is `true`. |

### Bars, frame and icons

| Function | Description |
|---|---|
| `setBars(level)` | Lights 0-4 bars, filling from the bottom. |
| `setFrame(bool)` | Frame on or off. |
| `setPercent(bool)` | Percent icon on or off. |
| `setCharging(bool)` | Charging icon on or off. |

### Individual segments

| Function | Description |
|---|---|
| `setSegment(n, bool)` | Sets segment `n` (1-24) on or off. |
| `segmentOn(n)` | Turns segment `n` on. |
| `segmentOff(n)` | Turns segment `n` off. |
| `toggleSegment(n)` | Switches segment `n` to the opposite of its current state. |
| `isSegmentOn(n)` | Returns `true` if segment `n` is on. |
| `allOn()` | Lights all 24 segments. |
| `clear()` | Turns everything off. |

`showNumber()` and `setBars()` overwrite the segments they control. Avoid controlling the same segments manually at the same time.

## Examples

- **SerialNumber**: type a number 0-99 in the Serial Monitor to show it.
- **Potentiometer**: shows how far a potentiometer on A0 is turned, with bars.
- **SegmentControl**: type a segment number 1-24 to toggle it, `all` to light everything, `clear` to turn everything off.

For the Serial Monitor examples use 9600 baud and the "Newline" line ending.

## Blinking an icon without delay()

```cpp
unsigned long last = 0;

void loop() {
  if (millis() - last >= 500) {
    last = millis();
    display.toggleSegment(15);   // blink the charging icon
  }
  display.update();
}
```

## Troubleshooting

- **Nothing lights up:** check that `update()` is in `loop()` and `begin()` is in `setup()`, and that the pin order in the constructor matches your wiring.
- **Wrong segments light:** the library's segment map is made for one specific display. A different display needs its own map in `src/VapeDisplay.cpp` (the `SEG` table).
- **Display looks dim:** use lower resistors (330 ohm) or light fewer segments at once.
- **Flicker or banding on a phone camera:** normal for multiplexed displays. Lower `setSegmentTime()` (for example 200) for a faster refresh.
- **Flicker you can see by eye:** make sure nothing in `loop()` blocks, such as `delay()`.

## Notes

The pins are switched between OUTPUT and INPUT (high impedance) very quickly. Do not connect anything else to the six display pins.
