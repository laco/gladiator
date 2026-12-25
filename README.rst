.. note::

   **This project is no longer actively maintained.**

   I'm keeping this repository available for historical reference and for anyone who still finds it useful.
   Feel free to fork it and continue building on it.

   Thank you to everyone who used, contributed to, or supported this project over the years. ❤️

   You can find my current work at `@tinmancoding <https://github.com/tinmancoding>`_.

*********
Gladiator
*********

Validation Framework for Python3

.. image:: https://travis-ci.org/laco/gladiator.svg?branch=master
    :target: https://travis-ci.org/laco/gladiator

.. image:: https://coveralls.io/repos/github/laco/gladiator/badge.svg?branch=master 
    :target: https://coveralls.io/github/laco/gladiator?branch=master

A quick example
===============

A registration form accepts this data structure::

  valid_test_data = {
      'email': 'test@example.com',
      'pw': 'password123',
      'name': 'Test Username',
      'birth_year': 1984
  }


The validation process can be::

  import gladiator as gl
  
  registration_form_validator = (
      ('email', gl.required, gl.format_email),
      ('pw', gl.required, gl.length_min(5)),
      ('name', gl.required, gl.type_(str)),
      ('birth_year', gl.required, gl.type_(int), gl.value_max(2014 - 18))
  )
  
  result = gl.validate(registration_form_validator, valid_test_data)
  assert result.success is True


