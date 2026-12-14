.. _hover-behavior:

HoverBehavior
=============

.. rst-class:: lead

    Detects desktop mouse hover over widgets and automatically transitions ``_bg_color`` to ``hover_color`` when paired with ``BackgroundColorBehavior``.

Overview
--------

On non-mobile platforms (``DEVICE_TYPE != "mobile"``), :class:`~carbonkivy.behaviors.hover_behavior.HoverBehavior` binds to ``Window.mouse_pos`` and sets ``hover = True`` when the cursor is over the widget (respecting visibility, ``disabled``, ``cstate != "disabled"``, and nested child hover precedence).

Key Properties
--------------

- ``hover``: Read-only/reactive ``BooleanProperty`` (``True`` when pointer is hovering).
- ``hover_enabled``: Enable or disable hover tracking (defaults to ``True``).
- ``hover_color``: Background color applied while ``hover`` is ``True``.

Example
-------

.. code-block:: python

    from carbonkivy.behaviors import BackgroundColorBehaviorRectangular, HoverBehavior
    from kivy.uix.boxlayout import BoxLayout

    class HoverCard(BackgroundColorBehaviorRectangular, HoverBehavior, BoxLayout):
        pass

.. code-block:: kv

    HoverCard:
        bg_color: app.layer_01
        hover_color: app.layer_hover_01

API
---

.. automodule:: carbonkivy.behaviors.hover_behavior
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
