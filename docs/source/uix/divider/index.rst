.. _divider:

Divider
=======

.. rst-class:: lead

    Lightweight horizontal or vertical rule used to separate sections in forms, cards, modals, and toolbars.

Overview
--------

:class:`~carbonkivy.uix.divider.divider.CDivider` renders a clean 1dp separator line colored by ``app.background_active`` by default.

Key Properties
--------------

- ``orientation``: ``"horizontal"`` *(default)* or ``"vertical"``.
- ``divider_width``: Thickness of the divider line (defaults to ``dp(1)``).
- ``color``: Line RGBA color (defaults to ``app.background_active``).

Example: Horizontal & Vertical Separators
-----------------------------------------

.. code-block:: kv

    CBoxLayout:
        orientation: "vertical"
        adaptive: [False, True]
        padding: dp(16)
        spacing: dp(16)

        CLabel:
            text: "Account Settings"
            style: "heading_03"

        CDivider:

        CBoxLayout:
            adaptive: [False, True]
            spacing: dp(16)

            CButtonGhost:
                text: "Profile"

            CDivider:
                orientation: "vertical"

            CButtonGhost:
                text: "Security"

.. figure:: /_static/images/divider/divider.png
    :alt: Horizontal and vertical CDivider components inside an account settings card
    :width: 640px
    :class: centered

    Horizontal ``CDivider`` separating sections and vertical ``CDivider`` lines separating action buttons.

API
---

.. automodule:: carbonkivy.uix.divider.divider
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
