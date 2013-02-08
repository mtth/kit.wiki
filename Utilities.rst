Utilities
=========


* Caching

  * ``cached_property``
  * ``Cacheable``

* Jsonifying

  * ``jsonify``
  * ``Jsonifiable``

* Logging

  * ``Loggable``

* Misc

  * ``Dict``, dictionary with depth, width methods and ``flatten`` and
    ``unflatten`` classmethods. Also comes with the ``table`` method to transform
    nested dictionaries easily into HTML table headers.
  * ``SmartDictReader``, like ``DictReader`` from ``csv`` but automatically converts
    fields from strings to other types (either by smart guessing or by passing the
    mapping as constructor argument)
