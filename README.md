# yuki-studio → Yuki's Mind Lab (run page)

`docs/index.html` (GitHub Pages) is the web interface of **Yuki's Mind Lab** (formerly Yuki Lab): paste a psychology, philosophy or science script, preview the scenes, make the video.
It drives the GitHub Actions workflows of the `yuki-video` repo, which holds the engine (see that README).
The repository keeps its original name so the Pages address and the saved token keep working.

## Formats

The page has a **Format** card: **Long video** (16:9, any length) or **Short** (vertical 9:16 for YouTube Shorts, always the Collage look, aim for 30-60 seconds).
It passes `format` to the `Make video` and `Preview scenes` workflows of `yuki-video`; Shorts are uploaded with `#Shorts` in the title and description.
