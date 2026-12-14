.. _elevation-behavior:

ElevationBehavior
=================

.. rst-class:: lead

    Renders a configurable Kivy ``BoxShadow`` underneath any widget or layout.

Key Properties
--------------

- ``shadow_color``: RGBA shadow color (default unset/transparent until assigned).
- ``shadow_offset``: ``[x, y]`` offset (defaults to ``[dp(1), dp(-1.25)]``).
- ``shadow_blur_radius``: Soft blur radius (defaults to ``0``).
- ``shadow_spread_radius``: ``[x, y]`` spread (defaults to ``[0, 0]``).
- ``shadow_border_radius``: 4-value corner radius matching rounded widgets.

Example
-------

.. code-block:: python

    from kivy.uix.boxlayout import BoxLayout
    from carbonkivy.behaviors import (
        AdaptiveBehavior,
        BackgroundColorBehaviorCircular,
        ElevationBehavior,
    )

    class ElevatedCard(
        AdaptiveBehavior,
        BackgroundColorBehaviorCircular,
        ElevationBehavior,
        BoxLayout,
    ):
        pass

.. code-block:: kv

    ElevatedCard:
        adaptive: [False, True]
        padding: dp(16)
        bg_color: app.layer_01
        radius: dp(12)
        shadow_color: [0, 0, 0, 0.2]
        shadow_blur_radius: dp(16)
        shadow_offset: [0, dp(-4)]
        shadow_border_radius: self.radius

API
---

.. automodule:: carbonkivy.behaviors.elevation_behavior
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
