# Third-party notices and attribution

This branch of `dsh-vim-nav` is a modified fork of the upstream plugin of the
same name. It is not the original work and it is not endorsed by the projects
credited below.

## dsh-vim-nav (upstream)

- Source: <https://github.com/Endermy/dsh-vim-nav>
- Version forked: `1.5.1`
- License: MIT, Copyright (c) 2026 Endermy
- Files derived from it: `client.js`, `index.js`, `cordis.patch.yml`,
  `locale/en.json`, `locale/zh.json`, `icon.svg`

The MIT license requires the copyright notice and permission text to travel
with every copy or substantial portion of the work. That is why `LICENSE`
carries Endermy's copyright line next to the fork's own, and why this notice
exists. The upstream notice is reproduced verbatim:

```
MIT License

Copyright (c) 2026 Endermy

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Modifications are listed in `CHANGELOG.md` and summarised in the README.

## Vimium

- Source: <https://github.com/philc/vimium>
- Copyright (c) 2010 Phil Crosby, Ilya Sukhar
- License: MIT (`MIT-LICENSE.txt` in the Vimium repository)

**No Vimium source code is included in this package.** Vimium is credited
because it is the interaction model this plugin follows: hold-to-scroll `j`/`k`,
half pages on `d`/`u`, `gg`/`G`, `f` link hints, `/` search, and `J`/`K` tab
switching. Ideas, key bindings, and command names are not copyrightable
expression; the implementations in `client.js` were written against the DSH
DOM and share no code with Vimium.

Vimium's MIT notice is reproduced for transparency, not because any of its code
is redistributed:

```
Copyright (c) 2010 Phil Crosby, Ilya Sukhar.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## License review

1. **Upstream MIT.** MIT permits modification, redistribution, sublicensing, and
   relicensing; it forbids removing the copyright and permission notice from
   copies and substantial portions. Keeping Endermy's notice in `LICENSE`, and
   naming the derived files here, satisfies that condition.
2. **Vimium.** MIT in the current repository. Vimium has changed licenses
   during its history, so an older tag may carry copyleft terms. Neither case
   creates an obligation here, because no Vimium code is copied. **If a future
   contribution copies Vimium source, this package would have to adopt the
   matching license**, and that would end its MIT-only status.
3. **DeepSeek Harness.** The plugin calls the published Client APIs
   (`slots`, `locale`, `layout`, `shortcuts`) and reads documented DOM
   attributes. No DSH source is copied.
4. **Names and marks.** "Vim" and "Vimium" are used descriptively to state what
   the keyboard model follows. Vimium's logo and artwork are not used, the
   plugin icon is a recoloured derivative of the upstream MIT icon, and the
   package does not claim to be an official Vimium or upstream release.

This notice is a factual attribution statement, not legal advice.
