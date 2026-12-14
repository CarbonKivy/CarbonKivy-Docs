.. _adaptive-behavior:

AdaptiveBehavior
================

.. rst-class:: lead

    Automatically sizes a widget or layout to wrap its content along the X axis, Y axis, or both.

Overview
--------

:class:`~carbonkivy.behaviors.adaptive_behavior.AdaptiveBehavior` eliminates repetitive ``size_hint: None, None`` and ``height: self.minimum_height`` / ``size: self.texture_size`` boilerplate.

- On ``Label`` subclasses (such as :class:`~carbonkivy.uix.label.label.CLabel`): binds ``size`` / ``width`` / ``height`` to ``texture_size``.
- On Layouts (such as :class:`~carbonkivy.uix.boxlayout.boxlayout.CBoxLayout`, :class:`~carbonkivy.uix.gridlayout.gridlayout.CGridLayout`, :class:`~carbonkivy.uix.stacklayout.stacklayout.CStackLayout`): binds ``size`` / ``width`` / ``height`` to ``minimum_size`` / ``minimum_width`` / ``minimum_height``.

Usage
-----

Set ``adaptive`` as a 2-element boolean list ``[adaptive_x, adaptive_y]``:

.. code-block:: kv

    CBoxLayout:
        orientation: "vertical"
        adaptive: [False, True]  # Full width (size_hint_x: 1), height fits children
        padding: dp(16)
        spacing: dp(8)

        CLabel:
            text: "Auto-wrapping title"
            adaptive: [False, True]

API
---

.. automodule:: carbonkivy.behaviors.adaptive_behavior
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
