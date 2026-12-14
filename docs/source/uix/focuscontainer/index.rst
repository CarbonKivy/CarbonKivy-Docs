.. _focus-container:

Focus Container
===============

.. rst-class:: lead

    A focusable, hoverable ``BoxLayout`` container ideal for interactive list rows, selectable option cards, and custom composite controls.

Overview
--------

:class:`~carbonkivy.uix.focuscontainer.focuscontainer.FocusContainer` combines :class:`~carbonkivy.behaviors.adaptive_behavior.AdaptiveBehavior`, :class:`~carbonkivy.behaviors.background_color_behavior.BackgroundColorBehaviorRectangular`, :class:`~carbonkivy.behaviors.state_focus_behavior.StateFocusBehavior`, :class:`~carbonkivy.behaviors.hover_behavior.HoverBehavior`, and :class:`~carbonkivy.behaviors.declarative_behavior.DeclarativeBehavior`.

It defaults ``hover_color`` to ``app.layer_hover_01`` and consumes touch events inside its bounds so child interactions stay isolated.

Example: Focusable Row with Checkbox
------------------------------------

.. code-block:: kv

    <SelectableRow@FocusContainer>:
        adaptive: [False, True]
        padding: [dp(16), dp(12)]
        spacing: dp(12)
        bg_color: app.layer_01
        line_color_focus: app.focus

        CCheckbox:
            id: chk
            pos_hint: {"center_y": 0.5}

        CLabel:
            text: "Enable automated backups"
            pos_hint: {"center_y": 0.5}

.. figure:: /_static/images/focuscontainer/focuscontainer.png
    :alt: FocusContainer interactive settings rows
    :width: 640px
    :class: centered

    Interactive ``FocusContainer`` rows with Carbon focus ring styling.

API
---

.. automodule:: carbonkivy.uix.focuscontainer.focuscontainer
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
