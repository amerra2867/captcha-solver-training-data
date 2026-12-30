# captcha-solver-training-data

Free, donated labeled captcha challenge data for open solver-training projects
(e.g. hcaptcha-challenger). MIT licensed. Collected by the Rowan Hexen office
automation whenever a platform challenges us — every encounter we solve becomes a
training sample: the raw challenge screenshot, the instruction text, the answer
points we clicked, and whether the answer actually cleared the challenge.

## Format
`labels.jsonl` — one JSON object per sample: `{id, image, instruction, points, solved, source, platform_hint, captured_at}`.
`images/*.png` — the raw challenge screenshots the labels refer to.

## License
MIT. Use it to train captcha solvers. No payment asked, ever.

Samples so far: 111
