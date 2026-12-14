.. _text-inputs:

Text inputs
===========

.. rst-class:: lead

    Text inputs enable users to enter free-form text data. CarbonKivy includes both rectangular (``CTextInputLayout``) and rounded/pill (``CTextInputLayoutCircular``) field containers.

Overview
--------

.. figure:: /_static/images/textinput/carbondesigntextinputs.png
    :class: centered

Text inputs are composed inside a container (:class:`~carbonkivy.uix.textinput.textinput.CTextInputLayout` or :class:`~carbonkivy.uix.textinput.textinput.CTextInputLayoutCircular`) that automatically adapts its background to the active layer (``app.field_01`` / ``app.field_02`` via ``HierarchicalLayerBehavior``), manages hover cursor switching (``ibeam`` ↔ ``arrow``), and renders the focus outline.

Child Widgets
-------------

- :class:`~carbonkivy.uix.textinput.textinput.CTextInput`: Editable input field with ``baseline_color`` underline.
- :class:`~carbonkivy.uix.textinput.textinput.CTextInputLabel`: Top label positioned above the field.
- :class:`~carbonkivy.uix.textinput.textinput.CTextInputHelperText`: Helper or validation caption positioned below the field.
- :class:`~carbonkivy.uix.textinput.textinput.CTextInputTrailingIconButton`: Circular trailing action button (e.g., password visibility toggle, clear button, or search trigger).

Live demo
---------

.. tab-set::

    .. tab-item:: Rectangular (Default)

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-textinput--default&globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CTextInputLayout:
                CTextInput:
                    hint_text: "Placeholder text"
                CTextInputLabel:
                    text: "Label text"
                CTextInputHelperText:
                    text: "Helper text"

    .. tab-item:: Circular / Pill (``CTextInputLayoutCircular``)

        .. code-block:: kv

            CTextInputLayoutCircular:
                radius: self.height / 2

                CTextInput:
                    hint_text: "Search..."
                    baseline_color: app.transparent
                    multiline: False

                CTextInputTrailingIconButton:
                    icon: "search"
                    spacing: 0

.. figure:: /_static/images/textinput/textinput_variants.png
    :alt: CTextInputLayout password toggle and pill-shaped CTextInputLayoutCircular search bar
    :width: 640px
    :class: centered

    Rectangular ``CTextInputLayout`` with password visibility toggle alongside a pill-shaped ``CTextInputLayoutCircular`` search input.

Example: Password Toggle & Pill Search
--------------------------------------

.. code-block:: python

    from kivy.clock import Clock
    from kivy.core.window import Window
    from kivy.lang import Builder
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.screen import CScreen


    def set_softinput(*args) -> None:
        Window.keyboard_anim_args = {"d": 0.2, "t": "in_out_expo"}
        Window.softinput_mode = "below_target"


    Window.on_restore(Clock.schedule_once(set_softinput, 0.1))

    appkv = """
    CScreen:
        CBoxLayout:
            orientation: "vertical"
            adaptive: [False, True]
            size_hint_x: None
            width: dp(320)
            spacing: dp(56)
            pos_hint: {"center_x": 0.5, "center_y": 0.5}

            CTextInputLayout:
                CTextInputLabel:
                    text: "Password"
                CTextInput:
                    id: pwd
                    hint_text: "Enter password"
                    password: True
                    multiline: False
                CTextInputHelperText:
                    text: "Click the eye icon to toggle visibility"
                CTextInputTrailingIconButton:
                    icon: "view" if pwd.password else "view--off"
                    spacing: 0
                    on_press:
                        pwd.password = not pwd.password

            CTextInputLayoutCircular:
                radius: self.height / 2
                CTextInputLabel:
                    text: "Quick Search"
                CTextInput:
                    hint_text: "Search items..."
                    baseline_color: app.transparent
                    multiline: False
                CTextInputTrailingIconButton:
                    icon: "search"
                    spacing: 0
    """


    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(appkv)


    if __name__ == "__main__":
        MyApp().run()

API
---

.. automodule:: carbonkivy.uix.textinput.textinput
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
