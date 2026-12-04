.. module:: itsdangerous.timed

Signing With Timestamps
=======================

If you want to expire signatures you can use the
:class:`TimestampSigner` class which adds timestamp information and
signs it. On unsigning you can validate that the timestamp is not older
than a given age.

.. code-block:: python

    from itsdangerous import TimestampSigner
    s = TimestampSigner('secret-key')
    string = s.sign('foo')

.. code-block:: python

    s.unsign(string, max_age=5)
    Traceback (most recent call last):
      ...
    itsdangerous.exc.SignatureExpired: Signature age 15 > 5 seconds

To check the remaining lifetime without raising for an expired signature, use
:meth:`TimestampSigner.remaining`. It returns the number of seconds until the
signature expires for the given ``max_age``, or a negative value if it is
already expired. A return value of zero means the signature is still valid for
the current second.

.. code-block:: python

    s.remaining(string, max_age=5)
    6

The countdown matches :meth:`TimestampSigner.unsign`: a signature is valid
through ``max_age + 1`` seconds, so the value immediately after signing is
``max_age + 1``.

.. autoclass:: TimestampSigner
    :members:

.. autoclass:: TimedSerializer
    :members:
