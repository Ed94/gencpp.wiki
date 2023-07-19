This project came about for a few reasons:

I've been trying out the "handmade" approach to programming to see whats its like in practice vs what I have to use at work, and what I learned before getting exposed to the community.

* Its very hard to unlearn OOP.
* Not a fan of pure C, maybe I'll succumb to the drawbacks
* All alternatives to C/C++ are too opinionated. They don't lax frontend, or a proper compiler backend with a frontend api to quickly roll your own frontend.
* One of the core issues I've always had with programming is there has always been a need for metaprogramming, but every single tool has horrible error deduction for the user (backend blackbox from codebase size or closed-source, error log nightmare).
  * I spend an obnoxious amount of time trying to express code that cannot be expressed well in templates or macros. The experience is inadequate; even with full blown IDEs.
  * I want to use a language frontend, with a backend that compiles to native code.
* I wanted to be able to easily refactor libraries integrated in projects with some form of curation. While still having the ability to not maintain a separate fork (IF the scanner gets implemented, that is possible).
* I did not use Metadesk as it was an esoteric library for me to use as a dependency when I didn't fully grasp the vision for how this library would end up. (Not much practice doing metaprogramming or code gen/transform development)
* This project showed me rewriting code isn't as expensive as people make it out to be (vs using a bloated toolchain)


