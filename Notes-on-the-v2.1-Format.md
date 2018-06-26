v2.1 is the oldest of the published vCard formats, dating back to September, 1996 where the [vCard: The Electronic Business Card][spec] specification was published by the [versit Consortium][versit]. Old cellphones are likely to communicate contact information in this format, and so is Microsoft-based products such as Outlook.

The specification itself has several weak points, incl. inconsistencies and what appears to be contractions, especially between its textual description and formal grammar. The below is an analysis of how to interpret these inconsistencies and a highlight of interesting v2.1 features. All section references will be to the v2.1 specification mentioned above, while emphasis in block quotes will be added to point out passages of interest.

## File Extension and Media Type
* Suggested file extension: `.vcf` (sec. 4.1)
* The suggested media types `text/x-vcard` (sec. 3.1.2) and `application/directory` (sec. 3.1.3) are now [deprecated][mimeRef]; **`text/vcard` should be used instead**.

## Special Treatment of Delimiters
Section 2.1.1 leads the reader to expect v2.1 vCards and streams of these to always begin with the string `BEGIN:VCARD`:
> A vCard data stream may include one or more vCard objects. An individual vCard object is identified within a data stream by the appearance of the Begin vCard Delimiter:
>
> `BEGIN:VCARD`
>
> **The sentinel string must appear as the first characters in the data stream or the first characters on a line.**

According to the formal grammar (sec 2.9) however, **any amount of whitespace may surround the `BEGIN` and `VCARD` strings, and there may even be entire lines of whitespace before and after a vCard**:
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
Note that in contrast to later specifications, the v2.1 specification never mentions `BEGIN:VCARD` and `END:VCARD` as anything but delimiters, i.e. they are _not_ properties. Since folding only is specified for properties (sec. 2.1.2, and sec. 2.9: `these (items, red.) may be “folded”`), **a writer should never fold the `BEGIN` and `END` delimiters of a v2.1 vCard, nor use other property features such as case insensitivity, groups, or parameters**. A lenient reader may however choose to treat delimiters as properties and handle them as such with special support for the potential extra whitespace.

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
**vCards may be terminated abruptly by end-of-file** rather than a `END:VCARD` delimiter (sec. 2.1.1):
> **The vCard object is terminated with either the logical end of the data stream** or the appearance of the End vCard Delimiter as the first character on a line:
>
> `END:VCARD`

Although technically optional, a vCard writer should always write the `END:VCARD` delimiter for the sake of compatibility.

## Case Sensitivity
The specification only mentions case sensitivity two places:
* `The specification of property names and property parameters is case insensitive` (sec. 2.1.2)
* `All literal property names are valid as upper, lower, or mixed case` (sec. 2.9)

The immediate take-aways are that **property names are case insensitive** and that **values and groups by default are case sensitive** since nothing are stated about these — noteworthy, as later versions explicitly specifies groups as case insensitive.

The casing rules for parameters are not clear though: What parts of a parameter is case insensitive? The key, value, or both? There are no examples or formal grammar comments to clarify this and there are no other standalone mentions of "parameters", only parameter values and references to whole parameters such as "parameter expression" (sec. 2.1.2), "parameter substrings" (sec. 2.1.3), and phrases such `by using the “CHARSET” property parameter` (sec. 2.1.6).

The best interpretation seems to be that **parameter keys are case insensitive** and that **the standard parameter values _may_ be treated as case insensitive**:
1) If only parameter values were case insensitive, the section 2.1.2 passage would have used the consistent term "parameter values" rather than "parameters". Parameter keys at least are hence included in "parameters" and thus case insensitive.
2) The concrete terminology is that the `specification of [...] property parameters is case insensitive`. A "property parameter specification" is only mentioned twice more in the specification, at the closing example of the section, where "property parameter specification" is used interchangeably with "property parameter expression". Since `property parameter expressions are specified as either a name=value or a value string` (sec. 2.1.2), this indicates that parameter values also are case insensitive.
3) It is not insensible to treat both parameter keys and values as case insensitive:
   * Most v2.1 vCard writers write uppercase parameters keys, but some *do* output lowercase keys, and parameters can unambiguously be identified despite casing differences.
   * Of all the v2.1 parameters specified, the values for the `ENCODING`, `VALUE` and `TYPE` parameters are all predefined with no risk of ambiguity in the advert of mixed casing. As for the `LANGUAGE` and `CHARSET` parameters, values are specified as `consistent with RFC 1766` (sec. 2.1.7) and as `any character set registered with the Internet Assigned Numbers Authority (IANA)` (sec. 2.1.6). Coincidentally, [RFC 1766 language tags are case insensitive][langTagCasing] and [so are IANA charset identifiers][charsetCasing].
4) This interpretation aligns with the later vCard specifications e.g. [RFC 2425][rfc2425] which states that:
> Type names and **parameter names are case insensitive** (e.g., the type name "fn" is the same as "FN" and "Fn"). **Parameter values MAY be case sensitive or case insensitive**, depending on their definition.

For maximum compatibility with other implementations, **a writer should stick to outputting property names, parameter keys and predefined values in uppercase**, i.e. as they are presented in the specification. Also **different casings of the same group name should not be used**, neither for the same nor different groups.

## Number of Groups
Section 2.1.2 says:
> The property name, along with **an optional grouping label**, must appear as the first characters on a line.

This clearly indicates that a property can be prefixed with a _single_ group name, something which section 2.1.4.2 supports:
> The Property Grouping is identified by a character string prefix to the property name; separated by the Period character (ASCII decimal 46).

Yet again, the formal grammar (sec 2.9) differs with its `groups` definition, which indicates that multiple groups in fact may be assigned to a property:
```
groups = groups “.” word
       / word
```
A lenient reader could decide to support the formal grammar definition but in practice multi-group properties do not seem to exist in the wild. It should therefore be safe for both readers and writers to **only support one group identifier per property**.

## Group Semantics
**Group names carry no meaning in themselves** and implementations are free to rename group names as they wish, as long as the member properties stay the same (sec. 2.1.4.2):
> _A Property Grouping_ is the definition of a method for specifying a collection of related properties within a vCard object. There is no requirement on a vCard reader that it preserve the property group name. However, the vCard reader is required to preserve the grouping of the properties.

Unlike later specifications, grouping a `NOTE` property with other properties carry the semantic meaning of that note/comment pertaining to those properties (sec. 2.6.1). The introduction of section 2 even gives an example:
> For example, the properties for a telephone number and comment can be grouped in order to preserve the coupling of the annotation with the telephone number.

## Semicolons in Parameter Values
Section 2.1.2 states that `A Semi-colon in a property parameter value must be escaped with a Backslash character (ASCII 92)`. This differs from later specifications, which only allow semicolons in quoted parameter values.
Notably the specification does not specify any escaping mechanism of backslashes, meaning **a naturally occurring `\` at the end of a (non-standard) parameter value can cause ambiguity and break readers**.

There are two ways to handle this situation:
1. If only one parameter value ends with `\`, position the parameter as the last parameter of the property, just before the value. This is the preferred solution as it will work with readers unaware of inter-parameter whitespace. Note that `:` is not allowed in parameter values and thus has no escape sequence.
2. If the parameter is _not_ the last parameter, instead insert a space (or horizontal tab) at the end of the value, thus breaking the escape sequence that otherwise would form. This is allowed by the formal grammar (sec. 2.9) for all parameters but the last:
```
ws        = 1*(SPACE / HTAB)
params    = “;” [ws] paramlist
paramlist = paramlist [ws] “;” [ws] param
          / param
```

## Key-less Parameters
**Parameters which unambiguously can be identified from their value may leave out the parameter key and `=`** (sec. 2.1.2):
> The property parameter expressions are specified as either a name=value or a value string. The value string can be specified alone in those cases where the value is unambiguous.

This leaves the question: Which value strings are unambiguous? According to the formal grammar (sec. 2.9) only `TYPE` parameters may be key-less (see `knowntype` and `ptypeval`):
```
param        = “TYPE”     [ws] “=“ [ws] ptypeval
             / “VALUE”    [ws] “=“ [ws] pvalueval
             / “ENCODING” [ws] “=“ [ws] pencodingval
             / “CHARSET”  [ws] “=“ [ws] charsetval
             / “LANGUAGE” [ws] “=“ [ws] langval
             / “X-” word  [ws] “=“ [ws] word
             / knowntype
ptypeval     = knowntype / “X-” word
pvalueval    = “INLINE” / “URL” / “CONTENT-ID” / “CID” / “X-” word
pencodingval = “7BIT” / “8BIT” / “QUOTED-PRINTABLE” / “BASE64” / “X-” word
knowntype    = “DOM” / “INTL” / “POSTAL” / “PARCEL” / “HOME” / “WORK”
             / “PREF” / “VOICE” / “FAX” / “MSG” / “CELL” / “PAGER”
             / “BBS” / “MODEM” / “CAR” / “ISDN” / “VIDEO” / “AOL”
             / “APPLELINK” / “ATTMAIL” / “CIS” / “EWORLD” / “INTERNET”
             / “IBMMAIL” / “MCIMAIL” / “POWERSHARE” / “PRODIGY” / “TLX”
             / “X400” / “GIF” / “CGM” / “WMF” / “BMP” / “MET” / “PMB”
             / “DIB” / “PICT” / “TIFF” / “PDF” / “PS” / “JPEG”
             / “QTIME” / “MPEG” / “MPEG2” / “AVI” / “WAVE” / “AIFF”
             / “PCM” / “X509” / “PGP”
```

And yes, of course, the formal grammar again conflicts with the textual description. Section 2.1.2 explicitly exemplifies a key-less `ENCODING` parameter (`QUOTED-PRINTABLE`) just after the passage quoted above:
> For example a complete property parameter specification might be:
> ```
> NOTE;ENCODING=QUOTED-PRINTABLE:Don’t remember to order Girl=
>   Scout cookies from Stacey today! //Full property parameter expression
> ```
> A valid short version of the same property parameter specification might be:
> ```
> NOTE;QUOTED-PRINTABLE:Don’t remember to order Girl=
>   Scout cookies from Stacey today! //Full property parameter expression
> ```

And in section 2.6.3 another key-less `ENCODING` parameter (`BASE64`) is exemplified:
> The following example shows the digtial sound representation and INLINE value:
> ```
> SOUND;WAVE;BASE64:
> 	UklGRhAsAABXQVZFZm10IBAAAAABAAEAESsAABErAAABAAgAZGF0YesrAACAg4eC
> 	eXR4e3uAhoiIiYmKjIiDfnx5eX6CgoKEhYWDenV5fH6BhISGiIiDfHZ2eXt/hIiK
> 	jY2IhH12d3Vyc3uDiIiFf3l7fn18eXl+houFf319fnyAgHl5eoCIiISChIeAfnt2
> 	...
> ```

A writer seeking compatibility with other readers should use the formal grammar referenced above, i.e. **only produce key-less `TYPE` parameters** (and skip the `[ws]`s). A lenient reader should instead use this following definition of `param`, which also **allow decoding of predefined stand alone `VALUE` and `ENCODING` parameter values**:
```
param = “TYPE”     [ws] “=“ [ws] ptypeval
      / “VALUE”    [ws] “=“ [ws] pvalueval
      / “ENCODING” [ws] “=“ [ws] pencodingval
      / “CHARSET”  [ws] “=“ [ws] charsetval
      / “LANGUAGE” [ws] “=“ [ws] langval
      / “X-” word  [ws] “=“ [ws] word
      / knowntype
      / “INLINE” / “URL” / “CONTENT-ID” / “CID”
      / “7BIT” / “8BIT” / “QUOTED-PRINTABLE” / “BASE64”
```
When parsing vCard parameters and determining the parameter key from a standalone parameter value, readers should also consider mixed value casing as per the [notes on parameter value case insensitivity](#case-sensitivity).

## Folding


## Nested vCards
* `a vCard can include other, nested vCard objects` (sec. 2)

## Non-standard Properties and Parameters
* Vendor-specific extension names SHOULD be prefixed with a vendor identification sub-string, e.g. `X-ABC-` for an extension created by the ABC organization. (sec. 5)

## Miscellaneous
* Date and time format: ISO 8601 (sec. 1.2)

[spec]:          https://github.com/mangstadt/ez-vcard/blob/master/docs/vcard-21.pdf
[versit]:        https://en.wikipedia.org/wiki/Versit_Consortium
[bnf]:           https://tools.ietf.org/html/rfc822#section-2
[langTagCasing]: https://tools.ietf.org/html/rfc1766#section-2
[charsetCasing]: https://tools.ietf.org/html/rfc1521#section-7.1.1
[rfc2425]:       https://tools.ietf.org/html/rfc2425#section-5.8.2
[mimeRef]:       https://tools.ietf.org/html/rfc6350#section-10.1