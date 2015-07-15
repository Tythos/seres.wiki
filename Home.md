# SeRes

[[Release Milestones]]

## Sources

Some decent starting points for Python serialization:
* https://marshmallow.readthedocs.org/en/latest/index.html
* http://www.diveintopython3.net/serializing.html
* https://blog.hartleybrody.com/python-serialize/
* http://docs.pylonsproject.org/projects/colander/en/latest/basics.html

Some reminders concerning RFC3986-aligned URI structure, and Python's treatment of it:
* https://en.wikipedia.org/wiki/Uniform_resource_locator
* https://docs.python.org/2/library/urlparse.html

## Design Overview

The pipeline for end-to-end serializaion to, and deserialization from, an arbitrary-format,
arbitrary-protocol REST data store involves several components:
`[source] <= Protocol => [plaintext] <= Format => [array of dictionaries] <= Serial => (single object or array of objects)`

At runtime, requests are routed through the appropriate Format and Protocol objects by a series
of matches in which registered patterns are evaluated against one or more URI components. There
is also an alternative pipeline in cases where the Format and Protocol are indistinguishable or the plaintext step is unnecessary or regressive (i.e., not part of the underlying transformation); worksheets in Excel spreadsheets are one example. This hybrid parser is implemented by an object that inherits from both Protocol and Format.
`[source] <= Protocol+Format => [array of dictionaries] <= Serial => (single object or array of objects)`
	
### [source]

In this diagram, [source] should be able to include ANY data source (local files, relational
databases, RSS feeds, web pages, remote sessions, etc.). Even non-REST-ful data stores can,
by virtue of the SeRes interface and abstraction, be treated in a REST-ful manner.

The one exception is data stores where authentication is required. The in-URI username/password
standard outlined in RFC3986 can be used, but is by nature insecure. A quasi-hidden
authentication service (OpenID-based? cookie-based?) should eventually be supported, even though
this violates the stateless property of REST data store specifications.

### Protocol

A Protocol object interprets CRUD operations for a specific, unique interface to and from an intermediary plaintext format. This is specific to the protocol used by the datastore--file, sql, and http are three common examples.

### Format

A Format object parses dictionaries to and from an intermediary plaintext format. Depending on the plaintext format used, different interpretations of different plaintext formats can be realized. This usually corresponds to a specific file extension--JSON, CSV, and XML are three examples. Non-file or non-plaintext formats can be stored in an intermediary plaintext format, but these interpretations are usually specific to a specific protocol (i.e., SQL table representations).

### Serial

The Serial object performs basic serialization and data format interpretation between dictionaries (whose values can only be primitives--logicals, numerics, and strings--or native data structures--lists and dictionaries) and realized Python objects. To support as many object property types as possible, this can also include interpretation of meta-data (class name and version) and non-primitive/native types (such as specific enumerations, complex numerics).

An instance of the Serial class also manages a unique set of registered patterns mapped to specific Protocol and Format classes. Unique instances of the Serial class can then be used to manage multiple sets of REST-ful pipeline mappings in the same programming session.
