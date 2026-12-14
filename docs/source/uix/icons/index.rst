.. _icons:

Icons
=====

.. rst-class:: lead

    Icons are visual symbols used to represent ideas, objects, or actions. They communicate messages at a glance, afford interactivity, and draw attention to important information.

Overview
--------

.. figure:: /_static/images/icons/carbondesignicons.svg
    :class: centered

.. seealso::

    `Icons - Carbon Design System <https://carbondesignsystem.com/elements/icons/library/>`_

CarbonKivy provides :class:`~carbonkivy.uix.icon.icon.CIcon` (rectangular background) and :class:`~carbonkivy.uix.icon.icon.CIconCircular` (rounded/circular background or image avatar).

`Access the icon font here <https://github.com/CarbonKivy/CarbonKivy/tree/master/carbonkivy/data/Icons/carbondesignicons.ttf>`_.
For the complete dictionary of glyph names, see `CarbonKivy Glyph Codes Dictionary <https://github.com/CarbonKivy/CarbonKivy/tree/master/carbonkivy/theme/icons.py>`_.

.. code-block:: kv

    CIcon:
        icon: "shopping--cart"
        color: app.interactive
        font_size: plex_24

    CIconCircular:
        icon: "checkmark"
        color: app.text_on_color
        bg_color: app.support_success
        font_size: plex_16
        size: dp(28), dp(28)
        radius: [self.height / 2]

Example: Browse All Available Glyphs
------------------------------------

.. figure:: /_static/images/icons/carbondesignicons.png
    :class: centered

Run the script below to inspect every glyph in ``ibm_icons``:

.. code-block:: python

    from kivy.lang import Builder
    from kivy.uix.recycleview import RecycleView
    from carbonkivy.app import CarbonApp
    from carbonkivy.theme.icons import ibm_icons
    from carbonkivy.uix.screen import CScreen

    appkv = """
    CScreen:
        CLabel:
            text: f"{app.icon_count} glyphs"
            color: app.text_primary
            style: "heading_04"
            padding: dp(8)
            pos_hint: {"top": 1}

        IconView:
            size_hint: 1, 0.9
            viewclass: "MyIcon"
            bar_width: "20dp"
            do_scroll_x: False
            scroll_type: ['bars', 'content']

            RecycleGridLayout:
                cols: 2
                default_size: None, None
                default_size_hint: 1, None
                size_hint: 1, None
                height: self.minimum_height
                padding: dp(16)
                spacing: dp(20)

    <MyIcon@CAnchorLayout>:
        anchor_x: 'center'
        anchor_y: 'center'
        size_hint: 1, 1
        text: ""
        icon: ""

        CBoxLayout:
            spacing: "20dp"
            orientation: "vertical"
            adaptive: [False, True]
            CIcon:
                icon: root.icon
                font_size: plex_32
                pos_hint: {'center_x': 0.5}
            CLabel:
                text: root.text
                halign: "center"
    """

    class IconView(RecycleView):
        def __init__(self, **kwargs):
            super().__init__(**kwargs)
            self.data = [{"icon": name, "text": name} for name in ibm_icons.keys()]

    class MyApp(CarbonApp):
        def __init__(self, *args, **kwargs):
            super().__init__(*args, **kwargs)
            self.icon_count = len(ibm_icons)

        def build(self) -> CScreen:
            return Builder.load_string(appkv)

    if __name__ == "__main__":
        MyApp().run()

API
---

.. automodule:: carbonkivy.uix.icon.icon
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
