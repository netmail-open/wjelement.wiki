==================================
WJElement - JSON manipulation in C
==================================

WJElement is a very flexible [JSON](http://json.org/) library developed by [Messaging Architects (aka netmail)](http://netmail.com/). It was created for MA's "WARP" webserver, and is built on top of the (also-included) lower-level WJReader and WJWriter libraries.

* WJReader and WJWriter are optimized for speed and memory-efficiency.
* WJElement focuses on flexibility and handy features, allowing C code to manipulate JSON documents with as few statements (fewer, sometimes!) as JavaScript itself.

License
-------
WJElement and its related libraries may be consumed in any project, open or closed, as outlined by the [GNU Lesser General Public License](http://www.gnu.org/licenses/lgpl.txt). Include it as-is and link to it from your code, massage it into your own statically-linked package, or use it in ways we haven't thought of. Read the docs/headers, have fun, and if you use it for something awesome, let us know about it! :^)

API
---
+ [WJElement](wiki/WJElement-API) - flexible JSON manipulation
  - [WJElement Selectors](wiki/WJElement-Selectors) - Syntax for referencing JSON elements
+ [WJReader](wiki/WJReader-API) - lightweight JSON reader
+ [WJWriter](wiki/WJWriter-API) - lightweight JSON writer

You may also want to check out a quick [WJElement Example](wiki/WJElement-Example) to see how WJElement accomplishes JavaScript-like data manipulation in C.

Quirks
------
In the spirit of being upfront, and to help you guage whether WJElement is right for you without asking you to invest too much time, it should be noted that there are a few things this library currently does not do, or handles in a seemingly-awkward way...

+ XplBool return values
  - Many functions return TRUE on success. Deal. :^)
+ Floating-point number values (unimplemented)
  - WJElement does not support floats, because we don't need them, at least not yet.
+ [Schema](http://json-schema.org/) validation (useful, incomplete)
  - "patternProperties" validation is unimplemented; JSON with invalid data in such a defined property will pass.
  - "format" validation on strings is unimplemented. The json-schema draft specification allows this to be missing, and so far, so do we.
  - "backlinks"... This is something we're making use of in netmail, but is not part of the base json-schema spec. You can safely ignore it (or dig in and use it, why not? :^)
+ Libraries, headers (stubs and #define's)
  - Xpl (cross-platform library) provides a consistent set of utility functions within netmail. WJElement uses a subset of these functions and definitions, so they have been included.
  - MemMgr (memory manager) provides optimized, slab-based memory management in netmail; for the sake of a general WJElement release, the MemMgr API simply calls malloc et al.

You are free and encouraged to add (and contribute back ;^) these features if you are so inclined. In most cases, there are comments or even empty code blocks, just waiting to be filled in. WJElement is great, but you can make it even better!

Contact
-------
* Owen Swerkstrom <<owens@netmail.com>> - community/repository front-man, primary WJElementSchema author
* Micah N Gorrell <<micahg@netmail.com>> - primary WJElement, WJReader, WJWriter author