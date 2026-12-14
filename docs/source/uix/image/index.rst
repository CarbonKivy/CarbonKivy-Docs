.. _cimage:

Image
=====

.. rst-class:: lead

    An ``AsyncImage`` subclass that preserves a fixed aspect ``ratio`` automatically when sized along one axis.

Overview
--------

:class:`~carbonkivy.uix.image.image.CImage` inherits from :class:`~kivy.uix.image.AsyncImage` and :class:`~carbonkivy.behaviors.declarative_behavior.DeclarativeBehavior`. Set ``ratio`` (default ``[4, 3]``) and keep ``size_hint_y: None`` to automatically scale ``height = width * (h_ratio / w_ratio)`` as the image loads or resizes.

Example: 16:9 Product Card Image
--------------------------------

.. code-block:: kv

    CBoxLayout:
        orientation: "vertical"
        adaptive: [False, True]
        size_hint_x: None
        width: dp(320)
        bg_color: app.layer_01
        padding: dp(16)
        spacing: dp(12)

        CImage:
            source: "product.jpg"
            ratio: [16, 9]
            fit_mode: "cover"

        CLabel:
            text: "16:9 Responsive Image"
            style: "heading_02"

.. figure:: /_static/images/image/cimage.png
    :alt: CImage 16:9 aspect ratio card
    :width: 640px
    :class: centered

    Product card displaying a 16:9 ``CImage`` above Carbon typography.

API
---

.. automodule:: carbonkivy.uix.image.image
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
