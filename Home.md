# Further advances

2025-10-20: all major advances starting with scripting language [wren](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/wren#wren) and all major modifications of existing source code will be noted here

---

<br/>

- 2026-12-18: [Pony](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Pony#pony)

- 2026-12-14: [Koka](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/02%20-%20functional%20languages/Koka#koka)

- 2026-12-13: [Goose](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Goose#goose)

- 2026-12-03: [PureScript](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/05%20-%20web%20programming/05f%20-%20PureScript#purescript)

- 2026-11-10: finished big page [Sources of a random seed](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/45%20-%20Sources%20of%20a%20random%20seed#sources-of-a-random-seed) for all language of my "official" language list so far. Doing this page led to improvements of the seeding mechanism in a couple of microbenchmark programs.

- 2026-07-29: [Haskell](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/02%20-%20functional%20languages/Haskell#haskell)

- 2026-07-24: [Awk](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Awk#awk)

- 2026-07-23: [Free Pascal](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Free%20Pascal#free-pascal)

- 2026-07-16: [Oberon](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Oberon#oberon)

- 2026-07-13: [Modula-3](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Modula-3#modula-3)

- 2026-07-12: [Modula-2](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/57e51c614d2ae0f8a9ba35acb7500114bb24dd36/03%20-%20source%20code/01%20-%20imperative%20languages/Modula-2#modula-2)

- 2026-07-08: [Forth](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/06%20-%20stack-oriented%20languages/Forth#forth)

- 2026-07-05: [Factor](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/06%20-%20stack-oriented%20languages/Factor#factor)

- 2026-07-01: [Hy](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/02%20-%20functional%20languages/Hy#hy)

- 2026-06-29: [Dylan](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Dylan#dylan)

- 2026-06-23: [Answer Set Programming (ASP)](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/04%20-%20logic%20programming/Answer%20Set%20Programming%20(ASP)#answer-set-programming-asp)

- 2026-06-24: "speed part" of microbenchmark program in [SPARK](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Ada#spark-for-deductive-formal-program-verification)

- 2026-06-24: fixed a bad bug in the [SWI Prolog](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/blob/main/03%20-%20source%20code/04%20-%20logic%20programming/Prolog/random_bitstring_and_flexible_password_generator.P) program: at the 2nd char there's also now a check to not exceed the totally allowed length of the generated password; while that wasn't so bad, the old program version sometimes stopped prematurely with a _false._ result. I added some lectures from here to my Prolog page: https://cs.union.edu/~striegnk/learn-prolog-now/html/node29.html

- 2026-06-23: [Curry](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/04%20-%20logic%20programming/Curry#curry)

- 2026-06-21: [Tcl](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Tcl#tcl)

---

- [x] 2026-05-22...2026-06-19: another round of refactoring

(A) POSIX [:graph:] + POSIX [:alphanumerical:] at variable _pattern_ (for a regular expression) if possible <==> variable _char_set_ (for a set/hash of characters/strings): 

development target: move more program versions, if feasible and reasonable, (back) from _char_set_ to _pattern_. It succeeded nicely with GNU Smalltalk, and thus should be possible with many more languages: this refactering will definitely decrease the SLOC's of a number of program versions (like already done at AssemblyScript)!!
  - first question here should always be: is pattern matching simple enough in language xy? Can I stay within this language or would pattern matching with regular expression need external resources? (don't implement such a solution; stay "native")
  - use Google AI to see, if a set of chars can be refactored into a regular expression (named _pattern_); have a look at the elegant Go solution
  - if using regular expressions are not possible or feasible:
    - for a set/hash of characters/strings, take the (old) Groovy or (old) Java or old Scala implementation as a role model which uses characters instead of codepoints throughout, here in Scala: 
      - _var char_set = (('a' to 'z') ++ ('A' to 'Z') ++ ('0' to '9')).toSet_
      - _ char_set = (('!' to '~')).toSet_
  - so, if possible, check if characters can be used instead of codepoints, which are then transpiled into chars/single char strings

(B) check for other potential improvements, mostly for saving source lines of code, at the first user dialog:
  - can the elegant Java implementation of: _if (answer_str.matches("\\d+")) {..}_ be a role model to strictly check string _answer_str_ to only allow strict integer values? => try to save one if-then-else construct to reduce this section to two if-then-else constructs:
    - if#1: is _answer_str_ strictly an int value? (check for only allowing decimal digits)
    - if#2: if yes, is its value >= 8?

(C) if done, update language in this list: [Pattern matching: (POSIX compliant) regular expressions or a set or hash of characters or single character strings, respectively?](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/55%20-%20pattern%20matching%3A%20regular%20expression%20or%20set%20of%20characters%3F#pattern-matching-posix-compliant-regular-expressions-or-a-set-or-hash-of-characters-or-single-character-strings-respectively)

---

- 2026-06-18: [Pike](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Pike#pike)

- 2026-05-21: [Smalltalk](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01a%20-%20object-oriented%20languages/Smalltalk#gnu-smalltalk)

- 2026-05-19: [Java](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Java#java)

- 2026-05-18: [Haxe](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/05%20-%20web%20programming/05e%20-%20Haxe#haxe)

- 2026-05-11: [Ballerina](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Ballerina#ballerina-aka-jballerina)

- 2026-05-07: [JS++](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/05%20-%20web%20programming/05a%20-%20web%20languages%20on%20node.js%2C%20WebAssembly%20and%20Wasmtime#js): program isn't completely working (try-catch exception handling fails); thus only "speed part" implemented, which is otherwise basically working => no further consideration of JS++

- 2026-05-03: [AssemblyScript](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/05%20-%20web%20programming/05a%20-%20web%20languages%20on%20node.js%2C%20WebAssembly%20and%20Wasmtime#assemblyscript)

- 2026-04-27: [COBOL](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/COBOL#cobol)

- 2026-02-17: [CoffeeScript](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/05%20-%20web%20programming/05a%20-%20web%20languages%20on%20node.js%2C%20WebAssembly%20and%20Wasmtime#coffeescript)

- 2026-02-12: TypeScript: [05d - TypeScript on Bun and Deno runtimes](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/05%20-%20web%20programming/05d%20-%20TypeScript%20on%20Bun%20and%20Deno%20runtimes) + [TypeScript and JavaScript](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/05%20-%20web%20programming/05a%20-%20web%20languages%20on%20node.js%2C%20WebAssembly%20and%20Wasmtime#typescript-and-javascript)

- 2026-02-11: [PHP](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/05%20-%20web%20programming/05c%20-%20PHP%20on%20the%20Zend%20Engine%20virtual%20machine#php)

- [x] 2026-02-09: another clean-up job: have dedicated string variables _bits_x_str_ + _bits_hex_str_ in the masterloop (which have been introduced for testing); if needed, rename existing string variables _bits_x_str_ + _bits_hex_str_ to _bits_x_str_total_ + _bits_hex_str_total_: this will further even out the different implementations of the algorithm (though, it shouldn't have a siginificant effect on execution speeds)

2026-02-08: done: [Dart](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Dart#dart)

2026-02-05: done: [Groovy](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Groovy#groovy)

2026-01-26:
- [x] re-checking if the very low level string concatenation solutions in **C and C3 and specifically Ada** can be brought to at least the more abstract level of Fortran or C++ without sacrificing too much of execution speed. Also the Eiffel solution of _create bits_x.make (M1)_ and _bits_x.append (bits_x_str)_ may serve as a role model here
- [x] Ada: no faster solution with copying little strings _bits_x_str_ at a dynamic position in the one, big string _bits_x_ of fixed length than the original C-like solution: 20.6ms versus original solution with 18.8 ms
- [x] C: no faster solution with using function _strncpy_ to copy from little strings into the big strings: 8.2 ms versus original solution with 7.8 ms
- [x] C3: in contrast to Ada, the new solution with copying little strings _bits_x_str_ at a dynamic position in the one, big string _bits_x_ of fixed length is even a little bit faster than the original C-like solution!
- [x] fixing Perl 5 with its confusing variable naming (for experimental reasons back then)
- [x] with the fixing of the Perl 5 program came a more polished version of the Raku program (which didn't fix the issue of its slow exe speed, however)
- [x] fixing V with its confusing variable naming (for experimental reasons back then)
- [x] fixing Inko for having, like the other languages, extra string variables _bits_x_str_ and _bits_hex_str_ (just to be fair and having them for testing purposes)
- [x] trying to a find better solution in Swift for the needed string padding of _bits_x_str_: I didn't find anything

2026-01-24: done: [Eiffel](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01a%20-%20object-oriented%20languages/Eiffel#eiffel)

2026-01-22: done: [D](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/D#d)

2026-01-19: done: [Ruby](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Ruby#ruby)

2026-01-15: done: [C++](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/C%2B%2B#c)

2026-01-13: done: [Nim](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Nim#nim)

2026-01-12: cleaned up the "masterloop" in the [PowerShell](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/PowerShell#powershell) programs a bit to have a more logical and efficient program

2026-01-09: done: [Odin](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Odin#odin)

2026-01-06: done: [Fortran](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Fortran#fortran)

2026-01-05: change of mind: I plan to implement the microbenchmark program, if possible for me, at last in [J](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/03%20-%20array-oriented%20languages/J#j), because I'm afraid that it will take me a long time, longer than a week for example. Although, my first baby steps in J worked. Before, I just shortly played with [ELI - A System for Programming with Arrays](https://fastarray.appspot.com/index.html), but didn't get it working. This language (from McGill University: https://www.sable.mcgill.ca/~hanfeng.c/eli/) hasn't been updated since 2015. The only question then is what to do with The Nial Language: https://www.nial-array-language.org/, as another array-oriented language.

2026-01-04: done: [Julia](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Julia#julia) (which is not a contender to Mojo or Chapel)

2025-12-31: full microbenchmark program in [Bigloo Scheme](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/02%20-%20functional%20languages/Scheme/Bigloo#bigloo-scheme). It highlights the differences to [Racket Scheme](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/02%20-%20functional%20languages/Scheme/Racket#racket-scheme).

2025-12-25: cleanup work almost done; cf. [Bigloo Scheme](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/02%20-%20functional%20languages/Scheme/Bigloo#bigloo-scheme)

2025-12-16: I'm not continuing with LFE (Lisp Flavoured Erlang: https://lfe.io/about/): even already compiled escripts are being re-compiled when running them again (_$ rebar3 lfe run-escript_); thus, LFE programs always have a slow start. I'm happy with [Gleam](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/02%20-%20functional%20languages/Erlang%3A%20Gleam%20on%20vm%20BEAM#gleam) as a (performant) language on Erlang's virtual machine and will keep it like that.

2025-12-13: update to latest Mojo version 0.26.1.0... with the Pixi package manager. The old Magic package manager, a fork of Pixi, is now deprecated: https://docs.modular.com/pixi; some slight, formalistic source code changes to get rid of new warnings: [Mojo](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/Mojo)

2025-12-10: [Oz](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/04%20-%20logic%20programming/Oz#oz): "speed part" of microbenchmark done, though not the rest because that has become practically impossible with this dead programming language

2025-11-22: done: [SWI Prolog](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/04%20-%20logic%20programming/Prolog#microbenchmark-program-in-swi-prolog) as a representative for the still numerous and actively maintained Prolog systems

2025-11-16: done: [Mercury](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/04%20-%20logic%20programming/Mercury#mercury), a logic and functional language in a purely declarative style: my microbenchmark program is working correctly and swiftly in this language. However and apparently, implementing solutions for more than simple Constraint Satisfaction Problems is (almost) impossible in this language.

2025-11-01: done: [Wolfram Language](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/03%20-%20array-oriented%20languages/Wolfram%20Language#wolfram-language): too slow, but working

2025-10-29: done: [Gleam](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/02%20-%20functional%20languages/Erlang%3A%20Gleam%20on%20vm%20BEAM#gleam), statically typed, functional programming on Erlang's BEAM virtual machine

2025-10-25: done: [Futhark](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/03%20-%20array-oriented%20languages/Futhark#futhark): not a general-purpose language, though I did a little demo

2025-10-24: done: [wren](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/01%20-%20imperative%20languages/wren#wren): too slow, but working

---

<br/>

2026-12-19: so far, I haven't touched yet these corners of programming languages:

(Pure Programming Language is a pure functional programming language; not using it because of: [Pure: Obsolete and unmaintained](https://github.com/agraef/pure-lang/issues/43))
- Lambda Prolog (λProlog), Teyjus implementation: a first test showed that backtracking is principally working; so, it should be usable as a general-purpose programming language: https://www.lix.polytechnique.fr/Labo/Dale.Miller/lProlog/ Open question: can I read user input into a string on the terminal? However, this project is idle since 2024, while [elpi](https://github.com/LPCIC/elpi) ("Embeddable Lambda Prolog Interpreter") is actively maintained: https://github.com/LPCIC/elpi/releases/tag/v4.1.3 I think I will start with this implementation first, and then see...
- **[Array-oriented languages](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/03%20-%20array-oriented%20languages#array-oriented-languages)**; maybe:
  - (GNU Octave (https://octave.org/): 2025-11-01: I will skip this MATLAB clone (https://www.rath.org/matlab-is-a-terrible-programming-language.html), since I successfully implemented the microbenchmark program in [Wolfram Language](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/03%20-%20source%20code/03%20-%20array-oriented%20languages/Wolfram%20Language#wolfram-language), though I had to put that language onto my list of too slow languages, to my regret by the way.)
  - The Nial Language: https://www.nial-array-language.org/
  - **J** 

---

<br/>

2026-12-04: Google AI: trying to refactor the too slow languages with an execution speed of over 1 seconds. The Koka solution was brought down from over 3 seconds of execution time to under 15 milliseconds by Google AI!! See at [Languages that were too slow](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/blob/main/30%20-%20languages%20that%20didn't%20make%20it%20to%20my%20list/README.md#languages-that-were-too-slow):
- Miranda
- Raku
- Wolfram Language
- wren

Trying to get a [Pony](https://github.com/practicalcomputerscience/MicrobenchmarkGPHLlanguages/tree/main/30%20-%20languages%20that%20didn't%20make%20it%20to%20my%20list#pony) solution with the help of Google AI, maybe based on the usual Groovy solution?

--- 

<br/>

## GUI (Graphical User Interface)

"Non-web" GUI apps for random_streams_for_perf_stats for Linux:

[ ] **Tkinter** is Python's de facto standard GUI: https://docs.python.org/3/library/tkinter.html, or Qt for Python? https://wiki.qt.io/Qt_for_Python

[ ] binary compiled language: **Vala** with GNOME-centric GTK with very low overhead; compiles to C (instead of the usual combo C++ + Qt): a "Hello, World!" app is already portable and working in a few Linux distros 

<br/>

"Web-based" GUI app for random_streams_for_perf_stats for Linux:

[ ] **Dart** or PureScript??

[ ] **ReScript** + React: https://rescript-lang.org/docs/react/introduction/

<br/>

##_ end

