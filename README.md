# LRCS Press Style

This repository contains the official LaTeX style and a working example for LRCS Press, the publishing arm of the Lastoria Royal College of Science.

## Build the example

Open the repository in its [development container](.devcontainer/devcontainer.json) to use the configured TeX environment. In VS Code, open [`main.tex`](main.tex) and run **LaTeX Workshop: Build LaTeX project**. The container selects the LuaLaTeX recipe.

You can also build from the repository root in a terminal with `latexmk`, LuaLaTeX, and the required TeX packages installed.

```sh
latexmk -lualatex main.tex
```

Open `main.pdf` to check the example before adapting it.

## Start a manuscript

1. Copy the example and its supporting files into your manuscript directory, preserving their relative paths. Use the preamble in [`main.tex`](main.tex) as the reference for the document class and package setup.
2. Keep [`lrcsstyle.sty`](lrcsstyle.sty) beside the main document so `\usepackage{lrcsstyle}` loads the local style.
3. Replace the sample title, author details, and body with your own. To change the cover, replace [`cover_pic.png`](cover_pic.png) or update the path in `\includegraphics` to match your artwork.
4. Rebuild and inspect the title page, contents, and representative pages of your manuscript.

## Maintain the template

Keep shared formatting in the style package and demonstrate its use in the example. When the package interface or required assets change, update the example alongside them. Build from a clean checkout to confirm that the tracked files are sufficient, then inspect the affected pages in the PDF.
