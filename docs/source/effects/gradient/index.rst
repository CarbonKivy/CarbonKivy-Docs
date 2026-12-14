.. _gradient-effect:

GradientEffect
==============

.. rst-class:: lead

    GPU GLSL shader mixin supporting smooth linear and radial gradients with optional animated sine-wave motion.

Overview
--------

:class:`~carbonkivy.effects.gradient.GradientEffect` replaces a widget's ``canvas`` with a custom ``RenderContext`` fragment shader supporting both ``"linear"`` and ``"radial"`` gradients, plus animated wave distortion (``gradient_animated``).

Ideal for hero cards, status banners, and dynamic screen backdrops.

.. important::

    Always place ``GradientEffect`` **first** in your class inheritance list (e.g., ``class GradientBox(GradientEffect, BoxLayout):``) so its ``RenderContext`` is created before ``BoxLayout`` initializes.

Key Properties
--------------

- ``gradient_type``: ``"linear"`` *(default)* or ``"radial"``
- ``gradient_color_top``: Top/outer RGBA color (defaults to white ``[1, 1, 1, 1]``)
- ``gradient_color_bottom``: Bottom/inner RGBA color (defaults to Carbon Blue 60 ``#0F62FE``)
- ``gradient_linear_bounds``: ``[start, end]`` normalized range for linear interpolation (defaults to ``[0.0, 1.0]``)
- ``gradient_radial_radius``: Normalized radius for radial gradients (defaults to ``0.7``)
- ``gradient_radial_center``: ``[x, y]`` center in UV space (defaults to ``[0.5, 0.5]``)
- ``gradient_animated``: ``True`` *(default)* to animate the wave offset
- ``gradient_speed``: Animation speed multiplier (defaults to ``1.0``)
- ``gradient_wave_height``: Sine wave amplitude (defaults to ``0.05``)
- ``gradient_wave_count``: Wave frequency across X (defaults to ``4.0``)
- ``render_fps``: Shader update rate (defaults to ``60.0``)

Example: Animated Linear & Radial Cards
---------------------------------------

.. code-block:: python

    from kivy.lang import Builder
    from carbonkivy.uix.boxlayout import CBoxLayout
    from carbonkivy.app import CarbonApp
    from carbonkivy.effects import GradientEffect
    from carbonkivy.uix.screen import CScreen


    class GradientLayout(GradientEffect, CBoxLayout):
        pass


    KV = """
    CScreen:
        CStackLayout:
            padding: dp(24)
            spacing: dp(24)
            size_hint: 1, 1

            GradientLayout:
                orientation: "vertical"
                padding: dp(24)
                gradient_type: "linear"
                gradient_color_top: app.blue_80
                gradient_color_bottom: app.blue_50
                gradient_animated: True
                gradient_wave_height: 0.06
                gradient_wave_count: 3.5
                size_hint: 1, 0.5

                CLabelNeutral:
                    text: "Animated Linear Wave Gradient"
                    style: "heading_04"
                    color: app.text_on_color

            GradientLayout:
                orientation: "vertical"
                padding: dp(24)
                gradient_type: "radial"
                gradient_color_top: app.gray_100
                gradient_color_bottom: app.teal_50
                gradient_radial_center: [0.25, 0.7]
                gradient_radial_radius: 0.85
                gradient_animated: True
                size_hint: 1, 0.5

                CLabelNeutral:
                    text: "Animated Radial Gradient"
                    style: "heading_04"
                    color: app.text_on_color
    """


    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(KV)


    if __name__ == "__main__":
        MyApp().run()

API
---

.. automodule:: carbonkivy.effects.gradient
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
