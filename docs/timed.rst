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
signature reaches the given ``max_age``, or a negative value once ``max_age``
has passed. A return value of zero means the signature has reached ``max_age``.

.. code-block:: python

    string = s.sign("foo")
    s.remaining(string, max_age=10)
    10

    # After 10 seconds:
    s.remaining(string, max_age=10)
    0

    # After 11 seconds:
    s.remaining(string, max_age=10)
    -1

.. autoclass:: TimestampSigner
    :members:

.. autoclass:: TimedSerializer
    :members:
