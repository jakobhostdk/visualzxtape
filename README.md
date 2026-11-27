# visualzxtape

Phosphor-lab visualization of the ZX Spectrum cassette interface.
Shows the EAR input waveform as a scrolling scope, coloured by the
current phase — PILOT (red), SYNC (yellow), HEADER (cyan), PAUSE,
DATA (green) — with the classic blue/cyan loading stripes rendered
on a mini border canvas. Decodes synthetic HEADER + DATA bytes using
the real ROM-loader timings (2168 T pilot, 667/735 T sync, 855/1710 T
bit half-cycles). Optional Web Audio playback.

Companion to [visualz80](https://visualz80.traeck.it) and
[visualula](https://visualula.traeck.it); appears in
[visualzx](https://visualzx.traeck.it) as the TAPE component.

## Deploy

Pushes to `main` build and deploy to the Hetzner swarm at
[visualzxtape.traeck.it](https://visualzxtape.traeck.it).
