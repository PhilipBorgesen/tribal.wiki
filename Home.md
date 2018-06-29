# Overview
Tribal is a vCard decoding/encoding Go framework currently in development. Its current API and implementation is in flux and not yet ready for publication. Stay tuned!

The Tribal wiki will serve as home for usage documentation beyond the scope of GoDoc. It will collect information on the vCard specifications and formats to help guide and document the design and implementation, provide Tribal users with help to correctly work with vCards, and serve as a useful vCard overview for authors of future vCard libraries.

## Project Goals
* Unified support for the text-based v2.1, v3.0, v4.0 vCard formats.
* High-performance vCard encoding, decoding, and validation.
* Correct decoding of valid vCards; lenient decoding of specification incompliant vCards.
* Syntactically compliant vCard encoding; let programs freely choose what to encode.
* Direct manipulation of the vCard data model.
* Extensible support for non-standard parameters and properties.
* Throughly tested and documented.

### Out of Scope
* Full-blown writer functionality; compatibility is a moving target.
* Specialized out-of-the-box handling of non-standard parameters or properties.
* CardDAV functionality.