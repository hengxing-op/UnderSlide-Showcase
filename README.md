# UnderSlide

**A slide reader for students studying in a second language**

I’m [Hengxing Qi](https://github.com/hengxing-op), the creator and developer of [UnderSlide](https://underslide.com/). I started the project in July 2026. I wanted students to be able to check a diagram or a line of reasoning on the original slide while reading an explanation.

[Explore the demo](https://underslide.com/demo) · [About the project](https://underslide.com/about) · [Sources and licences](https://underslide.com/demo?credits=all)

## Read a survival curve

On [slide 9 of Survival Analysis](https://underslide.com/demo?lecture=survival-analysis&page=9), a cross marks the end of follow-up for one participant. Why does the curve stay flat there? The explanation sits beside the graph so you can check the distinction between a censor mark and an event.

[![UnderSlide showing a Kaplan–Meier curve and the explanation beside it](images/slide-reader.png)](https://underslide.com/demo?lecture=survival-analysis&page=9)

## Trace an idea back to its source

Open the [Lecture Map](https://underslide.com/demo?lecture=survival-analysis&page=9&view=logic). Under **Build a survival curve**, select **p. 9** to return to the graph. I added these page references to every sentence in the map and carried the same navigation through to exam review, flashcards and practice questions.

[![Lecture Map for Survival Analysis showing a clickable source page after each sentence](images/lecture-map.png)](https://underslide.com/demo?lecture=survival-analysis&page=9&view=logic)

## What I built

- **Reader.** I designed and implemented the interface in TypeScript, React and Next.js. Students can annotate the original slide, edit their notes and move between study tools.
- **Lecture library.** I adapted open teaching materials into 10 demo lectures with 200 slides, including biostatistics, genetics and machine learning. The guest demo uses prepared explanations and requires no account.
- **PDF trial.** I built a separate, limited AI trial. PDF.js extracts text in the browser. After the student reviews and confirms it, the service sends that text to Cloudflare Workers AI for page explanations. The PDF stays on the device.

## Project history

I started the reader in July 2026. In December 2026, I published the guest library and added the PDF trial. This repository documents the public website. I maintain the application code privately.

[![UnderSlide home page with links to the course library and PDF trial](images/homepage.png)](https://underslide.com/)

## Teaching material credits

The survival analysis example adapts material from Hugo D. Hoffmann Santos, [*Análise de Sobrevida*](https://doi.org/10.5281/zenodo.1205078), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I adapted the presentation for an English-language lecture and added the explanations and source links. The [lecture credits](https://underslide.com/demo?credits=all) list individual sources and licences.
