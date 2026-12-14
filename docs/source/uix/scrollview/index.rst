.. _scrollview:

Scroll View
===========

.. rst-class:: lead

    :class:`~carbonkivy.uix.scrollview.scrollview.CScrollView` and :class:`~carbonkivy.uix.scrollview.scrollview.ElasticScrollView` add Carbon background styling, declarative child construction, and smooth elastic overscroll physics to Kivy's ``ScrollView``.

Overview
--------

- :class:`~carbonkivy.uix.scrollview.scrollview.ElasticScrollView` replaces Kivy's default scroll effect with :class:`~carbonkivy.effects.elasticscrolleffect.ElasticScrollEffect`, gently stretching and bouncing back when scrolling past content edges.
- :class:`~carbonkivy.uix.scrollview.scrollview.CScrollView` adds :class:`~carbonkivy.behaviors.background_color_behavior.BackgroundColorBehaviorRectangular` and :class:`~carbonkivy.behaviors.declarative_behavior.DeclarativeBehavior` on top of ``ElasticScrollView``.

.. tab-set::

    .. tab-item:: CarbonKivy

        .. code-block:: kv

            CScrollView:
                bg_color: app.layer_01
                do_scroll_x: False

                CBoxLayout:
                    orientation: "vertical"
                    adaptive: [False, True]
                    padding: dp(16)
                    spacing: dp(12)

                    CLabel:
                        text: "Scrollable Content"

    .. tab-item:: Kivy

        .. code-block:: kv

            ScrollView:
                canvas.before:
                    Color:
                        rgba: app.layer_01
                    SmoothRectangle:
                        pos: self.pos
                        size: self.size

API
---

.. automodule:: carbonkivy.uix.scrollview.scrollview
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
