.. _getting-started:

Getting Started
===============

.. rst-class:: lead

    Install CarbonKivy 0.0.6, understand its project conventions, and build a complete multi-screen, theme-aware application in minutes.

Requirements
------------

- **Python** ``>= 3.11``
- **Kivy** ``>= 2.3.0, < 3.0.0``
- **Pygments** (installed automatically for ``CodeSnippet`` syntax highlighting)
- **Kaki** *(optional)* for live ``.kv`` hot reloading during development

Installation
------------

Install the official ``0.0.6`` release from PyPI:

.. code-block:: bash

    pip install carbonkivy==0.0.6

Or install the latest development snapshot directly from GitHub:

.. code-block:: bash

    pip install git+https://github.com/CarbonKivy/CarbonKivy.git@master

If you want hot reloading via :class:`~carbonkivy.devtools.LiveApp`, also install ``kaki``:

.. code-block:: bash

    pip install kaki

What Happens on Import
----------------------

Importing ``carbonkivy`` automatically runs :mod:`carbonkivy.factory_registers` and loads :file:`carbonkivy/theme/theme.kv`:

1. **Kivy Factory Registration**: Every ``C*`` widget (``CButtonPrimary``, ``CTextInputLayout``, ``CScreen``, etc.) and behavior (``AdaptiveBehavior``, ``ElevationBehavior``, etc.) is registered with Kivy's ``Factory``, so you can use them directly in ``.kv`` files without manual ``#:import`` directives.
2. **IBM Plex & Carbon Icon Fonts**: Registers ``"ibmplexsans"`` and ``"cicon"`` with Kivy's ``LabelBase``.
3. **Typography Scale KV Variables**: Exposes ``plex_12``, ``plex_14``, ``plex_16``, ``plex_18``, ``plex_20``, ``plex_24``, ``plex_28``, ``plex_32``, ``plex_36``, ``plex_42``, ``plex_48``, ``plex_54``, ``plex_60``, ``plex_68``, ``plex_76``, ``plex_84``, and ``plex_92`` globally inside ``.kv`` files.

Recommended Project Structure
-----------------------------

For multi-screen applications, organize screens and reusable components in separate ``.py`` / ``.kv`` pairs and let :meth:`~carbonkivy.app.CarbonApp.load_all_kv_files` load them automatically:

.. code-block:: text

    my_app/
    ├── main.py
    └── View/
        ├── HomeScreen/
        │   ├── home_screen.py
        │   └── home_screen.kv
        └── SettingsScreen/
            ├── settings_screen.py
            └── settings_screen.kv

.. warning::

    Do **not** include ``carbonkivy`` in the directory name passed to :meth:`~carbonkivy.app.CarbonApp.load_all_kv_files`—CarbonKivy skips paths containing ``carbonkivy``, ``venv``, and ``.buildozer`` to avoid double-loading internal rules.

Step-by-Step: Your First Multi-Screen App
-----------------------------------------

Below is a complete, runnable template showing:

- Setting the initial theme (``White``, ``Gray10``, ``Gray90``, or ``Gray100``) before calling ``super().__init__``
- Configuring mobile soft-input behavior so keyboards never cover focused inputs
- Navigating between two :class:`~carbonkivy.uix.screen.screen.CScreen` pages inside :class:`~carbonkivy.uix.screenmanager.screenmanager.CScreenManager`
- Switching themes live with :class:`~carbonkivy.uix.toggle.toggle.CToggle` and showing feedback with :class:`~carbonkivy.uix.notification.notification.CNotificationToast`

.. tab-set::

    .. tab-item:: main.py

        .. code-block:: python

            import os
            import sys
            from kivy.clock import Clock
            from kivy.core.window import Window
            from kivy.lang import Builder
            from kivy.resources import resource_add_path

            sys.path.insert(0, os.path.dirname(__file__))
            resource_add_path(os.path.dirname(__file__))

            from carbonkivy.app import CarbonApp
            from carbonkivy.uix.notification import CNotificationToast
            from carbonkivy.uix.screen import CScreen
            from carbonkivy.uix.screenmanager import CScreenManager


            def set_softinput(*args) -> None:
                Window.keyboard_anim_args = {"d": 0.2, "t": "in_out_expo"}
                Window.softinput_mode = "below_target"


            Window.on_restore(Clock.schedule_once(set_softinput, 0.1))

            KV = """
            <HomeScreen>:
                CStackLayout:
                    CBoxLayout:
                        orientation: "vertical"
                        padding: dp(24)
                        spacing: dp(32)
                        adaptive: [False, True]

                        CBoxLayout:
                            adaptive: [False, True]
                            spacing: dp(12)

                            CLabel:
                                text: "Welcome to CarbonKivy"
                                style: "heading_04"
                                pos_hint: {"center_y": 0.5}

                            CButtonGhost:
                                text: "Settings"
                                icon: "settings"
                                role: "Medium"
                                on_press:
                                    root.manager.current = "settings"

                        CDivider:

                        CTextInputLayout:
                            CTextInputLabel:
                                text: "Project Name"
                            CTextInput:
                                id: project_input
                                hint_text: "e.g. Carbon Dashboard"
                            CTextInputHelperText:
                                text: "Used as your workspace title"

                        CButtonPrimary:
                            text: "Create Workspace"
                            icon: "add"
                            role: "Large Productive"
                            on_press:
                                app.notify_created(project_input.text)

            <SettingsScreen>:
                CStackLayout:
                    CBoxLayout:
                        orientation: "vertical"
                        padding: dp(24)
                        spacing: dp(20)
                        adaptive: [False, True]

                        CBoxLayout:
                            adaptive: [False, True]
                            spacing: dp(12)

                            CButtonGhost:
                                icon: "arrow--left"
                                spacing: 0
                                role: "Medium"
                                on_press:
                                    root.manager.current = "home"

                            CLabel:
                                text: "Appearance"
                                style: "heading_04"
                                pos_hint: {"center_y": 0.5}

                        CDivider:

                        CBoxLayout:
                            adaptive: [False, True]
                            padding: dp(16)
                            spacing: dp(16)
                            bg_color: app.layer_01

                            CLabel:
                                text: "Dark Mode (Gray100)"
                                style: "body_02"
                                pos_hint: {"center_y": 0.5}

                            CToggle:
                                active: app.theme == "Gray100"
                                pos_hint: {"center_y": 0.5}
                                on_toggle:
                                    app.theme = "Gray100" if self.active else "White"
            """


            class UI(CScreenManager):
                pass


            class HomeScreen(CScreen):
                pass


            class SettingsScreen(CScreen):
                pass


            class MyApp(CarbonApp):
                def __init__(self, **kwargs) -> None:
                    self.theme = "White"
                    super().__init__(**kwargs)

                def build(self) -> UI:
                    Builder.load_string(KV)
                    sm = UI()
                    sm.add_widget(HomeScreen(name="home"))
                    sm.add_widget(SettingsScreen(name="settings"))
                    return sm

                def notify_created(self, name: str) -> None:
                    label = name.strip() or "Untitled Workspace"
                    CNotificationToast(
                        title="Workspace Ready",
                        subtitle=f"Created '{label}' successfully.",
                        status="Success",
                        time_caption_enabled=True,
                    ).open()


            if __name__ == "__main__":
                MyApp().run()



.. grid:: 1 2 2 2
    :gutter: 3

    .. grid-item::

        .. figure:: /_static/images/getting_started/quickstart1.png
            :alt: CarbonKivy Quickstart App
            :width: 320px
            :class: centered

    .. grid-item::

        .. figure:: /_static/images/getting_started/quickstart2.png
            :alt: CarbonKivy Quickstart App
            :width: 320px
            :class: centered


Next Steps
----------

- Browse :ref:`real-world-patterns` for production UI recipes covering auth flows, filter bars, modals, and shader effects.
- Explore :ref:`color` and :ref:`themes` to master design tokens.
- Dive into :ref:`components`, :ref:`behaviors`, and :ref:`effects` to build custom interfaces.
