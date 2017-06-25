# WORK IN PROGRESS DRAFT

**NOTE:**

* The documentation is still ongoing.
* The examples can be wrong and change at any time.
--------

### When To Use

I recommend using this library to quickly build code around design patterns but only as proof of concept (POC). Once the POC is finalized, I strongly suggest moving away from this library and create, your own, more robust pattern implementations, as the patterns could be optimized/improved based on your project's requirements. 

Also, keep in mind that this library uses some techniques (e.g. dynamic inheritance) that are not part of JavaScript and that are, most likely, considered bad practices as they could have side effects. Rest assured, I have years of experience working with JavaScript and knowing about the side effects I was able to work around them.

### Background

go-patterns is a tool that builds design patterns _on the **go**_. The original idea was to create a library that could allow an easy access to inherit/inject patterns into the code without having to worry much about the actual implementation. Due to the complexity of a lot of patterns and some restrictions on ES6, it mutated into an API built around the builder pattern, which dynamically creates patterns using JavaScript.

The overhead, file size, and footprint of this library is intended to be very small (currently <20KB [<5KB when gzipped]), thus most of the patterns are simplified/abstracted to a heavy extent. Abstracting the patterns was crucial as it increased the flexibility of the library, allowed to wrap patterns on top of other patterns, and made patterns compatible with the library's pre-designed API.

In order to get the patterns working correctly, I followed —as much as possible— the patterns' implementations from the [Essential JS Design Patterns](https://addyosmani.com/resources/essentialjsdesignpatterns/book/) book. There are still a lot more patterns in this book that are missing from this library, some patterns I'm working on, some I don't really have time to implement, and some others are very hard to abstract to make it compatible with the API, e.g. I just added the MVW pattern which took a while to abstract to something flexible and usable that didn't consume a lot of computer power.