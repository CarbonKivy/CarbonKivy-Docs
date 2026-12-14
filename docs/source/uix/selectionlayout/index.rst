.. _selection-layout:

Selection Layout
================

.. rst-class:: lead

    A vertical adaptive container with built-in ``Single`` or ``Multiple`` selection tracking across child widgets.

Overview
--------

:class:`~carbonkivy.uix.selectionlayout.selectionlayout.CSelectionLayout` combines :class:`~carbonkivy.behaviors.selection_behavior.SelectionBehavior` with :class:`~carbonkivy.uix.boxlayout.boxlayout.CBoxLayout` (``orientation: "vertical"``, ``adaptive: [False, True]``).

Any child widget added to ``CSelectionLayout`` that exposes a boolean property matching ``selection_attr`` (default ``"selected"``)—for example via :class:`~carbonkivy.behaviors.selectable_behavior.SelectableBehavior`—is automatically tracked in ``selected_items``.

Key Properties
--------------

- ``selection_type``: ``"Single"`` *(default)* or ``"Multiple"``
- ``allow_no_selection``: ``False`` *(default)* — set ``True`` to permit zero active items in ``"Single"`` mode
- ``selection_attr``: ``"selected"`` *(default)* — attribute name watched on children
- ``selected_items``: ``DictProperty`` of active items

Example: Interactive Single/Multiple List
-----------------------------------------

.. code-block:: python

    from kivy.lang import Builder
    from kivy.properties import BooleanProperty, StringProperty
    from carbonkivy.app import CarbonApp
    from carbonkivy.behaviors import SelectableBehavior
    from carbonkivy.uix.focuscontainer import FocusContainer
    from carbonkivy.uix.screen import CScreen


    class OptionRow(FocusContainer, SelectableBehavior):
        text = StringProperty()

        def on_touch_down(self, touch):
            if self.collide_point(*touch.pos):
                self.selected = not self.selected
            return super().on_touch_down(touch)


    KV = """
    <OptionRow>:
        adaptive: [False, True]
        padding: [dp(16), dp(12)]
        spacing: dp(12)
        bg_color: app.layer_selected_01 if self.selected else app.layer_01

        canvas.after:
            Color:
                rgba: app.border_interactive if self.selected else app.transparent
            Line:
                width: dp(2)
                points: [self.x + dp(1), self.y + dp(2), self.x + dp(1), self.top - dp(2)]

        CCheckbox:
            active: root.selected
            pos_hint: {"center_y": 0.5}

        CLabel:
            text: root.text
            pos_hint: {"center_y": 0.5}

    CScreen:
        CBoxLayout:
            orientation: "vertical"
            padding: dp(24)
            spacing: dp(16)

            CLabel:
                text: f"Selected count: {len(sel_layout.selected_items)}"
                style: "heading_03"

            CSelectionLayout:
                id: sel_layout
                selection_type: "Multiple"
                spacing: dp(4)

                OptionRow:
                    text: "Standard Tier"
                    default: True
                OptionRow:
                    text: "Priority Support"
                OptionRow:
                    text: "Dedicated SLA"
    """


    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(KV)


    if __name__ == "__main__":
        MyApp().run()

.. figure:: /_static/images/selectionlayout/selectionlayout.png
    :alt: CSelectionLayout multi-select option group with left accent indicators
    :width: 640px
    :class: centered

    ``CSelectionLayout`` displaying selectable rows with active left accent bars.

API
---

.. automodule:: carbonkivy.uix.selectionlayout.selectionlayout
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
