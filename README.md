# UnderSlide

Understand your lectures, **page by page.**

I’m [Hengxing Qi](https://github.com/hengxing-op), the creator and developer of [UnderSlide](https://underslide.com/). I started building the website in July 2026 so students could read an explanation while keeping the original lecture slide in view.

[Explore the demo](https://underslide.com/demo) · [About the Author](https://underslide.com/about) · [Sources and licences](https://underslide.com/demo?credits=all)

## Try the reader

Open [slide 4 of the machine learning lecture](https://underslide.com/demo?lecture=machine-learning&page=4). Compare the microscope image on the left with the white regions on the right. The explanation shows how two touching cells can be counted as one.

[![The slide reader pairs a microscopy image and its segmentation mask with a written explanation](images/slide-reader.png)](https://underslide.com/demo?lecture=machine-learning&page=4)

## Follow an idea through the lecture

The [Lecture Map](https://underslide.com/demo?lecture=machine-learning&page=4&view=logic) connects the steps from identifying cells to making predictions. Each sentence links to its source slide. Under **What does one row represent?**, select **p. 4** to check the image, then **Back to your place** to return to the map.

[![The Lecture Map groups related ideas and links each sentence to a slide](images/lecture-map.png)](https://underslide.com/demo?lecture=machine-learning&page=4&view=logic)

## What I built

- **Reader and study tools.** I designed and built the interface in TypeScript, React and Next.js. Students can annotate slides, edit notes, organise ideas with lecture maps and review notes, and test themselves with flashcards and practice questions.
- **Guest library.** I adapted open teaching materials into 10 demo lectures with 200 slides. Visitors can explore all ten lectures and their study tools without signing in.
- **Personal courses.** I added support for PowerPoint and PDF files. Signed-in students can generate explanations and study tools, then return to their saved slides, notes and progress.

[![UnderSlide homepage with options to explore the demo or use your own slides](images/homepage.png)](https://underslide.com/)

## Using your own slides

Choosing a file within the page limits starts processing automatically. The original file stays on your device. UnderSlide sends images of visible slides to Alibaba Cloud Model Studio in Beijing, China, and uses the same service to create study tools from the explanations. Avoid private or confidential material. [Privacy notice](https://underslide.com/en/privacy)

This repository documents the public website. I maintain the application source code privately.

## Teaching material credits

I adapted the microscopy figures from [*Introduction to Machine Learning*](https://zenodo.org/records/15348199) by Robert Haase and colleagues, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I arranged the figures side by side and added the explanation and source links. The [lecture credits](https://underslide.com/demo?credits=all) list individual sources and licences.
