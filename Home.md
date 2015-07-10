Welcome to the SeRes wiki!

Some decent starting points for Python serialization:
* https://marshmallow.readthedocs.org/en/latest/index.html
* http://www.diveintopython3.net/serializing.html
* https://blog.hartleybrody.com/python-serialize/
* http://docs.pylonsproject.org/projects/colander/en/latest/basics.html

Some reminders concerning RFC3986-aligned URI structure, and Python's treatment of it:
* https://en.wikipedia.org/wiki/Uniform_resource_locator
* https://docs.python.org/2/library/urlparse.html

Ideally, all requests to the same URI return the same data (or, for non-R CRUD operations, make the same atomic change). However, secure credentials will require some sort of authentication state (OpenID? cookies?) that would need to be supported by the server request handler, if appropriate.
