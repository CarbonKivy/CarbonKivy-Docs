.. _shimmer-effect:

ShimmerEffect
=============

.. rst-class:: lead

    GPU-accelerated diagonal skeleton loading shimmer for images, labels, and placeholder cards.

Overview
--------

:class:`~carbonkivy.effects.shimmer.ShimmerEffect` renders an animated diagonal highlight wave across any widget while ``shimmering`` is ``True``. Once your data or image finishes loading (e.g., in ``AsyncImage.on_load``), set ``self.shimmering = False`` to restore normal texture rendering.

.. important::

    Place ``ShimmerEffect`` **first** in your mixin inheritance list (e.g., ``class ShimmerImage(ShimmerEffect, AsyncImage):``).

Key Properties
--------------

- ``shimmering``: ``BooleanProperty(False)`` — toggles the shimmer shader on/off.
- ``shimmer_speed``: ``NumericProperty(1.5)`` — speed of the diagonal highlight sweep.
- ``shimmer_base_color``: ``ColorProperty([0.6, 0.6, 0.6, 1])`` — base skeleton tone.
- ``shimmer_shine_color``: ``ColorProperty([0.9, 0.9, 0.9, 1])`` — highlight sweep tone.
- ``render_fps``: ``NumericProperty(60.0)`` — animation frame rate.

Example: Image Skeleton Loader
------------------------------

.. code-block:: python

    from kivy.lang import Builder
    from kivy.uix.image import AsyncImage
    from carbonkivy.app import CarbonApp
    from carbonkivy.effects import ShimmerEffect
    from carbonkivy.uix.screen import CScreen


    class ShimmerImage(ShimmerEffect, AsyncImage):
        def on_load(self, *args) -> None:
            self.shimmering = False


    KV = """
    CScreen:
        CBoxLayout:
            orientation: "vertical"
            padding: dp(32)
            spacing: dp(16)

            ShimmerImage:
                id: hero_img
                source: ""
                shimmering: True
                shimmer_base_color: app.skeleton_background
                shimmer_shine_color: app.skeleton_element
                size_hint: None, None
                size: dp(320), dp(200)
                pos_hint: {"center_x": 0.5}

            CButtonPrimary:
                text: "Toggle Shimmer"
                pos_hint: {"center_x": 0.5}
                on_press:
                    hero_img.shimmering = not hero_img.shimmering
    """


    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(KV)


    if __name__ == "__main__":
        MyApp().run()

.. figure:: /_static/images/effects/shimmer_effect.png
    :alt: ShimmerEffect skeleton loading card
    :width: 560px
    :class: centered

    Skeleton image and text placeholder card rendered with ``ShimmerEffect``.

API
---

.. automodule:: carbonkivy.effects.shimmer
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
