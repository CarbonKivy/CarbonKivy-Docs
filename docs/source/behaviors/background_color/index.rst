.. _background-color-behavior:

BackgroundColorBehavior
=======================

.. rst-class:: lead

    Adds background fill, background image, border lines, focus inset borders, rotation angle, and interactive ``cstate`` management to any widget.

Variants
--------

- :class:`~carbonkivy.behaviors.background_color_behavior.BackgroundColorBehaviorRectangular`: Sharp rectangular background and border lines (default Carbon style).
- :class:`~carbonkivy.behaviors.background_color_behavior.BackgroundColorBehaviorCircular`: Rounded rectangle background and smooth rounded border lines controlled by ``radius``.

Key Properties
--------------

- ``bg_color``, ``bg_color_focus``, ``bg_color_disabled``, ``active_color``
- ``bg_source``: Path to an optional background image.
- ``line_color``, ``line_color_focus``, ``line_color_disabled``, ``line_width``
- ``inset_color``, ``inset_color_focus``, ``inset_color_disabled``, ``inset_width``
- ``radius``: 4-value corner radius (for ``BackgroundColorBehaviorCircular``).
- ``angle``, ``background_origin``: Rotate the background and borders around the widget center or custom origin.
- ``cstate``: ``"normal"``, ``"active"``, or ``"disabled"`` (synchronizes with Kivy's ``disabled`` property).

Example: Custom Rounded Card
----------------------------

.. code-block:: python

    from kivy.uix.boxlayout import BoxLayout
    from carbonkivy.behaviors import (
        AdaptiveBehavior,
        BackgroundColorBehaviorCircular,
        DeclarativeBehavior,
    )

    class RoundedCard(
        AdaptiveBehavior,
        BackgroundColorBehaviorCircular,
        BoxLayout,
        DeclarativeBehavior,
    ):
        pass

.. code-block:: kv

    RoundedCard:
        orientation: "vertical"
        adaptive: [False, True]
        padding: dp(16)
        radius: dp(16)
        bg_color: app.layer_01
        line_color: app.border_subtle_01
        line_width: dp(1)

API
---

.. automodule:: carbonkivy.behaviors.background_color_behavior
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
