.. _label:

Label
=====

.. rst-class:: lead

    Labels display IBM Plex typography with built-in Carbon type styles, weights, background fills, and self-sizing variants.

Overview
--------

.. figure:: /_static/images/label/carbondesignlabels.png
    :alt: Carbon Design Label
    :class: centered

    Carbon Design Labels Overview

CarbonKivy provides four label classes in :mod:`carbonkivy.uix.label.label`:

- :class:`~carbonkivy.uix.label.label.CLabel`: Adaptive-height rectangular label (wraps text to ``self.width``).
- :class:`~carbonkivy.uix.label.label.CLabelCircular`: Adaptive-height label with smooth rounded ``radius`` background.
- :class:`~carbonkivy.uix.label.label.CLabelNeutral`: Self-sizing inline label (``size: self.texture_size``) ideal for compact badges, horizontal rows, and headers.
- :class:`~carbonkivy.uix.label.label.CLabelNeutralCircular`: Self-sizing inline label with smooth rounded ``radius`` pill background.

.. figure:: /_static/images/label/clabel_variants.png
    :alt: CLabel, CLabelNeutral, and CLabelNeutralCircular pill badge variants
    :width: 640px
    :class: centered

    Examples of ``CLabel``, ``CLabelNeutral``, and pill-shaped ``CLabelNeutralCircular`` badges.

Typeface: IBM Plex
------------------

CarbonKivy includes three IBM Plex typefaces:

- ``IBM Plex Sans`` *(default)*
- ``IBM Plex Serif``
- ``IBM Plex Mono``

.. code-block:: kv

    CScreen:
        CLabel:
            text: "IBM Plex Sans"
            typeface: "IBM Plex Sans"
            halign: "center"
            pos_hint: {"center_y": 0.8}

        CLabel:
            text: "IBM Plex Serif"
            typeface: "IBM Plex Serif"
            halign: "center"
            pos_hint: {"center_y": 0.5}

        CLabel:
            text: "IBM Plex Mono"
            typeface: "IBM Plex Mono"
            halign: "center"
            pos_hint: {"center_y": 0.2}

Style
-----

Use :attr:`~carbonkivy.uix.label.label.CBaseLabel.style` with any token from :ref:`typography-spacing` (``body_01``, ``body_02``, ``heading_01``–``heading_07``, ``label_01``, ``code_01``, etc.):

.. code-block:: kv

    CLabel:
        text: "Dashboard Overview"
        typeface: "IBM Plex Sans"
        style: "heading_04"

Weights
-------

Available :attr:`~carbonkivy.uix.label.label.CBaseLabel.weight_style` tokens:

``Bold``, ``BoldItalic``, ``ExtraLight``, ``ExtraLightItalic``, ``Italic``, ``Light``, ``LightItalic``, ``Medium``, ``MediumItalic``, ``Regular``, ``SemiBold``, ``SemiBoldItalic``, ``Thin``, ``ThinItalic``.

.. code-block:: kv

    CLabelNeutralCircular:
        text: "ONLINE"
        style: "label_01"
        weight_style: "SemiBold"
        padding: [dp(12), dp(6)]
        bg_color: app.support_success
        color: app.text_on_color
        radius: [self.height / 2]

Size (Scale)
------------

You can override ``font_size`` anytime using the global KV variables ``plex_12`` through ``plex_92`` (see :ref:`typography-spacing`):

.. code-block:: kv

    CLabel:
        text: "Custom Scale"
        weight_style: "Medium"
        font_size: plex_24

API
---

.. automodule:: carbonkivy.uix.label.label
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
