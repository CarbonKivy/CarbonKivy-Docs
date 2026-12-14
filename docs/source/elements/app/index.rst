.. _Carbon-Design-App:

Carbon Design App
=================

.. rst-class:: lead

    The :class:`~carbonkivy.app.CarbonApp` class inherits from :class:`~kivy.app.App` and :class:`~carbonkivy.theme.theme.CarbonTheme` to manage themes, design tokens, system bars, and automatic KV file loading.

Overview
--------

.. figure:: /_static/images/carbondesignexamples.svg
    :class: centered

    CarbonKivy Examples Overview

.. seealso::

    `CarbonKivy Examples on GitHub <https://github.com/CarbonKivy/CarbonKivy/tree/master/examples>`_

Key Capabilities
----------------

- **Automatic Theme Initialization**: Inherits from :class:`~carbonkivy.theme.theme.CarbonTheme`, exposing all thematic and static color tokens directly on ``app`` (for example ``app.background``, ``app.layer_01``, ``app.interactive``, ``app.text_primary``).
- **Android System Bar Synchronization**: When ``defaults`` is ``True`` (the default), changing ``app.theme`` automatically schedules :meth:`~carbonkivy.app.CarbonApp.apply_system_bars`, updating Android status and navigation bar colors and switching icon contrast between ``"Dark"`` (for ``White`` / ``Gray10``) and ``"Light"`` (for ``Gray90`` / ``Gray100``).
- **Recursive KV Discovery**: Call ``self.load_all_kv_files(self.directory)`` (or pass a ``View/`` directory) to load all ``.kv`` files automatically while skipping ``venv``, ``.buildozer``, ``carbonkivy``, ``style.kv``, and ``__MACOS``.

.. warning::

    Avoid naming your project directory ``carbonkivy`` when calling :meth:`~carbonkivy.app.CarbonApp.load_all_kv_files`, as paths containing ``"carbonkivy"`` are skipped internally.

Minimal Example
---------------

.. code-block:: python

    from kivy.lang import Builder
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.screen import CScreen

    KV = """
    CScreen:
        CLabel:
            text: "Carbon Design System"
            font_size: plex_18
            halign: "center"
            pos_hint: {"center_x": 0.5, "center_y": 0.6}

        CButtonPrimary:
            text: "Primary Button"
            role: "Large Productive"
            pos_hint: {"center_x": 0.5, "center_y": 0.4}
            on_press:
                self.icon = "add"
    """

    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(KV)

    if __name__ == "__main__":
        MyApp().run()

Multi-Screen App with Directory KV Loading
------------------------------------------

In multi-screen applications, initialize ``self.theme`` or ``self.defaults`` before ``super().__init__(**kwargs)`` and load your ``View/`` folder recursively:

.. code-block:: python

    import os
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.screen import CScreen
    from carbonkivy.uix.screenmanager import CScreenManager

    class UI(CScreenManager):
        pass

    class HomeScreen(CScreen):
        pass

    class MyApp(CarbonApp):
        def __init__(self, **kwargs) -> None:
            self.theme = "Gray100"
            super().__init__(**kwargs)
            self.load_all_kv_files(os.path.join(self.directory, "View"))

        def build(self) -> UI:
            sm = UI()
            sm.add_widget(HomeScreen(name="home"))
            return sm

API
---

.. automodule:: carbonkivy.app
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
