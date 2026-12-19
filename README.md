# UnderSlide

Understand your lectures, **page by page.**

I’m [Hengxing Qi](https://github.com/hengxing-op), the creator and developer of [UnderSlide](https://underslide.com/). I started the project in July 2026. I wanted students to be able to check a diagram or a line of reasoning on the original slide while reading an explanation.

[Explore the demo](https://underslide.com/demo) · [About the project](https://underslide.com/about) · [Sources and licences](https://underslide.com/demo?credits=all)

## How many cells can you see?

Compare the microscope image on [slide 4 of the machine learning lecture](https://underslide.com/demo?lecture=machine-learning&page=4) with the white regions on the right. If two cells touch, the software may count them as one. The explanation stays beside the slide so you can check the boundaries yourself.

[![UnderSlide showing a microscopy image, a segmentation mask and the explanation beside the slide](images/slide-reader.png)](https://underslide.com/demo?lecture=machine-learning&page=4)

## Trace an idea back to its source

Open the [Lecture Map](https://underslide.com/demo?lecture=machine-learning&page=4&view=logic). Under **From image to labelled object**, select **p. 4** to return to the microscope image. I added these page references to every sentence in the map and carried the same navigation through to exam review, flashcards and practice questions.

[![Machine learning lecture map with a source link after each sentence](images/lecture-map.png)](https://underslide.com/demo?lecture=machine-learning&page=4&view=logic)

## What I built

- **Reader.** I designed and implemented the interface in TypeScript, React and Next.js. Students can annotate the original slide, edit their notes and move between study tools.
- **Lecture library.** I adapted open teaching materials into 10 demo lectures with 200 slides, including biostatistics, genetics and machine learning. The guest demo uses prepared explanations and requires no account.
- **PDF trial.** I built a preview so students can check the text extracted from each page before requesting explanations. The PDF stays on their device. Only the text they confirm goes to Cloudflare. [Privacy notice](https://underslide.com/en/privacy)

## Project history

I started the reader in July 2026. In December 2026, I published the guest library and added the PDF trial. This repository documents the public website. I maintain the application code privately.

[![UnderSlide home page with links to the course library and PDF trial](images/homepage.png)](https://underslide.com/)

## Teaching material credits

I adapted the microscopy figures from [*Introduction to Machine Learning*](https://zenodo.org/records/15348199) by Robert Haase and colleagues, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I arranged the figures side by side and added the explanation and source links. The [lecture credits](https://underslide.com/demo?credits=all) list individual sources and licences.
