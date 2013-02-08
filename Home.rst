Flasker Wiki
============

*This wiki is under (heavy) development.*

Why Flasker?
------------

*Flasker helps you build complex apps by seamlessly integrating a database backend, asynchronous workers and a web frontend.*

Since all the configuration is contained in a single file, it is very easy to version control everything.

How does it work?
-----------------

Flasker is a Flask_ webapp project manager with built in ORM'ed database using SQLAlchemy_ and Celery_ backend support.

- What Flasker is!
  
    - A transparent integration of Flask, SQLAlchemy and Celery which lets you
      configure these individually according to your project needs via a single
      ``.cfg`` file.
    
    - A simple pattern to organize your project via the ``current_project``
      proxy (cf. `Structuring your project`_ for an example). No more
      complicated import schemes!

    - A command line tool from where you can create new projects, launch the
      Flask buit in Werkzeug server, start Celery workers and the Flower_ tool,
      and run a shell in the current project context (inspired by Flask-Script_).

- What Flasker isn't?

    - A simplified version of Flask, Celery, and SQLAlchemy. Flasker handles the
      setup but intentionally leaves you free to interact with the raw Flask,
      Celery and SQLAlchemy session objects. Some knowledge of these frameworks is
      therefore required. 

Flasker also comes with two optional extensions:

- `ReSTful API`_

- `Authentication`_

Docs
----

* Overview_
* Extensions_
* Utilities_
* Misc_


.. _Overview: https://github.com/mtth/flasker/wiki/overview
.. _Extensions: https://github.com/mtth/flasker/wiki/extensions
.. _Utilities: https://github.com/mtth/flasker/wiki/utilities
.. _Misc: https://github.com/mtth/flasker/wiki/misc
