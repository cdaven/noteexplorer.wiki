You will probably notice that NoteExplorer is fast. Maybe so fast you won't believe it does what it does? Yeah, I get it. That's exactly the feeling I get when searching through files with [ripgrep](https://github.com/BurntSushi/ripgrep) by Andrew Gallant.

Actually, NoteExplorer has some things in common with ripgrep. They are both written in Rust, and they both use the same libraries.

- Searching through directories for note files is done with [walkdir](https://docs.rs/walkdir/2.3.1/walkdir/). This is a Rust "crate" (library) written by ... Andrew Gallant. I started with the usual [`fs::read_dir()`](https://doc.rust-lang.org/std/fs/fn.read_dir.html), but walkdir is incredibly fast!
- Parsing text is done with [regex](https://docs.rs/regex/1.4.3/regex/). This is another Rust crate written by ... Andrew Gallant.

You can [read more about why ripgrep is so insanely fast here](https://blog.burntsushi.net/ripgrep/).

## Compared to Python

The first version of NoteExplorer was written in Python. Of course, Python is an interpreted language, and Rust is compiled to binaries, so it's unfair to compare the two. But it's still fun.

On my personal note collection with about 500 notes (not much), execution time for the Rust version is more than 10x faster.

The Python version takes about 1 second at best. The Rust version about 50 ms at best.