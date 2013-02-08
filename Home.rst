Flasker Wiki
============

*This wiki is under (heavy) development.*

* Extensions_
* Utilities_
* Misc_

- Editing your project:

  The ``flasker`` module exposes a ``current_project`` proxy which grants 
  access to the Flask app, the Celery application and the SQLAlchemy database
  object respectively through its attributes ``app``, ``celery``, and ``db``.
  Inside each project module (as defined by the ``MODULES`` option of the
  configuration file) you can then do, for example::

    from flasker import current_project

    app = current_project.app
    # do stuff

The following keys are valid in the ``PROJECT`` section:

* ``NAME``, name of the project
* ``MODULES``, modules to import on project load (comma separated list)
* ``DB_URL``, URL of database (defaults to the in memory ``sqlite://``)
* ``APP_FOLDER``, path to Flask application root folder, relative to the
  configuration file (defaults to ``app/``)
* ``APP_STATIC_FOLDER``, path to folder where the Flask static files lie,
  relative to the Flask root folder (defaults to ``static/``)
* ``APP_TEMPLATE_FOLDER``, path to folder where the Flask template files lie,
  relative to the Flask root folder (defaults to ``templates/``)
* ``STATIC_URL``, optional URL to serve static files

The ``APP`` section can contain any Flask_ configuration options (as defined here: 
http://flask.pocoo.org/docs/config/) and the ``CELERY`` section can contain any
Celery_ configuration options (as defined here: http://docs.celeryproject.org/en/latest/configuration.html). Any options defined in either section will be passed along
to the corresponding object.

There are two pregenerated configurations available through the ``flasker new`` command:

* ``basic``, minimal configuration
* ``celery``, includes default celery configuration with automatic
  worker hostname generation and task routing


.. _Extensions: https://github.com/mtth/flasker/wiki/extensions
.. _Utilities: https://github.com/mtth/flasker/wiki/utilities
.. _Misc: https://github.com/mtth/flasker/wiki/misc
