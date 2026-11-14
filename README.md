# ali@terminal — Personal Portfolio (`ali-hf.github.io`)

A zero-dependency, retro CRT terminal portfolio website hosted on GitHub Pages at **[https://ali-hf.github.io](https://ali-hf.github.io)**.

## Features

- **Interactive CLI Prompt (`ali@karachi:~$`)**: Supports built-in terminal commands (`help`, bio, projects, links, etc.) with command history.
- **CRT & Matrix Rain Effects**: Scanline flicker overlay, VT323 monospace typography, and toggleable HTML5 Canvas Matrix rain background.
- **Single-File Architecture**: Self-contained `index.html` with zero build step or runtime dependencies.

## Local Preview

```bash
# 1. Clone the repository
git clone https://github.com/Ali-HF/Ali-HF.github.io.git
cd Ali-HF.github.io

# 2. Serve locally (or open index.html directly in your browser)
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser, and type `help` at the prompt.
