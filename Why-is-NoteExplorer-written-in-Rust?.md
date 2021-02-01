The first version of NoteExplorer was written in Python. It's the language I learned and loved in 2004, but now... Not so much.

Migrating lots of code from Javascript to TypeScript at work showed me that, yes, static typing is very useful. I was a naive proponent of "scripting languages" 20 years ago, but C# and TypeScript have changed my mind. Types help the IDE improve my productivity, and improves the documentation of arguments and return values.

Anyway, when I grew too frustrated with Python, I looked for a new language. I found [this article by Nicolas Hahn, comparing Python, Go and Rust](https://www.nicolas-hahn.com/python/go/rust/programming/2019/07/01/program-in-python-go-rust/). I thought I'd like Go at first, but the article says that Go "is not as fun a language as Python is".

This was just what I needed to hear. So, which languages *are* fun? According to the [2020 StackOverflow survey](https://insights.stackoverflow.com/survey/2020#technology-most-loved-dreaded-and-wanted-languages-loved), the most loved technology is ... Rust!

A few Google searches later, I was convinced. ["Thought you loved Python? Wait until you meet Rust"](https://towardsdatascience.com/thought-you-loved-python-wait-until-you-meet-rust-64a06d976ce).

## Learning Rust

Boy, learning Rust was harder than I thought. I mean, I've learned about a dozen languages in my life, but most of them have been "managed", with a garbage collector. This was more like C++, which I have never fully understood (despite writing an iTunes clone with it).

I spent the nights reading [the Rust Book](https://doc.rust-lang.org/book/) and starting on my project. I would read a chapter and not understand it, write some code and not getting it to compile.

["Why isn't this working? I'm getting crazy! I'm going to kill myself! Oh. I love coding!"](https://www.reddit.com/r/ProgrammerHumor/comments/kuh11f/the_four_horsemen_of_software_development/)

Lifetimes, particularly for closures, was hard to grasp, and I'm still not sure how it works. The life-saver in my case was [reference counting](https://doc.rust-lang.org/stable/book/ch15-04-rc.html), since my references had no one owner. That took a few days and a lot of googling to figure out.

Long story short, Rust is clearly a great choice for such command-line tools. And it can be compiled for Windows, Mac OS and Linux.

The Python version has ~400 lines of code and the Rust version ~850 (actually, 1200 lines after writing a more advanced Markdown parser). Sure, the Rust version does more and is better, but developing in Python is faster.

However, developing in Rust is much more fun, so I don't mind the extra lines of code. Rust empowers me to write great code, and stops me from [shooting myself in the foot](http://www.toodarkpark.org/computers/humor/shoot-self-in-foot.html). Python doesn't trust my abilities as a programmer, and feels more like a language for beginners.

## Performance

You will probably notice that NoteExplorer is fast. Maybe so fast you won't believe it does what it does? Yeah, I get it. That's exactly the feeling I get when searching through files with [ripgrep](https://github.com/BurntSushi/ripgrep) by Andrew Gallant.

Actually, ripgrep is also written in Rust, and they both use the same libraries. In other words, it's not really because of my skills that NoteExplorer is fast, it's because of my choices.

- Searching through directories for note files is done with [walkdir](https://docs.rs/walkdir/2.3.1/walkdir/). This is a Rust "crate" (library) written by ... Andrew Gallant! I started with the usual [`fs::read_dir()`](https://doc.rust-lang.org/std/fs/fn.read_dir.html), but walkdir is must faster!
- Parsing text is done with [regex](https://docs.rs/regex/1.4.3/regex/). This is another Rust crate written by ... Andrew Gallant! Since ripgrep uses it, it's probably very fast.

You can [read more about why ripgrep is so insanely fast here](https://blog.burntsushi.net/ripgrep/).

## Comparing performance of Python with Rust

Of course, Python is an interpreted language, and Rust is compiled to binaries, so it's unfair to compare the two. But it's still fun.

On my personal note collection with about 500 notes (not much), execution time for the Rust version is more than 10x faster.

The Python version takes about 1 second at best. The Rust version about 60 ms at best. Python can't even `print("Hello, world")` in less than 100 ms!

Go Rust! You're the best!