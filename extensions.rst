API
***

This extension is meant to expose URL endpoints for your models.

Preface
^^^^^^^

There exist other great ReSTful extensions for Flask_. Here are the 
main differences with two popular ones:

* FlaskRESTful_

  FlaskRESTful works at a sligthly lower level. It provides great tools but it
  would still require work to tie them with each model. Here, the extension uses
  the Flasker model structure to do most of the work.

* Flask-Restless_

  Flask-Restless is closer to the purpose of this extension at first glance.
  In comparison, the API manager is intended to provide:

    * *Faster queries*: the 'jsonification' of model entities is heavily optimized
      for large queries.
    * *More flexibility*: API responses are not restricted to returning model columns but
      also return properties.
    * *Convenient access to nested models*: queries can go arbitrarily deep
      within nested models (the extension takes care of not repeating information).
      This is especially useful with a client-side library such as Backbone-Relational_.
    * *More endpoints*: each one-to-many relation can have its own model specific endpoint.
    * *Support for models with composite primary keys*

  Nevertheless this extension is much younger and currently lacks several great
  features offered by Flask-Restless (such as arbitrary queries and function
  evaluation).

Example
^^^^^^^

The following file::

  from flasker import current_project
  from flasker.ext.api import APIManager
  from flasker.util import Model
  from sqlalchemy import Column, ForeignKey, Integer, Unicode

  # Define the models

  class House(Model):

    id = Column(Integer, primary_key=True)
    address = Column(Unicode(128))

  class Cat(Model):

    name = Column(Unicode(64), primary_key=True)
    house_id = Column(ForeignKey('houses.id'))
    house = relationship('House', backref='cats')

  # Create the APIManager

  api_manager = APIManager()
  api_manager.add_all_models()
  current_project.register_manager(api_manager)

Will create the following endpoints:

* ``/api/houses/ (GET, POST)``
* ``/api/houses/<id> (GET, PUT, DELETE)``
* ``/api/houses/<id>/cats/ (GET, PUT)``
* ``/api/houses/<id>/cats/<position> (GET)``
* ``/api/cats/ (GET, POST)``
* ``/api/cats/<name> (GET, PUT, DELETE)``

Documentation
^^^^^^^^^^^^^

Cf. the wiki.

This will add URL endpoints for all registered models and allow GET requests for each.
Models are defined as subclasses of the ``flasker.util.Model`` class. They can have
arbitrary keys and columns. For POST and PUT requests to work, the constructor must
accept kwargs arguments (similar to the default implementation).  You can also of
course add models individually::

  api_manager.add_model(YourModel, methods=['GET', 'POST'])

Options specified anew for a given model will override previous ones. ``add_model``
and ``add_all_models`` accept the same arguments:

* ``Model``, the model class
* ``relationships``, whether or not to create endpoints for one-to-many
  relationships on the model. Can be a list of keys, ``True`` (default) to
  create all or ``False`` to create none.
* ``allow_put_many``, allow PUT method for collections (defaults to ``True``).
* ``methods``, list of allowed methods (defaults to ``['GET', 'POST', 'PUT',
  'DELETE']``).

URLs are generated from the model's tablename and relationship keys. For example,
assume we have defined the following models::


Calling ``api_manager.add(House)`` will create the following endpoints:

For convenience, the root url ``api/`` yields a list of all endpoints, columns
and relationships available through the API.  Note that relationship endpoints
for now only allow GET and PUT requests.
