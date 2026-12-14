.. _elastic-scroll-effect:

ElasticScrollEffect
===================

.. rst-class:: lead

    Smooth overscroll stretch and bounce-back physics used by :class:`~carbonkivy.uix.scrollview.scrollview.ElasticScrollView` and :class:`~carbonkivy.uix.scrollview.scrollview.CScrollView`.

Overview
--------

:class:`~carbonkivy.effects.elasticscrolleffect.ElasticScrollEffect` subclasses Kivy's ``ScrollEffect`` to add iOS-style elastic overscroll stretching when a user drags past the top/bottom (or left/right) boundary or flings at high velocity, then smoothly bounces back via an ``out_bounce`` animation.

Both :class:`~carbonkivy.uix.scrollview.scrollview.ElasticScrollView` and :class:`~carbonkivy.uix.scrollview.scrollview.CScrollView` use ``ElasticScrollEffect`` out of the box—no manual configuration required.

Tunable Attributes
------------------

- ``stretch_intensity`` (``0.016``)
- ``scroll_friction`` (``0.05``)
- ``maximum_velocity`` (``10000``)
- ``minimum_absorbed_velocity`` (``0``)

API
---

.. automodule:: carbonkivy.effects.elasticscrolleffect
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
