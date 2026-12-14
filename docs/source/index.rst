.. CarbonKivy documentation master file.

CarbonKivy - Carbon Design System for Kivy
==========================================

.. rst-class:: lead

    Build modern, accessible, cross-platform Python applications with IBM's `Carbon Design System <https://www.carbondesignsystem.com/>`_ powered by `Kivy <https://kivy.org>`_.

.. image:: _static/images/carbon1.png
    :alt: CarbonKivy Design Showcase
    :class: centered

.. grid:: 1 2 3 3
    :gutter: 3
    :margin: 3 0 3 0

    .. grid-item-card:: Release 0.0.6 on PyPI
        :link: changelog
        :link-type: doc

        Now live on PyPI! Install with ``pip install carbonkivy==0.0.6`` for GLSL shaders, Frosted Glass, animated Gradients, Tabs, Dropdowns, and more.

    .. grid-item-card:: 5-Minute Quickstart
        :link: getting_started/index
        :link-type: doc

        Go from ``pip install`` to a themed multi-screen CarbonKivy app with live theme switching and responsive layouts.

    .. grid-item-card:: Real-World Patterns
        :link: patterns/index
        :link-type: doc

        Step-by-step recipes from production CarbonKivy apps covering auth flows, filter toolbars, tabbed modals, and frosted glass toolbars.

Quick Install
-------------

.. tab-set::

    .. tab-item:: PyPI (Recommended)

        .. code-block:: bash

            pip install carbonkivy==0.0.6

    .. tab-item:: Latest Development

        .. code-block:: bash

            pip install git+https://github.com/CarbonKivy/CarbonKivy.git@master

    .. tab-item:: Hot Reload (Optional)

        .. code-block:: bash

            pip install kaki

Why CarbonKivy?
---------------

CarbonKivy brings IBM's battle-tested Carbon Design System directly into Kivy's hardware-accelerated Python UI engine—giving you a cohesive design language across **Android, iOS, Windows, macOS, and Linux** without writing boilerplate canvas instructions.

.. grid:: 1 2 2 2
    :gutter: 3

    .. grid-item-card:: 40+ Carbon Components & Layouts
        :link: uix/index
        :link-type: doc

        Buttons, Text Inputs (rectangular & pill), Modals, Notifications, Tabs, Date Pickers, Dropdowns, Code Snippets, UI Shell, and Responsive Grids.

    .. grid-item-card:: 4 Built-in Themes & Design Tokens
        :link: elements/theme/index
        :link-type: doc

        Switch between ``White``, ``Gray10``, ``Gray90``, and ``Gray100`` at runtime. Automatic layering tokens, IBM Plex typography, and 1,900+ Carbon icons.

    .. grid-item-card:: GPU Shader Effects
        :link: effects/index
        :link-type: doc

        Built-in ``FrostedGlassEffect`` (golden-angle spiral blur), ``GradientEffect`` (linear/radial wave shaders), ``ShimmerEffect``, and ``ElasticScrollEffect``.

    .. grid-item-card:: Composable Behaviors
        :link: behaviors/index
        :link-type: doc

        Mix in ``AdaptiveBehavior``, ``ElevationBehavior``, ``HierarchicalLayerBehavior``, ``HoverBehavior``, ``StateFocusBehavior``, ``SelectionBehavior``, and ``DeclarativeBehavior``.

Minimal Example
---------------

Create a working, themed CarbonKivy app in under 25 lines of Python:

.. code-block:: python

    from kivy.lang import Builder
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.screen import CScreen

    KV = """
    CScreen:
        CBoxLayout:
            orientation: "vertical"
            adaptive: [False, True]
            padding: dp(24)
            spacing: dp(16)
            pos_hint: {"center_x": 0.5, "center_y": 0.5}

            CLabel:
                text: "Carbon Design System"
                style: "heading_04"
                halign: "center"

            CButtonPrimary:
                text: "Toggle Theme"
                role: "Large Productive"
                icon: "contrast"
                pos_hint: {"center_x": 0.5}
                on_press:
                    app.theme = "Gray100" if app.theme == "White" else "White"
    """

    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(KV)

    if __name__ == "__main__":
        MyApp().run()

Explore the Documentation
-------------------------

.. toctree::
    :hidden:

    Introduction <self>

.. toctree::
    :hidden:

    carbondesignsystem
    contributing
    financialsupport
    showcase

.. toctree::
    :hidden:

    getting_started/index
    patterns/index
    changelog

.. tab-set::

    .. tab-item:: Elements

        Basic Elements of the CarbonKivy library.

        .. toctree::
            :maxdepth: 2
            :glob:

            elements/index

    .. tab-item:: Components

        List of the available Components of the CarbonKivy library.

        .. toctree::
            :maxdepth: 2
            :glob:

            uix/index

    .. tab-item:: Behaviors

        Composable mixin behaviors powering CarbonKivy widgets.

        .. toctree::
            :maxdepth: 2
            :glob:

            behaviors/index

    .. tab-item:: Effects

        GPU GLSL shader effects and elastic scroll physics.

        .. toctree::
            :maxdepth: 2
            :glob:

            effects/index

.. toctree::
    :hidden:

    build_instructions/index
    devtools/index
    utilities/index
