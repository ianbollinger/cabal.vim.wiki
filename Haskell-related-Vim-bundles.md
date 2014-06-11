Name                         | License | Updated  | Type                 | Requires                  | Superseded by
---------------------------- | ------- | -------- | -------------------- | ------------------------- | -------------
[alex.vim]                   | **no**  | **2010** | Syntax (Alex)        |                           | ?
[cumino]                     | MIT     | **2012** | Tool (GHCi)          | Python, Tmux              | ?
[dan-t/vim-hoogle]           | BSD3    |   2013   | Tool (Hoogle)        |                           |
[ghcmod-vim]                 | BSD3    |   2014   | Tool (ghc-mod)       | GHC, [vimproc]            |
[happy.vim]                  | **no**  | **2010** | Syntax (Happy)       |                           | ?
[Haskell-Cuteness]           | **no**  | **2009** |                      |                           | ?
[haskell.vim--Dusek]         | **no**  | **2009** | Syntax (Haskell)     |                           | (legally) [Hasksyn]
[haskell.vim--lilydjwg]      | **no**  |   2013   | Indent (Haskell)     |                           | (legally) [Hasksyn]
[haskell_syntax.vim]         | **no**  |   2013   | Syntax (Haskell)     |                           | (legally) [Hasksyn]
[haskellmode-vim]            | **no**  |   2014   |                      | GHC, Wget                 | (legally) [Hasksyn]
[hasksyn]                    | BSD3    |   2013   |                      |                           |
[Haskell-Highlight-Enhanced] | **no**  | **2010** | Syntax (Haskell)     |                           | (legally) [Hasksyn]
[indenthaskell.vim]          | **no**  | **2007** | Indent (Haskell)     |                           | ?
[lushtags]                   | MIT     |   2013   | Tool (lushtags)      | [Tagbar]                  |
[neco-ghc]                   | BSD3    |   2014   | Completion (Haskell) |                           |
[neosnippet-snippets]        | **no**  |   2014   | Snippets (Haskell)   | neosnippet                |
[nerdcommenter]              | WTFPL   |   2013   |                      |                           |
[mbbx6spp/vim-haskell-cabal] | **no?** | **2011** |                      | cabal, NERDTree           | ?
[repl.vim]                   | **no**  | **2011** | Tool (GHCi)          | GHC                       | ?
[SHIM]                       | GPLv3   |   2013   |                      | GHC, Ruby                 |
[Syntastic]                  | WTFPL   |   2014   |                      | GHC, ghc-mod, [hdevtools], HLint, Cabal, scan |
[Twinside/vim-hoogle]        | BDD3?   |   2013   | Tool (Hoogle)        |                           |
[vim-addon-haskell]          | **no**  | **2012** |                      |                           | (legally) [cabal.vim] + [ghcmod-vim]
[vim-filetype-haskell]       | MIT     | **2011** | Indent (Haskell)     |                           |
[vim-haskellConceal]         | BSD3?   |   2014   |                      |                           |
[vim-haskellFold]            | BSD3?   |   2014   | Folding (Haskell)    |                           |
[vim-hdevtools]              | **no**  | **2012** | Tool ([hdevtools])   | GHC                       | (legally) [ghcmod-vim]
[vim-hsimport]               | BSD3    |   2014   | Tool (hsimport)      | **[hdevtools]**           |
[vim-snippets]               | MIT     |   2014   | Snippets (Haskell)   | Ultisnips or snipmate or neosnippet |
[vim-syntax-haskell-cabal]   | **no**  | **2012** | Syntax (Haskell)     |                           | (legally) [Hasksyn], [cabal.vim]
[vim2hs]                     | **no**  |   2014   |                      |                           | (legally) [Hasksyn]

Obsolete
========
Name        | Bundle | License | Updated  | Requires       | Superseded by
----------- | ------ | ------- | -------- | -------------- | -------------
[ghci-vim]  | yes    | **no**  | **2011** | GHC, [vimproc] | [ghcmod-vim]
[hlint.vim] | yes    | **no**  | **2011** | HLint          | [Syntastic]
[htip]      | yes    | **no**  | **2010** | GHC            | [ghcmod-vim]

Non-bundles
===========
Name              | License | Updated | Requires
----------------- | ------- | ------- | -------------------------
[haskell-vim-now] | MIT     | 2014    | vundle, tslime, [vimproc], supertab, [Syntastic], vim-fugitive, vim-extradite, nerdtree, vim-airline, ctrlp, [Tagbar], Align, Gundo, vim-commentary, tabular, [hasksyn], [vim-haskellConceal], [ghcmod-vim], [neco-ghc], [Twinside/vim-hoogle]

[alex.vim]: https://github.com/vim-scripts/alex.vim
[cabal.vim]: https://github.com/ianbollinger/cabal.vim
[cumino]: https://github.com/adinapoli/cumino
[dan-t/vim-hoogle]: https://github.com/dan-t/vim-hoogle
[ghci-vim]: https://github.com/eagletmt/ghci-vim
[ghcmod-vim]: https://github.com/eagletmt/ghcmod-vim
[happy.vim]: https://github.com/vim-scripts/happy.vim
[Haskell-Cuteness]: https://github.com/vim-scripts/Haskell-Cuteness
[Haskell-Highlight-Enhanced]: https://github.com/vim-scripts/Haskell-Highlight-Enhanced
[haskell-vim-now]: https://github.com/begriffs/haskell-vim-now/
[haskell.vim--Dusek]: https://github.com/vim-scripts/haskell.vim--Dusek
[haskell.vim--lilydjwg]: https://github.com/vim-scripts/haskell.vim--lilydjwg
[haskell_syntax.vim]: https://github.com/urso/haskell_syntax.vim
[haskellmode-vim]: https://github.com/lukerandall/haskellmode-vim
[hasksyn]: https://github.com/travitch/hasksyn
[hdevtools]: http://hackage.haskell.org/package/hdevtools
[hlint.vim]: https://github.com/dag/hlint
[htip]: https://github.com/vim-scripts/htip
[indenthaskell.vim]: https://github.com/chongli/indenthaskell.vim
[lushtags]: https://github.com/bitc/lushtags
[mbbx6spp/vim-haskell-cabal]: https://github.com/mbbx6spp/vim-haskell-cabal
[neco-ghc]: https://github.com/eagletmt/neco-ghc
[neosnippet-snippets]: https://github.com/Shougo/neosnippet-snippets
[nerdcommenter]: https://github.com/scrooloose/nerdcommenter
[repl.vim]: https://github.com/ujihisa/repl.vim
[SHIM]: https://github.com/vim-scripts/Superior-Haskell-Interaction-Mode-SHIM
[Syntastic]: https://github.com/scrooloose/syntastic
[Tagbar]: http://majutsushi.github.com/tagbar/
[Twinside/vim-hoogle]: https://github.com/Twinside/vim-hoogle
[vim-addon-haskell]:https://github.com/MarcWeber/vim-addon-haskell
[vim-filetype-haskell]: https://github.com/kana/vim-filetype-haskell
[vim-haskellConceal]: https://github.com/Twinside/vim-haskellConceal
[vim-haskellFold]: https://github.com/Twinside/vim-haskellFold
[vim-hdevtools]: https://github.com/bitc/vim-hdevtools
[vim-hsimport]: https://github.com/dan-t/vim-hsimport
[vim-snippets]: https://github.com/honza/vim-snippets
[vim-syntax-haskell-cabal]: https://github.com/Twinside/vim-syntax-haskell-cabal
[vim2hs]: https://github.com/dag/vim2hs
[vimproc]: https://github.com/Shougo/vimproc.vim