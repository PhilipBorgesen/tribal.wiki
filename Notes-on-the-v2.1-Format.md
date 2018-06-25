v2.1 is the oldest of the published vCard formats, dating back to September, 1996 where the [vCard: The Electronic Business Card][spec] specification was published by the [versit Consortium][versit]. Old cellphones are likely to communicate contact information in this format, and so is Microsoft-based products such as Outlook.

## Unstructured
* Date and time format: ISO 8601 (sec 1.2)
* The suggested media types `text/x-vcard` (sec. 3.1.2) and `application/directory` (sec. 3.1.3) are now [deprecated][mimeRef]; `text/vcard` should be used instead.
* Suggested file extension: `.vcf` (sec. 4.1)
* Vendor-specific extension names SHOULD be prefixed with a vendor identification sub-string, e.g. `X-ABC-` for an extension created by the ABC organization. (sec. 5)

[mimeRef]: https://tools.ietf.org/html/rfc6350#section-10.1
[spec]: https://github.com/mangstadt/ez-vcard/blob/master/docs/vcard-21.pdf
[versit]: https://en.wikipedia.org/wiki/Versit_Consortium