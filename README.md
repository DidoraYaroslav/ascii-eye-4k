# ASCII Eye 4K

[**Open the live demo**](https://didorayaroslav.github.io/ascii-eye-4k/)

Move your pointer and the eye follows. Hold still and watch the pupil change size, the gaze shift slightly, and the tiny blood vessels pulse.

[![A blue eye with an amber ring around the pupil and red capillaries at the corners, drawn with text on a black background.](./preview.jpg)](https://didorayaroslav.github.io/ascii-eye-4k/)

## Controls

| Input | Action |
| --- | --- |
| Move the pointer or drag a finger | Guide the gaze |
| Click, tap, press **Space** or **Enter** | Blink |
| Press **S** | Save the current frame as a 3840 × 2160 PNG |

## Run it offline

Download [index.html](https://github.com/DidoraYaroslav/ascii-eye-4k/raw/refs/heads/main/index.html) and open it in a modern browser. The page contains all the HTML, CSS, and JavaScript. It runs without a server, a build step, or external libraries.

## How it works

The eye is drawn with 14 symbols and spaces. Save a frame and zoom in to see them.

```text
)(;:/-.,?!’@“&
```

The renderer draws each symbol in a monospace font and caches the resulting masks. It uses those masks to build separate layers for the iris, pupil, sclera, reflections, and eyelids. The preview above is a frame from the animation. The page generates the eye from scratch.

The iris narrows as the gaze turns sideways. The eyelids blink every 3–7 seconds, closing faster than they reopen. The canvas keeps its full 4K resolution as the page scales to fit the window.
