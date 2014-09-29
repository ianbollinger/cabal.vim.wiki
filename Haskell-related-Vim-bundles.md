General/other
=============

Name                         | License  | Updated  | Type         | Requires          | Successor
---------------------------- | -------- | -------- | ------------ | ----------------- | ---------
[Haskell-Cuteness]           | **no**   | **2009** |              |                   | ?
[haskellmode-vim]            | **no\*** |   2014   | General      | GHC, Wget         | (legally) [ghcmod-vim]
[nerdcommenter]              | WTFPL    |   2014 |              |                   |
[mbbx6spp/vim-haskell-cabal] | **no‡**  | **2011** |              | cabal, [nerdtree] | ?
[Syntastic]                  | WTFPL    |   2014   | Syntax check | [ghc-mod], [hdevtools], [HLint], [cabal-install], scan |
[vim-addon-haskell]          | **no**   | **2012** |              |                   | (legally) [cabal.vim] + [ghcmod-vim]
[vim-haskellConceal]         | BSD3†    |   2014   |              |                   |
[vim-haskellFold]            | BSD3†    |   2014   | Folding .hs  |                   |
[vim2hs]                     | **no\*** |   2014   | General      |                   | (legally) [Hasksyn]

Syntax highlighting
===================
Name                         | License  | Updated  | Type           | Superseded by
---------------------------- | -------- | -------- | -------------- | ----------------------------------
[alex.vim]                   | **no**   | **2010** | Alex           | ?
[happy.vim]                  | **no**   | **2010** | Happy          | ?
[hasksyn]                    | BSD3     |   2014   | Cabal, Haskell |
[haskell-vim]                | BSD2     |   2014   | Haskell        |
[haskell.vim--Dusek]         | **no**   | **2009** | Haskell        | (legally) [haskell-vim] or [Hasksyn]
[Haskell-Highlight-Enhanced] | **no**   | **2010** | Haskell        | (legally) [haskell-vim] or [Hasksyn]
[haskell_syntax.vim]         | **no**   |   2013   | Haskell        | (legally) [haskell-vim] or [Hasksyn]
[vim-syntax-haskell-cabal]   | **no**   | **2012** | Cabal          | (legally) [Hasksyn] or [cabal.vim]
[vim-syntax-shakespeare]     | MIT      | **2014** | Cassius, Hamlet, Julius, Lucius |
[vim2hs]                     | **no**   |   2014   | Cabal, Cabal Config, Haskell, Heist, JMacro, Literate Haskell | (legally) [Hasksyn]

Tool integration
================
Name                  | License  | Updated  | Tool        | Requires     | Superseded by
--------------------- | -------- | -------- | ----------- | ------------ | ----------------------
[cumino]              | MIT      | **2012** | GHCi        | Python, Tmux |
[dan-t/vim-hoogle]    | BSD3     |   2013   | [Hoogle]    |              |
[ghcmod-vim]          | BSD3     |   2014   | [ghc-mod]   | [vimproc]    |
[lushtags]            | MIT      |   2013   | [lushtags]  | [Tagbar]     |
[repl.vim]            | **no**   | **2011** | GHCi        |              | (legally) [cumino] or [SHIM]
[SHIM]                | GPLv3    |   2013   | GHCi        | Ruby         |
[Twinside/vim-hoogle] | BDD3†    |   2013   | [Hoogle]    |              |
[vim-hdevtools]       | **no\*** | **2012** | [hdevtools] |              | (legally) [ghcmod-vim]
[vim-hsimport]        | BSD3     |   2014   | [hsimport]  |              |

Haskell autoindentation
=======================
Name                    | License  | Updated  | Superseded by
----------------------- | -------- | -------- | ---------------------------------------------
[haskell-vim]           | BSD2     |   2014   |
[haskell.vim--lilydjwg] | **no**   |   2013   | (legally) [haskell-vim] or [Hasksyn] or [vim-filetype-haskell]
[hasksyn]               | BSD3     |   2014   |
[indenthaskell.vim]     | **no**   | **2007** | (legally) [haskell-vim] or [Hasksyn] or [vim-filetype-haskell]
[vim-filetype-haskell]  | MIT      | **2011** |
[vim2hs]                | **no\*** |   2014   | (legally) [haskell-vim] or [Hasksyn] or [vim-filetype-haskell]

Haskell autocompletion
======================
Name       | License | Updated | Requires
---------- | ------- | ------- | --------------------------------------------------------
[neco-ghc] | BSD3    | 2014    | [ghc-mod], neocomplete or neocomplcache or YouCompleteMe

Haskell code snippets
=====================
Name                  | License | Updated  | Requires
--------------------- | ------- | -------- | -----------------------------------
[neosnippet-snippets] | **no**  |   2014   | neosnippet
[vim-snippets]        | MIT     |   2014   | Ultisnips or snipmate or neosnippet
[xptemplate]          | **no**  |   2014   |

Obsolete
========
Name        | Bundle | License | Updated  | Requires        | Superseded by
----------- | ------ | ------- | -------- | --------------- | -------------
[ghci-vim]  | yes    | **no**  | **2011** | GHCi, [vimproc] | [ghcmod-vim]
[hlint.vim] | yes    | **no**  | **2011** | [HLint]         | [Syntastic]
[htip]      | yes    | **no**  | **2010** | GHCi            | [ghcmod-vim]

Non-bundles
===========
Name              | License | Updated | Requires
----------------- | ------- | ------- | -------------------------
[haskell-vim-now] | MIT     | 2014    | vundle, tslime, [vimproc], supertab, [Syntastic], vim-fugitive, vim-extradite, nerdtree, vim-airline, ctrlp, [Tagbar], Align, Gundo, vim-commentary, tabular, [hasksyn], [vim-haskellConceal], [ghcmod-vim], [neco-ghc], [Twinside/vim-hoogle]

Haskell utilities used by bundles
=================================

Name              | License    | Updated  | Requires
----------------- | ---------- | -------- | ------------
[codex]           | Apache-2.0 |   2014   |
[ghc-mod]         | BSD3       |   2014   | GHC
[hasktags]        | BSD3       |   2014   |
[Hoogle]          | BSD3       |   2014   |
[HLint]           | BSD3       |   2014   |
[hdevtools]       | MIT        | **2012** | GHC
[hsimport]        | BSD3       |   2014   | ?
[lushtags]        | MIT        |   2011   |
[pointfree]       | MIT\*\*    |   2014   |
[pointful]        | BSD3       | **2009** |
[stylish-haskell] | BSD3       |   2012   |

Footnotes
=========
*: Asked author to clarify what terms their bundle is licensed under. Awaiting a response.

†: The bundle author claims that the bundles are licensed under BSD3 but refuses to add the license to the source repository. Perhaps he'd accept a pull request?

‡: The author licenses her contributions under the 3-clause BSD license, but it is a fork of unlicensed code.

**: Package description should be updated to reflect this.

[alex.vim]: https://github.com/vim-scripts/alex.vim
[cabal.vim]: https://github.com/ianbollinger/cabal.vim
[codex]: http://hackage.haskell.org/package/codex
[cumino]: https://github.com/adinapoli/cumino
[dan-t/vim-hoogle]: https://github.com/dan-t/vim-hoogle
[ghc-mod]: http://hackage.haskell.org/package/ghc-mod
[ghci-vim]: https://github.com/eagletmt/ghci-vim
[ghcmod-vim]: https://github.com/eagletmt/ghcmod-vim
[happy.vim]: https://github.com/vim-scripts/happy.vim
[Haskell-Cuteness]: https://github.com/vim-scripts/Haskell-Cuteness
[Haskell-Highlight-Enhanced]: https://github.com/vim-scripts/Haskell-Highlight-Enhanced
[haskell-vim]: https://github.com/raichoo/haskell-vim
[haskell-vim-now]: https://github.com/begriffs/haskell-vim-now/
[haskell.vim--Dusek]: https://github.com/vim-scripts/haskell.vim--Dusek
[haskell.vim--lilydjwg]: https://github.com/vim-scripts/haskell.vim--lilydjwg
[haskell_syntax.vim]: https://github.com/urso/haskell_syntax.vim
[haskellmode-vim]: https://github.com/lukerandall/haskellmode-vim
[hasksyn]: https://github.com/travitch/hasksyn
[hasktags]: http://hackage.haskell.org/package/hasktags
[hdevtools]: http://hackage.haskell.org/package/hdevtools
[hlint]: http://hackage.haskell.org/package/hlint
[hlint.vim]: https://github.com/dag/hlint
[hoogle]: http://hackage.haskell.org/package/hoogle
[hsimport]: http://hackage.haskell.org/package/hsimport
[htip]: https://github.com/vim-scripts/htip
[indenthaskell.vim]: https://github.com/chongli/indenthaskell.vim
[lushtags]: https://github.com/bitc/lushtags
[mbbx6spp/vim-haskell-cabal]: https://github.com/mbbx6spp/vim-haskell-cabal
[neco-ghc]: https://github.com/eagletmt/neco-ghc
[neosnippet-snippets]: https://github.com/Shougo/neosnippet-snippets
[nerdcommenter]: https://github.com/scrooloose/nerdcommenter
[nerdtree]: https://github.com/scrooloose/nerdtree
[pointfree]: http://hackage.haskell.org/package/pointfree
[pointful]: http://hackage.haskell.org/package/pointful
[repl.vim]: https://github.com/ujihisa/repl.vim
[SHIM]: https://github.com/vim-scripts/Superior-Haskell-Interaction-Mode-SHIM
[stylish-haskell]: http://hackage.haskell.org/package/stylish-haskell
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
[vim-syntax-shakespeare]: https://github.com/pbrisbin/vim-syntax-shakespeare
[vim2hs]: https://github.com/dag/vim2hs
[vimproc]: https://github.com/Shougo/vimproc.vim
