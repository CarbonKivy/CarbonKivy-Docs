.. _selection-behavior:

SelectionBehavior & SelectableBehavior
======================================

.. rst-class:: lead

    Coordinate single-select or multi-select state across any group of child widgets.

Overview
--------

- :class:`~carbonkivy.behaviors.selectable_behavior.SelectableBehavior` gives a child widget ``selected`` and ``default`` boolean properties.
- :class:`~carbonkivy.behaviors.selection_behavior.SelectionBehavior` manages a container's ``selection_items`` and ``selected_items`` dictionary, enforcing ``"Single"`` or ``"Multiple"`` selection rules and optional ``allow_no_selection``.

Used by :class:`~carbonkivy.uix.selectionlayout.selectionlayout.CSelectionLayout`, :class:`~carbonkivy.uix.radio.radio.CRadioGroup`, :class:`~carbonkivy.uix.tab.tab.CTabHeader`, and custom dropdowns (like ``SEDropdown`` in **NfsBrowser**).

Key Properties on ``SelectionBehavior``
---------------------------------------

- ``selection_type``: ``"Single"`` *(default)* or ``"Multiple"``.
- ``allow_no_selection``: ``BooleanProperty(False)`` — whether all items can be deselected in ``"Single"`` mode.
- ``selection_attr``: Name of the boolean attribute watched on children (defaults to ``"selected"``).
- ``selected_items``: ``DictProperty`` mapping currently selected child instances to ``True``.

API
---

.. automodule:: carbonkivy.behaviors.selectable_behavior
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:

.. automodule:: carbonkivy.behaviors.selection_behavior
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
