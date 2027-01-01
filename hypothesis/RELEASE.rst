RELEASE_TYPE: patch

:func:`~hypothesis.strategies.from_regex` now accepts case-insensitive literals
and character classes when the alphabet contains only a matching case variant,
such as ``(?i)a`` with ``alphabet="A"`` or ``(?i)k`` with ``alphabet="K"``.

Thanks to Iliya Romm for this fix!
