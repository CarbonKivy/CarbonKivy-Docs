.. _toggle:

Toggle
======

.. rst-class:: lead

    A toggle is used to quickly switch between two possible states. They are commonly used for "on/off" switches.

Overview
--------

.. figure:: /_static/images/toggle/toggle-overview.png
    :class: centered

Toggle is a control that is used to quickly switch between two possible states. Toggles are only used for binary actions that occur immediately after the user flips the switch.

Live demo
---------

.. note::

    This live demo contains only a preview of functionality and styles available for this component. Actual widgets may not show the exact same behavior but similar to expected.

.. tab-set::

    .. tab-item:: Default

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-toggle--default&globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CToggle:

Size & Events
-------------

There are two available size tokens for :attr:`~carbonkivy.uix.toggle.toggle.CToggle.role`:

- ``"Small"`` (``34dp × 20dp``, with checkmark indicator when active)
- ``"Large"`` *(default)* (``48dp × 28dp``)

``CToggle`` also provides:

- ``active``: ``BooleanProperty(False)``
- ``readonly``: ``BooleanProperty(False)`` — locks user touch toggling
- ``on_toggle``: Event dispatched whenever the user flips the switch

Example: Live Dark Mode Switcher
--------------------------------

.. code-block:: python

    from kivy.lang import Builder
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.screen import CScreen

    appkv = """
    CScreen:
        CBoxLayout:
            adaptive: [True, True]
            padding: dp(16)
            spacing: dp(16)
            bg_color: app.layer_01
            pos_hint: {"center_x": 0.5, "center_y": 0.5}

            CLabelNeutral:
                text: "Dark Theme"
                style: "body_02"
                pos_hint: {"center_y": 0.5}

            CToggle:
                role: "Large"
                active: app.theme == "Gray100"
                pos_hint: {"center_y": 0.5}
                on_toggle:
                    app.theme = "Gray100" if self.active else "White"
    """

    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(appkv)

    if __name__ == "__main__":
        MyApp().run()

API
---

.. automodule:: carbonkivy.uix.toggle.toggle
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
