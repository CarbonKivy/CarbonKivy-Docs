.. _dropdown:

Dropdown
========

.. rst-class:: lead

    Floating elevated menu anchored to a trigger widget (``master``) with automatic viewport boundary flipping.

Overview
--------

:class:`~carbonkivy.uix.dropdown.dropdown.CDropdown` inherits from :class:`~carbonkivy.uix.boxlayout.boxlayout.CBoxLayout` and :class:`~carbonkivy.behaviors.elevation_behavior.ElevationBehavior`. When ``visibility`` is set to ``True``, it computes its screen position relative to ``master``, flips ``Upward``/``Downward`` automatically if near a window edge, and adds itself to ``Window``. Tapping outside dismisses it automatically.

.. figure:: /_static/images/dropdown/dropdown.png
    :alt: CDropdown overlay menu anchored below trigger button
    :width: 460px
    :class: centered

    Trigger button with an open ``CDropdown`` menu showing selectable items.

Key Properties
--------------

- ``master``: The trigger widget the dropdown anchors to.
- ``visibility``: ``BooleanProperty(False)`` — set to ``True`` to open, ``False`` to close.
- ``pointer``: Preferred direction ``"Upward"`` *(default)* or ``"Downward"``.
- ``margin``: Optional horizontal edge margin when clamped near window sides.

Step-by-Step Example: Single-Select Filter Dropdown
---------------------------------------------------

Combine ``CDropdown`` with :class:`~carbonkivy.behaviors.selection_behavior.SelectionBehavior` and :class:`~carbonkivy.behaviors.selectable_behavior.SelectableBehavior` to build single-select menus:

.. tab-set::

    .. tab-item:: Python

        .. code-block:: python

            from kivy.lang import Builder
            from kivy.properties import ObjectProperty, StringProperty
            from kivy.uix.behaviors import ButtonBehavior
            from carbonkivy.app import CarbonApp
            from carbonkivy.behaviors import SelectableBehavior, SelectionBehavior
            from carbonkivy.uix.boxlayout import CBoxLayout
            from carbonkivy.uix.dropdown import CDropdown
            from carbonkivy.uix.screen import CScreen


            class RoleOption(ButtonBehavior, CBoxLayout, SelectableBehavior):
                text = StringProperty()


            class RoleDropdown(SelectionBehavior, CDropdown):
                role = StringProperty("Admin")

                def on_selected_items(self, *args) -> None:
                    for item in self.selected_items:
                        self.role = item.text
                    self.visibility = False


            class HomeScreen(CScreen):
                role_dropdown = ObjectProperty()

                def on_kv_post(self, base_widget) -> None:
                    self.role_dropdown = RoleDropdown(master=self.ids.filter_btn)
                    return super().on_kv_post(base_widget)


            KV = """
            <RoleOption>:
                adaptive: [False, True]
                padding: [dp(16), dp(12)]
                bg_color: app.layer_selected_01 if self.selected else app.transparent
                on_press: self.selected = True

                CLabel:
                    text: root.text
                    pos_hint: {"center_y": 0.5}

            <RoleDropdown>:
                width: dp(220)
                padding: dp(4)
                shadow_color: [0, 0, 0, 0.2]
                shadow_blur_radius: dp(8)

                RoleOption:
                    text: "Admin"
                    default: True
                RoleOption:
                    text: "Editor"
                RoleOption:
                    text: "Viewer"

            <HomeScreen>:
                CButtonPrimary:
                    id: filter_btn
                    text: f"Role: {root.role_dropdown.role if root.role_dropdown else 'Admin'}"
                    icon: "list--dropdown"
                    pos_hint: {"center_x": 0.5, "center_y": 0.5}
                    on_press:
                        root.role_dropdown.visibility = True
            """


            class MyApp(CarbonApp):
                def build(self) -> HomeScreen:
                    Builder.load_string(KV)
                    return HomeScreen()


            if __name__ == "__main__":
                MyApp().run()

API
---

.. automodule:: carbonkivy.uix.dropdown.dropdown
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
