## Introduction
vCards can be described as a virtual business cards in the regard that they can record all the same contact information as an ordinary paper business cards can, including multimedia such as photos and company logos. More general however, a vCard records information related to a single contact, may it be an individual, a company, an organization, a computer system, or a grouping of any of these. vCards are ubiquitous and the most common means to exchange contact information between consumer applications, may it be e-mail programs or address book applications.  

## Data Model
Logically each vCard consists of a set of **properties**, each describing some aspect of the contact or being metadata about the vCard itself. Each property is made up by an identifying name, a value, a set of parameters (key/value attributes), and optionally a group name. Multiple properties sharing the same **group** name are grouped together, usually to relate one property to another, such as an address label with a structured representation of the same address.

**Parameters** are property metadata: They describe some aspect of the property, either its encoding, what contexts the property applies to (e.g. work or home), alternative encodings of the property value itself, or similar. Each parameter may carry a single value or — depending of parameter — a list of multiple values, with valid values predeclared either by enumeration or type specification.

**Property values** each has a **type** that depends on the property and/or its parameters. Types include text, dates, URIs, lists of simple types, and even compounds of multiple fields that each has its own type.

## Formats
While all vCards share this logical data model, multiple incompatible versions and encodings exists. Each version specifies a text-based encoding and the properties and parameters a vCard of that version may contain. Specification extensions add support for additional properties and parameters or add new encoding rules. Meanwhile other specifications add alternative encodings of these vCard versions, such as XML-based [xCards][xcard], JSON-based [jCards][jcard], or HTML-based [hCards][hcard].

[//]: # (TODO: Update these to repository hosted documents)
[xcard]: https://tools.ietf.org/html/rfc6351
[jcard]: https://tools.ietf.org/html/rfc7095
[hcard]: http://microformats.org/wiki/hCard
[mimeRef]: https://tools.ietf.org/html/rfc6350#section-10.1
