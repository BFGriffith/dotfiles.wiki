<h1 align="center">Nerd‑Fonts ⌨️ <br><small><code>iconic font aggregator, collector, and patcher</code></small></h1>
<div align="center">

![glyphs-combined-diagram](https://www.nerdfonts.com/assets/img/sankey-glyphs-combined-diagram.png)

</div>

> `Nerd Fonts` is a project that patches developer targeted fonts with a high number of glyphs (icons). Specifically, they add a substantial number of extra glyphs from popular “iconic fonts” such as [Font Awesome ➶](https://fontawesome.com), [Devicons ➶](https://devicon.dev), [Octicons ➶](https://primer.style/octicons/), 𝘦𝘵 𝘢𝘭…
* [`GitHub`](https://github.com/ryanoasis/nerd-fonts)
* [𝘋𝘰𝘤𝘶𝘮𝘦𝘯𝘵𝘢𝘵𝘪𝘰𝘯 𝐖𝐞𝐛𝐬𝐢𝐭𝐞](https://www.nerdfonts.com)
---
### 𝘐𝘯𝘴𝘵𝘢𝘭𝘭𝘪𝘯𝘨 Nerd Fonts
> There're a number of ways to do this listed on the GitHub repo, out of those options I think two are really useful.
1) 𝘔𝘢𝘯𝘶𝘢𝘭 𝘪𝘯𝘴𝘵𝘢𝘭𝘭𝘢𝘵𝘪𝘰𝘯
Go to the patched font directory, choose your font, download and install into `~/.local/share/fonts` on Linux (or the usual Fonts directory on another 𝐎𝐒 such as `/Library/fonts/` on 𝘔𝘢𝘤)
2) 𝘊𝘶𝘳𝘭 𝘥𝘰𝘸𝘯𝘭𝘰𝘢𝘥
Another easy option for writing your own script is to use the `curl` command to download a font using syntax like this:
```
mkdir -p ~/.local/share/fonts
cd ~/.local/share/fonts && curl -fLo "Fira Code Regular Nerd Font Complete.otf" https://github.com/ryanoasis/nerd-fonts/blob/master/patched-fonts/FiraCode/Regular/complete/Fira%20Code%20Regular%20Nerd%20Font%20Complete.otf
```
---
### `ttf` 🆚 `otf`
* `otf` is a newer standard based on `ttf`, when given the option you should generally choose `otf`…
* [here](https://www.makeuseof.com/tag/otf-vs-ttf-fonts-one-better/) is a good article explaining the difference.
---

