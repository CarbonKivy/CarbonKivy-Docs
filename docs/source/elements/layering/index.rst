.. _layering-model:

Layering Model
==============

.. rst-class:: lead

    Carbon's layering model creates clear visual depth across backgrounds, cards, panels, and input fields without heavy drop shadows.

Overview
--------

Instead of relying solely on elevation shadows, Carbon organizes surfaces into stacked layers (``background`` -> ``layer_01`` -> ``layer_02`` -> ``layer_03``) and pairs form fields to the layer they sit on (``field_01`` -> ``field_02`` -> ``field_03``).

.. tab-set::

    .. tab-item:: Layering

        .. figure:: /_static/images/elements/layering_model_light.png
            :alt: Carbon Layering Model Light
            :class: centered


Automatic Nesting with ``HierarchicalLayerBehavior``
----------------------------------------------------

Widgets such as :class:`~carbonkivy.uix.textinput.textinput.CTextInputLayout` and :class:`~carbonkivy.uix.loading.loading.CLoadingIndicator` inherit from :class:`~carbonkivy.behaviors.hierarchical_layer_behavior.HierarchicalLayerBehavior`.

When nested inside another ``HierarchicalLayerBehavior`` container, ``layer_code`` alternates automatically between ``1`` and ``2`` so inputs and nested panels always contrast cleanly against their parent surface.

Example
-------

.. code-block:: kv

    CScreen:
        bg_color: app.background

        CBoxLayout:
            orientation: "vertical"
            padding: dp(24)
            spacing: dp(24)
            bg_color: app.layer_01

            CLabel:
                text: "Layer 01 Card"
                style: "heading_03"

            CBoxLayout:
                orientation: "vertical"
                padding: dp(16)
                spacing: dp(16)
                bg_color: app.layer_02

                CLabel:
                    text: "Nested Layer 02 Panel"
                    style: "heading_02"

                CTextInputLayout:
                    CTextInputLabel:
                        text: "Nested Input"
                    CTextInput:
                        hint_text: "Automatically styled for the active layer"
