### Algorithms in C/C++
=====


    gcc mycode.c

    c++ mycode.c++

    gcc mycode.cpp -lstdc++

If c++ file does not have the main function (declared in another file), instead of: 

    c++ mycode.cpp

Try: 

    g++ -c mycode.cpp
    g++ -c codethathasmain.cpp

Link with

    g++ -omy_program codethathasmain.o mycode.o


C#

Unlike C++, there are no object (.obj) files created as a result of invoking the C# compiler
Output files are created directly, so the C# compiler does not need a linker.

csc File.cs (=> File.exe)
csc /out:MyFile.exe File.cs (=> MyFile.exe)

to create dll (dynamically linked library):
csc /target:library File.cs

+ [3D real time physics simulation library](https://github.com/bepu/bepuphysics2)

+ [Blaze](https://bitbucket.org/blaze-lib/blaze/src/master/) -  high-performance C++ math library 
+ [Eigen](https://eigen.tuxfamily.org/index.php?title=Main_Page) - C++ template library for linear algebra: matrices, vectors, numerical solvers, and related algorithms
+ [STX](https://lamarrr.github.io/STX/) - collection of libraries and utilities designed to make working with C++ easier and less error-prone; [source code](https://github.com/lamarrr/stx)

### Language used in unity
+ [Learn Unity](https://learn.unity.com/)

===

+ [compile C#/C++ faster](https://github.com/Microsoft/FASTER)
+ [Fluent C++ scripting](https://jaiscript.com/)
+ [Writing your own C++ standard library](https://nibblestew.blogspot.com/2025/05/writing-your-own-c-standard-library.html)
+ [C++ modules](https://nibblestew.blogspot.com/2025/08/we-need-to-seriously-think-about-what.html)
+ [The Best C++ Library](https://mcyoung.xyz/2025/07/14/best/)
+ [a history of C compilers](https://thechipletter.substack.com/p/a-history-of-c-compilers-part-1-performance)
+ [Hello World](https://thecoder08.github.io/hello-world.html)
+ [Compiler Explorer](https://godbolt.org/)
+ [C compiler that used Excel](https://github.com/mrthefakeperson/Excel-Virtual-Machine)
+ [C++ exception performance](https://databasearchitects.blogspot.com/2024/12/c-exception-performance-three-years.html)
+ [vdb](https://github.com/abdimoallim/vdb) - header-only C library for storing and searching high-dimensional vector embeddings with optional multithreading support.
+ [understanding Objective-C](https://www.jviotti.com/2023/12/01/understanding-objective-c-by-transpiling-it-to-cpp.html) by transpiling it to C++
+ [awk to C compiler](https://github.com/nokia/awkcc)
+ [c2fj](https://github.com/tomhea/c2fj) - Compile C to Not Gates
+ [xmake](https://github.com/xmake-io/xmake) - build utility
+ [virtual machine that runs C in the browser](https://vasyop.github.io/miniC-hosting)
+ [Single Instruction C compiler](https://github.com/xoreaxeaxeax/movfuscator)
+ [Faster than light compiler](https://rysana.com/ftlc)
+ [High Performance Garbage Collector](https://v8.dev/blog/high-performance-cpp-gc)
+ [C++23: Removing garbage collection support](https://www.sandordargo.com/blog/2023/11/01/cpp23-garbage-collection)
+ [A garbage collector for C and C++](https://hboehm.info/gc/)
+ [C++ for Android and iOS development](https://github.com/ashampoosystems/boden)
+ [Intro to pointers](https://www.brainstobytes.com/a-gentle-introduction-to-pointers-in-c/)
+ [So you think you know C?](https://wordsandbuttons.online/so_you_think_you_know_c.html)
+ [Memory Leak-Proof every C program](https://flak.tedunangst.com/post/memory-leak-proof-every-C-program)
+ [Memory-safe C interpretation](https://lwn.net/SubscriberLink/1042938/ac9a001023324bf8/)
+ [C can be memory safe](https://blog.erratasec.com/2023/02/c-can-be-memory-safe.html)
+ [Cake - C23 and Beyond](http://thradams.com/cake/ownership.html) - towards memory safety
+ [memory safety for C#](https://devblogs.microsoft.com/dotnet/improving-csharp-memory-safety/)
+ [C and C++  - no memory safety?](https://www.whitehouse.gov/wp-content/uploads/2024/02/Final-ONCD-Technical-Report.pdf) - White house, FEBRUARY 2024
+ [Obvious Things C Should Do](https://www.digitalmars.com/articles/Cobvious.html)
+ [Implementing a class with a void *](http://web.eecs.utk.edu/~jplank/plank/classes/cs140/Notes/Running_Times/voidstar.html)
+ [Obfuscation tricks](https://github.com/ColinIanKing/christmas-obfuscated-C/blob/master/tricks/obfuscation-tricks.txt)
+ [Defining C macros](https://bowero.nl/blog/2020/10/25/defining-c-macros-the-right-way/)
+ [Cling](https://root.cern/cling/) - an interactive C++ interpreter
+ [EDG C++](https://github.com/edgcpp/compiler)
+ [C++ ionsights](https://github.com/andreasfertig/cppinsights) -  See your source code with the eyes of a compiler.
+ [Blogging Engine in C](https://github.com/spc476/mod_blog)
+ [Neco](https://github.com/tidwall/neco) -  C library that provides concurrency using coroutines
+ [C++17 parallel algorithms and HIPSTDPAR](https://rocm.blogs.amd.com/software-tools-optimization/hipstdpar/README.html)
+ [GenMC](https://plv.mpi-sws.org/genmc/) - open-source state-of-the-art model checker for verifying concurrent C/C++ programs under the RC11, IMM, and LKMM memory models
+ [Zero C++](https://onurgumus.github.io/zero-csharp/index.html)
+ [Tempo Specializer - A Partial Evaluator for C](https://phoenix.labri.fr/software/tempo/)
+ [Default and {}](https://lemire.me/blog/2026/11/02/default-and-braces-are-not-the-same-constructor/)
+ [C++ needs to catch up](https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast)
+ [Polars execution engine](https://ibexlang.org/polars.html)
===
Creating dynamically sized arrays at run-time is done using std::vector<T>

//sizeof(i) returns the amount of memory (in bytes) for the variable or type i
//sizeof an array is the distance between elements of that array	

+ [Efficient Array Programming](https://github.com/razetime/efficient-array-programming?tab=readme-ov-file)

+ [Checked-size Array Parameters](https://lwn.net/SubscriberLink/1046840/3eb9029084cc9e1e/)


+ [Box2D](https://github.com/erincatto/Box2D/commits/master) -  2D physics engine for games
+  [script video games](https://github.com/ArkScript-lang/Ark)
+  [Making Games in 2025](https://www.noelberry.ca/posts/making_games_in_2025/)
+ [NasNas](https://github.com/Madour/NasNas) - C++ game framework
+ [Particle Life](https://github.com/hunar4321/particle-life) - simulate artificial life using attraction/reuplsion forces between many particles
+ [Liquid Fun](http://google.github.io/liquidfun/) - 2D rigid-body and fluid simulation libraries based on Box2D
+ [Undefined Behavior](https://lumagraph.ie/undefined-behavior) in C and C++
+ [CPP26](https://andreasfertig.com/blog/2026/11/cpp26-dis-failed-how-does-cpp-survive/)


[Standard C++ Library reference](http://www.cplusplus.com/reference/iostream/cout/)
    
[Castor](https://github.com/leprojetcastor/castor) - C++ library to code a la Matlab
    
[Libraries for server applications](https://github.com/facebook/folly) from MEta/FB   

[C++ web server](https://oshub.org/projects/retros-32/posts/getting-a-webserver-running)

[building a website with C++](https://blog.sourcerer.io/building-a-website-with-c-db942c801aee)

    [c++ web toolkit](https://www.webtoolkit.eu/wt/)
    
    [A little Web Server in C](https://github.com/robdelacruz/lkwebserver)

    [Blogtech](https://github.com/cozis/blogtech) - minimal web server designed to host a blog

* Essential C (http://cslibrary.stanford.edu/101/)
Explains the basic features of the C programming language.
* Pointers and Memory (http://cslibrary.stanford.edu/102/)
Explains how pointers and memory work in C and other languages. Starts
with the very basics, and extends through advanced topics such as
reference parameters and heap management.
    
(Hunting a memory leak](https://medium.com/zendesk-engineering/hunting-down-a-c-memory-leak-in-a-go-program-2d08b24b617d
    )

unrecognized command line option "-std=gnu++0x"
GCC 4.2 is ancient, but Apple don't ship a newer version.

You can either install a modern GCC from somewhere like Mac Ports 
(which is probably simpler and quicker) or build it yourself following the instructions 
at http://gcc.gnu.org/wiki/InstallingGCC
brew tap homebrew/versions && brew install gcc48


Basic Data Structures:
1. [STACKS](HASH/stack.cpp)
        [Hashing for strings](http://0x80.pl/notesen/2023-04-30-lookup-in-strings.html)
2. [QUEUES](HASH/queue.c%2B%2B)
3. LINKED LISTS
    * [Linked List Basics](http://cslibrary.stanford.edu/103/)
    * [Linked List problems](http://cslibrary.stanford.edu/105/LinkedListProblems.pdf)

4. BINARY TREES
    * Binary Tree basics (http://cslibrary.stanford.edu/110/)
    * The Great Tree List Problem (http://cslibrary.stanford.edu/109/)

[Lock-free data structures](https://github.com/DNedic/lockfree)

[Representing Heterogenous Data](https://journal.stuffwithstuff.com/2023/08/04/representing-heterogeneous-data/)

[Structures in C: From Basics to Memory Alignment](https://abstractexpr.com/2023/06/29/structures-in-c-from-basics-to-memory-alignment/)

[safe Zero copy operations in C](https://ssg.dev/safe-zero-copy-operations-in-c/)

#### [SORT](https://github.com/Aurametrix/Alg-C/tree/master/SORT)

------

| Sort       			                                                | Worst Case    | Average Case   	| Best Caase        | 
| -------------			 |:-------------: |:-------------:													| -----:		    |
|  [Bogo](https://en.wikipedia.org/wiki/Bogosort)   					| O((n+1)!)	|O((n+1)!)		  	 | O(n)					|
|  [Bubble](https://en.wikipedia.org/wiki/Bubble_sort)   				| O(n<sup>2</sup>)|	O(n<sup>2</sup>) | O(n)				|
|  [Cocktail Shaker](https://en.wikipedia.org/wiki/Cocktail_shaker_sort)| O(n<sup>2</sup>) |O(n<sup>2</sup>)		| O(n)		|
|  [Selection](https://en.wikipedia.org/wiki/Selection_sort)   			| O(n<sup>2</sup>) |O(n<sup>2</sup>) | O(n<sup>2</sup>)	|
|  [Gnome](https://en.wikipedia.org/wiki/Gnome_sort)   				    | O(n<sup>2</sup>)|	O(n<sup>2</sup>) |  O(n<sup>2</sup>)|
|  [Comb](https://en.wikipedia.org/wiki/Comb_sort)   					| O(n<sup>2</sup>) |O(nlogn) |O(nlogn)              	|
|  [Insertion](https://en.wikipedia.org/wiki/Insertion_sort)   			| O(n<sup>2</sup>)|	O(n<sup>2</sup>) |O(n)				|
|  [Shell](https://en.wikipedia.org/wiki/Shellsort)   					| O(n(log(n))<sup>2</sup>) | O(n(log(n))<sup>2</sup>)|O(nlogn)	|
|  [Merge Sort](https://en.wikipedia.org/wiki/Merge_sort)  				| O(nlogn)	| O(nlogn)		 |O(nlogn)		            |				
|  [Quick Sort](https://en.wikipedia.org/wiki/Quicksort)  		 		| O(n<sup>2</sup>)| 	O(nlogn)	|O(nlogn)	    	|
|  [Heap Sort](https://en.wikipedia.org/wiki/Heapsort)  		 		| O(nlogn)|	 O(nlogn)			 |O(nlogn)	        	|

+ [Sorting functions implemented in C as std qsort() format](https://github.com/p1v0t/Sort)
+ [C++26](https://www.sandordargo.com/blog/2026/03/11/cpp26-oxford-variadic-comma)
 



* [C++ cheet sheet](https://github.com/jwasham/coding-interview-university/blob/master/extras/cheat%20sheets/Cpp_reference.pdf)
* [Reference](http://en.cppreference.com/w/)
* [Coding Interview University](https://github.com/jwasham/coding-interview-university/blob/master/programming-language-resources.md)

### What not to do: 
+use malloc to dynamically allocate memory, and free to deallocate it. 
+malloc takes a count of bytes and returns a void pointer

+[coding guidelines](https://howardhinnant.github.io/coding_guidelines.html)

* Stroustrup's ["The C++ Programming Language" ](http://www.stroustrup.com/4th.html) 
* [C++ video lectures](https://www.youtube.com/user/BoQianTheProgrammer/playlists)
* [Teach yourself programming](http://norvig.com/21-days.html)
* [Recommendations about coding in C++](https://software.intel.com/en-us/articles/the-ultimate-question-of-programming-refactoring-and-everything): pay attention
* [C++ Coding Standards](http://www.informit.com/articles/article.aspx?p=373339)
* [Circle](https://www.circle-lang.org/) - the C++ automation language


##### Best ways to learn modern C

- Tour of C++ (http://www.stroustrup.com/Tour.html)
- Principles and Practice Using C++ (http://www.stroustrup.com/programming.html)

- From Mathematics to Generic Programming (http://www.fm2gp.com/)

- The Scott Meyers books

-  Some of the Bjarne Stroustrup videos: "Learning and Teaching Modern C++" - https://www.youtube.com/watch?v=fX2W3nNjJIo

-  Some of the Herb Sutter videos: "Writing Good C++14... By Default" - https://www.youtube.com/watch?v=hEx5DNLWGgA

- "Back to the Basics! Essentials of Modern C++ Style" - https://www.youtube.com/watch?v=xnqTKD8uD64

- Some of the Kate Gregory videos,"Stop Teaching C" - https://www.youtube.com/watch?v=YnWhqhNdYyk

- "10 Core Guidelines You Need to Start Using Now" - https://www.youtube.com/watch?v=XkDEzfpdcSg

- "It's Complicated" - https://www.youtube.com/watch?v=tTexD26jIN4

- [CPP Guidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md)

- [free open-source books](https://www.ossblog.org/master-c-programming-with-open-source-books/)

- [Google's C++ class](https://developers.google.com/edu/c++/)
    
- [Top secure coding practices](https://www.incredibuild.com/blog/top-10-secure-c-coding-practices)    

- [So you think you know C?](https://wordsandbuttons.online/so_you_think_you_know_c.html)

##### misc / interesting

* [C++ UI libraries](https://philippegroarke.com/posts/2018/c++_ui_solutions/)
* [C++ implementation of the I2P anonymous network](https://github.com/monero-project/kovri)
* [Real-Time C/C++/Rust Build Visualizer](https://danielchasehooper.com/posts/syscall-build-snooping/)
* [Time in C++](https://www.sandordargo.com/blog/2025/12/24/clocks-part-5-conversions)
* [C++20 concepts](https://thecodepad.com/cpp/c20-concepts-the-definitive-guide/)
* [clice v1.0 Released: Welcome to Modern C++ ](https://ykiko.me/en/articles/2105384023094834022/)
* [C3](https://news.ycombinator.com/item?id=32005678)
* [Checked C](https://github.com/microsoft/checkedc) - adds static and dynamic checking to C to detect or prevent common programming errors such as buffer overruns and out-of-bounds memory accesses
* [c & memory safety](https://gavinhoward.com/2023/02/why-i-use-c-when-i-believe-in-memory-safety/)
* [runewordCalculator](https://github.com/downIoads/cpp_diablo2r_runewordCalculator) - for Diablo gamers
* [myth & reality](https://www.lelanthran.com/chap9/content.html)
* [W++](https://github.com/sinisterMage/WPlusPlus) - python-style scripting langiage; Full tokenizer, parser, and interpreter written in C#

* [Mildly interesting quirks of C](https://gist.github.com/fay59/5ccbe684e6e56a7df8815c3486568f01)
* [CUDA-accelerated raytracer](https://github.com/maxilevi/raytracer)
* [C Is Not a Low-level Language](https://queue.acm.org/detail.cfm?id=3212479)
* [Beating NumPy's matrix multiplication in 150 lines of C code]([Beating NumPy's matrix multiplication in 150 lines of C code](https://salykova.github.io/matmul-cpu))
* [What’s new in C++26](https://mariusbancila.ro/blog/2024/09/06/whats-new-in-c26-part-1/)
* [](https://jorenar.com/blog/less-known-c) - lesser known tricks, quirks and features of C
* [Hexi](https://github.com/EmberEmu/Hexi) - lightweight, header-only C++23 library for safely handling binary data from arbitrary sources
* [Carbon language](https://docs.carbon-lang.dev/) - An experimental successor to C++
* [Open source physics simulator for robotics](https://deepmind.com/blog/announcements/mujoco)
    + [C API](https://mujoco.org/download)
    + https://deepmind.com/blog/announcements/mujoco

* [C++ implementation of a secure messaging protocol](https://github.com/equalitie/np1sec)

* [CADseer](https://gitlab.com/blobfish/cadseer/-/releases) - CAD desktop app
* [Secure cache](https://github.com/rongarret/scache)

* [Beej's Guide to C Programming](http://beej.us/guide/bgc/)

* [X macros](https://danilafe.com/blog/chapel_x_macros/)

* [Floating point library](https://github.com/oprecomp/FloatX)
* [Floating point arithmetic types](https://github.com/clemensmanert/fas)
* [Float to Int conversion](https://kttnr.net/blog/cpp-float-to-int-conversion-undefined-behavior/)

* [Asynchronous programming in C#](https://github.com/davidfowl/AspNetCoreDiagnosticScenarios/blob/master/AsyncGuidance.md)
* []espix(https://github.com/RoanBrand/espix) - A small Unix-like operating system for the ESP32

* [libgrapheme](https://libs.suckless.org/libgrapheme/) - utilities for properly handling strings
* [ANIL](https://github.com/AnilBK/ANIL) - A Nice Intermediate Language, 
statically typed programming language, inspired by Python and C++, that can be embedded within C source files.

* [Circle](https://github.com/rsta2/circle) - C++ bare metal programming environment for the Raspberry Pi
* [Raspberry Pi 6](https://www.jeffgeerling.com/blog/2026/news-about-raspberry-pi-6-and-microcontroller-development/)
* [BirdNet-Pi](https://github.com/Nachtzuster/BirdNET-Pi) - Bird song recognition and cataloguing using the BirdNET machine learning model. Runs on a Raspberry Pi with a provided shell script
* [Open-Source Robot Vacuum]((https://makerspet.com/blog/building-an-open-source-robot-vacuum-meet-oomwoo/)

* [binfmtc](https://www.netfort.gr.jp/~dancer/software/binfmtc.html.en) - binfmt_misc C scripting interface
* [lib0xc](https://github.com/microsoft/lib0xc) - A set of C standard library-adjacent APIs for safer systems programming
    

* [A Tutorial on Pointers and Arrays in C:] (http://home.netcom.com/%7Etjensen/ptr/pointers.htm)
* [Trust your compiler](https://categorica.io/blog/2026.06.29_trust_your_compiler/)
* [Static Analyzers](https://nrk.neocities.org/articles/c-static-analyzers)
* [Learn C++ for embedded code](https://luckyresistor.me/knowledge/learn-cpp/)
* [Embedded template library](https://www.etlcpp.com/)

* [mle](https://github.com/adsr/mle) - small, flexible, terminal-based text editor

* [Right-left Rule:] (http://ieng9.ucsd.edu/~cs30x/rt_lt.rule.html)
* [Zstandard, real time compression](https://github.com/facebook/zstd)
see also [Zstd before FB](https://github.com/luben/zstd-jni)
* [Parcing C in Tcl](https://wiki.tcl-lang.org/page/Parsing+C+Types)
* [implementing generic types](https://btmc.substack.com/p/implementing-generic-types-in-c)

* [C and C++ refactoring tips](https://software.intel.com/content/www/us/en/develop/articles/the-ultimate-question-of-programming-refactoring-and-everything.html)

* [Microsoft Build Accelerator](https://news.ycombinator.com/item?id=19791515)
* [Alternative Operator Representations](https://en.cppreference.com/w/cpp/language/operator_alternative)
* [Top 21 C++ Library Pairings Every Developer Must Know](https://www.youtube.com/watch?v=uzxM_4EGqOk) - youtube

* [Understanding the C/C++ memory model](https://davmac.wordpress.com/2018/01/28/understanding-the-c-c-memory-model/)
* [Memory Safe C++](https://lobste.rs/s/txcnjn/memory_safe_c)

* [Near-duplicate features of C++](https://www.nayuki.io/page/near-duplicate-features-of-cplusplus)

* [Some obscure C features](https://multun.net/obscure-c-features.html)

* [Linux driver for the Xbox One wireless dongle](https://github.com/medusalix/xow)

* [lager](https://sinusoid.es/lager/), a C++ library to assist value-oriented design by implementing the unidirectional data-flow architecture; [github](https://github.com/arximboldi/lager)

* [Math parser](https://github.com/ArashPartow/math-parser-benchmark-project)

* [Google's robots.rxt parser](https://github.com/google/robotstxt)

* [Algorithm visualizer](https://algorithm-visualizer.org/)
* [C-Sharp Syntax Rewriter Tool](https://github.com/ShiftLeftSecurity/SharpSyntaxRewriter)
* [C++ pandas alternative](https://github.com/hosseinmoein/DataFrame)
* [Autodiff in C++](https://tbz533.blogspot.com/2021/01/spin-your-own-autodiff-in-c.html)

* [MS application inspector](https://github.com/Microsoft/ApplicationInspector)

+ [TOML++](https://marzer.github.io/tomlplusplus/) - parser and serializer

+ [Virtual CPU](http://megalomaniacbore.blogspot.com/2014/04/virtual-cpu-in-c-4001-cpu.html)
    
+ [Template engine for modern C++](https://github.com/pantor/inja)
+ [Modern C development environment](https://interrupt.memfault.com/blog/a-modern-c-dev-env)

+ [Circle](https://github.com/seanbaxter/circle) - C++ compiler
+ [Circle C++ with Memory Safety](https://www.circle-lang.org/site/intro/)

+ [writing games](https://benpaulhanna.com/writing-a-game-in-c-parsing-s-expressions.html)
+ [C Reduce](https://bernsteinbear.com/blog/creduce/) can be used for any language

+ [Anomaly detection in graphs](https://github.com/bhatiasiddharth/MIDAS)
+ [transcribe-cpp](https://workshop.cjpais.com/projects/transcribe-cpp) - ggml based transcription library

+ [Modern C++](https://docs.microsoft.com/en-us/cpp/cpp/welcome-back-to-cpp-modern-cpp?view=vs-2019)
    
+ [C'](https://github.com/pfusik/cito/blob/master/ci.md)
+ [C++ error explosion competition](https://tgceec.tumblr.com/post/74534916370/results-of-the-grand-c-error-explosion)
+ [Maps on chains](https://bannalia.blogspot.com/2025/07/maps-on-chains.html)

+ [Inline and sideline approaches for low-cost memory safety in C](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-954.html)

+ [Test anything in C++ ](http://testanything.org/testing-with-tap/c-plus-plus.html)
+ [unit testing](https://freshsources.com/code-capsules/test-part2/) on the cheap
+ [Time in C++](https://www.sandordargo.com/blog/2025/11/19/clocks-part-1-intro-to-chrono)

+ [Find partners for software projects](https://redsand.io/)

+ [Orca](https://git.sr.ht/~rabbits/orca) - audio-visual live coding
+ [Audacity](https://github.com/audacity/audacity/blob/8d6e45a9756e700b7fe6892a5d485a0f09e5eca0/au3/src/update/UpdateManager.cpp) - Digital Audio Editor
+ [Tenacity](https://tenacityaudio.org/) - cross-platform multi-track audio editor/recorder

+ [PlotJuggler](https://github.com/facontidavide/PlotJuggler) - time seeries visualization
+ [Implot](https://github.com/epezent/implot) - GPU plotting library

+ [mini-Dog](https://github.com/XRobots/miniDogV2)
+ [Maco](https://github.com/chjj/mako) - full bitcoin implementation

+ [Terminal File Manager](https://github.com/jarun/nnn); see also [vifm](https://github.com/vifm/vifm)

+ [olive](https://tsoding.org/olive.c/) - graphics lib with no dependencies
+ [LVGL](https://github.com/lvgl/lvgl) - embedded graphics library to create beautiful UIs
    
+ [Fast Server for Python written in C](https://github.com/jamesroberts/fastwsgi)

+ [Fast note-raking app](https://github.com/nuttyartist/notes)
+ [In Defense of C++](https://dayvster.com/blog/in-defense-of-cpp/)
+ [Less slow C++](https://github.com/ashvardanian/less_slow.cpp)

+ [C++ overtakes Java in popularity ](https://www.infoworld.com/article/3682141/c-plus-plus-overtakes-java-in-language-popularity-index.html): Dec 2022
+ [C++ projects packaged for Zig](https://github.com/allyourcodebase)

+ [XHTTP:](https://github.com/cozis/xHTTP) - An HTTP server library in a single C file
+ [Max/MSP externals covering essential studio gear.](https://github.com/apresta/max-studio-tools)

+ [NLP-based programming](https://twitter.com/matvelloso/status/1263193089310461952)
+ [	Run Llama 13B with a 6GB graphics card](https://gist.github.com/rain-1/8cc12b4b334052a21af8029aa9c4fafc)
+ [X OLLAMA](https://www.x-cmd.com/mod/ollama)
+ [A DOS JavaScript Canvas with sound written in C](https://github.com/SuperIlu/DOjS)
+ [Sabre C](https://github.com/garritfra/sabre)
+ [Little](http://www.little-lang.org/) - statically typed, C-like scripting language.
+ [Matplot++](https://github.com/alandefreitas/matplotplusplus)
+ [Cinder](https://libcinder.org/)  - a C++ library for programming with aesthetic intent
+ [darkhttpd](https://unix4lyfe.org/darkhttpd/) - an http server in a single .c file
+ [Rust vs C/C++](http://cliffle.com/blog/prefer-rust/)
+ [Embedded Rust or C firmware?](https://news.ycombinator.com/item?id=47974307)
+ [Safety vs Performance](https://github.com/Voultapher/sort-research-rs/blob/main/writeup/sort_safety/text.md) - A case study of C, C++ and Rust sort implementations.
+ [Embracing Modern C++ safely](https://www.cppstories.com/2022/embracing-modern-cpp-book/)
+ [Miraclecast](https://github.com/albfan/miraclecast) - Wifi-Display
+ [C++23](http://modernescpp.com/index.php/c-23-the-next-c-standard)
+ [Java decompiler written in C](https://github.com/neocanable/garlic)
+ [flow](https://github.com/apple/foundationdb/tree/main/flow) - actor-based language for C++
+ [Apple Open Source projects](https://opensource.apple.com/)
+ [C++Builder 11](https://www.embarcadero.com/products/cbuilder/starter)  Community Edition
+ [Compilation of incomplete C code](http://cuda.dcc.ufmg.br/psyche-c/)
+ [C++ for high frequency trading](https://arxiv.org/abs/2309.04259)
+ [Low latency stock exchange](https://github.com/sneilan/stock-exchange)
+ [RR](https://rr-project.org/) - C/C++ debugging tool for Linux
+ [Avalonia Visual Basic 6](https://github.com/BAndysc/AvaloniaVisualBasic6) - A recreation of the classic Visual Basic 6 IDE and language in C# using Avalonia.
+ [jank](https://jank-lang.org/blog/2025-07-11-jank-is-cpp/)
+ [forth-vm](https://github.com/no382001/forth-vm)
+ [Cicada](https://github.com/heltilda/cicada) - scripting language that integrates with C
+ [C++: The Documentary](https://herbsutter.com/2026/06/04/c-the-documentary-released-today/)
+ [Threadsanitizer](https://theconsensus.dev/p/2026/09/06/data-races-and-the-limits-of-threadsanitizer-in-c-and-go.html)
+ [keybites](https://github.com/notaroomba/keybytes)
+ [Outperforming Rust HashMap with 300 lines of C](https://fredric-cover.me/outperforming-rusts-hashmap-with-300-lines-of-c/)
  

### Swift
[rem](https://github.com/jasonjmcghee/rem) - remember everything
[calling Haskell from Swift](https://alt-romes.github.io/posts/2024-04-02-calling-haskell-from-swift.html)

[Embedded Swift ](https://forums.swift.org/t/embedded-swift-on-the-raspberry-pi-pico-rp2040-without-the-pico-sdk/69338) for Raspberry Pi
[AttributeGrap](https://saagarjha.com/blog/2024/02/27/making-friends-with-attributegraph/), used internally by SwiftUI

[vulnerabilities in FFMPEG](https://depthfirst.com/research/21-zero-days-in-ffmpeg)

[Software rendering in 500 lines of bare C++](https://haqr.eu/tinyrenderer/)

[Practical Guide to Bare Metal C++](https://arobenko.github.io/bare_metal_cpp/#_abstract_classes)

[Static Website Generator](https://github.com/x3hy/plate)

[DescPad](https://github.com/Stengo/DeskPad/tree/main/DeskPad) - A virtual monitor for screen sharing
[Swift](https://nmn.sh/blog/2023-10-02-swift-is-the-more-convenient-rust) - a more convenient Rust

[RISC-V Emulator and Linux System from Scratch](https://github.com/WerWolv/riscv-emulator)

### Raspberry Pi
https://github.com/hoglet67/RGBtoHDMI
https://stardot.org.uk/forums/viewtopic.php?f=3&t=14430
https://joetruncale.medium.com/thermos-d089e1c4974b
https://github.com/gerrito333/mousehunter-edge/blob/master/README.md
https://www.skyatnightmagazine.com/advice/diy/raspberry-pi-meteor-detector/
https://magpi.raspberrypi.org/articles/build-a-magic-mirror
https://tinypilotkvm.com

[Raspberry Pi 500+](https://www.raspberrypi.com/news/the-ultimate-all-in-one-pc-raspberry-pi-500-plus-on-sale-now-at-200/)



[PCB, 3D printing and C](https://news.ycombinator.com/item?id=49022355)

[You can't buy a Raspberry Pi right now](https://www.jeffgeerling.com/blog/2022/you-cant-buy-raspberry-pi-right-now) - Oct 3, 2022
[Cray vs Raspberry Pi](http://www.roylongbottom.org.uk/Cray%201%20Supercomputer%20Performance%20Comparisons%20With%20Home%20Computers%20Phones%20and%20Tablets.htm)
[Un LLM en un Raspberry Pi](https://blog.novusteck.com/un-llm-en-un-raspberry-pi)
[C -> Java != Java -> LLM](https://www.observationalhazard.com/2025/12/c-java-java-llm.html)
