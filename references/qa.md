# QA before delivering (check every line, say which ones you could not check)

File
- [ ] `final.mp4` exists, size > 0; `ffprobe` duration matches the composition duration (±0.1 s).
- [ ] Resolution and fps match the interview (default 1080×1920, 30 fps).
- [ ] Audio stream present (unless the user chose silent).

Picture (extract frames: `ffmpeg -ss <t> -i final.mp4 -frames:v 1 f_<t>.png` at the hook, each scene middle, the end — and open them)
- [ ] Hook frame is strong on its own (it is also the cover).
- [ ] No blank/black frames, no missing images, no unstyled text.
- [ ] Every on-screen word spelled right; numbers and names match `plan.md`.
- [ ] Thai tone marks and vowels not clipped; no line breaks inside a word.
- [ ] Text inside safe zone (side ≥ 90 px, bottom 300 px clear on 9:16).
- [ ] Locked style kept everywhere (palette, fonts, motion).
- [ ] Something moves in every second (no dead frames).

Sound
- [ ] Voice clear over music (music ducked ~ -12 to -18 dB under voice).
- [ ] Captions in sync with voice (spot-check 3 places).
- [ ] No clipping/peaks; ends cleanly (no cut-off word, music fades).

Delivery message
- MP4 path, cover PNG path, `.srt` path.
- Post caption (1–2 lines, hook first) + 3–5 hashtags.
- What was not verified, if anything.
