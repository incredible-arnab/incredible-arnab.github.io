# incredible-arnab.github.io

Personal website of **Arnab Das**: co-founder of Gretchen AI and researcher at DFKI Berlin, working on deepfake detection, media forensics and trustworthy AI.

The whole site is one static page (`index.html` + `favicon.svg`) served by GitHub Pages. There is no build step.

## Adding a paper

Open `index.html`, find `var PUBS = [` near the bottom, and add a line at the top of the list:

```js
{y:2027,t:"df first",ti:"Paper title",au:"A. Das, Co-Author, …",ve:"Interspeech 2027",u:"https://arxiv.org/abs/…",c:0},
```

- `t` tags: `df` deepfake detection · `pv` privacy & voice · `xv` XAI & vision · `first` first author
- `u` link (optional) · `c` citations (optional) · `hl` highlight badge (optional)
