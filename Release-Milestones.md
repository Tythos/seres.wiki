# Release Milestones

All releases should maintain compatibility with both Python v2 and Python v3.

## v1.0.0

The v1.0.0 release will be defined by the following features, tested and documented, with appropriate use-cases and data where appropriate.

1. Protocols implemented: file:// (local), sqlite://, http(s)://
2. Formats implemented: .CSV, .JSON, Python pickle
3. Serial implementation, including Protocol & Format registry and object-dictionary-object conversion
4. Complete REST URI parsing and matching objects

As of 7/21/2015, two of three protocols and two of three formats have been implemented, as well as all REST URI parsing and matching models. The pipeline has also been implemented in serial.py, including filter managing and matching behaviors. Remaining tasks include:

1. Remaining protocol (sqlite://)
2. Remaining format (Python pickle)
3. Serialization and deserialization behaviors in serial.py's Serial class

Once features have been completed (in approximately one week or less), documentation and packaging will take place before the v1.0.0 is published to GitHub and PyPI.