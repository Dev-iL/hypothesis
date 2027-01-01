RELEASE_TYPE: patch

:func:`~hypothesis.extra.pandas.series` now rejects out-of-range NumPy dates
and date strings that would wrap around at nanosecond precision. It can also
generate modern dates with nanosecond precision and a :class:`zoneinfo.ZoneInfo`
timezone.

Thanks to Iliya Romm for this fix!
