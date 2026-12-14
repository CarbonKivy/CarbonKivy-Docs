.. _themes:

Themes
======

.. rst-class:: lead

    Themes are used to customize component styles to fit the specific aesthetic of a brand or product.

Overview
--------

A theme is a collection of design tokens that define the visual style of components. Whenever :attr:`~carbonkivy.theme.theme.CarbonTheme.theme` changes, CarbonKivy recalculates Kivy's ``colormap`` and updates every thematic color property on the active :class:`~carbonkivy.app.CarbonApp` instance—allowing instant live light/dark mode switching.

Available Themes
~~~~~~~~~~~~~~~~

Use :attr:`~carbonkivy.theme.theme.CarbonTheme.theme` to get or set the active theme:

- ``White`` *(default)*
- ``Gray10``
- ``Gray90``
- ``Gray100``

.. tab-set::

    .. tab-item:: White

        .. figure:: /_static/images/themes/color-overview-themes-white.png
            :alt: White Theme
            :class: centered

    .. tab-item:: Gray10

        .. figure:: /_static/images/themes/color-overview-themes-gray10.png
            :alt: Gray10 Theme
            :class: centered

    .. tab-item:: Gray90

        .. figure:: /_static/images/themes/color-overview-themes-gray90.png
            :alt: Gray90 Theme
            :class: centered

    .. tab-item:: Gray100

        .. figure:: /_static/images/themes/color-overview-themes-gray100.png
            :alt: Gray100 Theme
            :class: centered

Setting an Initial Theme
------------------------

Set ``self.theme`` **before** calling ``super().__init__(*args, **kwargs)`` so the window clearcolor and initial tokens are ready before widgets load:

.. code-block:: python

    from carbonkivy.app import CarbonApp

    class MyApp(CarbonApp):
        def __init__(self, *args, **kwargs) -> None:
            self.theme = "Gray100"
            super().__init__(*args, **kwargs)

Live Runtime Theme Switching
----------------------------

Updating ``app.theme`` at runtime updates all widgets bound to ``app.<token>`` automatically:

.. code-block:: kv

    CBoxLayout:
        adaptive: [False, True]
        padding: dp(16)
        spacing: dp(16)
        bg_color: app.layer_01

        CLabel:
            text: f"Current Theme: {app.theme}"
            pos_hint: {"center_y": 0.5}

        CToggle:
            active: app.theme in ("Gray90", "Gray100")
            pos_hint: {"center_y": 0.5}
            on_toggle:
                app.theme = "Gray100" if self.active else "White"

Disabling ``defaults`` & Local Component Themes
-----------------------------------------------

By default, :attr:`~carbonkivy.theme.theme.CarbonTheme.defaults` is ``True``, which sets :class:`kivy.core.window.Window` ``clearcolor`` and updates Android system bars whenever the theme changes.

If you want to manage ``Window.clearcolor`` yourself—or instantiate an isolated :class:`~carbonkivy.theme.theme.CarbonTheme` for a single widget (for example, high-contrast notifications using an inverted theme)—set ``defaults=False``:

.. code-block:: python

    from carbonkivy.theme.theme import CarbonTheme

    inverse_theme = CarbonTheme(theme="Gray100", defaults=False)

API
---

.. automodule:: carbonkivy.theme.theme
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
