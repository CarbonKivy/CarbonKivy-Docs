.. _state-focus-behavior:

StateFocusBehavior
==================

.. rst-class:: lead

    Tracks focus state on touch and applies Carbon's ``bg_color_focus``, ``inset_color_focus``, and ``line_color_focus`` tokens.

Key Properties
--------------

- ``focus``: ``BooleanProperty(False)`` — becomes ``True`` when tapped/clicked, and ``False`` when clicking outside.
- ``focus_enabled``: ``BooleanProperty(True)`` — controls whether ``Window.on_touch_down`` updates ``focus``.

Example
-------

.. code-block:: kv

    FocusContainer:
        bg_color: app.layer_01
        bg_color_focus: app.layer_01
        line_color_focus: app.focus
        inset_color_focus: app.focus_inset

API
---

.. automodule:: carbonkivy.behaviors.state_focus_behavior
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
