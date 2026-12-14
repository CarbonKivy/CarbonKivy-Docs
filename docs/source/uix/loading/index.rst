.. _loading:

Loading
=======

.. rst-class:: lead

    Loading indicators are used when retrieving data or performing slow computations and help notify users that a process is underway.

Overview
--------

.. figure:: /_static/images/loading/loadingusage.png
    :class: centered

    Example of the loading component in a UI

The loading component provides visual feedback indicating a process or action is in progress. Depending on the context, use :class:`~carbonkivy.uix.loading.loading.CLoadingIndicator` standalone or inside a :class:`~carbonkivy.uix.loading.loading.CLoadingLayout` full-area overlay.

Live demo
---------

.. note::

    This live demo contains only a preview of functionality and styles available for this component. Actual widgets may not show the exact same behavior but similar to expected.

.. tab-set::

    .. tab-item:: Large

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-loading--default&globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CLoadingIndicator:
                role: "Large"

    .. tab-item:: Small

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?globals=theme:white&args=small:!true&id=components-loading--default" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CLoadingIndicator:
                role: "Small"

    .. tab-item:: With overlay

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?globals=theme:white&args=withOverlay:!true&id=components-loading--default" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CLoadingLayout:
                CLoadingIndicator:
                    role: "Large"

Size & Customization
--------------------

- ``role``: ``"Large"`` (``88dp``) or ``"Small"`` *(default, ``16dp``)*.
- ``active``: ``BooleanProperty(True)`` — toggles animation and visibility (``opacity``).
- ``stroke_color`` / ``stroke_width``: Arc color (defaults to ``app.interactive``) and line thickness (``dp(4)``).
- ``angular_velocity`` / ``rotation_interval``: Control rotation speed and FPS.

.. code-block:: kv

    CLoadingIndicator:
        role: "Small"

Example
-------

.. code-block:: python

    from kivy.lang import Builder
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.screen import CScreen

    appkv = """
    CScreen:
        GridLayout:
            size_hint: 1, 1
            cols: 1
            padding: dp(16)

            AnchorLayout:
                CLoadingIndicator:
                    role: "Large"

            AnchorLayout:
                CLoadingIndicator:
                    role: "Small"

            CFloatLayout:
                size_hint_x: 1

                CLabel:
                    text: "Overlay"
                    halign: "center"
                    pos_hint: {"center_y": 0.5, "center_x": 0.5}
                    style: "heading_05"

                CLoadingLayout:
                    pos_hint: {"center_y": 0.5, "center_x": 0.5}
                    CLoadingIndicator:
                        role: "Large"
    """

    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(appkv)

    if __name__ == "__main__":
        MyApp().run()

API
---

.. automodule:: carbonkivy.uix.loading.loading
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
