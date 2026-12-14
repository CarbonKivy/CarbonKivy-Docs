.. _frosted-glass-effect:

FrostedGlassEffect
==================

.. rst-class:: lead

    Real-time translucent frosted glass using golden-angle spiral blurring, vibrancy saturation boost, film grain, rounded borders, and FBO background capture.

Overview
--------

:class:`~carbonkivy.effects.frostedglasseffect.FrostedGlassEffect` captures a target ``background`` widget into an offscreen ``Fbo``, applies a 128-tap golden-angle spiral Gaussian-like blur in GLSL, boosts color vibrancy (``saturation``), adds subtle film grain, and draws a tinted ``overlay_color`` with a crisp ``SmoothLine`` border.

Ideal for floating translucent toolbars, glassmorphic cards, and overlay panels.

Key Properties
--------------

.. list-table::
    :header-rows: 1
    :widths: 24 22 54

    *   - Property
        - Default
        - Description
    *   - ``background``
        - ``None``
        - Widget whose canvas is captured and blurred behind the glass.
    *   - ``blur_size``
        - ``0.03``
        - Normalized spiral blur radius.
    *   - ``saturation``
        - ``1.8``
        - Vibrancy multiplier applied to blurred background colors.
    *   - ``overlay_color``
        - ``[0.1, 0.1, 0.1, 0.35]``
        - Translucent RGBA tint mixed over the blurred surface.
    *   - ``border_radius``
        - ``[0, 0, 0, 0]``
        - 4-element corner radius list.
    *   - ``outline_color``
        - ``[1.0, 1.0, 1.0, 0.4]``
        - Border stroke RGBA color.
    *   - ``outline_width``
        - ``1``
        - Border stroke width in pixels.

Step-by-Step Example
--------------------

1. Create a layout subclass mixing ``BoxLayout`` and ``FrostedGlassEffect``.
2. Place your backdrop content in a sibling/underlying widget with an ``id`` (e.g., ``id: backdrop``).
3. Bind ``background: backdrop`` on the glass container.

.. code-block:: python

    from kivy.lang import Builder
    from kivy.uix.boxlayout import BoxLayout
    from carbonkivy.app import CarbonApp
    from carbonkivy.effects import FrostedGlassEffect
    from carbonkivy.uix.screen import CScreen


    class FrostedGlass(BoxLayout, FrostedGlassEffect):
        def __init__(self, **kwargs) -> None:
            super().__init__(**kwargs)


    KV = """
    CScreen:
        CFloatLayout:
            CBoxLayout:
                id: backdrop
                orientation: "vertical"
                padding: dp(32)
                spacing: dp(16)
                bg_color: app.background

                CLabel:
                    text: "CarbonKivy Glassmorphism"
                    style: "heading_06"
                    color: app.interactive

                CLabel:
                    text: "Content behind FrostedGlassEffect is captured via FBO and blurred in real time using a golden-angle spiral shader."
                    style: "body_02"

            FrostedGlass:
                background: backdrop
                size_hint: None, None
                size: dp(360), dp(140)
                pos_hint: {"center_x": 0.5, "center_y": 0.45}
                padding: dp(20)
                blur_size: 0.04
                saturation: 1.6
                overlay_color: [0.06, 0.38, 1.0, 0.22]
                border_radius: [dp(16), dp(16), dp(16), dp(16)]
                outline_color: [1, 1, 1, 0.45]

                CLabel:
                    text: "Floating Frosted Panel"
                    style: "heading_03"
                    color: app.text_on_color
                    pos_hint: {"center_y": 0.5}
    """


    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(KV)


    if __name__ == "__main__":
        MyApp().run()

.. figure:: /_static/images/effects/frosted_glass.png
    :alt: FrostedGlassEffect translucent overlay panel
    :class: centered

    Translucent ``FrostedGlassEffect`` panel blurring underlying Carbon typography and color swatches.

API
---

.. automodule:: carbonkivy.effects.frostedglasseffect
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
