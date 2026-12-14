.. _tooltip-behavior:

TooltipBehavior
===============

.. rst-class:: lead

    Attaches a :class:`~carbonkivy.uix.tooltip.tooltip.CTooltip` or :class:`~carbonkivy.uix.toggletip.toggletip.CToggletip` to any widget.

Overview
--------

Set ``self.tooltip`` to an instance of ``CTooltip`` or ``CToggletip`` (any widget implementing ``set_visibility(instance, visibility)``). When mixed with :class:`~carbonkivy.behaviors.hover_behavior.HoverBehavior`, hovering automatically shows and hides the tooltip.

Example
-------

.. code-block:: python

    from carbonkivy.behaviors import TooltipBehavior
    from carbonkivy.uix.button import CButtonPrimary
    from carbonkivy.uix.tooltip import CTooltip

    class InfoButton(CButtonPrimary, TooltipBehavior):
        def __init__(self, **kwargs) -> None:
            super().__init__(**kwargs)
            self.tooltip = CTooltip(text="Saves your current configuration.")

API
---

.. automodule:: carbonkivy.behaviors.tooltip_behavior
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
