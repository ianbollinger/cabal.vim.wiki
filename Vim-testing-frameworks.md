Comparisons
===========

Repository                          | License  | Updated | Travis example | Test runner   | C,F | Use?
----------------------------------- | -------- | ------- | -------------- | ------------- | ---- | -----
[Shougo/vesting]                    | MIT      | 2014-06 | **No**         | ?             | 1,1  | *Doubtful*
[biskark/vim-ultimate-test-utility] | MIT      | 2013-09 | **No**         | ?             | 1,0  | *Doubtful*
[dsummersl/vimunit]                 | **None** | 2013-08 | **No**         | *Bash*        | 2,2  | **No**
[google/vroom]                      | Apache 2 | 2014-03 | **No**         | **Python**    | 5,10 | *Doubtful*
[h1mesuke/vim-unittest]             | MIT      | 2012-04 | **No**         | *Bash*        | 1,0  | *Doubtful*
[inkarkat/runVimTests]              | Vim      | 2014-01 | **No**         | Bash/Batch    | 2,3  | **No**
[junegunn/vader.vim]                | MIT      | 2014-05 | Yes            | ?             | 1,3  | *Possibly*
[kana/vim-vspec]                    | MIT      | 2014-04 | Yes            | **Ruby**/*Bash* | 2,5  | *Possibly*
[tomtom/spec_vim]                   | **GPL**  | 2013-01 | **No**         | ?             | 1,0  | **No**

C: Contributors, F: Forks

Frameworks
==========

vesting
--------
Little to no documentation. Pure Vimscript, which is bad.

vimunit
-------
No license means no legal right to use or modify. Requires MSYS on Windows.

vroom
-----
Requires contributors sign CLA, yet it has the most contributors (presumably all work for Google.) Requires a heinous amount of boilerplate per test. Each test must be in its own file. Each assertion requires at least two lines of code. The literate style is quite readable.

vim-unittest
------------
Requires MSYS on Windows due to requiring Bash. No updates in two years.

runVimTests
-----------
Interface is absurdly verbose and quite unpleasant to use. 2-4 files for *each* test.

vader
-----
Obnoxiously verbose and obtuse syntax. Roll your own Travis CI script. This seems like the most promising option, were it not for the bizarre syntax.

vim-vimspec
-----------
Breaks vimlint since as it uses `.vim` extensions while not truly being Vimscript. Its usage of Ruby is quite obnoxious; I don't want to install packages globally! Additionally, it doesn't work out of the box and yields a totally useless error message. Dumb subdirectory for tests (`t/`).

spec_vim
--------
Too lazy to figure out the implications of GPL-licensed dependency. Ambiguous what version of GPL it uses: links to GPLv3+ but states GPL which may mean *any* version of GPL.

[Shougo/vesting]: https://github.com/Shougo/vesting
[biskark/vim-ultimate-test-utility]: https://github.com/biskark/vim-ultimate-test-utility
[dsummersl/vimunit]: https://github.com/dsummersl/vimunit
[google/vroom]: https://github.com/google/vroom
[h1mesuke/vim-unittest]: https://github.com/h1mesuke/vim-unittest
[inkarkat/runVimTests]: https://github.com/inkarkat/runVimTests
[junegunn/vader.vim]: https://github.com/junegunn/vader.vim
[kana/vim-vspec]: https://github.com/kana/vim-vspec
[tomtom/spec_vim]: https://github.com/tomtom/spec_vim
