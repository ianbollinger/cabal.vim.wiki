Repository                          | License     | Updated    | Travis example | Depends on    | Verdict
----------------------------------- | ----------- | ---------- | -------------- | ------------- | -------
[Shougo/vesting]                    | MIT         | 2014-06-02 | **No**         |               | Little to no documentation. Pure Vimscript.
[biskark/vim-ultimate-test-utility] | MIT         | 2013-09-18 | **No**         |               |
[dsummersl/vimunit]                 | **None**    | 2013-08-29 | **No**         | **Bash**      | **Won't use**. No license means no legal right to use or modify. Requires MSYS on Windows.
[google/vroom]                      | Apache 2.0  | 2014-03-26 | **No**         | **Python**    | *Probably won't use*. Requires contributers sign CLA, which means no contributors.
[h1mesuke/vim-unittest]             | MIT         | 2012-04-01 | **No**         | **Bash**      | Requires MSYS on Windows due to requiring Bash. No updates in two years.
[inkarkat/runVimTests]              | Vim License | 2014-01-29 | **No**         | Bash/Batch    | **Won't use**. Interface is absurdly verbose and quite unpleasant to use. 2-4 files for *each* test.
[junegunn/vader.vim]                | MIT         | 2014-05-14 | Yes            |               | Obnoxiously verbose and obtuse syntax. Roll your own Travis CI script.
[kana/vim-vspec]                    | MIT         | 2014-04-12 | Yes            | **Ruby/Bash** | Breaks vimlint since as it uses `.vim` extensions while not truly being Vimscript. Its usage of Ruby is quite obnoxious; I don't want to install packages globally! Additionally, it doesn't work out of the box and yields a totally useless error message.
[tomtom/spec_vim]                   | **GPLv?**   | 2013-01-20 | **No**         |               | **Won't use**. Too lazy to figure out the implications of GPL-licensed dependency. Ambiguous what version of GPL it uses: links to GPLv3+ but states GPL which may mean *any* version of GPL.

[Shougo/vesting]: https://github.com/Shougo/vesting
[biskark/vim-ultimate-test-utility]: https://github.com/biskark/vim-ultimate-test-utility
[dsummersl/vimunit]: https://github.com/dsummersl/vimunit
[google/vroom]: https://github.com/google/vroom
[h1mesuke/vim-unittest]: https://github.com/h1mesuke/vim-unittest
[inkarkat/runVimTests]: https://github.com/inkarkat/runVimTests
[junegunn/vader.vim]: https://github.com/junegunn/vader.vim
[kana/vim-vspec]: https://github.com/kana/vim-vspec
[tomtom/spec_vim]: https://github.com/tomtom/spec_vim
