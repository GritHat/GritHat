<!--
  Hello, reader of raw files.

      procedure visit(profile)
          while you.are_reading() do
              lights ← lights + 1        ▷ one more window on in the skyline
          end while
          return "a presto!"
      end procedure

  Every graphic here is an SVG drawn by a small Python script (gen.py):
  no external services, no trackers, just CSS keyframes and SMIL.
-->

<p align="center">
<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/hero-mobile-light.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
  <img src="assets/hero.svg" width="100%" alt="IGNAZIO CROCCHIOLO — a neon sunrise behind Vesuvius over the Gulf of Naples. I spent ten years writing programs. Now I study what happens when machines write them.">
</picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-about-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/h-about-light.svg">
  <img src="assets/h-about-dark.svg" width="100%" alt="01 · hello, world">
</picture>

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/emblem-light.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/emblem-mobile-light.svg">
  <source media="(max-width: 600px)" srcset="assets/emblem-mobile.svg">
  <img src="assets/emblem.svg" align="right" width="36%" alt="Writing programs since 2014 — now studying how machines write them">
</picture>

I wrote software for a living for ten years, in Rome: e-commerce platforms, the C/C++ core of a backend, the server and engine of an MMORPG. At 28 I went back to university, and theoretical computer science changed my direction. I had spent years writing programs; formal languages made me curious about what happens when a machine learns to write them.

Now I study Computer Science at the **University of Naples Federico II**, with a 30/30 average. What draws me most is **constrained decoding**: grammars and automata that check every step of a language model, so that what it writes is valid by construction.

> *I prototype early, test against independent checks, and measure before I claim.*

<br clear="right">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-projects-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/h-projects-light.svg">
  <img src="assets/h-projects-dark.svg" width="100%" alt="02 · things I built">
</picture>

<p align="center">
  <a href="https://github.com/GritHat/pseudoscope"><picture><source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/card-pseudoscope-light.svg"><source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/card-pseudoscope-mobile-light.svg"><source media="(max-width: 600px)" srcset="assets/card-pseudoscope-mobile.svg"><img src="assets/card-pseudoscope.svg" width="49%" alt="pseudoscope — runs pseudocode step by step, forwards and backwards; translates it to 7 languages"></picture></a>
  <a href="https://github.com/GritHat/hoplab"><picture><source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/card-hoplab-light.svg"><source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/card-hoplab-mobile-light.svg"><source media="(max-width: 600px)" srcset="assets/card-hoplab-mobile.svg"><img src="assets/card-hoplab.svg" width="49%" alt="hoplab — a network laboratory in your terminal: byte-exact packets, from ARP to Raft"></picture></a>
  <a href="https://github.com/GritHat/littlebit-runtime"><picture><source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/card-littlebit-runtime-light.svg"><source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/card-littlebit-runtime-mobile-light.svg"><source media="(max-width: 600px)" srcset="assets/card-littlebit-runtime-mobile.svg"><img src="assets/card-littlebit-runtime.svg" width="49%" alt="littlebit-runtime — LLMs below one bit per weight, on PCs, phones and a watch"></picture></a>
  <a href="https://github.com/GritHat/GoldenGarden"><picture><source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/card-goldengarden-light.svg"><source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/card-goldengarden-mobile-light.svg"><source media="(max-width: 600px)" srcset="assets/card-goldengarden-mobile.svg"><img src="assets/card-goldengarden.svg" width="49%" alt="GoldenGarden — winner of the Long Life Hack challenge, Beautiful Hack Roma 2026"></picture></a>
  <a href="https://github.com/GritHat/swarmer"><picture><source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/card-swarmer-light.svg"><source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/card-swarmer-mobile-light.svg"><source media="(max-width: 600px)" srcset="assets/card-swarmer-mobile.svg"><img src="assets/card-swarmer.svg" width="49%" alt="swarmer — a swarm of specialist agents for coding agents"></picture></a>
  <a href="https://github.com/GritHat/Movi"><picture><source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/card-movi-light.svg"><source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/card-movi-mobile-light.svg"><source media="(max-width: 600px)" srcset="assets/card-movi-mobile.svg"><img src="assets/card-movi.svg" width="49%" alt="MoVi — perception that declares what it has not observed"></picture></a>
</p>

<details open>
<summary><b>See them run</b> <sub>(real recordings, ~5.7 MB of GIFs)</sub></summary>
<br>
<table>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/GritHat/hoplab"><img src="https://raw.githubusercontent.com/GritHat/hoplab/main/media/preview.gif" width="100%" alt="A ping crossing a router in hoplab: ARP first, then ICMP, on the map, as a sequence diagram and byte by byte"></a><br><sup><b>hoplab</b> · a ping crosses a router: ARP first, then ICMP, byte by byte · <a href="https://www.youtube.com/watch?v=bQqE4w2FR7c">1-min video</a></sup></td>
    <td width="50%" valign="top"><a href="https://github.com/GritHat/pseudoscope"><img src="https://raw.githubusercontent.com/GritHat/pseudoscope/main/docs/demo/preview.gif" width="100%" alt="Pseudoscope in forty-five seconds"></a><br><sup><b>pseudoscope</b> · forty-five seconds of it · <a href="https://youtu.be/h44POh3ymnc">the whole tour</a></sup></td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><a href="https://github.com/GritHat/littlebit-runtime"><img src="https://raw.githubusercontent.com/GritHat/littlebit-runtime/main/docs/media/watch-sudoku.gif" height="320" alt="A Galaxy Watch Ultra 2 solving Sudoku puzzles with a 6.8 MB LittleBit model, about half a second each"></a><br><sup><b>littlebit-runtime</b> · a 6.8 MB model solves Sudoku on a watch, ~0.5 s each · <a href="https://youtu.be/ffFUKMKZsqk">video</a></sup></td>
    <td width="50%" align="center" valign="top"><a href="https://github.com/GritHat/GoldenGarden"><img src="https://raw.githubusercontent.com/GritHat/GoldenGarden/main/docs/media/demo.gif" height="320" alt="GoldenGarden on Android: Leo schedules a call in his own voice for his grandfather Franco; at 8:30 Franco's phone rings, he listens and taps Done, and the therapy petal fills with colour"></a><br><sup><b>GoldenGarden</b> · a call scheduled in your own voice rings at 8:30</sup></td>
  </tr>
</table>
</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-journey-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/h-journey-light.svg">
  <img src="assets/h-journey-dark.svg" width="100%" alt="03 · the road so far">
</picture>

<p align="center">
<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/journey-light.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/journey-mobile-light.svg">
  <source media="(max-width: 600px)" srcset="assets/journey-mobile.svg">
  <img src="assets/journey.svg" width="100%" alt="A neon metro line from Rome to Naples. Rome, 2014–2024: web and e-commerce developer (2014), MMORPG server and game engine (2018), C/C++ core of a backend platform (2021). Naples: back to university, Computer Science at Federico II (2024); formal languages × LLMs and a hackathon win (2026); next stop to be decided.">
</picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/h-stack-light.svg">
  <img src="assets/h-stack-dark.svg" width="100%" alt="04 · toolbox">
</picture>

<p align="center">
<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/stack-light.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/stack-mobile-light.svg">
  <source media="(max-width: 600px)" srcset="assets/stack-mobile.svg">
  <img src="assets/stack.svg" width="100%" alt="Languages: C, C++, Rust, Python, TypeScript, JavaScript, Java, SQL, Lua, PHP, Bash. ML systems: PyTorch, Hugging Face Transformers, llama.cpp and GGUF, constrained decoding. Theory: context-free grammars, automata, CYK and Earley, transpilation. Systems: Linux, FreeBSD, networking and IPC, CMake, Cargo, Make. Craft: pytest, differential testing, sanitizers, fuzzing, GDB, Git, GitHub Actions.">
</picture>
</p>

<p align="center">
<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/footer-light.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/footer-mobile-light.svg">
  <source media="(max-width: 600px)" srcset="assets/footer-mobile.svg">
  <img src="assets/footer.svg" width="100%" alt="grazie for stopping by — a presto! Naples at night under Vesuvius; the city skyline is my GitHub activity, one building per week from December 2025 to December 2026.">
</picture>
</p>

<p align="center">
  <a href="https://grithat.dev/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/btn-site-light.svg"><img src="assets/btn-site.svg" height="56" alt="Visit grithat.dev: my site, with the projects and a Lab with an arcade of ten games"></picture></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ignazio-crocchiolo/"><picture><source media="(prefers-color-scheme: light)" srcset="assets/btn-linkedin-light.svg"><img src="assets/btn-linkedin.svg" height="48" alt="LinkedIn"></picture></a>
  <a href="https://github.com/GritHat?tab=repositories&amp;type=source"><picture><source media="(prefers-color-scheme: light)" srcset="assets/btn-repos-light.svg"><img src="assets/btn-repos.svg" height="48" alt="All repositories"></picture></a>
  <a href="https://youtu.be/h44POh3ymnc"><picture><source media="(prefers-color-scheme: light)" srcset="assets/btn-tour-light.svg"><img src="assets/btn-tour.svg" height="48" alt="pseudoscope tour on YouTube"></picture></a>
  <a href="https://ko-fi.com/grithat"><picture><source media="(prefers-color-scheme: light)" srcset="assets/btn-kofi-light.svg"><img src="assets/btn-kofi.svg" height="48" alt="Support me on Ko-fi"></picture></a>
</p>

<p align="center"><sub>Commits signed with GPG key <a href="https://github.com/GritHat.gpg"><code>A4EA05FFE98B0E78</code></a> · every graphic here is an SVG drawn by code</sub></p>
