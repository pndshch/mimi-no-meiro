# 🎧 みみのめいろ — Ear Maze

> ステレオの音だけを たよりに、ひかる ホタルを さがそう。
> Find the firefly using only spatial audio.

**6〜9 years old** · A spatial-audio navigation game for kids that grows the often-undertrained sense of **auditory spatial reasoning**.

▶ Play: <https://pndshch.github.io/mimi-no-meiro/>

---

## なぜ作ったか / Why

スマホで遊ぶゲームは ほとんど「目で見て・指でタップ」ばかり。
耳の空間感覚（どこから音がしているか）を鍛えるあそびは ほとんど ない。

This game asks the player to find a hidden firefly that **emits a continuous chime**:

| Cue | Maps to |
|---|---|
| Stereo pan (L/R) | Horizontal direction to goal |
| Volume | Distance |
| Pitch (220–880 Hz) | Distance (closer = higher) |
| Pulse rate | Distance (closer = faster) |

…so even on **mono speakers**, kids can solve it by listening for *louder/higher/faster*.
With **headphones**, the L/R direction also pops out. Compass + warmth dots provide visual scaffolding in dim/dark modes for kids who are still building the audio map.

## あそびかた / How to play

1. ▶ **はじめる** to start.
2. Move the bug (🐛) with **arrow keys**, **swipe**, or the on-screen buttons.
3. Listen for the firefly's chime — head toward where it sounds **loudest, highest, fastest**.
4. Reach the firefly to complete the round.
5. Three levels: **あかるい** (bright, full sight) → **うすやみ** (dim, goal hidden) → **まっくら** (pitch dark).

## どこが新しい / What's novel

- Most "audio games" for kids are **rhythm or sound-matching**. This one teaches **spatial hearing** — a sense rarely targeted by edu apps.
- Mono fallback (volume + pitch + pulse) so it works on tablets without headphones.
- 3-stage scaffold (bright → dim → dark) so a 6-year-old can succeed, then graduate to audio-only.

## ぎじゅつ / Tech

- 100% browser, single HTML file
- Web Audio API (`OscillatorNode` + `StereoPannerNode`)
- No backend, no analytics, no permissions required
- iPhone Safari / Android Chrome / desktop tested

## 作者 / Author

[Pinda Lab](https://pndshch.github.io/) — browser games & tools

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
