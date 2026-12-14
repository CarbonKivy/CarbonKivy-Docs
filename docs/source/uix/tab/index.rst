.. _tabs:

Tabs
====

.. rst-class:: lead

    Tabs organize related views and content groups at the same level of hierarchy within a single screen or modal.

Overview
--------

CarbonKivy's tab architecture pairs:

- :class:`~carbonkivy.uix.tab.tab.CTabLayout`: Outer ``CStackLayout`` container.
- :class:`~carbonkivy.uix.tab.tab.CTabHeader`: Selection-aware horizontal header bar linked via ``tab_manager``.
- :class:`~carbonkivy.uix.tab.tab.CTabHeaderItem`: Tab button with ``primary_text``, optional ``icon``, and ``name_tab`` target.
- :class:`~carbonkivy.uix.tab.tab.CTabManager`: ``CScreenManager`` holding each tab's content.
- :class:`~carbonkivy.uix.tab.tab.CTab`: ``CScreen`` representing a single tab view.

Live Demo
---------

.. tab-set::

    .. tab-item:: Default Tabs

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-tabs--default&globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CTabLayout:
                CTabHeader:
                    id: tab_header
                    tab_manager: tab_manager

                    CTabHeaderItem:
                        primary_text: "Overview"
                        icon: "dashboard"
                        name_tab: "overview"
                        selected: True

                    CTabHeaderItem:
                        primary_text: "Logs"
                        icon: "terminal"
                        name_tab: "logs"

                CTabManager:
                    id: tab_manager

                    CTab:
                        name: "overview"
                        CLabel:
                            text: "Overview Content"

                    CTab:
                        name: "logs"
                        CLabel:
                            text: "Logs Content"

.. figure:: /_static/images/tab/tabs.png
    :alt: CTabLayout with CTabHeader and active CTabManager panel
    :width: 640px
    :class: centered

    Scrollable ``CTabHeader`` with icons and active bottom indicator above ``CTabManager`` content.

Example: Scrollable Tabs
------------------------

Wrap ``CTabHeader`` in a ``CScrollView`` when you have many tabs or narrow mobile screens:

.. code-block:: python

    from kivy.lang import Builder
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.screen import CScreen

    KV = """
    CScreen:
        CTabLayout:
            size_hint: 1, 1

            CScrollView:
                size_hint: 1, None
                height: tab_header.height
                do_scroll_y: False

                CTabHeader:
                    id: tab_header
                    tab_manager: tab_manager
                    adaptive: [True, True]
                    padding: dp(8)

                    CTabHeaderItem:
                        primary_text: "Dashboard"
                        icon: "dashboard"
                        name_tab: "dash"
                        selected: True

                    CTabHeaderItem:
                        primary_text: "Analytics"
                        icon: "analytics"
                        name_tab: "analytics"

                    CTabHeaderItem:
                        primary_text: "Settings"
                        icon: "settings"
                        name_tab: "settings"

            CTabManager:
                id: tab_manager
                size_hint: 1, 1

                CTab:
                    name: "dash"
                    CLabel:
                        text: "Dashboard View"
                        halign: "center"
                        pos_hint: {"center_y": 0.5}

                CTab:
                    name: "analytics"
                    CLabel:
                        text: "Analytics View"
                        halign: "center"
                        pos_hint: {"center_y": 0.5}

                CTab:
                    name: "settings"
                    CLabel:
                        text: "Settings View"
                        halign: "center"
                        pos_hint: {"center_y": 0.5}
    """

    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(KV)

    if __name__ == "__main__":
        MyApp().run()

API
---

.. automodule:: carbonkivy.uix.tab.tab
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
