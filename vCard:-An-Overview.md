## Introduction
**vCards can be described as virtual business cards** in the regard that they can record all the same contact information as an ordinary paper business cards can, including multimedia such as photos and company logos.
More general however, a vCard records information related to a single contact, may it be an individual, a company, an organization, a computer system, or a grouping of any of these entities. vCards are ubiquitous and the most common means to exchange contact information between consumer applications, may it be e-mail programs or address book applications.  

## Data Model
Logically each vCard consists of a set of **properties**, each describing some aspect of the contact or being metadata about the vCard itself. Each property is made up by an identifying name, a value, a set of parameters (key/value attributes), and optionally a group name. Multiple properties sharing the same **group** name are grouped together, usually to relate one property to another, such as an address label to a structured representation of the same address.

**Parameters** are property metadata: They describe some aspect of the property, either its encoding, what contexts the property applies to (e.g. work or home), alternative encodings of the property value itself, or similar. Each parameter may carry a single value or — depending of parameter — a list of multiple values, with valid values predeclared either by enumeration or type specification.

**Property values** each has a **type** that depends on the property and/or its parameters. Types include text, dates, URIs, lists of simple types, and even compounds of multiple fields that each has its own type.

## Formats
While all vCards share the same logical data model, multiple incompatible versions and encodings exists. [Each][v2.1] [version][v3.0] [specifies][v4.0] a text-based encoding and the properties and parameters a vCard of that version may contain. Specification extensions add support for additional properties and parameters or add new encoding rules. Meanwhile other specifications add alternative encodings of these vCard versions, such as XML-based [xCards][xcard], JSON-based [jCards][jcard], or HTML-based [hCards][hcard].

### Text-based vCards
Text-based vCards are the most common and follow a similar structure across versions, albeit with [subtle][v2.1] [syntax][v3.0] [differences][v4.0] that can make correct parsing tricky. Multiple text-based vCards can usually be send across networks as a stream and stored together, although **some vCard readers fail to process more than the first vCard in a stream**, ignoring the rest. When a set of text-based vCards are stored in a file, the file is usually given the [`.vcf`][mimeRef] extension, although [`.vcard`][mimeRef] also is valid. Text-based vCards has the media type [`text/vcard`][mimeRef], or optionally `text/vcard;version=X` with `X` denoting the version of every vCard occurring in the stream.

Text-based vCards — from here on simply referred to a vCards — consist of **content lines**, with each content line corresponding to one property. A content line that becomes too long, e.g. due to a large property value, may be split to span multiple physical lines using a procedure called **folding**. Every physical line, and thus content line, is terminated by CRLF (U+000D followed by U+000A). A physical line that continues a content line from the previous physical line is called a **folded line** and starts with either space (U+0020) or horizontal tab (U+0009). The procedure to reconstruct a content line from its folded representation is called **unfolding**. How to fold and unfold a content line depends on the concrete vCard version used.

The unfolded content line representation of a property has the generic form:
1. If present, the group name followed by `.`
2. The property name
3. Each parameter prefixed with `;`, its key and value separated by `=`
4. `:` followed by the property value

Individual vCards are delimited by the special delimiter properties `BEGIN` and `END`, each having the value `VCARD`. Here is an example of a v4.0 vCard:

```
BEGIN:VCARD
VERSION:4.0
FN:Dr. John Doe
N:Doe;John;;Dr.;
EMAIL;TYPE=work:johndoe@example.com
NOTE:This is an example note that contains a comma\, which according to th
 e v4.0 specification must be escaped with a backslash.
END:VCARD
```

[//]: # (TODO: Update examples with more elaborate ones produced by Tribal)

[//]: # (TODO: Update these to repository hosted documents)
[v2.1]: https://github.com/PhilipBorgesen/tribal/wiki/Notes-on-the-v2.1-Format
[v3.0]: https://github.com/PhilipBorgesen/tribal/wiki/Notes-on-the-v3.0-Format
[v4.0]: https://github.com/PhilipBorgesen/tribal/wiki/Notes-on-the-v4.0-Format
[xcard]: https://tools.ietf.org/html/rfc6351
[jcard]: https://tools.ietf.org/html/rfc7095
[hcard]: http://microformats.org/wiki/hCard
[mimeRef]: https://tools.ietf.org/html/rfc6350#section-10.1
