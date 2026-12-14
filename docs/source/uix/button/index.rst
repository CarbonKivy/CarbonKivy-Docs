.. _button:

Button
======

.. rst-class:: lead

    Buttons are used to initialize an action. Button labels express what action will occur when the user interacts with it.

Overview
--------

.. figure:: /_static/images/button/carbondesignbuttons.png
    :alt: Carbon Design Button
    :class: centered

    Carbon Design Buttons Overview

Buttons are clickable elements that are used to trigger actions. They communicate calls to action to the user and allow users to interact with pages in a variety of ways.

CarbonKivy provides 5 built-in semantic button classes—``CButtonPrimary``, ``CButtonSecondary``, ``CButtonTertiary``, ``CButtonGhost``, and ``CButtonDanger``—plus ``CButton`` (rectangular) and ``CButtonCircular`` (rounded/pill) base classes for custom styling.

Live demo
---------

Click the below buttons to test user interactivity.

.. note::

    This live demo contains only a preview of functionality and styles available for this component. Actual widgets may not show the exact same behavior but similar to expected.

.. tab-set::

    .. tab-item:: Primary

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-button--default&amp;globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CButtonPrimary:
                text: "Button"
                role: "Large Productive"
                # icon: "add"

    .. tab-item:: Secondary

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-button--secondary&amp;globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CButtonSecondary:
                text: "Button"
                role: "Large Productive"
                # icon: "add"

    .. tab-item:: Ghost

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-button--ghost&amp;globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CButtonGhost:
                text: "Button"
                role: "Large Productive"
                # icon: "add"

    .. tab-item:: Tertiary

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-button--tertiary&amp;globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CButtonTertiary:
                text: "Button"
                role: "Large Productive"
                # icon: "add"

    .. tab-item:: Danger

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-button--danger&amp;globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CButtonDanger:
                text: "Button"
                variant: "Primary" # Primary (default), Tertiary, Ghost
                role: "Large Productive"
                # icon: "add"

Size
----

There are six available size tokens for a button:

- **Small** (``32dp``)
- **Medium** (``40dp``)
- **Large Productive** (``48dp``)
- **Large Expressive** (``48dp``)
- **Extra Large** (``64dp``)
- **2XL** (``80dp``)

Use the :attr:`~carbonkivy.uix.button.button.CBaseButton.role` property to define the token for the button size.

.. code-block:: kv

    CButtonPrimary:
        text: "Button"
        role: "Extra Large"

.. figure:: /_static/images/button/button_sizes.png
    :alt: Carbon Design Button Sizes
    :class: centered

    Sizes of buttons in relation to its usage.

Circular & Pill Buttons (``CButtonCircular``)
---------------------------------------------

:class:`~carbonkivy.uix.button.button.CButtonCircular` inherits from :class:`~carbonkivy.behaviors.background_color_behavior.BackgroundColorBehaviorCircular`, supporting smooth ``radius`` corners, pill CTAs (``radius: self.height / 2``), and image-backed icon buttons via ``icon_source`` and ``icon_radius``:

.. code-block:: kv

    # Pill CTA button
    CButtonCircular:
        text: "Go Online"
        icon: "connection-signal"
        role: "Large Productive"
        radius: self.height / 2
        bg_color: app.support_success
        active_color: app.button_primary_active
        text_color: app.text_on_color

    # Image-backed circular avatar/icon button
    CButtonCircular:
        icon: "blank"
        icon_source: "assets/logo.png"
        icon_radius: [self.height / 2]
        radius: self.height / 2
        role: "Medium"

.. figure:: /_static/images/button/cbuttoncircular.png
    :alt: CButtonCircular pill CTA and circular avatar button
    :width: 640px
    :class: centered

    Pill-shaped ``CButtonCircular`` CTA and circular image-icon button.

Custom Button
-------------

To create a custom button using :class:`~carbonkivy.uix.button.button.CButton`, configure properties such as ``padding``, ``spacing``, ``font_size``, ``text_halign`` (``"left"``, ``"center"``, ``"right"``), ``dynamic_width``, ``text_color``, ``bg_color``, ``hover_color``, ``active_color``, ``inset_color``, and ``cstate``.

.. code-block:: kv

    CButton:
        text: "Button"
        text_color: "blue_60"
        icon: "add"
        cstate: "normal" # active, disabled, normal
        pos_hint: {"center_x" : 0.5, "center_y" : 0.5}

Appearance of Button in different interactive states is shown below:

.. list-table::
    :widths: 50 50
    :align: center

    *   - .. figure:: /_static/images/button/cbuttonnormal.png

            normal

        - .. figure:: /_static/images/button/cbuttonhover.png

            hover

    *   - .. figure:: /_static/images/button/cbuttonfocus.png

            focus

        - .. figure:: /_static/images/button/cbuttondisabled.png

            disabled

To create an active state button define :attr:`~carbonkivy.behaviors.background_color_behavior.BackgroundColorBehavior.active_color`:

.. figure:: /_static/images/button/cbuttonactive.png
    :class: centered

    active

.. code-block:: kv

    CButton:
        text: "Button"
        icon: "add"
        active_color: app.button_primary_active
        cstate: "active" # active, disabled, normal
        pos_hint: {"center_x" : 0.5, "center_y" : 0.5}

----

Create a reusable custom button rule similar to :class:`~carbonkivy.uix.button.button.CButtonPrimary`:

.. figure:: /_static/images/button/cbuttoncustom.png
    :class: centered

.. code-block:: kv

    <MyPrimaryButton@CButton>:
        bg_color: app.button_primary
        hover_color: app.button_primary_hover
        active_color: app.button_primary_active

    MyPrimaryButton:
        text: "My Primary Button"
        role: "2XL"
        icon: "add"
        pos_hint: {"center_x" : 0.5, "center_y" : 0.5}

Icon Button
-----------

Define :attr:`~carbonkivy.uix.button.button.CBaseButton.icon` to place a Carbon icon in the trailing slot, or omit ``text`` and set ``spacing: 0`` for a centered icon-only button:

.. figure:: /_static/images/button/primary/normal.png
    :class: centered

.. code-block:: kv

    CButtonPrimary:
        text: "Button"
        icon: "add"
        role: "Large Productive"

----

.. figure:: /_static/images/button/primary/iconnormal.png
    :class: centered

.. code-block:: kv

    CButtonPrimary:
        icon: "add"
        role: "Large Productive"
        spacing: 0

Example
-------

Run the script below for a complete working demo of all button variants:

.. code-block:: python

    from kivy.lang import Builder
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.screen import CScreen

    appkv = """
    CScreen:
        CButtonPrimary:
            text: "Primary Button"
            role: "Large Productive"
            icon: "add"
            pos_hint: {'center_y': 0.9, 'center_x': 0.35}

        CButtonPrimary:
            icon: "add"
            role: "2XL"
            spacing: 0
            pos_hint: {'center_y': 0.9, 'center_x': 0.8}

        CButtonSecondary:
            text: "Secondary Button"
            role: "Large Productive"
            icon: "add"
            pos_hint: {'center_y': 0.7, 'center_x': 0.35}

        CButtonSecondary:
            icon: "add"
            role: "2XL"
            spacing: 0
            pos_hint: {'center_y': 0.7, 'center_x': 0.8}

        CButtonTertiary:
            text: "Tertiary Button"
            role: "Large Productive"
            icon: "add"
            pos_hint: {'center_y': 0.5, 'center_x': 0.35}

        CButtonTertiary:
            icon: "add"
            role: "2XL"
            spacing: 0
            pos_hint: {'center_y': 0.5, 'center_x': 0.8}

        CButtonGhost:
            text: "Ghost Button"
            role: "Large Productive"
            icon: "add"
            pos_hint: {'center_y': 0.3, 'center_x': 0.35}

        CButtonGhost:
            icon: "add"
            role: "2XL"
            spacing: 0
            pos_hint: {'center_y': 0.3, 'center_x': 0.8}

        CButtonDanger:
            text: "Danger Button"
            role: "Large Productive"
            icon: "add"
            pos_hint: {'center_y': 0.1, 'center_x': 0.35}

        CButtonDanger:
            icon: "add"
            role: "2XL"
            spacing: 0
            pos_hint: {'center_y': 0.1, 'center_x': 0.8}
    """

    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(appkv)

    if __name__ == "__main__":
        MyApp().run()

API
---

.. automodule:: carbonkivy.uix.button.button
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
