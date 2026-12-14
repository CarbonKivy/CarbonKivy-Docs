.. _hierarchical-layer-behavior:

HierarchicalLayerBehavior
=========================

.. rst-class:: lead

    Automatically alternates ``layer_code`` between ``1`` and ``2`` when widgets are nested inside layered containers.

Overview
--------

Carbon's layering model stacks alternating surface tones (``layer_01`` ↔ ``layer_02``, ``field_01`` ↔ ``field_02``). When a widget inheriting :class:`~carbonkivy.behaviors.hierarchical_layer_behavior.HierarchicalLayerBehavior` is attached to a parent that also inherits it, ``layer_code`` flips automatically from ``1`` to ``2`` (or ``2`` to ``1``).

Example
-------

.. code-block:: kv

    CTextInputLayout:
        # layer_code == 1 -> uses app.field_01
        CTextInput:
            hint_text: "Top-level field"

.. seealso::

    :ref:`layering-model`

API
---

.. automodule:: carbonkivy.behaviors.hierarchical_layer_behavior
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
