Hi, I'm Modestas 👋

I work on programming languages, and on making sure their grammars, parsers and specifications make sense.

I recently found [three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/). The post reached [580+ points on Hacker News](https://news.ycombinator.com/item?id=50958822) and was [featured in a Fireship video](https://www.youtube.com/watch?v=04MpTEsSTHE&t=227s) with over 2M views. I've also found bugs in the parsers of other languages, including [Dart](https://github.com/dart-lang/sdk/issues/64835) and [drift's SQLite dialect](https://github.com/simolus3/drift/issues/3911).

### Work with me

I'm available for consulting on languages, DSLs and file formats. For example, I can derive a formal grammar for your language, help you keep your parser and specification consistent with it, and advise you on how to design new features.

[I'd love to hear what you're working on](mailto:valauskasmodestas@gmail.com), and I'll tell you whether I can help. If you just want to talk about grammars, or your project can't pay for consulting, feel free to [reach out](mailto:valauskasmodestas@gmail.com) anyway!

### My approach

I've been working with formal models of context-free grammars for 4+ years, as part of my research on formalizing Dart's syntax. I've built my own tooling around that research. It can prove that a syntax is unambiguous, generate parsers, and find bugs in existing parsers and compilers.

I also use what I've learned from working on other languages to evaluate whether a specification makes sense, and where it could cause problems as the language evolves.

### Other current work

I've landed [100+ changes in the Dart SDK](https://github.com/dart-lang/sdk/commits?author=modulovalue), most of them to [bring better SIMD to Dart](https://github.com/dart-lang/sdk/issues/64170). My post [ASCII Validation from 2.5 to 114 GB/s with SIMD](https://modulovalue.com/blog/vectorizing-ascii-decoding/) is a step-by-step introduction to SIMD, with ideas that carry over to other languages.

### Past projects

Before I started shifting my focus to languages, I enjoyed building cool demos with Flutter. Here are some of my favorites:

- [Simulating 3D in Flutter (2020)](https://x.com/modulovalue/status/1253397391463546887)
- [An interactive class diagram of Flutter (2020)](https://x.com/modulovalue/status/1289275271107899392)
- [A Flutter IDE made with Flutter (2020)](https://x.com/modulovalue/status/1231041808437841921)
- [A cool minimap (2024)](https://x.com/modulovalue/status/1809520407285752019)
- [A hyperbolic tree, based on research from Xerox PARC in the 90s (2023)](https://x.com/modulovalue/status/1642582438143569923)

Feel free to scroll back through [my X account](https://x.com/modulovalue) for more cool demos!

If you're curious how I got here, I wanted to build a better IDE, but I kept getting stuck on syntax. Existing methods make it very hard to build the incremental parsers and analyzers that IDEs need, and that's how I landed in the world of formal languages.
