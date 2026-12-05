# Murmuration

**▶ Live: [danielbutnar.github.io/murmuration](https://danielbutnar.github.io/murmuration/)**

A flock of starlings at dusk that writes whatever you type in the sky.

- **Write:** type a line and press Enter (on a phone, use the box at the bottom). The birds fly in and spell it out, then scatter.
- **Hunt:** move the mouse, or drag a finger, to become a falcon. Birds bank away, and the alarm passes from bird to bird as a wave through the flock.
- **Clap:** click or tap to scatter the birds nearby and turn on the sound. The wind follows the flock's speed, and each line plays one note per letter.

Leave it alone and it writes lines of its own while a falcon makes passes.

## How it works

One `index.html` with no dependencies, drawn on a 2D canvas.

- Each bird watches only its 7 nearest neighbours, as real starlings do. A grid lookup finds those neighbours quickly enough for up to 2,800 birds at 60 fps.
- Two moving points pull on the flock, so it splits apart and joins again.
- Typed text is drawn off-screen and sampled into points. Birds are matched to those points from left to right.
- Panic spreads from bird to bird and fades with each hop. Banking birds are drawn thinner and lighter, so the wave shows as a ripple.
- The sound is built live with Web Audio: brown noise for the wind, plus plucked notes on a five-note scale sent through an echo.

Built in 30 minutes for a design challenge.
