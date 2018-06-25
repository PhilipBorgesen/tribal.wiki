v2.1 is the oldest of the published vCard formats, dating back to September, 1996 where the [vCard: The Electronic Business Card][spec] specification was published by the [versit Consortium][versit]. Old cellphones are likely to communicate contact information in this format, and so is Microsoft-based products such as Outlook.

The specification itself has several weak points, incl. inconsistencies and what appears to be contractions, especially between its textual description and formal grammar. The below is an analysis of how to interpret these inconsistencies and a highlight of interesting v2.1 features. All section references will be to the v2.1 specification mentioned above, while emphasis in block quotes will be added to point out passages of interest.

## Delimiters
### Special treatment of delimiters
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

To decode a vCard data stream created by a writer of any of these inconsistent definitions, **the formal grammar to implement thus appears to be**:
```
ws         = 1*(SPACE / HTAB)
wsls       = 1*(SPACE / HTAB / CRLF)
vcard      = “BEGIN” [ws] “:” [ws] “VCARD” [ws] 1*CRLF
             items *CRLF
             “END” [ws] “:” [ws] “VCARD”
vcard_file = [wsls] 1*(vcard [wsls])
```
Note that in contrast to later specifications, the v2.1 specification never mentions `BEGIN:VCARD` and `END:VCARD` as anything but delimiters, i.e. they are *not* properties. Since folding only is specified for properties (sec. 2.1.2, and sec. 2.9: `these (items, red.) may be “folded”`), **a writer should never fold the `BEGIN` and `END` delimiters of a v2.1 vCard, nor use other property features such as case insensitivity, groups, or parameters**. A lenient reader may however choose to treat delimiters as properties and handle them as such with special support for the potential extra whitespace.

When it comes to writing a compliant, reader-compatible v2.1 data stream, **the formal grammar to implement thus appears to be**:
```
vcard      = “BEGIN:VCARD” CRLF
             items
             “END:VCARD” CRLF
vcard_file = vcard
           ; Writing multiple vCards to a stream will be met by incompatibility
```
Note that every `item` that `items` is made up by, by expansion ends with one or more CRLFs:
```
items = items *CRLF item
      / item
      ; these may be “folded”
item  = [groups “.”] name    [params] “:” value CRLF
      / [groups “.”] “ADR”   [params] “:” addressparts CRLF
      / [groups “.”] “ORG”   [params] “:” orgparts CRLF
      / [groups “.”] “N”     [params] “:” nameparts CRLF
      / [groups “.”] “AGENT” [params] “:” vcard CRLF
      ; these may be “folded”
```

### Final END:VCARD is optional
vCards may be terminated abruptly by end-of-file rather than a `END:VCARD` delimiter (sec. 2.1.1):
> **The vCard object is terminated with either the logical end of the data stream** or the appearance of the End vCard Delimiter as the first character on a line:
>
> `END:VCARD`

Although technically optional, a vCard writer should always write the `END:VCARD` delimiter for the sake of compatibility.

## Nested vCards
* `a vCard can include other, nested vCard objects` (sec. 2)

## Non-standard Properties and Parameters
* Vendor-specific extension names SHOULD be prefixed with a vendor identification sub-string, e.g. `X-ABC-` for an extension created by the ABC organization. (sec. 5)

## Miscellaneous
* Date and time format: ISO 8601 (sec. 1.2)
* The suggested media types `text/x-vcard` (sec. 3.1.2) and `application/directory` (sec. 3.1.3) are now [deprecated][mimeRef]; `text/vcard` should be used instead.
* Suggested file extension: `.vcf` (sec. 4.1)

[spec]:    https://github.com/mangstadt/ez-vcard/blob/master/docs/vcard-21.pdf
[versit]:  https://en.wikipedia.org/wiki/Versit_Consortium
[bnf]:     https://tools.ietf.org/html/rfc822#section-2
[mimeRef]: https://tools.ietf.org/html/rfc6350#section-10.1