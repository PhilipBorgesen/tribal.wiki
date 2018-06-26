v2.1 is the oldest of the published vCard formats, dating back to September, 1996 where the [vCard: The Electronic Business Card][spec] specification was published by the [versit Consortium][versit]. Old cellphones are likely to communicate contact information in this format, and so is Microsoft-based products such as Outlook.

The specification itself has several weak points, incl. inconsistencies and what appears to be contractions, especially between its textual description and formal grammar. The below is an analysis of how to interpret these inconsistencies and a highlight of interesting v2.1 features. All section references will be to the v2.1 specification mentioned above, while emphasis in block quotes will be added to point out passages of interest.

## Special Treatment of Delimiters
Section 2.1.1 leads the reader to expect v2.1 vCards and streams of these to always begin with the string `BEGIN:VCARD`:
> A vCard data stream may include one or more vCard objects. An individual vCard object is identified within a data stream by the appearance of the Begin vCard Delimiter:
>
> `BEGIN:VCARD`
>
> **The sentinel string must appear as the first characters in the data stream or the first characters on a line.**

The formal grammar (sec 2.9) however allows any amount of whitespace to surround the `BEGIN` and `VCARD` strings, and there may even be entire lines of whitespace before and after a vCard:
```
ws         = 1*(SPACE / HTAB)
wsls       = 1*(SPACE / HTAB / CRLF)
vcard      = “BEGIN” [ws] “:” [ws] “VCARD” [ws] 1*CRLF
             items *CRLF
             “END” [ws] “:” [ws] “VCARD”
vcard_file = [wsls] vcard [wsls]
```
As if one inconsistency is not enough, the formal grammar only allows one vCard object per file, which conflicts with the definition of a data stream (sec. 1.1):
> **A vCard is a data stream consisting of one or more vCard objects**. The individual vCard definitions can be identified and parsed within the datastream. **The vCard data stream may exist as a persistent form in a file system**, document management system, network connection between two network endpoints, or in any other digital transport that has an abstraction of a stream of bytes.

To decode a vCard data stream created by a writer of any of these inconsistent definitions, the superset of formal grammar to implement thus must allow one or more vCards for `vcard_file`; simultaneously inter-`vcard` whitespace should still be allowed to support simple concatenation of individual `vcard_file`s:
```
ws         = 1*(SPACE / HTAB)
wsls       = 1*(SPACE / HTAB / CRLF)
vcard      = “BEGIN” [ws] “:” [ws] “VCARD” [ws] 1*CRLF
             items *CRLF
             “END” [ws] “:” [ws] “VCARD”
vcard_file = [wsls] vcard *([wsls] CRLF [wsls] vcard) [wsls]
```
Note that in contrast to later specifications, the v2.1 specification never mentions `BEGIN:VCARD` and `END:VCARD` as anything but delimiters, i.e. they are *not* properties. Since folding only is specified for properties (sec. 2.1.2, and sec. 2.9: `these (items, red.) may be “folded”`), **a writer should never fold the `BEGIN` and `END` delimiters of a v2.1 vCard, nor use other property features such as case insensitivity, groups, or parameters**. A lenient reader may however choose to treat delimiters as properties and handle them as such with special support for the potential extra whitespace.

When it comes to writing a compliant, uniformly reader-compatible v2.1 data stream, the subset of formal grammar to implement appears to be:
```
vcard      = “BEGIN:VCARD” CRLF
             items
             “END:VCARD”
vcard_file = vcard
           ; Multi-vCard streams is not supported by all readers
```
Note that every `item` that `items` is made up by, by expansion ends with one or more CRLFs (sec. 2.9) and that vCards and their properties are delimited — not terminated — by CRLF (sec. 2.1.3, 2.9).

## Final END:VCARD is Optional
vCards may be terminated abruptly by end-of-file rather than a `END:VCARD` delimiter (sec. 2.1.1):
> **The vCard object is terminated with either the logical end of the data stream** or the appearance of the End vCard Delimiter as the first character on a line:
>
> `END:VCARD`

Although technically optional, a vCard writer should always write the `END:VCARD` delimiter for the sake of compatibility.

## Case Sensitivity
The specification only mentions case sensitivity two places:
* `The specification of property names and property parameters is case insensitive` (sec. 2.1.2)
* `All literal property names are valid as upper, lower, or mixed case` (sec. 2.9)

The immediate take-away is that **property names are case insensitive**, and that **values and groups by default are case sensitive** since nothing are stated about these — noteworthy, as later versions explicitly specifies groups as case insensitive.

**The casing rules for parameters are not clear** though: What parts of a parameter is case insensitive? Both key and value, or only the key? Section 2.1.2 throughly refers to a complete parameter as a "parameter expression" or "parameter specification", while section 2.1.3 calls them "parameter substrings".  The rest of the specification seems to refer to complete parameters with phrases such as `by using the “CHARSET” property parameter` (sec. 2.1.6) or `This property parameter` (sec. 2.2.3.1), with `This` referring to the section title. Meanwhile there are multiple explicit references to "parameter value" throughout the specification, while the key of the key/value pair only is identified once: as `name` in section 2.1.2.
Furthermore while the formal grammar explicitly states that property names are case insensitive, it does not mention any casing deliberties for parameters.

TODO: Implemention conclusions

## Number of Groups
* `The property name, along with an optional grouping label, must appear as the first characters on a line.` (sec. 2.1.2)

## Group Semantics

## Semicolons in Parameter Values
* `A Semi-colon in a property parameter value must be escaped with a Backslash character (ASCII 92)` (sec. 2.1.2)

## Key-less Parameters
Section 2.1.2 says:
> The property parameter expressions are specified as either a name=value or a value string. The value string can be specified alone in those cases where the value is unambiguous. For example a complete property parameter specification might be:
> ```
> NOTE;ENCODING=QUOTED-PRINTABLE:Don’t remember to order Girl=
>   Scout cookies from Stacey today! //Full property parameter expression
> ```
> A valid short version of the same property parameter specification might be:
> ```
> NOTE;QUOTED-PRINTABLE:Don’t remember to order Girl=
>   Scout cookies from Stacey today! //Full property parameter expression
> ```

## Folding


## Nested vCards
* `a vCard can include other, nested vCard objects` (sec. 2)

## Non-standard Properties and Parameters
* Vendor-specific extension names SHOULD be prefixed with a vendor identification sub-string, e.g. `X-ABC-` for an extension created by the ABC organization. (sec. 5)

## Miscellaneous
* Date and time format: ISO 8601 (sec. 1.2)
* `A Semi-colon in a property parameter value must be escaped with a Backslash character (ASCII 92)` (sec. 2.1.2)
* The suggested media types `text/x-vcard` (sec. 3.1.2) and `application/directory` (sec. 3.1.3) are now [deprecated][mimeRef]; `text/vcard` should be used instead.
* Suggested file extension: `.vcf` (sec. 4.1)

[spec]:    https://github.com/mangstadt/ez-vcard/blob/master/docs/vcard-21.pdf
[versit]:  https://en.wikipedia.org/wiki/Versit_Consortium
[bnf]:     https://tools.ietf.org/html/rfc822#section-2
[mimeRef]: https://tools.ietf.org/html/rfc6350#section-10.1