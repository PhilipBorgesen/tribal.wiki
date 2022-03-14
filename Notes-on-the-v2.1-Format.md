v2.1 is the oldest of the published [vCard](./vCard:-An-Overview) formats, dating back to September, 1996 where the [vCard: The Electronic Business Card][spec] specification was published by the [versit Consortium][versit]. Old cellphones and PDAs are likely to communicate contact information in this format, and so is Microsoft-based products such as Outlook.

The specification itself has several weak points, incl. inconsistencies and what appears to be contradictions, especially between its textual description and formal grammar. Below is an analysis of how to interpret these inconsistencies and a highlight of interesting v2.1 features. Unless otherwise stated all section references will be to the v2.1 specification mentioned above while emphasis in block quotes will be added to point out passages of interest.

### Contents
1. [Identification](#identification)
   1. [File extension and media type](#file-extension-and-media-type)
   2. [Number of vCards in a stream](#number-of-vcards-in-a-stream)
   3. [Special treatment of delimiters](#special-treatment-of-delimiters)
   4. [Final END:VCARD is optional](#final-endvcard-is-optional)
2. [Identifiers](#identifiers)
   1. [Case sensitivity](#case-sensitivity)
   2. [Custom identifiers & values](#custom-identifiers--values)
3. [Groups](#groups)
   1. [Number of groups](#number-of-groups)
   2. [Group semantics](#group-semantics)
4. [Parameters](#parameters)
   1. [Extra parameter whitespace](#extra-parameter-whitespace)
   2. [Semicolon escapes in parameter values](#semicolon-escapes-in-parameter-values)
   3. [Key-less parameters](#key-less-parameters)
5. [Encoding](#encoding)
   1. [Default encoding: 7-bit](#default-encoding-7-bit)
   2. [Do not use redundant encodings](#do-not-use-redundant-encodings)
   3. [8-bit encoded values are allowed](#8-bit-encoded-values-are-allowed)
   4. [Analysis of the 7-bit encoding](#analysis-of-the-7-bit-encoding)
   5. [Analysis of the 8-bit encoding](#analysis-of-the-8-bit-encoding)
   6. [Analysis of the quoted-printable encoding](#analysis-of-the-quoted-printable-encoding) 
   7. [Analysis of the base64 encoding](#analysis-of-the-base64-encoding) 
   8. [Dealing with inconsistent encoding restrictions](#dealing-with-inconsistent-encoding-restrictions)
   9. [Selecting an encoding](#selecting-an-encoding)
6. [Character Sets](#character-sets)
   1. [Default character set: ASCII](#default-character-set-ascii)
   2. [How do you specify the character set for a single property value?](#how-do-you-specify-the-character-set-for-a-single-property-value)
   3. [On which properties may the `CHARSET` parameter be used?](#on-which-properties-may-the-charset-parameter-be-used)
   4. [Which character sets may a writer use for property values?](#which-character-sets-may-a-writer-use-for-property-values)
   5. [Which character sets should a reader support?](#which-character-sets-should-a-reader-support)
7. [Values](#values)
   1. [Default language: American English](#default-language-american-english)
   2. [May all property values be stored externally?](#may-all-property-values-be-stored-externally)
   3. [Formatted value newline: CRLF](#formatted-value-newline-crlf)
   4. [Nested vCards](#nested-vcards)
8. [Compound Values](#compound-values)
   1. [Semicolons in compound values](#semicolons-in-compound-values)
   2. [Exclusion of compound value components](#exclusion-of-compound-value-components)
   3. [Does the `VALUE` parameter work with compound values?](#does-the-value-parameter-work-with-compound-values)
   3. [How does the `ENCODING` parameter work with compound values?](#how-does-the-encoding-parameter-work-with-compound-values)
   4. [What is the `“\” CRLF` component production?](#what-is-the--crlf-component-production)
9. [Folding](#folding)
   1. [What is the purpose of folding?](#what-is-the-purpose-of-folding)
   2. [Lines are delimited, not terminated](#lines-are-delimited-not-terminated)
   3. [How do you actually fold/unfold?](#how-do-you-actually-foldunfold)
   4. [Can delimiters be folded?](#can-delimiters-be-folded)
   5. [Can property names be folded?](#can-property-names-be-folded)
   6. [Can quoted-printable encoded values be folded?](#can-quoted-printable-encoded-values-be-folded)
   7. [When should a property be folded?](#when-should-a-property-be-folded)
   8. [When should a property NOT be folded?](#when-should-a-property-not-be-folded)
   9. [I want to fold, but there is no whitespace...](#i-want-to-fold-but-there-is-no-whitespace)

## Identification
### File extension and media type
* Suggested file extension: `.vcf` (sec. 4.1; exemplified by sec. 3.1.1 and 3.1.2).
* The suggested media types `text/x-vcard` (sec. 3.1.2) and `application/directory` (sec. 3.1.3) are outdated; **`text/vcard` should be used instead**.

The `application/directory` media type mentioned in sec. 3.1.3 is from [the second public draft][rfc2425-draft01] of RFC 2425.
By [the fifth draft][rfc2425-draft04] the media type had been changed to `text/directory` and an `application/directory` media type was never registered.
In 2011 the `text/x-vcard` and `text/directory` media types were [deprecated by RFC 6350][mimeDeprecation] in favor of `text/vcard`.

### Number of vCards in a stream
According to the formal grammar (sec. 2.9) a vCard file may only contain a single vCard:
```
wsls       = 1*(SPACE / HTAB / CRLF)
vcard_file = [wsls] vcard [wsls]
```
This conflicts with the rest of the specification which numerous times declares that **a data stream may contain multiple vCards**.
Here is the definition of a data stream from section 1.1 which implies that multiple vCards may be stored in the same file:
> **A vCard is a data stream consisting of one or more vCard objects.** The individual vCard definitions can be identified and parsed within the datastream. **The vCard data stream may exist as a persistent form in a file system**, document management system, network connection between two network endpoints, **or in any other digital transport that has an abstraction of a stream of bytes**.

And here is an explicit requirement that readers should handle multi-vCard data streams (sec. 2.1.4.1):
> The vCard data stream can consist of multiple vCard objects.
> **The vCard data stream can, sequentially, contain one or more vCard objects.**,
> In addition, the vCard data stream can contain a property whose value is a nested vCard.
> In both of these cases, each vCard object will be delimited by the vCard Delimiters.
> **The vCard Reader conforming to this specification must be able to parse and process any of these combinations of vCard Groupings.**

In conclusion, a vCard writer aiming for maximum compatibility should as per the formal grammar **only write a single vCard to individual data streams**, while a vCard reader should **expect multiple vCards to have been concatenated into a single vCard stream** as per this modified grammar:
```
vcard_file = [wsls] vcard *([wsls] CRLF [wsls] vcard) [wsls]
           ; CRLF-separated instances of vcard and/or vcard_file.
           ; CRLF is the property delimiter (sec. 2.1.3).
```

### Special treatment of delimiters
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

It is also noteworthy that in contrast to later specifications, the v2.1 specification never mentions `BEGIN:VCARD` and `END:VCARD` as anything but delimiters, i.e. they are _not_ properties. Since [folding only seems to be specified for properties](#can-delimiters-be-folded) (sec. 2.1.2, and sec. 2.9: "these (items, red.) may be “folded”"), **a writer should never fold the `BEGIN` and `END` delimiters of a v2.1 vCard, nor use other property features such as case insensitivity, groups, or parameters**. A lenient reader may however choose to treat delimiters as properties and handle them as such with special support for the potential extraneous whitespace; see also the updated `vcard_file` definition in [previous section](#number-of-vcards-in-a-stream).

The recommended formal grammar for writing vCards leaves out superfluous whitespace:
```
vcard      = “BEGIN:VCARD” CRLF
             items
             “END:VCARD”
vcard_file = vcard *(CRLF vcard) [CRLF]
```
Note that each `item` of `items` itself ends with a CRLF, and while vCards and their properties are described as delimited—not terminated—by CRLF (sec. 2.1.3) the formal grammar allows either. It is not clear whether inclusion or exclusion of a terminating CRLF leads to better compatibility. While a terminating CRLF aligns with the formal grammar of later vCard versions, potentially allowing simple v2.1 vCards to be read by more implementations, it could also cause problems with v2.1 implementations that strictly adhere to section 2.1.3. The safest bet may be to mimic Outlook and **include a terminating CRLF**.

### Final END:VCARD is optional
**vCards may be terminated abruptly by end-of-file** rather than a `END:VCARD` delimiter (sec. 2.1.1):
> **The vCard object is terminated with either the logical end of the data stream** or the appearance of the End vCard Delimiter as the first character on a line:
>
> `END:VCARD`

Although technically optional, a vCard writer should always write the `END:VCARD` delimiter for the sake of compatibility.

## Identifiers
### Case sensitivity
The specification only mentions case sensitivity twice (sec. 2.1.2, 2.9):
> The specification of property names and property parameters is case insensitive.

> All literal property names are valid as upper, lower, or mixed case.

The immediate take-aways are that **property names are case insensitive** and that **the default case sensitivity of groups and values is undefined** — noteworthy, as later versions explicitly specify groups as being case insensitive.
It is not an issue that property values have no default case sensitivity specified as a reader generally has no reason to compare them, and when it has, the casing rules will be given by the property type.
The lack of casing rules for groups means that **only groups with identical names can be considered equal** and **only groups with different names, casing aside, can be considered unequal** — anything in-between is undetermined.

As for the parameter casing rules it seems that both **parameter keys and values are case insensitive**. The expression "property parameters" is only used twice in the specification, the other being four lines earlier in the described form of a property (sec. 2.1.2):
> PropertyName [‘;‘ PropertyParameters] ’:‘ PropertyValue

"PropertyParameters" matches the `paramlist` rule of the formal grammar (sec. 2.9) which encompasses both parameter keys and values, and it also aligns with the textual description of "property parameter expressions" given later in section 2.1.2:
> **Property parameter expressions are delimited from the property name with a Semi-colon
> character** (ASCII 59). A Semi-colon in a property parameter value must be escaped with a
> Backslash character (ASCII 92). **The property parameter expressions are specified as
> either a name=value or a value string.** The value string can be specified alone in those
> cases where the value is unambiguous.

That both parameter keys and values are case insensitive is not insensible:
* The parameter keys serve as identifiers just as the case insensitive property names do, and each predefined identifier can uniquely be distinguished from every other irrespective of their casing.
* Of all the v2.1 parameters specified, the values for the `ENCODING`, `VALUE` and `TYPE` parameters are all predefined with no risk of ambiguity in the event of mixed casing.
As for the `LANGUAGE` and `CHARSET` parameters, values are specified as "consistent with RFC 1766" (sec. 2.1.7) and as "any character set registered with the Internet Assigned Numbers Authority (IANA)" (sec. 2.1.6). Coincidentally, [RFC 1766 language tags are case insensitive][langTagCasing] and [so are IANA charset identifiers][charsetCasing].

For maximum compatibility with other implementations, **a writer should stick to outputting property names, parameter keys and parameter values in their canonical form**, i.e. in uppercase for those declared by the vCard specification; this is what most writers do.
Additionally **different casings of the same group name should not be used**, neither for the same nor different groups.
A lenient reader should recognize and handle property and parameter identifiers no matter their casing. If comparison of group identifiers becomes a necessity for a reader, case-insensitive comparison will yield consistent results no matter what version the vCard is converted to.

### Custom identifiers & values
The specification specifies a number of predefined names for properties and parameters that one may use. It also allows custom groups, properties, and parameters to be declared, loosely defining their names as "strings" (sec. 2.1.4.2, 2.8.1). So which characters may these "strings" contain?

Here is an overview based on the formal grammar in section 2.9:
```
word            = <any printable 7bit us-ascii except []=:., >
group           = word
extension-value = word          ; the value of a custom parameter
extension       = “X-” word
                ; custom, non-standard properties and parameters
                ; also non-standard values of standard parameters
```
Looking at the definition of `word`, one may doubt whether space is included in the definition or not. For the syntax to stay unambiguous however, space must be excluded; if not, one cannot differentiate a leading or ending space in a parameter value from [additionally inserted parameter whitespace](#extra-parameter-whitespace), and a group starting with space would make its content line indistinguishable from a folded continuation of the previous value. It also makes sense that space is excluded given that horizontal tabs are.

The expanded definition of `word`, which any reader must be able to handle, thus appears to be any combination of ``!"#$%&'()*+-/0123456789<>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ\^_`abcdefghijklmnopqrstuvwxyz{|}~;``. Unfortunately such an inclusion of special symbol characters leads to encoding complications, in this case due to the `\` and `;` characters:
* [A raw parameter value ending with an `\` requires special encoding care](#semicolon-escapes-in-parameter-values) in order not to create an unintended escape sequence.
* A raw parameter value cannot contain the sequence `\;` as that would be unescaped to a single semicolon.
* Property and parameter names cannot include `;` as that would be ambiguous with the parameter delimiter; they _may_ however contain and end with `\` as the parameter delimiter cannot be escaped outside parameter values.
* Although not ambiguous, group names _should not_ contain `;` as simple readers could parse that as the separator between the property name and parameters. A sophisticated reader can handle this case correctly by detecting the presence of `.` at a later, otherwise illegal position; see the comment on handling `.` further below.

For best compatibility it is recommended for vCard producers to **limit group, property, and parameter names to the ASCII letters (`a-z`, `A-Z`), digits (`0-9`), and dashes (`-`)** as defined by the [later vCard specifications][rfc2425]. This avoids most of the complications listed above and allows round-trip conversions with other vCard versions.

While `[]= .,` are not allowed by `word`, lenient readers should handle those gracefully anyway:
* No complications arise from accepting `[`, `]`, or `,`.
* Space can unambiguously be handled as long as [parameter keys and values do not start or end with it](#extra-parameter-whitespace) and the first identifier of a content line does not begin with it.
* `.` can unambiguously be handled in group names and in parameters that follow the first parameter key/value separator. To support `;` in group names **a `.` anywhere before the first parameter key/value separator must parse as the continuation of the group name to at least that point**; a `.` anywhere beyond that point carries no delimiter significance.
* `=` can unambiguously be handled outside parameter names, although for group identifiers an earlier `;` must not occur. The latter is important when `.` also is accepted in identifiers.

While a lenient reader also unambiguously could parse identifiers containing non-printable characters, the security implications of such behavior should carefully be considered; failing parsing of such illegal characters may be the safer choice with only a slim impact on interoperability, if any.

Finally also note that section 2.8.1 explicitly specifies the extension prefix `X-` as capitalized, which is another reason to always [encode property names in uppercase](#case-sensitivity). **The specification also recommends extensions to include a vendor prefix** in order to "facilitate readability of the extensions and minimize possible collision of names between different vendors" (sec. 2.8.1). Section 5 exemplifies these prefixes:
> It is requested that any vendor-specific extensions include the vendor identification sub-string in the extension name. **For example, the extension name _X-ABC-_ for an extension created by the ABC organization.**

## Groups
### Number of groups
Section 2.1.2 says:
> The property name, along with **an optional grouping label**, must appear as the first characters on a line.

This clearly indicates that a property can be prefixed with a _single_ group name, something which the definite nouns of section 2.1.4.2 support:
> A _Property Grouping_ is the definition of a method for specifying a collection of related
> properties within a vCard object. There is no requirement on a vCard reader that it preserve **the
> property group name**. However, the vCard reader is required to preserve the grouping of the
> properties.
>
> **The Property Grouping is identified by a character string prefix to the property name**; separated by the Period character (ASCII decimal 46).

The formal grammar (sec 2.9) however differs with its `groups` definition which indicates that multiple groups may be assigned to a single property:
```
groups = groups “.” word
       / word
```
A lenient reader could decide to support the formal grammar definition but in practice it appears no implementation in use generates multi-group properties. It should therefore be safe for both readers and writers to **only support one group identifier per property**, which simplifies the data model and improves interoperability with later vCard versions.

### Group semantics
**Group names carry no meaning in themselves** and implementations are free to rename group names as they wish, as long as the member properties stay the same (sec. 2.1.4.2):
> _A Property Grouping_ is the definition of a method for specifying a collection of related properties within a vCard object. **There is no requirement on a vCard reader that it preserve the property group name. However, the vCard reader is required to preserve the grouping of the properties.**

Since [the case sensitivity of groups is unspecified](#case-sensitivity), care must be taken when renaming groups: **Identical group identifiers must be renamed the same and each unique casing variation must remain a unique casing variation of the renamed name**. Given the groups `XX` and `xx`, if `XX` is renamed to `YY` then `xx` must be renamed to one of `yy`, `Yy`, or `yY`. Changing `xx` to `YY` will change the meaning for case-sensitive readers; letting `xx` be a non-`yy` casing variation will change the meaning for case-insensitive readers.

Unlike later specifications, grouping a `NOTE` property with other properties carry the semantic meaning of that note/comment pertaining to those properties (sec. 2.6.1). The introduction of section 2 even gives an example:
> For example, the properties for a telephone number and comment can be grouped in order to preserve the coupling of the annotation with the telephone number.

## Parameters
### Extra parameter whitespace
According to the formal grammar (sec. 2.9) **extra whitespace may surround each individual parameter key and value**, except after the final parameter value:
```
ws        = 1*(SPACE / HTAB)
params    = “;” [ws] paramlist
paramlist = paramlist [ws] “;” [ws] param
          / param
param     = “TYPE”     [ws] “=“ [ws] ptypeval
          / “VALUE”    [ws] “=“ [ws] pvalueval
          / “ENCODING” [ws] “=“ [ws] pencodingval
          / “CHARSET”  [ws] “=“ [ws] charsetval
          / “LANGUAGE” [ws] “=“ [ws] langval
          / “X-” word  [ws] “=“ [ws] word
          / knowntype
```
A reader should be able to handle these, while a writer should abstain from outputting these unless to handle certain [edge](#semicolon-escapes-in-parameter-values) [cases](#i-want-to-fold-but-there-is-no-whitespace).

### Semicolon escapes in parameter values
Section 2.1.2 states that "a Semi-colon in a property parameter value must be escaped with a Backslash character (ASCII 92)". This differs from later specifications, which only allow semicolons inside quoted parameter values.
Notably the specification does not specify any escape mechanism for backslashes, meaning **a naturally occurring `\` at the end of a parameter value will escape any `;` parameter separator that directly follows**, corrupting the two involved parameters.

There are two ways to handle this situation for a writer:
1. If only one parameter value ends with `\`, position that parameter as the last parameter of the property, just before the `:` value separator. This is the preferred solution as it will work with readers unaware of inter-parameter whitespace. Note that `:` is not allowed in parameter values and thus has no escape sequence.
2. If the parameter is _not_ the last parameter, instead insert a space (or horizontal tab) after the parameter value, thus breaking the escape sequence that otherwise would form. [This is allowed](#extra-parameter-whitespace) by the formal grammar (sec. 2.9) for all parameters but the last.

### Key-less parameters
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

Yet again the formal grammar conflicts with the textual description, which in section 2.1.2, just after the passage quoted above, explicitly exemplifies a key-less `ENCODING` parameter (`QUOTED-PRINTABLE`):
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
>     UklGRhAsAABXQVZFZm10IBAAAAABAAEAESsAABErAAABAAgAZGF0YesrAACAg4eC
>     eXR4e3uAhoiIiYmKjIiDfnx5eX6CgoKEhYWDenV5fH6BhISGiIiDfHZ2eXt/hIiK
>     jY2IhH12d3Vyc3uDiIiFf3l7fn18eXl+houFf319fnyAgHl5eoCIiISChIeAfnt2
>     ...
> ```

A writer seeking compatibility with other readers should use the formal grammar referenced above and **never leave out a parameter key**, except maybe for `TYPE` parameters.
A lenient reader should instead use the following definition of `param` which also **allow a parameter to be decoded from predefined `VALUE` and `ENCODING` parameter values**:
```
param = “TYPE”     [ws] “=“ [ws] ptypeval
      / “VALUE”    [ws] “=“ [ws] pvalueval
      / “ENCODING” [ws] “=“ [ws] pencodingval
      / “CHARSET”  [ws] “=“ [ws] charsetval
      / “LANGUAGE” [ws] “=“ [ws] langval
      / “X-” word  [ws] “=“ [ws] word
      / knowntype
      / “INLINE” / “URL” / “CONTENT-ID” / “CID”          ; VALUE values
      / “7BIT” / “8BIT” / “QUOTED-PRINTABLE” / “BASE64”  ; ENCODING values
```
Readers should also consider [the possibility of a parameter value being in mixed casing](#case-sensitivity) when using it to determine an implicit parameter key.

## Encoding
### Default encoding: 7-bit
v2.1 vCards are by default encoded as [7-bit](#analysis-of-the-7-bit-encoding) clear-text ASCII which groups, property names and parameters are [restricted to](#custom-identifiers--values) (sec. 2.1.5, 2.9).
By setting the `ENCODING` parameter accordingly the encoding of inline property values may be changed to either full [8-bit](#analysis-of-the-8-bit-encoding), [quoted-printable](#analysis-of-the-quoted-printable-encoding), or [base64](#analysis-of-the-base64-encoding) as defined by the vCard specification.

**vCards may also be defined and exchanged using other encodings than 7-bit** (sec. 2.1.5):
> Some transports (e.g., MIME based electronic mail) may also provide an encoding property at
> the transport wrapper level. This property can be used in these cases for transporting **a vCard
> data stream that has been defined using a default encoding other than 7-bit** (e.g., 8-bit).

Note that such override changes the encoding of the entire vCard, not just the property values.
In MIME based email for example a `Content-Transfer-Encoding` property of `base64` implies that a vCard message part must be base64 decoded in its whole before it can be parsed.
Similarly a `quoted-printable` transport encoding means that the message part must be quoted-printable decoded before further interpretation.

While an 8-bit transport level encoding property in principle makes all `ENCODING=8BIT` parameter declarations superfluous, such transport level specification should not be relied upon for correct parsing. With no way to record the default override inside a vCard data stream the information is at risk of becoming lost.
Instead **writers should stick to 7-bit as the default encoding and override it explicitly on a property basis**.
On the other hand **lenient readers should be prepared to accept 8-bit encoded vCards without explicit overrides**, recognizing implicit overrides from the presence of 8-bit octets and assigning meaning to them according to specified `CHARSET` parameters, associated property types, and educated guesses.

Finally while not mentioned by the textual description, according to the formal grammar (sec. 2.9) **the encoding of property values may also be specified as 7-bit explicitly**, meaning a transport level encoding overwrite can be reverted for an individual property value:
```
pencodingval = “7BIT” / “8BIT” / “QUOTED-PRINTABLE” / “BASE64” / “X-” word
```

### Do not use redundant encodings
Even though the `ENCODING` parameter may be used on any property (sec. 2.1.5) **there are good reasons for a vCard writer not to specify an `ENCODING` parameter when the default suffices**: Any unnecessary override is unexpected, and any unexpected parameterization may cause a naive reader to fail.
One can easily imagine that a reader will have problems determining the version of a vCard if its `VERSION` property has been specified as `VERSION;ENCODING=BASE64:Mi4x`, or even `VERSION;ENCODING=7BIT:2.1` if the reader merely scans for the plain string `VERSION:2.1`.

### 8-bit encoded values are allowed
While 8-bit encoding clearly is supported as a valid `ENCODING` parameter option by both the textual description (sec. 2.1.5) and formal grammar (sec. 2.9), curiously the formal grammar does not list 8-bit data as actual permissible _values to be set_:
```
value = 7bit / quoted-printable / base64
```
Since `ENCODING=8BIT` otherwise would have no use, the most simple explanation is that **the formal grammar for values is incomplete and should include `8bit`**:
```
value = 7bit / 8bit / quoted-printable / base64
```
Further arguments in favor of this include that the `8bit = <MIME RFC 1521 8-bit text>` rule as written otherwise has no use, and that no other obvious use case exists for it.

The `7bit`, `8bit`, `quoted-printable`, and `base64` rules appear in that consecutive order within the grammar, right after the `value` rule. The other encoding rules are _only_ used by the `value` rule, and the order is the same as the corresponding `ENCODING` options given by the `pencodingval` rule.
This indicates that the encoding rules organizationally belong together and makes it less likely that the `8bit` rule was intended for any other purpose but as a part of the `value` rule.

### Analysis of the 7-bit encoding
The specification defines the 7-bit encoding in the formal grammar (sec. 2.9) as follows:
```
7bit = <7bit us-ascii printable chars, excluding CR LF>
```
In other words **7-bit values are restricted to contain only octets in the hexadecimal range `20`–`7E`**, bounds included, corresponding to the ASCII characters `a–z`, `A–Z`, `0–9`, ``!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~``, and space.

There are two important things to notice:
1) While 7-bit values are limited to printable ASCII characters, **this does not mean that the character set also will be ASCII**. The [ISO/IEC 646][iso646] set of standards for example specify a multitude of 7-bit ASCII variants with certain code points representing other characters, while [UTF-7][rfc2152] encodes Unicode text using only ASCII characters.
2) **Horizontal tabs are not allowed** since those are non-printable control characters, essentially limiting [folding](#how-do-you-actually-foldunfold) of 7-bit values to where space occurs. If horizontal tabs are needed, another `ENCODING` such as `QUOTED-PRINTABLE` must be specified.

A curious thing to notice about the definition is its redundant `printable chars, excluding CR LF` wording: Being non-printable characters, CR and LF are already excluded by the first condition, making `excluding CR LF` superfluous. With no reasonable alternative apparent the best interpretation appears to be that of emphasis; a reminder that [formatted newlines must be encoded using quoted-printable or base64](#formatted-value-newline-crlf).

### Analysis of the 8-bit encoding
The specification defines the 8-bit encoding in the formal grammar (sec. 2.9) as follows:
```
8bit = <MIME RFC 1521 8-bit text>
```
RFC 1521 in turn contains the following 8-bit encoding definition ([RFC 1521, sec. 5][8bit]):
> **"8bit" means that the lines are short, but there may be
>      non-ASCII characters (octets with the high-order
>      bit set).**
>
> "Binary" means that not only may non-ASCII characters
>      be present, but also that the lines are not
>      necessarily **short enough for SMTP transport**.
>
> **The difference between "8bit" (or any other conceivable bit-width
> token) and the "binary" token is that "binary" does not require
> adherence to any limits on line length or to the SMTP CRLF semantics,
> while the bit-width tokens do require such adherence.**

Since "the SMTP CRLF semantics" is to terminate SMTP commands and message data with CRLF ([RFC 2821, sec. 2.3.7][smtpLines]), it follows that **an 8-bit encoded value can be any sequence of octets that does not not contain CRLF**, i.e. octet sequence `0D` `0A`. This aligns with the vCard specification that similarly forbids CRLFs from being embedded directly into values (sec. 2.1.3).

As for how short a "short line" is, RFC 1521 only ever discusses 8-bit encoded values in the context of mail transport (specifically SMTP) where the maximum line length is 1000 octets ([RFC 1521, sec. 5][max1000], clarified by [RFC 1426, sec. 4][max1000-2]). In the context of a vCard transmitted outside of email it is unclear whether 8-bit values have to adhere to any line limits, although the lack of a line limit for the `7bit` literal (sec. 2.9) speaks in favor of none.

The vCard specification itself states that it "can be used in environments which are constrained to [...] short line lengths" (sec. 1.1) but only explicitly specifies a 75 characters limit for quoted-printable encoded values (sec. 2.1.3). As a result the only guideline that can be derived is that a line length of no more than 75 characters should allow data to be consumed by even the most line length constrained implementations.

In conclusion **the maximum length for a valid 8-bit value is uncertain**, meaning **lenient readers should accept vCard data irrespective the length of its lines**. For compatibility it is suggested that **writers restrict themselves to [75 characters per line](#when-should-a-property-be-folded)** no matter the encoding of those lines.

### Analysis of the quoted-printable encoding
The specification defines the quoted-printable encoding in the formal grammar (sec. 2.9) as follows:
```
quoted-printable = <MIME RFC 1521 quoted-printable text>
```
Consulting [RFC 1521, section 5.1][qp] one finds a reasonable, clear specification of quoted-printable, which readers are referred to. Readers may also wish to **consult [RFC 2045, section 6.7][updatedQp] which provides an equivalent but slightly clearer specification of the quoted-printable encoding** in addition to guidance on how to handle illegal sequences.

Sadly compliance is not as simple as following the quoted-printable specification; the unfolding mechanism causes confusion, and the vCard specification provides additional, partially conflicting requirements in section 2.1.3:
> For example, in the Quoted-Printable encoding the **multiple lines of formatted text are separated with a
> Quoted-Printable CRLF sequence of “=0D” followed by “=0A” followed by a Quoted-Printable softline break
> sequence of “=“**. Quoted-Printable lines of text must also be limited to **less than 76 characters**. The 76
> characters does not include the CRLF (RFC 822) linebreak sequence. For example a multiple line LABEL
> property value of:
>
>     123 Winding Way
>     Any Town, CA 12345
>     USA
>
> Would be represented in a Quoted-Printable encoding as:
>
>     LABEL;ENCODING=QUOTED-PRINTABLE:123 Winding Way=0D=0A=
>       Any Town, CA 12345=0D=0A=
>       USA

The first thing to notice is how the above conflicts with rule #1 and #4 of the quoted-printable specification, which explicitly state that formatted newlines must be expressed as unencoded CRLFs. The detour of encoding CRLFs as `=0D=0A` is critical for vCards to avoid ambiguity but it means that **encoding text values using a third-party quoted-printable implementation likely will produce incompliant results**.

The second thing to notice is how **the vCard specification forces a soft line break (`=` followed by CRLF) after each encoded line break**, something that the quoted-printable specification does not. While this requirement enhances the readability to the benefit of humans, on the downside it yet again reduces the likelihood that a third-party encoder successfully can be used.
[There](        https://github.com/horde/turba/blob/ab9cb5243961853b2c72d27cc560836a80f30dc0/doc/vcf/dimitris.vcf)
[are](          https://www.cbre.co.jp/api/sitecore/Vcard/GetVcf?id=5bc19a27-11b1-4c3d-89f1-84d85159fd69)
[many](         https://www.mcguirewoods.com/vcard.txt?id={CBAB7496-79B7-4DAA-9EE0-A5F9A34AC37C})
[examples](     https://www.weltman.com/People-Charles-G-Pona/vcard)
[of](           http://kultur.net/vcard/390)
[vCards](       https://www.vsdk-mollusca.org/vcardMedlem.asp?ID=184)
[that](         http://lavinboehm.com/vcard-display.asp?X=0&VCID=2)
[are](          https://fmforums.com/topic/23630-how-to-import-vcf-files/?tab=comments#comment-106265)
[incompliant](  https://android.googlesource.com/platform/frameworks/native/+/6f85953/vcard/tests/res/raw/v21_complicated.vcf)
[with](         https://github.com/freedesktop/SyncEvolution-syncevolution/blob/master/test/testcases/vcard21.vcf#L20)
[this](         https://github.com/mangstadt/ez-vcard/blob/48b763d473ca7faa40508d51bc34111c1c45d79d/src/test/resources/ezvcard/io/text/outlook-2003.vcf#L1)
[requirement](  http://www.gazeboinn.com/index.php?option=com_contact_enhanced&task=vcard&contact_id=1&format=raw&tmpl=component).

The third thing to notice is how the vCard specification tightens the quoted-printable line length limit of "no more than 76 characters" to be "less than 76 characters", one character shorter. There does not seem to be any advantages of going this route, only complications, but at least it is in compliance with the quoted-printable specification.

The fourth thing to notice is that the example is wrong: No matter how you encode or fold the value, one cannot freely insert whitespace after encoded line breaks as those will end showing up in the decoded value. This leads to the question of whether quoted-printable values are split over multiple physical lines using folding, the quoted-printable soft line break technique, or a combination of the two. While the vCard specification does not state either directly there are strong indications that **quoted-printable values are _not_ folded but split over multiple lines using soft line breaks alone**:

* Formatted newlines in text rarely occur before a horizontal tab or space, which is required to fold. Since one cannot freely insert additional whitespace to make a fold possible, a fold generally cannot be used to create the CRLF of the soft line break that is mandated when encoding a formatted line break. This means that soft line breaks must constitute their own independent line splitting technique capable of introducing CRLF sequences, at least when encoding formatted newlines.

* All quoted-printable examples in the specification use soft line breaks when splitting content lines across physical lines, even when no formatted line break demands it (sec. 2.1.2, 2.6.1). This indicates that soft line breaks always are involved when splitting quoted-printable data into shorter lines.

* Unfolding quoted-printable data may corrupt it: Rule #3 and #5 of the quoted-printable specification instructs that "when decoding a Quoted-Printable body, any trailing white space on a line must be deleted" while "an equal sign as the last character on a encoded line" indicates "a non-significant ('soft') line break" to be removed. If quoted-printable encoded values are unfolded before they are decoded, line delimiters that follow whitespace will be discarded, disrupting the quoted-printable decoder from acting in accordance with the above two rules. For example the quoted-printable encoding of `\n 42` (`=0D=0A=\r\n 42`) would unfold to `=0D=0A= 42`, which incorrectly would become `\n= 42` when decoded. Unfolding after decoding would obviously also result in incorrect results, in this case ` 42`. This indicates that folding has no place when working with quoted-printable data and that soft line breaks are used exclusively.

* That folding and soft line breaks should work in tandem is further refuted by the three `LABEL` examples in section 2.3.2 and 2.3.2.1, which from their lack of initial space on continued lines clearly are not folded.

* There are no indications that unfolding and quoted-printable decoding were intended to work in tandem: The folding technique is borrowed from RFC 822 where it is used to split email header fields across multiple lines, whereas the quoted-printable encoding is from RFC 1521 and used to split email body data across multiple lines; the vCard specification is based on these two RFCs and neither it nor they mention _any_ interactions between folding and quoted-printable encoded text.

With the understanding that reconstruction of content lines depends on the encoding of their associated property values, v2.1 parsing turns out to be more challenging than that of later versions. While the non-value part of a property still may be folded at "higher-level syntactic breaks" in the parameter list (sec. 2.1.3), **detecting the end of a property value depends on the `ENCODING` parameter**: If it is present and set to `QUOTED-PRINTABLE` the value ends on the next line not ending in `=`, ignoring spaces and horizontal tabs that follow each of those `=`; if not the value ends right before the next line that does not start with a space or horizontal tab. As some implementations produce folded rather than soft line broken quoted-printable encoded values, a lenient reader may elect to treat either line signature as a continuation of a `QUOTED-PRINTABLE` encoded value.

A lenient reader may also elect to gracefully handle other invalid quoted-printable sequences under the philosophy that best guess decoding is better than aborting altogether. **Here is a list of suggestions on how to leniently decode quoted-printable encoded vCard values**:
* Accept quoted-printable data no matter the length of each individual line.
* Accept 8-bit values, encoded or not, even though octets larger than 127 are invalid.
* Accept `=` escapes even when the hexadecimal value is in (partial) lowercase; `=3d` is invalid but should be decoded as `=3D`.
* Decode `=` escapes with incomplete or non-hexadecimal values as literals. Examples:
  * `=1`, `=1G`, `="å` decodes to `=1`, `=1G`, `="å`.
  * `=1=24` decodes to `=1@`.
* Decode hard line breaks as soft line breaks when followed by a space or tab; this allows folded, non-soft line broken quoted-printable data to be handled gracefully.
* Decode a lone `=` at the end of data as a soft line break to be removed; a line terminator may have been lost in transit.
* Decode a `=` followed by horizontal tabs and/or spaces at the end of a line as a single soft line break (remove them with the CRLF); really this is just a reminder to fully implement rule #3 of the quoted-printable specification.

While producing quoted-printable values mostly just is following the quoted-printable specification with the vCard modifications in mind, when to produce soft line breaks requires more thought. Soft line breaks allow lines to be broken _anywhere_ and can thus produce more compact, more uniform output than folding allows, yet exploiting this flexibility comes with a compatibility cost.

When a faulty implementation unable to handle arbitrary soft line breaks encounters a non-fold line break it may believe the value to end there and incorrectly treat the remainder of the value as the start of a separate property. This will most likely result in a perceived syntax error and cause parsing of the entire vCard to be aborted.
If vCard producers instead **restrict soft line breaks to before a space or horizontal tab**, at least to the extent possible, soft line breaks becomes concealed as folds and large-scale syntax errors are avoided. Rather than failing parsing of the entire vCard in the example above, the quoted-printable value would be decoded with unintended `=`s mixed in, usually resulting in readable text; a much less severe error depending on context.

The readability of the text after unintended `=`s have been mixed in will however depend on the character set encoding: Single-byte encodings will be readable, while stateful, multi-byte, or variable-width encodings may have segments of garbled text. To minimize these garbled segments **soft line breaks should never be inserted between the bytes of multi-byte code units but be aligned with the code point boundaries**; when used with variable-width encodings such as UTF-8, Big5, Shift JIS, or [EUC][euc]-based encodings this will prevent formation of illegal sequences.

As a final note it should be mentioned that the quoted-printable example in section 2.6.1 of the specification seemingly shows that **the non-value parts of a property are included in the first line character count of that property's value**:
```
NOTE;ENCODING=QUOTED-PRINTABLE:This facsimile machine if operational=
 0830 to 1715 hours=0D=0A=
Monday through Friday. Call +1-213-555-1234 if you have problems=0D=0A=
with access to the machine.
```
Complete and syntactically correct, this example serves well as a closing example, showcasing how to use the encoding.

### Analysis of the base64 encoding
The specification defines the base64 encoding in the formal grammar (sec. 2.9) as follows:
```
base64 = <MIME RFC 1521 base64 text>
       ; the end of the text is marked with two CRLF sequences
       ; this results in one blank line before the start of the next property
```
Consulting [RFC 1521, section 5.2][base64] one finds a reasonable, clear specification of base64, which readers are referred to. For readers already familiar with base64 from either [RFC 4648][rfc4648] or its predecessor [RFC 3548][rfc3548], the key points and differences are:
* **Lines are limited to 76 characters, delimited by CRLF.**
* **Illegal characters are to be ignored when decoding base64 data.**
* The base64 alphabet is made up by ASCII characters `A-Z`, `a-z`, `0-9`, `+`, and `/`, in that order.
* `=` is used for padding; `=`s that occur illegally are to be ignored.
* [Formatted line breaks in text must be converted to CRLF before encoding](#formatted-value-newline-crlf).

The extra CRLF specified to occur at the end of base64 encoded data can mostly be ignored by readers as it fits both as part of the property delimiter (sec. 2.9, see the `items` rule) and as a character to be ignored inside base64 data. It does make the most sense to treat it as part of the property delimiter though as to not invalidate otherwise valid base64 data.

Lenient readers are also recommended to:
* **Accept base64 data no matter the length of each individual line.**
* Accept base64 data containing illegal character sequences by stripping those out, optionally raising a warning if non-whitespace characters were involved.

The fundamental recommendation for vCard producers is to adhere to the base64 encoding in its strictest form: Not to use characters outside the established alphabet and only to use `=` to produce correct paddings.
Producers should also [limit the line length of vCards to 75 characters](#when-should-a-property-be-folded) for uniformity with quoted-printable encoded values, indenting continued lines with space to create folds.

**A writer should make sure to terminate base64 encoded values with an extra CRLF** as required by the formal grammar (sec. 2.9) as [some readers rely on this][virginityB64] for detecting the end of the base64 encoding.
Curiously the existence of such readers indicates that [some people interprets that no folding is done when base64 encoding][b64noIndent] and that the base64 line length requirement is met by inserting plain CRLFs.
To handle vCards produced under that interpretation and still handle folded base64 values with no additional CRLF at the end **a lenient reader should treat colon-less content lines as a continuation of the previous value**.
The base64 alphabet does not include `:` so non-folded lines of base64 will not form properties.

### Dealing with inconsistent encoding restrictions
The vCard specification appears to impose arbitrary limitations on its encodings in regards to permitted octets and line lengths, with no rationale or intentions given.
For instance the [8-bit](#analysis-of-the-8-bit-encoding) encoding allows non-printable ASCII code units while the [7-bit](#analysis-of-the-7-bit-encoding) encoding defines no maximum line length.
Although one can wonder whether these differences were intentional, for the sake of compatibility producers should comply with their definitions as-is when it comes to [selecting an encoding](#selecting-an-encoding).

Lenient readers on the other hand should overall ignore the restrictions of the encodings, decoding values first into binary on a best-effort basis, then decoding text values further into a local character set (probably Unicode) using any declared `CHARSET`s, and finally [converting formatted newlines](#formatted-value-newline-crlf) as necessary.
Taking this decoding approach (or any functional equivalent) enables handling of text values encoded as `base64`, images encoded as `quoted-printable`, or even arbitrary CRLF-free binary data included as `8bit`, none of which are incompliant with the specification as-is, although uncommon; it also leniently handles 8-bit data mislabeled as 7-bit.

### Selecting an encoding
There is no single correct way of encoding a vCard v2.1 property value as each encoding option comes with its own benefits and drawbacks in terms of human readability, compatibility, and compactness. Selecting an encoding is thus a matter of priorities.

When encoding text (non-binary data) the 7-bit encoding will generally yield the most compact, most compatible, and most human readable result and should therefore be preferred whenever possible. The 8-bit encoding is almost as good allowing support for a greater number of code points at the small cost of an explicit `ENCODING` parameter. If formatted line breaks are to be included however, a choice between base64 and quoted-printable must be made:

* In regards to human readability, quoted-printable is favorable in proportion to the ratio of printable ASCII code points used. When no printable ASCII code points are used like in Chinese texts, in terms of readability neither quoted-printable nor base64 has an edge over the other.

* In regards to compactness, quoted-printable is favorable insofar that about 5/6th or more of the text consists of printable ASCII or `09` (tab) code points, otherwise base64 will yield a more compact result.

* In regards to compatibility there should be no universal answer, yet quoted-printable appears to come out on top. While [quoted-printable soft line breaks may cause trouble for simple parsers](#analysis-of-the-quoted-printable-encoding) it is also the most common choice among vCard producers and what the specification exclusively showcases. **At the time of writing (July 2019) neither Google Gmail nor Apple Contacts were capable of handling text encoded as base64.**

While any of the four encodings in principle could be used to encode any value it appears that formally **only base64 and quoted-printable are supported for encoding binary data** (sec. 2.1.9): 
> The vCard format supports inclusion of binary information, such as computer graphic images, digital audio, or video graphic images. The binary information may either be referenced with a Uniform Reference Locator (URL) or placed inline in the vCard as the value of a property. **Inline binary information is included as a property value after being encoded into clear-text with a Base 64 (default) or Quoted-Printable encoding**

When it comes to encoding binary data, choosing an encoding boils down to many of the same arguments already discussed:

* When it comes to human readability, quoted-printable may be favorable if the binary data contains segments of ASCII text. For image and audio data, neither base64 nor quoted-printable offers any readability benefits.

* As for compactness, base64 will be favorable if at least 1/6th of the data are octets in the hexadecimal ranges `00`–`08`, `0A`–`1F`, `3D`, and/or `7F`–`FF`. Since these ranges account for 63% of all octets, in general base64 will yield the most compact results when dealing with binary data, especially images and audio.

* In regards to compatibility base64 is emphasized as the default encoding, is exclusively showcased by the specification, and the only binary encoding in widespread use. While both are stated as permissible, base64 is in clear favor when it comes to compatibility.

In summary, writers should generally:

* **Select the `7BIT` encoding for text containing only printable ASCII code points.** Do not specify `ENCODING=7BIT` explicitly when it is the default.
* **Select the `8BIT` encoding for text incompatible with `7BIT` yet void of `0D` `0A` octet sequences.**
* **Select the `QUOTED-PRINTABLE` encoding for text containing formatted line breaks.**
* **Select the `BASE64` encoding for binary data.**

## Character Sets
### Default character set: ASCII
v2.1 vCards are by default encoded as clear-text ASCII (sec. 2.1.6) which applies to all parts of a vCard, not just the property values.
The latter can be seen from section 2.1.6 (see excerpt below) and from section 2.9 which formally defines v2.1 vCards in terms of ASCII code units.
While the standard provides a means to [override the default character set for individual property values](#how-do-you-specify-the-character-set-for-a-single-property-value), there is no such mechanism for groups, property names, or parameters; [those are restricted to 7-bit ASCII](#custom-identifiers--values).

Still according to section 2.1.6, **a v2.1 vCard can be defined and exchanged using other character sets than ASCII**:
> Some transports (e.g., MIME based electronic mail) may also provide a character set property
> at the transport wrapper level. This property can be used in these cases for transporting a vCard
> data stream that has been defined using a default character set other than ASCII (e.g., UTF-8).

It is unclear which default character sets a lenient vCard reader should support.
At face value the excerpt could be taken to mean that vCards may be defined using any character set, but there are arguments against that:

1. The formal grammar defines a vCard in terms of ASCII code units. To be called a vCard, data must adhere to the formal grammar. If a vCard is transcoded into a different character set such that the glyphs are represented using different code units, then the transcoded data can no longer be called a vCard.

2. Section 2.1.6 only says that "any character set registered with the Internet Assigned Numbers Authority (IANA) can be specified by this property parameter", not that any character set may be used to define a vCard data stream.

3. The only example of a default override given by the specification is UTF-8 (sec. 2.1.6), a superset of the formal grammar. A vCard defined using UTF-8 can still abide to the formal grammar, and should do so.

4. There exist character sets which does not even have the capability of encoding key vCard characters such as the [colon][Latin-greek-1] or [ASCII letters][greek7].

5. Section 1.1 of the specification says that "the encoding of this specification can be used in environments which are constrained to 7-bit transfer encodings" but any vCard defined in a character set that utilizes the high bit for identifiers or delimiters cannot. The EBCDIC character pages are examples of this as all the ASCII letters are mapped to octets with the high bit set.

6. There is no evidence that vCards defined using non-ASCII characters ever have been in active use.

A more pragmatic interpretation is thus that **lenient vCard readers should be able to parse vCards defined with ASCII code units regardless of the default character set used**. They may parse vCard-like data in other character encodings as well but such support appears irrelevant.

Note that vCards defined in compliance with the formal grammar can be supported with little effort regardless of the actual character set used.
As the data remains the same structurally, a default override only changes which decoder to use for property values with no explicit `CHARSET` parameter, and being able to parse a vCard does not mean being able to decode and use its every property value.
A reader may safely ignore any property it does not use and it may raise an error upon accessing any value in a character set that it does not support.
After all the specification only requires conformant programs to support ASCII; any character set beyond that is optional (sec. 5).

___________________________________________________________________________
> **NOTE: Implementing a reader that supports any default character set**
>
> Because the character set may be overridden for individual properties a v2.1 vCard reader cannot simply transcode the whole data stream to an internally understood encoding; 7-bit and 8-bit encoded values must not be modified, so transcoding must be done in tandem with parsing to observe property value bounderies. It is not impossible to do so but the diversity of character set encodings in existence makes the efficient design of such universal reader a complicated topic.
>
> Even if the goal is a universal reader it is likely better to await specific default character set encodings to be encountered before adding support for them, compared to the huge task of implementing support for all possible character sets up front.
___________________________________________________________________________

Specifying a different default character set when _writing_ vCards may save explicit `CHARSET` overrides on text-based properties but comes at the risk of integrity loss: There is no means of recording the default override within a vCard so its contents may become garbled if ever separated from the character set metadata. Passing such vCard via a channel that does not support external metadata thus also requires re-encoding the vCard.
While there may be cases where overriding the default character set is useful, such as including a vCard into an e-mail text verbatim (sec. 3.1.1), this feature should therefore generally be avoided. **vCard writers should stick to ASCII as the default character set and override it explicitly on a property basis.**

However **if a vCard writer absolutely needs to override the default character set then use UTF-8**.
UTF-8 is compliant with the formal grammar and is the default encoding of strings in many programming languages.
There is hence a _chance_ that the produced vCard will be read correctly even if the reader does not support alternative default character sets or the override metadata becomes lost.

### How do you specify the character set for a single property value?
Every vCard property text value is limited to use characters from a single character set, [by default ASCII](#default-character-set-ascii).
To use another character set in a value, the `CHARSET` parameter of the property should be set to the name of that character set (sec. 2.1.6), to which the specification refers to [RFC 1521][charset] for a definition (sec. 2.9).
RFC 1521 in turn states that **character set names are case-insensitive** (sec. 7.1.1) and refers to the Internet Assigned Numbers Authority (IANA) for [a complete list of character set names][charsets].

The IANA registry lists multiple names for each character set, among these secondary aliases and a preferred MIME name.
Since RFC 1521 documents MIME, **vCard writers should use the exact casing of the preferred MIME name** when specifing character sets in `CHARSET` parameters. This is what the vCard specification does in its only example of the `CHARSET` parameter (sec. 2.1.6).
**vCard readers should meanwhile recognize a character set by any of its IANA registered names, independent of its casing.**

**vCard writers should also follow the "lowest common denominator" practice set forth by RFC 1521**, to increase the chance that a recipient can decode their vCards. The practice is described in RFC 1521, sec. 7.1.1, a subsection of the section referred to by the vCard specification:
> In general, mail-sending software must always use the "lowest common
> denominator" character set possible.  For example, if a body contains
> only US-ASCII characters, it must be marked as being in the US-ASCII
> character set, not ISO-8859-1, which, like all the ISO-8859 family of
> character sets, is a superset of US-ASCII.  More generally, if a
> widely-used character set is a subset of another character set, and a
> body contains only characters in the widely-used subset, it must be
> labeled as being in that subset.  This will increase the chances that
> the recipient will be able to view the mail correctly.

### On which properties may the `CHARSET` parameter be used?
The specification allows the `CHARSET` parameter to be set on any property but adds that "the use of this parameter on some properties may not make sense" (sec. 2.1.6).
**A lenient reader should thus be able to handle a `CHARSET` parameter on any property** although not necessarily assign any special meaning to it.
The use of alternative character sets only makes sense in the context of text and should thus only be specified on properties with text values, and only those using a different character set than the default.
**A vCard writer should thus refrain from using the `CHARSET` parameter on properties with non-text values** such as the `PHOTO`, `BDAY`, `REV`, `UID`, `GEO`, `TZ`, and `VERSION` properties.

### Which character sets may a writer use for property values?
Officially a v2.1 vCard writer may encode a property value using any of the [character sets registered with the Internet Assigned Numbers Authority (IANA)][charsets] (sec. 2.1.6) but this does not mean that any character set _should_ be used.
[UTF-7 is considered obsolete][utf7obsolete] for example and is prohibited by many specifications due to security implications.

Other character sets may be problematic to use because they assign other glyphs to the ASCII code units for newline, carriage return, tab, or space; can encode those characters differently; or do not feature glyphs for those characters at all. Character sets that 1) belong to the EBCDIC family, 2) are multi-byte encoded (UTF-16, JIS X 0208, ...), or 3) utilize a stateful encoding scheme (such as ISO 2022) are examples.
They are (or can be) problematic because

* the vCard specification as written assumes that CRLFs in text values are encoded as in ASCII, plainly stating that formatted newlines are to be encoded as CRLFs that correspond to `=0D=0A` in quoted-printable (sec. 2.1.3). If the octet sequence `0D` `0A` can occur within a text and mean something else than CRLF then those octet sequences risk being converted to single `0A`s, corrupting the text.

* the vCard specification is not explicit on the order in which unfolding, decoding, character transcoding, and newline conversion is done. If the reader and writer of a vCard do not agree on this and newline, carriage return, tab, or space have non-ASCII representations then encoded values may be misread.

* folding works on octet sequences. If a character set rarely uses the octets for ASCII space or horizontal tab then a value encoded in that character set may not be possible to fold.

Luckily, nowadays UTF-8 is ubiquitous and can encode all the glyphs present in past character sets, and so there is little reason to use any other encoding than UTF-8.
It is supported by all major vCard consumers, even Microsoft Outlook since version 2010 that was released more than a decade ago.
Even naive vCard readers may handle UTF-8 encoded values despite no explicit `CHARSET` support as UTF-8 is the default string encoding of many modern programming languages.

Therefore **a vCard writer should encode all text values as UTF-8 though only specify `CHARSET=UTF-8` for non-ASCII values**, following [the lowest common denominator practice](#how-do-you-specify-the-character-set-for-a-single-property-value).
Only if targeting a specific legacy vCard reader should other character encodings be considered.

### Which character sets should a reader support?
It is infeasible for a vCard reader to support all 250+ IANA registered character sets that a compliant v2.1 vCard can use. Fortunately it is also largely unnecessary as many of the character sets never have been used in a vCard, nor realistically will.
The table below attempts to enumerate all character sets that historically have been used, indicative of which character sets a vCard reader may encounter. The table remains a work in progress and should not be taken as exhaustive.

| MIME Name        | Evidence                                                                                                                                                                                                                                                                                                                                                                        | Notes                                                                                                                                                                                   |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `US-ASCII`       | Section 5 of the vCard specification requires all readers to support ASCII. Here is an [example](https://govanbrown.com/site/govan_brown_v2/assets/other/david_contardi_-_govan_brown_west.vcf) produced by Microsoft Outlook.                                                                                                                                                  | This is the assumed default when no other character set has been specified.                                                                                                             |
| `UTF-8`          | [Example](https://barunlaw.com/member/1789/card)                                                                                                                                                                                                                                                                                                                                | UTF-8 is exemplified as a possible default character set override in sec. 2.1.6 of the vCard specification. It is potentially _the_ most common character encoding used in v2.1 vCards. |
| `UTF-7`          | Sony Ericsson [Z600, T610](https://www.mobile01.com/topicdetail.php?f=121&t=20261), and [K700](https://www.daimajiaoliu.com/daima/711c2a7c7363400) phone models have used this encoding.                                                                                                                                                                                        | Consider the [security implications][utf7security] before implementing support.                                                                         |
| `ISO-8859-1`     | [Example](http://www.sareno.at/wp-content/uploads/2018/09/SarenoObjektisolierung.vcf)                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                         |
| `ISO-8859-2`     | [Example](http://amper.ped.muni.cz/svetlo/2001-December/000186.html) of a mail-based default character set override, produced by Mozilla Thunderbird.                                                                                                                                                                                                                           |                                                                                                                                                                                         |
| `ISO-8859-3`     |                                                                                                                                                                                                                                                                                                                                                                                 | See discussion following this table.                                                                                                                                                    |
| `ISO-8859-4`     |                                                                                                                                                                                                                                                                                                                                                                                 | See discussion following this table.                                                                                                                                                    |
| `ISO-8859-5`     | [Dell Axim X5](https://forum.ixbt.com/topic.cgi?id=45:2855-15) PDAs have used this encoding.                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                         |
| `ISO-8859-6`     |                                                                                                                                                                                                                                                                                                                                                                                 | See discussion following this table.                                                                                                                                                    |
| `ISO-8859-7`     | [Example](http://lists.hellug.gr/pipermail/hellug/2000/002516.html) of a mail-based default character set override, produced by Mozilla Thunderbird.                                                                                                                                                                                                                            | The character set is not explicitly given but the `FN` property of the referred vCard `ISO-8859-7` decodes to the message sender's name.                                                |
| `ISO-8859-8`     |                                                                                                                                                                                                                                                                                                                                                                                 | Section 2.1.6 of the vCard specification exemplifies the `CHARSET` parameter using this encoding. See also the discussion following this table.                                         |
| `ISO-8859-9`     | [Example](http://inet-tr.org.tr/inetconf6/yazismalar/Oct/0021.html) of a mail-based default character set override, produced by Mozilla Thunderbird.                                                                                                                                                                                                                            |                                                                                                                                                                                         |
| `ISO-8859-10`    |                                                                                                                                                                                                                                                                                                                                                                                 | See discussion following this table.                                                                                                                                                    |
| `ISO-8859-11`    |                                                                                                                                                                                                                                                                                                                                                                                 | See discussion following this table.                                                                                                                                                    |
| `ISO-8859-13`    | [Example](https://triniti.ee/meeskond/tonis-tamme/vcard) produced by Microsoft Outlook.                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                         |
| `ISO-8859-14`    |                                                                                                                                                                                                                                                                                                                                                                                 | See discussion following this table.                                                                                                                                                    |
| `ISO-8859-15`    | [Example](https://pari.math.u-bordeaux.fr/archives/pari-dev-9911/msg00067.html) of a mail-based default character set override, produced by Mozilla Thunderbird.                                                                                                                                                                                                                |                                                                                                                                                                                         |
| `ISO-8859-16`    |                                                                                                                                                                                                                                                                                                                                                                                 | See discussion following this table.                                                                                                                                                    |
| `windows-874`    | [Example](http://w3c.senate.go.th/pictures/content/file_1420780316.vcf) produced by Microsoft Outlook.                                                                                                                                                                                                                                                                          |                                                                                                                                                                                         |
| `windows-1250`   | [Example](https://s3.eu-central-1.amazonaws.com/uploads.mangoweb.org/shared-prod/novalia.cz/uploads/2017/05/Iva-Javorsk%C3%A1-1.vcf) produced by Microsoft Outlook.                                                                                                                                                                                                             |                                                                                                                                                                                         |
| `windows-1251`   | [Example](https://yus.ru/attachments/get/189/maria-lovtsova.vcf) produced by Microsoft Outlook.                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                         |
| `windows-1252`   | [Example](https://www.sgrr.es/wp-content/uploads/Segarra-Bargues-Vicente.vcf) produced by Microsoft Outlook.                                                                                                                                                                                                                                                                    |                                                                                                                                                                                         |
| `windows-1253`   | [Example](http://unicomp.gr/unicomp/UNICOMP.vcf) produced by Microsoft Outlook.                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                         |
| `windows-1254`   | [Example](https://gun.av.tr/media/qqaidjjs/mehmet-gun.vcf) produced by Microsoft Outlook.                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                         |
| `windows-1255`   | [Example](https://card.2mycard.co.il/shimon_hayun/shimon_hayun.vcf) produced by Microsoft Outlook.                                                                                                                                                                                                                                                                              |                                                                                                                                                                                         |
| `windows-1256`   | [Example](https://www.officena.net/ib/topic/39234-طريقة-تحويل-ملف-اكسل-الى-csv-أو-vcf/page/2/?do=findComment&comment=523317) seemingly produced by Microsoft Outlook.                                                                                                                                                                                                           |                                                                                                                                                                                         |
| `windows-1257`   | [Example](https://www.glimstedt.ee/wp-content/uploads/2015/09/Leho-Pihkva.vcf) produced by Microsoft Outlook.                                                                                                                                                                                                                                                                   |                                                                                                                                                                                         |
| `macintosh`      | The default encoding used by the macOS Contacts app [when configured to export v2.1 vCards](https://i.stack.imgur.com/8JEjE.png). vCards produced under a Classic Mac OS may have used this encoding. [Example](https://www.printbusinesscards.com/marketing/qrcode/QR-Code-Quality-Standards-Test.php#TEST12-03).                                                              |                                                                                                                                                                                         |
| `SHIFT_JIS`      | Phones on the Japanese market such as [Hikari FLET'S Phone VP3000](https://www.ntt-west.co.jp/kiki/download/reflection/vp3000/vp3000_screen_custum.pdf#page=28), [Samsung Galaxy S](http://takkunpapa.air-nifty.com/blog/2010/11/au-w52hgalaxy-s.html), and [Fujitsu FOMA F880iES](http://pasiri.seesaa.net/pages/user/m/article?article_id=115282781) have used this encoding. |                                                                                                                                                                                         |
| `KS_C_5601-1987` | [Example](https://cong4u.tistory.com/125)                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                         |
| `EUC-KR`         | Phones on the Korean market such as [LG MAXX](http://egloos.zum.com/chanik/v/3553503) have used this encoding. Mozilla Thunderbird [have also used it](https://github.com/Perl/perl5/issues/207).                                                                                                                                                                               |                                                                                                                                                                                         |
| `GB2312`         | [Example](http://www.glo.com.cn/Plus/Lowyer/?id=651)                                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                         |
| `Big5`           | [Example](http://192.83.167.156/~GICEP/files/news/1721_89210053.vcf) produced by Microsoft Outlook.                                                                                                                                                                                                                                                                             |                                                                                                                                                                                         |
| `KOI8-R`         | [Example](https://mail.gnome.org/archives/gnome-cyr/2001-August/msg00223.html) of a mail-based default character set override, produced by Mozilla Thunderbird.                                                                                                                                                                                                                 |                                                                                                                                                                                         |

Evidence of use is missing for some of the ISO 8859 encodings listed above. Despite a lack of direct evidence there are reasons to believe that at least some of them have been used in v2.1 vCards:
* The initial list of MIME-supported character sets contained just ASCII and ISO 8859 parts 1–9 ([RFC 1521, sec. 7.1.1][charset]) meaning the ISO 8859 encodings once were the only compliant way to exchange non-English text.
* The "IrWW (Infrared Wrist Watch) Generic Binary Object (GBO) Specification" from December 1999 by the Infrared Data Association specifies a binary vCard format in which some property parameters can be expressed using a single byte rather than as string. [Table 2-6 on page 12][binaryVcard] assigns a single byte to ISO 8859 parts 1–9, Shift-JIS, and some unspecified Unicode encoding. This indicates that the ISO 8859 part 1–9 encodings were commonly used in the late 90s, or at least were expected to be.
* Direct evidence shows that Mozilla Thunderbird have been used to send vCards in several of the ISO 8859 encodings. At least some of the other ISO 8859 encodings have likely been used as well.
* Section 2.1.6 of the vCard specification exemplifies the `CHARSET` parameter using the Latin/Hebrew `ISO-8859-8` character set. Some writers might have used it for Hebrew text as a result, and some readers will probably support it for similar reasons.

Which character sets a reader should support ultimately depends upon its application area and designated market.
**The greatest degree of compatibility will be achieved by supporting all the listed encodings, but just supporting UTF-8 will go a long way**.
[Based on website statistics][charsetStats] the next most important character sets to support appears to be `ISO-8859-1`, `windows-1251`, and `windows-1252`, particularly if catering to the European market.
The website statistics may also hint which other character encodings that are worth supporting.

## Values
### Default language: American English
Differing from later specifications which specify no default language, a v2.1 vCard property value is in American English (en-US) by default (sec. 2.1.7). **The default language should only hesitantly be relied upon** however as vCard producers generally are unaware of the language of data they encode, meaning the language might be left unspecified even when not American English. **A vCard writer with knowledge about the language of data should explicitly state this using the `LANGUAGE` parameter**, if it is important, even if the language is American English and appears to be covered by the specified default.

Note that v2.1 vCard languages are specified using [RFC 1766][rfc1766] language tags (sec. 2.1.7); language tags taken from elsewhere, such as a v4.0 vCard, may be of a later specification (e.g. [RFC 5646][rfc5646], [RFC 4646][rfc4646], or [RFC 3066][rfc3066]) and require simplification before use in a v2.1 vCard.

Note also that the `LANGUAGE` parameter "may be used on any property" although "the use of this parameter on some properties may not make sense" (sec. 2.1.7). In other words, **a lenient reader should be able to handle a `LANGUAGE` parameter on any property** although not necessarily assign any special meaning to it.
While a case can be made for assigning a language to most property types it probably makes no sense for a writer to annotate properties such as `BDAY`, `REV`, `TZ`, `UID`, or `VERSION`. The `LANGUAGE` parameter should thus not be used on those; any unexpected parameterization may cause naive readers to fail.

### May all property values be stored externally?
Section 2.1.8 describes the `VALUE` parameter as declaring the location of the property's value:
* `INLINE` is the default and means the property value literally is the value.
* `URL` means the property value is a URL to the actual value.
* `Content-ID`, or preferably `CID`, means the property value is a reference to a MIME entity value in the email that transported the vCard. Outside specialized mail implementations these have no use.
  * Note: The section 2.1.8 sample Content-ID value contains a leading `<`, which appears to be a mistake. While Content-IDs are surrounded by `<` and `>` in MIME headers, the clamps are not part of the IDs themselves.

The section then goes on to say that "this property parameter may be used on any property" but adds that "the use of this parameter on some properties may not make sense", to which it mentions the `VERSION`, `TZ`, `NOTE`, and `UID` properties.
While it would be a poor choice to externalize any information that is important for processing the vCard, such as the `VERSION` or `UID`, and it generally makes little sense to externalize data that takes less space than a resource locator (e.g. `TZ`), it is _technically possible_ to do so.

This does not appear to be the case for the [compound](#compound-values) and `AGENT` properties as their formal definitions (sec. 2.9) leave no way to specify resource locators in place of inline data:
```
item = [groups “.”] name    [params] “:” value CRLF
     / [groups “.”] “ADR”   [params] “:” addressparts CRLF
     / [groups “.”] “ORG”   [params] “:” orgparts CRLF
     / [groups “.”] “N”     [params] “:” nameparts CRLF
     / [groups “.”] “AGENT” [params] “:” vcard CRLF
```
It thus seems that those properties always have their values stored inline. While `VALUE` technically still is a valid parameter to specify, it is pointless as `INLINE` is the default.
If a reader anyhow encounters one of these properties with a non-`INLINE` location assigned, then the inline value can be treated as a single location reference that can be consulted to retrieve the actual data. How to handle non-inline compound values is discussed [here](#does-the-value-parameter-work-with-compound-values).

The only places where the specification mentions or showcases `VALUE` parameters is with multimedia properties, the most direct being about binary values in section 2.1.9:
> The vCard format supports inclusion of binary information, such as computer graphic images, digital audio, or video graphic images. **The binary information may either be referenced with a Uniform Reference Locator (URL)** or placed inline in the vCard as the value of a property.

It is not clear which properties beyond `LOGO`, `PHOTO`, and `SOUND` (i.e. multimedia properties) the `VALUE` parameter is expected to work with, so for the sake of compatibility a writer should **only use the `VALUE` parameter on multimedia properties**; inlining their values may be a more robust solution however, ensuring they are available when a network connection is not.
**A lenient reader should be able to handle a `VALUE` parameter on any property** but not necessarily fetch external data automatically.

### Formatted value newline: CRLF
Inline text-based **property values represent formatted newlines as CRLF** sequences, i.e. octets `0D` `0A`. Since these clash with the normal vCard line delimiters, **property values containing newlines must be encoded as either [quoted-printable or base64](#selecting-an-encoding)** (sec. 2.1.3).

Unfortunately the specification stops here, leaving out any guidance on how vCard producers and consumers are to convert input to and from this CRLF representation, the main issue being [the existence of competing newline conventions][newlines]. CRLF and LF are both popular line break representations and so has CR been, meaning that the plain text occurrence of any three of these is unlikely to mean anything else. **A reasonable default for a vCard producer is thus to treat all of CRLF, LF, and CR as formatted newlines**, converting the latter two and leaving CRLFs as is.

Yet there is the unlikely possibility that one of these sequences mark something different than a line break, for which reason **a vCard producer also should allow its invokers to take charge of the CRLF-encoding, bypassing the default behavior**. A text using CRLF for a different purpose than representing a line break will still be out of luck though, becoming corrupt if passed through a system that converts newline sequences to local conventions.

Since there is a possibility that CR and LF in received text do not represent line breaks, **vCard consumers should generally trust that all line breaks correctly have been encoded** and thus only treat CRLFs as formatted newlines. For the same reason producers must take responsibility and do their best to encode all line breaks; they are the most knowledgeable of the data, certainly not less.

The best recommendation to deal with competing newline representations is to avoid them altogether; **do not send lone LF or CR characters in text**. A rationale for this is that unless the vCard recipient system exclusively processes the vCard data using CRLF newline conventions, the consumer will likely convert the CRLFs to CR or LF conventions at which point the intended and non-intended newlines becomes indistinguishable, corrupting the text if they were meant to convey separate things. The best a vCard consumer component can do in this case is to **warn when lossy conversions occur**, enable conversion errors to propagate, and to **provide access to the unconverted text originally received** to allow other processing strategies to be deployed.

In the end, how to transform data with mixed newline sequences will heavily depend on how the data is to be used, and as such there cannot be a single best practice; it will always depend on the individual application in question. The only general recommendation thus remains to avoid creating text property values with isolated LF or CR characters. As a bonus this will allow lossless round-trips to vCards of later versions which [forbid non-printable ASCII characters in text][noV3CTLs].

### Nested vCards
A property may have an entire vCard embedded as its value (sec. 2.1.4.1):
> The vCard data stream can consist of multiple vCard objects. The vCard data stream can, sequentially, contain one or more vCard objects., In addition, **the vCard data stream can contain a property whose value is a nested vCard. In both of these cases, each vCard object will be delimited by the vCard Delimiters.** The vCard Reader conforming to this specification must be able to parse and process any of these combinations of vCard Groupings.

This is done by inserting the entire vCard after the property that should have its value set, as exemplified by the `AGENT` property (sec. 2.5.4):
> This property is identified by the property name `AGENT`. The value of this property is a string containing another vCard object. An example of this property follows:
> ```
> AGENT:
> BEGIN:VCARD
> VERSION:2.1
> N:Friday;Fred
> TEL;WORK;VOICE:+1-213-555-1234
> TEL;WORK;FAX:+1-213-555-5678
> END:VCARD
> ```

Interestingly the formal grammar for the `AGENT` property is `[groups “.”] “AGENT” [params] “:” vcard CRLF` (sec. 2.9), which leaves a description, an example, and a formal grammar that are all out of sync:
1) The description describes the embedded vCard as a `string value` but none of the properties of the exemplified embedded vCard are indented, clearly showing that the embedded vCard has not been folded. This means a full set of delimited vCard properties instead must have been inserted as per the formal grammar.
2) The example clearly shows that the embedded vCard starts on a new line, but the formal grammar does not declare the CRLF that makes this happen. The formal grammar seems to be faulty here, considering that the only other embedded vCard example in the specification (sec 2.8.1) in this regard mimics the first example:
> the following example might be an extension for grouping vCard objects into a distribution list for the Design Work Group.
> ```
> BEGIN:VCARD
> VERSION:2.1
> X-DL;Design Work Group:List Item 1;List Item 2;List Item 3
> BEGIN:VCARD
> UID:List Item 1
> N:John Smith
> TEL:+1-213-555-1111
> END:VCARD
> BEGIN:VCARD
> UID:List Item 2
> N:I. M. Big
> TEL:+1-213-555-9999
> END:VCARD
> BEGIN:VCARD
> UID:List Item 3
> N:Jane Doe
> TEL:+1-213-555-5555
> END:VCARD
> END:VCARD
> ```
Ignoring that the showcased `X-DL` property sports an illegal parameter (`Design Work Group` — [spaces are not allowed](#custom-identifiers--values), and where is the parameter key?) and that the `N` properties incorrectly are used as `FN` properties, this example also seems to indicate that in reality _multiple_ embedded vCards may be assigned to a property _in addition_ to a property value, potentially a [compound one](#compound-values).

In summary, the interpretation that yields the most fault-tolerant reader appears to be:
* The `AGENT` property example is correct.
* A property can—if formally specified—be assigned up to multiple embedded vCards in addition to a property value.
* **A series of embedded vCards belong to the property that they directly follow**. A CRLF is used to separate them from each other, the belonging property, and the subsequent property or `END`-delimiter.

In practice a reader is unlikely to encounter a property sporting any embedded vCards as the feature failed to gain widespread attraction.
As of vCard version 3.0 the `AGENT` property values have become [actual string values][v3Agent], and as of version 4.0 the feature has been [removed altogether][v4Removed].
No non-standard property is known to use embedded vCards, and the support in most readers is limited to the embedding of a single vCard following an `AGENT` declaration. [Some][sabreAgent] [popular implementations][androidAgent] does not even support that.

It should be clear that producers should hesitate to embed nested vCards, especially multiple ones.
The embedding of multiple vCards can barely be said to be documented, being based on an interpretation of a single theoretical example that contains numerous error, and is de facto unsupported.

## Compound Values
Some properties have compound values that are semicolon-delimited into components.
Special rules apply for these in addition to those discussed for [normal property values](#values):

### Semicolons in compound values
To differ component delimiters from regular data semicolons **any semicolon that appears within a component must be escaped by prefixing it with a backslash** (`\`) (sec. 2.1.3).
Semicolon escaping is only specified for compound values though: **Within non-compound values semicolons must not be escaped, nor should `\;` sequences be unescaped**.

The specification furthermore details no escape sequence for backslashes and so **no component but the last of a compound value may end with a backslash**. An unintentional `\;` escape sequence will form if another component is to follow, wrongfully merging the two components into one.
When a component does follow a problematic backslash, one fix is to [utilize quoted-printable encoding](#how-does-the-encoding-parameter-work-with-compound-values) and escape the backslash. If this is not done, an error should be raised.

### Exclusion of compound value components
The `N`, `ADR`, and `ORG` properties are the only use cases of compound values within the specification, and for each of them only a single component is mandatory. The formal grammar of the `N` compound value for example supports up to five positional components but only requires one to be specified (sec. 2.9):
```
nameparts = 0*4(strnosemi “;”) strnosemi
          ; Family, Given, Middle, Prefix, Suffix.
          ; Example:Public;John;Q.;Reverend Dr.;III, Esq.
```
No textual description explains which components can be omitted but examples show that **an unused component may be assigned the empty value or be excluded entirely if followed by no more components**.
The first is exemplified by section 2.3.1 and even better by 2.3.1.1, which showcases an `ADR` property where the extended address, street, and country components have been left blank:
```
ADR;DOM;WORK;HOME;POSTAL:P.O. Box 101;;;Any Town;CA;91921-1234;
```
The exclusion of components is meanwhile demonstrated by sections 2.2.2 and 2.5.4 where the latter provides a [nested vCard](#nested-vcards) example with a `N` property that only specifies its first two components:
```
BEGIN:VCARD
VERSION:2.1
N:Friday;Fred
TEL;WORK;VOICE:+1-213-555-1234
TEL;WORK;FAX:+1-213-555-5678
END:VCARD
```

Sections 3.1.1–3.1.3 also give examples, albeit with errors: Compound value components are positional and so by leaving out the postbox (and extended address) of the `ADR` properties, all given address values have effectively been shifted left and assigned to incorrect, lower-positioned components.
It is not a feasible explanation that the `ADR` components really should be listed from right to left as the examples also exclude their right-most country components.

To avoid any confusion on what given components represent, for best possible compatibility **a writer should always write out all components, leaving unused components blank**.
As a bonus this may avoid errors in faulty reader implementations that are unaware that latter components may be excluded.
The exception to this recommendation is when the last utilized component ends with a backslash in which case [omitting the trailing blank components can prevent corruption](#semicolons-in-compound-values).

### Does the `VALUE` parameter work with compound values?
According to the specification (sec. 2.1.3) the components of a compound value form a single property value, and the `VALUE` parameter is itself both formally (sec. 2.9) and textually (sec. 2.1.8) valid to declare on standard properties that utilize compound values. 
If the `VALUE` parameter is used to [store a compound value externally](#may-all-property-values-be-stored-externally) the components should thus be stored together in semicolon delimited fashion.
The formal definitions (sec. 2.9) however restrict compound values of standard properties to inline values made up by components, and with no formal way to designate the external storage location this ultimately leaves the applicability of the `VALUE` parameter questionable.

Given the ambiguity surrounding the `VALUE` parameter and compound value properties, **the safest choice for a writer is not to use the `VALUE` parameter on compound value properties** and limit the properties to inline data as in later vCard versions.
This appears to be the design intent and is hardly a loss given the small data they typically hold.

If a reader encounters a compound value property with a `VALUE` parameter assigned a different value than `INLINE`, then the inline value may be treated as a single location reference that can be consulted to retrieve the actual data.
Support for decoding non-inline compound values should be considered optional though; there is no evidence of their usage.

### How does the `ENCODING` parameter work with compound values?
A complication revealed by the formal grammar (sec. 2.9) is that **8-bit encoding is not permitted for compound values** since the `nonsemi` rule only allows printable ASCII characters.
While writers should stick to the formal grammar and instead [use the quoted-printable encoding](#selecting-an-encoding), for robustness sake **lenient readers should accept 8-bit encoded compound values anyway**.

Given that the components of a compound value form a single property value (sec. 2.1.3), the entire value could potentially be [encoded as base64](#analysis-of-the-base64-encoding). Doing so would risk poor interoperability however, as many readers treat each component of a compound value as a separate value and generally only support the base64 encoding for binary data properties.
Encoding the entire compound value might also violate the components-only formal grammar (sec. 2.9), leaving it ambiguous whether base64 encoding compound values is specification compliant at all.

While it may be slightly better to base64-encode the individual components, **writers should generally not use base64 to encode compound values** at all.
**A lenient reader on the other hand may accept one or more base64 encoded fragments delimited by semicolons** (hex `3B`) given a `ENCODING=BASE64` parameter has been set.
If a single fragment is present that fragment can be assumed to be the encoding of an entire compound value, to be split into components after both base64 decoding and character set transcoding it.
If multiple fragments are present the producer can be assumed to have encoded each component on its own as semicolons are not part of the base64 alphabet.
It is expected that this approach will work well since `ADR` and `N` properties generally utilize multiple components while post office box identifiers, family names, and organization names generally do not contain semicolons.

A strength of the [quoted-printable encoding](#analysis-of-the-quoted-printable-encoding) is that it can be performed to yield identical results no matter whether a consumer assumes the compound value or its components to have been encoded.
If you **backslash-escape semicolons within components and do not quoted-printable escape `\;` sequences or `;` delimiters** then splitting components after quoted-printable decoding will yield the same result as splitting them before.
This unique characteristic makes quoted-printable encoding compliant with both of the otherwise conflicting textual and formal descriptions, meaning **quoted-printable is the best method to encode compound values with formatted line breaks or non-ASCII characters**.

A weakness of this approach is however that it only works with character sets in which semicolons and backslashes exist as the same code units as in ASCII. **Writers should thus stick to character sets in which semicolons and backslashes are represented by respectively hex `3B` and `5C`.**
When it is not the case the most interoperable approach may be to quoted-printable escape `3B` and `5C` octets within components, perform no semicolon backslash escaping, and join components with the hex `3B` octet (semicolon in ASCII).
Such data will successfully decode if the consumer split components before decoding them, which appears to be what most readers do.
**Readers are recommended to follow the general consensus and split components before decoding them**; this will also ensure that encoded trailing backslashes are not interpreted as escape sequences.
Readers should otherwise follow the same procedure as recommended for base64 encoded compound values and treat a seemingly lone component as an encoded compound value.

### What is the `“\” CRLF` component production?
The formal grammar (sec. 2.9) definition of a component, `strnosemi`, contains a completely undocumented `“\” CRLF` rule whose meaning one can only guess at:
```
strnosemi = *(*nonsemi (“\;” / “\” CRLF)) *nonsemi
          ; To include a semicolon in this string, it must be escaped
          ; with a “\” character.
nonsemi   = <any non-control ASCII except “;”>
```
A best guess is that it is a remainder from a previous draft based on RFC 822, which allows a CRLF to be escaped by prefixing it with a backslash ([RFC 822, sec. 3.4.1][crlfEscape]). This interpretation aligns with later vCard versions which drop alternate encodings in favor of denoting formatted line breaks with the escape sequence `\n`.
With no documentation however **a writer should not produce `“\” CRLF` sequences within a component, neither as a formatted line break nor as the result of a fold**.
Readers should meanwhile be safe to ignore its existence as
1) there is no evidence of the grammar production ever having been used in a vCard.
2) there appears to be no reasonable interpretation of the sequence beyond use as an escaped formatted line break and the need for such is exceptionally rare within the type of data encoded by the `N`, `ADR`, and `ORG` properties.  	
3) quoted-printable is capable of encoding formatted line breaks and is widely supported for compound values to deal with names in foreign scripts. It is thus unlikely that any writer would resort to include formatted line breaks through use of an obscure, undocumented `“\” CRLF` production when such better alternative exists.

## Folding
The [folding][foldIntro] procedure described by the specification (sec. 2.1.3) is cryptic and can be difficult to make sense of. Here is a break-down:

### What is the purpose of folding?
The purpose of folding appears to be in aiding compatibility with short line length constrained systems. The specification is not explicit about this but hints it by stating that the vCard encoding "can be used in environments which are constrained to [...] short line lengths" (sec. 1.1).
Meanwhile folding originates from RFC 822 in which it serves such purpose, namely to enable viewing on legacy display systems ([RFC 822, sec. 3.4.8][mailLineLimit]). The line length limits imposed on base64 and quoted-printable encoded vCard property values are inherited from RFC 1521 which imposes them for similar reasons (see [RFC 1521, appendix B, guideline 4][rfc1521appB]).

In addition to presentation constraints, in some systems line lengths are constrained by the fixed size of line buffers. vCards were designed to be embedded directly into email and thus be transported via the SMTP protocol (sec. 3.1.1). The SMTP protocol restricts text lines to 1000 octets and thus some implementations allocate buffers no larger than that. As a consequence in such contexts vCards had to support a means of standardized wrapping to be sent as is.

Today folding can still be beneficial for human readability. Folding otherwise long content lines across multiple lines provides indention that serves as a visual aid in discerning properties from one another, and the result is superior to what most text editors can do through automatic line wrapping.

Folding is no longer likely to play a significant role when it comes to aiding systems compatibility. On the contrary compatibility may improve with some implementations if folding is foregone as less room is left for misinterpretation of the poorly written specification. The purpose of folding and whether to fold or not thus comes down to the intended application area. It may be beneficial to fold when interfacing with legacy systems.

### Lines are delimited, not terminated
[As also explained elsewhere][foldIntro], vCard properties can be folded over multiple physical lines. v2.1 lines are however not _terminated_ by CRLF but _delimited_ (sec. 2.1.3), although this makes little difference as the [vCard delimiters are not properties and may be surrounded by arbitrary number of CRLFs](#special-treatment-of-delimiters) (sec. 2.9).

### How do you actually fold/unfold?
The folding technique description is almost directly copied from RFC 822 which provides insights into how folding is meant to work. Here is the v2.1 specification wording stripped from its example (sec. 2.1.3):
> wherever there may be linear white space (NOT simply LWSP-chars), a CRLF immediately followed by at least one LWSP-char may instead be inserted.
>
> The process of moving from this folded multiple-line representation of a property definition to its single line representation is called “unfolding”.
> Unfolding is accomplished by regarding CRLF immediately followed by a LWSP-char as equivalent to the LWSP-char.
>
> It is recommended that folding be limited to higher-level syntactic breaks in structured components of the property definition.

And here is a nearly identical, shortened exempt from [RFC 822, sec. 3.1.1][rfcFolding], it too stripped from examples:
> wherever there may be linear-white-space (NOT simply LWSP-chars), a CRLF immediately followed by AT LEAST one LWSP-char may instead be inserted.
>
> The process of moving from this folded multiple-line representation of a header field to its single line representation is called "unfolding".
> Unfolding is accomplished by regarding CRLF immediately followed by a LWSP-char as equivalent to the LWSP-char.
>
> [...] it is recommended that structured fields, such as those containing addresses, limit folding to higher-level syntactic breaks.

By reading into RFC 822 one gets two pieces of information that are missing in the v2.1 specification, namely the definition of `LWSP-char`s and linear white space, in RFC 822 called `linear-white-space` ([RFC 822, sec. 3.3][LWSP-Definition]):
```
LWSP-char          = SPACE / HTAB          ; semantics = SPACE
linear-white-space = 1*([CRLF] LWSP-char)  ; semantics = SPACE
                                           ; CRLF => folding
```

The next piece that is missing is context: RFC 822 describes header fields that consist of a name and body, the latter either being plain text or a structured field described as a series of lexical tokens ([RFC 822, sec. 3.1.2][rfc822Headers]–[3.1.4][rfc822Fields]).
Inside structured fields, individual lexical tokens may be separated by any amount of `linear-white-space` deemed necessary, such as to allow the structured field to be folded. Ultimately however, the inter-token whitespace will be ignored and so any amount of `LWSP-char`s has the semantics of a single space, which may serve to delimit tokens that are not self-delimiting ([RFC 822, sec. 3.1.4][rfc822Fields] and [3.4.2][rfc822Space]). This is what the BNF-notation refers to with its `semantics = SPACE` comment and why folding allows one or more `LWSP-char`s to be inserted.

When the RFC recommends limiting folding to "higher-level syntactic breaks" it means that folds preferably should be inserted between lexical tokens, rather than inside them, such as is possible with `quoted-string` tokens.
Any folding done inside tokens that are whitespace sensitive should also be done in such a way that the unfolding procedure will regenerate the original, non-folded token; inserting CRLF followed by a different or multiple `LWSP-char`s compared to the original is one sure way to mess this up.

As for which cases there may be `LWSP-char`s but not `linear-white-space` as per the cryptic `wherever there may be linear-white-space (NOT simply LWSP-chars)` the answer is "none". The "NOT simply LWSP-chars" condition instead appears to be a leftover from RFC 733, which allowed each symbol (`fnatom`) of a field name to be separated by `LWSP-char`s but _not_ CRLFs and thus not `linear-white-space`. RFC 822 updated RFC 733 and simplified its rules, among others removing the support for `LWSP-char`s inside field names, the only construction where the "NOT simply LWSP-chars" condition mattered; the outdated folding description was seemingly overlooked though, slipped into RFC 822, and later made its way into the vCard specification.

Transferring the findings to v2.1 vCards, all in all these seem to be the folding rules:
* **You fold by inserting a CRLF before a horizontal tab or space.**
  * You should prefer to fold properties after the occurrence of a delimiter.
  * Although you have no good reason, and for compatibility reasons should not, you are allowed to insert extra horizontal tabs or spaces at the fold, given that the semantic meaning will be preserved upon unfolding the line.
* **You unfold a fold by removing the CRLF.**

While these folding rules are what makes sense, the _only_ folding example of unencoded text in the entire specification erroneously fails to unfold cleanly (sec. 2.1.3):
> For example the line:
>
>     NOTE:This is a very long description that exists on a long line.
>
> Can be represented as:
>
>     NOTE:This is a very long description
>       that exists on a long line.

Because the only way for the above to unfold cleanly is to remove both the CRLF _and_ the first of the two spaces that begin the continued line, some misled implementations will greedily collapse all tabs and spaces that follow a CRLF. To avoid such decoding corruptions in recipients, **writers should avoid to fold properties in ways that create sequences of CRLF followed by multiple horizontal tabs and/or spaces**.

However, the four-space (or single tab) folds of base64-encoded values in sections 2.2.3, 2.5.3, and 2.6.3 _are_ valid: The `base64` encoding is specified [in terms of RFC 1521][base64], which states that invalid characters, such as tabs and spaces, are to be ignored. They are thus examples of the case where extra whitespace does not alter the semantic meaning of a value.

A final important detail to highlight is that **a property is character set transcoded, transfer encoded, and folded in that order**.
The specification is not explicit on this but since it introduces folding by stating "long lines of text can be split into a multiple-line representation" (sec. 2.1.3) it can be argued that folding (or [soft line breaking](#can-quoted-printable-encoded-values-be-folded)) should be the very last transformation done to a property, transforming its logical content line into multiple physical lines.
Logically character transcoding, if necessary, must then be the first transformation done to a value, followed by a quoted-printable or base64 encoding if the transcoded value contains `0D 0A` bytes.

It is important that **a reader likewise unfolds, transfer decodes, and transcodes text in that order** as parsing otherwise may break badly. Care must be taken [not to unfold quoted-printable encoded values](#can-quoted-printable-encoded-values-be-folded), only [folds that may occur within their associated parameter lists](#extra-parameter-whitespace).
If a text value is transcoded before it is unfolded and a fold is placed within the bytes of a multi-byte character then the transcoding of that character will fail. There may likewise be problems if the target encoding represents CR, LF, HTAB and/or SP using different code units than the source or do not support those characters at all.

### Can delimiters be folded?
Section 2.1.3 says "long lines of text can be split into a multiple-line representation" but solely describes the unfolding process in terms of a property definition. Likewise the formal grammar for the `item` property rule is explicitly annotated with a "these may be “folded”" comment but no such remark is made for the `vcard` rule that defines the `BEGIN` and `END` delimiters.
Since it seems that the [delimiters merely are (complicated) sentinel strings and not properties](#special-treatment-of-delimiters), then it appears that **vCard delimiters cannot be folded**.

### Can property names be folded?
The formal grammar (sec. 2.9) has a comment at the declaration of the property `name` saying that "these may be “folded”". This does not makes sense however as [individual names cannot contain whitespace](#custom-identifiers--values) and thus the earliest possible location for foldable whitespace is [just after the parameter delimiter](#extra-parameter-whitespace).
The most simple and cross-compliant interpretation of the comment is thus that it is a copy-paste mistake, possibly intended the `value` rule that it precedes. **Property names cannot be folded.**

### Can quoted-printable encoded values be folded?
No. [Quoted-printable encoded values use soft line breaks for splitting data across physical lines](#analysis-of-the-quoted-printable-encoding) and may be corrupted if attempted unfolded. Their associated parameter lists _may_ be folded though.

### When should a property be folded?
The specification only states that lines encoded as quoted-printable must be limited to less than 76 characters, excluding the delimiting CRLF (sec. 2.1.3). This is interesting as its quoted-printable format is [defined by RFC 1521][qp], which allows quoted-printable lines to be one character longer. Its base64 encoding is also defined [in terms of RFC 1521][base64], which requires each line to be "of no more than 76 characters each".

Later specifications recommend what amounts to a **line length limit of 75 characters**, which matches the v2.1 specification requirements to quoted-printable values and consequently can be considered a safe length for consumption by [short line length constrained systems](#what-is-the-purpose-of-folding). It should also be noted that the quoted-printable example in section 2.6.1 seemingly shows that **the group, name, and parameters of a property are included in the line count of that property's first value line**. This makes sense since its the physical line length that matters to short line length constrained systems, not the length of line segments belonging to the value.

If you are to embed the vCard into other protocols, [notably mail][mailLimits], there might be other line limitations.
If a vCard is to be consumed by poorly written implementations it might make sense to forego folding and content line splitting altogether, so as to avoid any misinterpretations of how content line reconstruction is to be done.

### When should a property NOT be folded?
In summary of all previous sections a property should not be folded
* [after a backslash occurring within a compound value component](#what-is-the--crlf-component-production).
* [before a sequence of multiple horizontal tabs and/or spaces](#how-do-you-actually-foldunfold).
* [at the whitespace allowed within vCard delimiters](#can-delimiters-be-folded).
* [within a `quoted-printable` encoded value](#can-quoted-printable-encoded-values-be-folded).

Since properties rarely are observed folded within their parameter lists it is safest to refrain from folding properties at these positions.
Some implementations might not even be able to handle [the superfluous whitespace surrounding parameter delimiters](#extra-parameter-whitespace) that enables such folding.

### I want to fold, but there is no whitespace...
In that case, here are your options:
* You can [insert whitespace after any of the `;` parameter delimiters](#extra-parameter-whitespace) and then fold there.
* You can encode a value as base64 and insert whitespace to be folded as you please.
* You can [encode a value as quoted-printable instead of folding](#analysis-of-the-quoted-printable-encoding) and delimit lines with soft line breaks as you please.
* You can **fold before or after an unfoldable word** within a value, instead creating lines of non-uniform length. This is the recommended and most cross-compatible solution.

When a writer has the option to insert whitespace to fold, **space should be chosen over horizontal tab**: Spaces are rendered consistently across viewers and take up less visual space, which combined improves human readability of the raw vCard data. Coincidentally this is also what Outlook does. 

---------------
# Work in Progress

## Identification
* Interoperability with implementations that use non-CRLF line delimiters.

## Values
* How do you handle control characters during encoding and decoding of textual values, permitted or not?
* Document whether any known implementation does not add/expect a CRLF before a nested `AGENT` vCard.
* When should formatted line breaks be encoded to / decoded from CRLF representation? (document encoding/decoding steps)
  * Note: Formatted line breaks should only be `0D` `0A` in character sets where CR = 13 and LF = 10. The newline conversion should happen before character set transcoding when encoding, and after character set transcoding when decoding, to allow any character set to be used, irrespective of CR, LF, HTAB, SP representations. This is not strictly what section 2.1.3 says although it is equivalent for all character sets the specified procedure can support.
  * Update "Analysis of the quoted-printable encoding", "Formatted value newline: CRLF", and (maybe) "Which character sets may a writer use for property values?" and "Dealing with inconsistent encoding restrictions". "How do you actually fold/unfold?" should also be updated (the last two paragraphs pertains to this subject and should likely be extracted).

## Properties
* vCard feature support by various (popular) implementations.
* For which properties may the `TYPE` parameter be set, and to which values?
* `BDAY`, `TZ`, `REV`: Formal ISO 8601 grammar (sec. 1.2)

[spec]:            https://github.com/mangstadt/ez-vcard/blob/master/docs/vcard-21.pdf
[versit]:          https://en.wikipedia.org/wiki/Versit_Consortium
[rfc2425-draft01]: https://datatracker.ietf.org/doc/html/draft-ietf-asid-mime-direct-01.txt#section-5
[rfc2425-draft04]: https://datatracker.ietf.org/doc/html/draft-ietf-asid-mime-direct-04.txt#section-5
[mimeDeprecation]: https://tools.ietf.org/html/rfc6350#section-10.1
[langTagCasing]:   https://tools.ietf.org/html/rfc1766#section-2
[charsetCasing]:   https://tools.ietf.org/html/rfc1521#section-7.1.1
[rfc2425]:         https://tools.ietf.org/html/rfc2425#section-5.8.2
[iso646]:          https://en.wikipedia.org/wiki/ISO/IEC_646
[rfc2152]:         https://tools.ietf.org/html/rfc2152
[8bit]:            https://tools.ietf.org/html/rfc1521#page-15
[smtpLines]:       https://tools.ietf.org/html/rfc2821#section-2.3.7
[max1000]:         https://datatracker.ietf.org/doc/html/rfc1521#section-5
[max1000-2]:       https://datatracker.ietf.org/doc/html/rfc1426#page-3
[qp]:              https://tools.ietf.org/html/rfc1521#section-5.1
[updatedQp]:       https://tools.ietf.org/html/rfc2045#section-6.7
[euc]:             https://en.wikipedia.org/wiki/Extended_Unix_Code
[base64]:          https://tools.ietf.org/html/rfc1521#section-5.2
[rfc4648]:         https://tools.ietf.org/html/rfc4648
[rfc3548]:         https://tools.ietf.org/html/rfc3548
[virginityB64]:    https://github.com/viadeo/virginity/blob/01a0f69b43ebc1c61818e51d5d17e21e542b7a87/lib/virginity/vcard21/parser.rb#L169
[b64noIndent]:     https://github.com/viadeo/virginity/blob/01a0f69b43ebc1c61818e51d5d17e21e542b7a87/spec/data/support21.vcf#L6
[Latin-greek-1]:   https://www.compart.com/en/unicode/charsets/Latin-greek-1
[greek7]:          https://www.compart.com/en/unicode/charsets/greek7
[charset]:         https://tools.ietf.org/html/rfc1521#section-7.1.1
[charsets]:        https://www.iana.org/assignments/character-sets/character-sets.xhtml
[utf7obsolete]:    https://docs.microsoft.com/en-us/dotnet/core/compatibility/core-libraries/5.0/utf-7-code-paths-obsolete
[utf7security]:    https://en.wikipedia.org/wiki/UTF-7#Security
[binaryVcard]:     https://www.ttc.or.jp/application/files/8515/5417/2728/JF-IR008.10Ev1.pdf#page=159
[charsetStats]:    https://w3techs.com/technologies/history_overview/character_encoding
[rfc1766]:         https://tools.ietf.org/html/rfc1766#section-2
[rfc5646]:         https://tools.ietf.org/html/rfc5646#section-2
[rfc4646]:         https://tools.ietf.org/html/rfc4646#section-2
[rfc3066]:         https://tools.ietf.org/html/rfc3066#section-2
[newlines]:        https://en.wikipedia.org/wiki/Newline#Representation
[noV3CTLs]:        https://tools.ietf.org/html/rfc2426#page-37
[v3Agent]:         https://tools.ietf.org/html/rfc2426#section-3.5.4
[v4Removed]:       https://tools.ietf.org/html/rfc6350#appendix-A.2
[sabreAgent]:      https://github.com/sabre-io/vobject/blob/3.5/lib/Component/VCard.php#L81-L82
[androidAgent]:    https://cs.android.com/android/platform/superproject/+/android-12.0.0_r32:frameworks/opt/vcard/java/com/android/vcard/VCardParserImpl_V21.java;l=907-925
[crlfEscape]:      https://datatracker.ietf.org/doc/html/rfc822#section-3.4.1
[foldIntro]:       https://github.com/PhilipBorgesen/tribal/wiki/vCard:-An-Overview#text-based-vcards
[mailLineLimit]:   https://tools.ietf.org/html/rfc822#section-3.4.8
[rfc1521appB]:     https://tools.ietf.org/html/rfc1521#page-63
[rfcFolding]:      https://tools.ietf.org/html/rfc822#section-3.1.1
[LWSP-Definition]: https://datatracker.ietf.org/doc/html/rfc822#section-3.3
[rfc822Headers]:   https://datatracker.ietf.org/doc/html/rfc822#section-3.1.2
[rfc822Fields]:    https://datatracker.ietf.org/doc/html/rfc822#section-3.1.4
[rfc822Space]:     https://datatracker.ietf.org/doc/html/rfc822#section-3.4.2
[mailLimits]:      https://tools.ietf.org/html/rfc5321#section-4.5.3.1.6