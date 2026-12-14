.. _typography-spacing:

Typography & Spacing Tokens
===========================

.. rst-class:: lead

    CarbonKivy ships IBM Plex fonts, Carbon's productive/expressive type scale, spacing tokens, and button height tokens ready to use in Python and Kvlang.

Typography Tokens
-----------------

All type tokens are defined in :mod:`carbonkivy.theme.size_tokens` (``font_style_tokens``) and can be applied directly to :class:`~carbonkivy.uix.label.label.CLabel` via ``style`` or queried with :func:`~carbonkivy.utils.get_font_style`:

.. list-table:: Available ``font_style_tokens``
    :header-rows: 1
    :widths: 28 18 18 22

    *   - Token
        - Font Size
        - Line Height
        - Weight Override
    *   - ``code_01`` / ``code_02``
        - ``12sp`` / ``14sp``
        - ``16sp`` / ``20sp``
        - —
    *   - ``label_01`` / ``label_02``
        - ``12sp`` / ``14sp``
        - ``16sp`` / ``18sp``
        - —
    *   - ``helper_text_01`` / ``helper_text_02``
        - ``12sp`` / ``14sp``
        - ``16sp`` / ``18sp``
        - —
    *   - ``legal_01`` / ``legal_02``
        - ``12sp`` / ``14sp``
        - ``16sp`` / ``18sp``
        - —
    *   - ``body_compact_01`` / ``body_compact_02``
        - ``14sp`` / ``16sp``
        - ``18sp`` / ``22sp``
        - —
    *   - ``body_01`` / ``body_02``
        - ``14sp`` / ``16sp``
        - ``20sp`` / ``24sp``
        - —
    *   - ``heading_compact_01`` / ``heading_compact_02``
        - ``14sp`` / ``16sp``
        - ``18sp`` / ``22sp``
        - ``SemiBold``
    *   - ``heading_01`` / ``heading_02``
        - ``14sp`` / ``16sp``
        - ``20sp`` / ``24sp``
        - ``SemiBold``
    *   - ``heading_03`` / ``heading_04`` / ``heading_05``
        - ``20sp`` / ``28sp`` / ``32sp``
        - ``28sp`` / ``36sp`` / ``40sp``
        - —
    *   - ``heading_06`` / ``heading_07``
        - ``42sp`` / ``54sp``
        - ``50sp`` / ``64sp``
        - ``Light``

Kvlang Size Variables (``plex_*``)
----------------------------------

:file:`carbonkivy/theme/theme.kv` registers global ``#:set`` variables for quick sizing in any ``.kv`` file:

``plex_12``, ``plex_14``, ``plex_16``, ``plex_18``, ``plex_20``, ``plex_24``, ``plex_28``, ``plex_32``, ``plex_36``, ``plex_42``, ``plex_48``, ``plex_54``, ``plex_60``, ``plex_68``, ``plex_76``, ``plex_84``, ``plex_92``.

Spacing & Button Size Tokens
----------------------------

Use :func:`~carbonkivy.utils.get_spacing` and :func:`~carbonkivy.utils.get_button_size` in Python:

- **Spacing tokens**: ``spacing_01`` (``2dp``) through ``spacing_13`` (``160dp``): ``2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96, 160``.
- **Button size tokens**: ``"Small"`` (``32dp``), ``"Medium"`` (``40dp``), ``"Large Productive"`` (``48dp``), ``"Large Expressive"`` (``48dp``), ``"Extra Large"`` (``64dp``), ``"2XL"`` (``80dp``).

.. code-block:: python

    from carbonkivy.utils import get_spacing, get_font_name, get_button_size

    pad = get_spacing("spacing_05")          # dp(16)
    btn_h = get_button_size("Large Productive")  # dp(48)
    mono_font = get_font_name("IBM Plex Mono", "SemiBold")
