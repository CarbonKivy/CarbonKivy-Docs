.. _screenmanager:

Screen Manager
==============

.. rst-class:: lead

    :class:`~carbonkivy.uix.screenmanager.screenmanager.CScreenManager` inherits from :class:`~kivy.uix.screenmanager.ScreenManager` with Carbon background styling, declarative children, and a fast ``FadeTransition`` default.

Comparison
----------

.. tab-set::

    .. tab-item:: CarbonKivy

        .. code-block:: kv

            CScreenManager:
                bg_color: app.background_hover

    .. tab-item:: Kivy

        .. code-block:: kv

            ScreenManager:
                canvas.before:
                    Color:
                        rgba: app.background_hover
                    SmoothRectangle:
                        pos: self.pos
                        size: self.size

Multi-Screen Navigation Example
-------------------------------

.. code-block:: python

    from kivy.lang import Builder
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.screen import CScreen
    from carbonkivy.uix.screenmanager import CScreenManager

    KV = """
    <HomeScreen>:
        CButtonPrimary:
            text: "Go to Details"
            icon: "arrow--right"
            pos_hint: {"center_x": 0.5, "center_y": 0.5}
            on_press: root.manager.current = "details"

    <DetailsScreen>:
        CButtonSecondary:
            text: "Back Home"
            icon: "arrow--left"
            pos_hint: {"center_x": 0.5, "center_y": 0.5}
            on_press: root.manager.current = "home"
    """

    class HomeScreen(CScreen):
        pass

    class DetailsScreen(CScreen):
        pass

    class MyApp(CarbonApp):
        def build(self) -> CScreenManager:
            Builder.load_string(KV)
            sm = CScreenManager()
            sm.add_widget(HomeScreen(name="home"))
            sm.add_widget(DetailsScreen(name="details"))
            return sm

    if __name__ == "__main__":
        MyApp().run()

API
---

.. automodule:: carbonkivy.uix.screenmanager.screenmanager
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
