# The Reasonable Path

Societal Decisions about AI Simulator: 16 everyday decisions about AI between 2027 and 2042, then the world they lead to. Made by James Armitage, working alongside Claude.

## Files

- `reasonable-path.html`: the simulator.
- `weights.json`: the scoring weights. The page loads this file when it sits next to it, and falls back to the defaults built into the page if it can't.

The in-page "save weights" control only works inside Claude, where the page was first published. On GitHub Pages, change the weights by editing `weights.json` directly.

## How the ending is chosen

Six hidden scores start at 100. An area that ends below the guardrail (`guard`, 50) is labelled "Hollowed", so the label and the guardrail line always agree. The average of the six picks one of four worlds: 65 or more, 50 or more, 38 or more, and below 38.
