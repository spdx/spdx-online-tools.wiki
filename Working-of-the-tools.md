## SPDX Online Tools is a collection of tools

Each of tools available on SPDX Online Tools
works exactly how the underlying command line tool / API works
except it takes minimum input from the user and do the rest from those input.

As of October 2025, there are 8 tools provided:

1. _Validation_ - To verify and validate valid SPDX tag/value file and RDF file.
1. _Conversion_ - To convert from one SPDX format to another.
1. _Comparison_ - To compare multiple SPDX files and return the result as an Excel sheet.
1. _Check license_ – To compares license text to the SPDX listed licenses.
1. _License XML editor_ - To write, edit, and submit changes to XML source of a license in SPDX License List.
1. _Conformance checker_ - To check if an SPDX document conforms to NTIA, CISA, and other mininum requirements.
1. _Visual editor_ - To edit SPDX 3 document with a point-and-click interface.
1. _License requests_ - To submit a new license or to request to archive an existing license.

### Validation

- The user inputs a file and upload it to the server.
- Then the Django app through JPype calls the SPDX Java Tools jar file and
  run the verify function and return the result as Success or Error.
- Success shows that the file is valid as per the latest SPDX specifications.
- Error shows that the file is either an invalid file format or an invalid
  tag/value or RDF file. If it’s the later one, it shows the line no. of the
  error or the XML tag that file has missed.

*Calls the [SPDX Java Tools][tools-java].*

### Comparison

- This tool has 2 types of file input method.
  The user can select the file one by one if the files are in different folder
  or select them all at once if they are all in the same folder.
- After the files are uploaded, they are first verified whether they are valid
  or not.
- If they are not valid, the user is shown which file is invalid and what
  errors are there.
- If all the files are valid (or only warnings are raised) then the comparison
  method is called and the files are compared and an Excel file is available
  for the user to download.

*Calls the [SPDX Java Tools][tools-java].*

### Conversion

The user can convert from one SPDX file format to another.
For example, from tag/value to RDF, from RDF to Excel, or vice versa.

The tool first validates the file whether it is valid or not,
and then only call the convert function and return the downloadable file.

*Calls the [SPDX Java Tools][tools-java].*

### Check license

The user can compare license text to the SPDX listed licenses.
The user inputs the license text to be searched and the tool searches the text
in the [SPDX License List][spdx-license-list].

*Calls the [SPDX License Matcher][spdx-license-matcher],
which in turn calls the [SPDX Java Tools][tools-java].
It relies on Redis database to find for duplicate and near matches.*

### License XML editor

Edit License XML, generate diff, and submit changes to [license-list-XML][license-list-XML].

### Conformance checker

Users can check if an SPDX document meets specific requirements,
such as the NTIA Minimum Elements.

*Calls [NTIA Conformance Checker][ntia-conformance-checker],
which in turns calls [SPDX Python Tools][tools-python] for SPDX 2.X input
and calls [SPDX Python Model][spdx-python-model] for SPDX 3 input.*

### Visual editor

The tool is hosted off-site (not on tools.spdx.org) and displayed via iframe.

*It is hosted at <https://condots.duckdns.org/>.*

### License requests

A simple HTML form that submits a new license issue to the
[license-list-XML][license-list-XML] GitHub repository.
The form also lets users check if the license already exists.

## Working of the REST API

The API works the same way as the above tools.

See [REST API Fields Request and Response](REST-API-Fields-Request-and-Response)
for the file input fields for the different tools.

[license-list-XML]: https://github.com/spdx/license-list-XML/
[ntia-conformance-checker]: https://github.com/spdx/ntia-conformance-checker
[spdx-license-list]: https://spdx.org/licenses/
[spdx-license-matcher]: https://github.com/spdx/spdx-license-matcher
[spdx-python-model]: https://github.com/spdx/spdx-python-model
[tools-java]: https://github.com/spdx/tools-java
[tools-python]: https://github.com/spdx/tools-python

----

*This page's original content comes from the
["Online SPDX Tool, Google Summer of Code 2017"](Online-SPDX-Tool,-Google-Summer-of-Code-2017)
page and is updated to reflect the current state of the SPDX Online Tools.*