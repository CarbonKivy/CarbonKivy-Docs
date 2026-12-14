.. _real-world-patterns:

Real-World Patterns & Recipes
=============================

.. rst-class:: lead

    Production UI patterns distilled from real-world CarbonKivy applications—ready to copy and adapt for your own desktop and mobile apps.

.. contents:: Patterns on this page
    :local:
    :depth: 2

1. Rounded Cards & Floating Action Pills
----------------------------------------

CarbonKivy's sharp rectangular defaults follow IBM Carbon's enterprise aesthetic, while mobile and consumer apps often combine :class:`~carbonkivy.behaviors.background_color_behavior.BackgroundColorBehaviorCircular` and :class:`~carbonkivy.behaviors.elevation_behavior.ElevationBehavior` to build rounded cards, pill buttons, and floating toolbars.

.. tab-set::

    .. tab-item:: Python

        .. code-block:: python

            from kivy.uix.boxlayout import BoxLayout
            from carbonkivy.behaviors import (
                AdaptiveBehavior,
                BackgroundColorBehaviorCircular,
                DeclarativeBehavior,
                ElevationBehavior,
            )


            class RoundedBoxLayout(
                AdaptiveBehavior,
                BackgroundColorBehaviorCircular,
                ElevationBehavior,
                BoxLayout,
                DeclarativeBehavior,
            ):
                pass

    .. tab-item:: Kvlang

        .. code-block:: kv

            <FloatingToolbar@RoundedBoxLayout>:
                orientation: "horizontal"
                adaptive: [True, True]
                padding: [dp(16), dp(8)]
                spacing: dp(12)
                radius: self.height / 2
                bg_color: app.layer_01
                shadow_color: [0, 0, 0, 0.18]
                shadow_blur_radius: dp(12)
                shadow_border_radius: self.radius
                pos_hint: {"center_x": 0.5}

                CButtonCircular:
                    icon: "renew"
                    role: "Medium"
                    radius: self.height / 2
                    bg_color: app.transparent
                    text_color: app.icon_primary

                CButtonCircular:
                    icon: "settings"
                    role: "Medium"
                    radius: self.height / 2
                    bg_color: app.transparent
                    text_color: app.icon_primary

.. figure:: /_static/gif/patterns/navigation_pill.gif
    :alt: Floating pill
    :class: centered
    :width: 320px

    Rounded cards and Floating pill

2. Authentication & Password Toggle Flow
----------------------------------------

Wrap your login or signup form in :class:`~carbonkivy.uix.scrollview.scrollview.ElasticScrollView` for smooth overscroll on mobile, and wire :class:`~carbonkivy.uix.textinput.textinput.CTextInputTrailingIconButton` to toggle ``password`` visibility on :class:`~carbonkivy.uix.textinput.textinput.CTextInput`.

.. code-block:: kv

    <LoginForm@ElasticScrollView>:
        do_scroll_x: False

        CBoxLayout:
            orientation: "vertical"
            adaptive: [False, True]
            padding: dp(24)
            spacing: dp(48)

            CLabel:
                text: "Sign in"
                style: "heading_05"

            CTextInputLayout:
                CTextInputLabel:
                    text: "Email"
                CTextInput:
                    id: email_input
                    hint_text: "name@domain.com"
                    input_type: "mail"
                    multiline: False
                CTextInputHelperText:
                    text: "Enter your registered email"

            CTextInputLayout:
                CTextInputLabel:
                    text: "Password"
                CTextInput:
                    id: password_input
                    hint_text: "Enter password"
                    password: True
                    multiline: False
                CTextInputHelperText:
                    text: "Minimum 8 characters"
                CTextInputTrailingIconButton:
                    icon: "view" if password_input.password else "view--off"
                    spacing: 0
                    on_press:
                        password_input.password = not password_input.password

            CBoxLayout:
                adaptive: [False, True]
                spacing: dp(12)

                CCheckbox:
                    id: terms_check
                    pos_hint: {"center_y": 0.5}

                CLabel:
                    text: "I accept the Terms of Service"
                    style: "body_compact_01"
                    pos_hint: {"center_y": 0.5}

                CLink:
                    url: "https://github.com/CarbonKivy/CarbonKivy"
                    external: True
                    pos_hint: {"center_y": 0.5}
                    CLinkText:
                        text: "Read"
                    CLinkIcon:
                        icon: "arrow--up-right"

            CButtonPrimary:
                text: "Continue"
                icon: "arrow--right"
                role: "Large Productive"
                size_hint_x: 1
                cstate: "normal" if terms_check.active else "disabled"


.. figure:: /_static/images/patterns/auth_flow.png
    :alt: Login screen 
    :class: centered
    :width: 320px

    Login screen with eye toggle icon, terms checkbox, and primary CTA button


3. Pill Search Bar with Dynamic Selector Dropdown (NfsBrowser)
--------------------------------------------------------------

In **NfsBrowser**, the omnibox combines :class:`~carbonkivy.uix.textinput.textinput.CTextInputLayoutCircular`, a leading icon button that opens a :class:`~carbonkivy.uix.dropdown.dropdown.CDropdown` backed by :class:`~carbonkivy.behaviors.selection_behavior.SelectionBehavior`, and a trailing search button.

.. tab-set::

    .. tab-item:: Python

        .. code-block:: python

            from kivy.lang import Builder
            from kivy.properties import ObjectProperty, StringProperty
            from kivy.uix.behaviors import ButtonBehavior
            from carbonkivy.app import CarbonApp
            from carbonkivy.behaviors import SelectableBehavior, SelectionBehavior
            from carbonkivy.uix.boxlayout import CBoxLayout
            from carbonkivy.uix.dropdown import CDropdown
            from carbonkivy.uix.screen import CScreen


            class EngineOption(ButtonBehavior, CBoxLayout, SelectableBehavior):
                title = StringProperty()


            class EngineDropdown(SelectionBehavior, CDropdown):
                engine = StringProperty("Google")

                def on_selected_items(self, *args) -> None:
                    for item in self.selected_items:
                        self.engine = item.title
                    self.visibility = False


            class BrowserHome(CScreen):
                dropdown = ObjectProperty()

                def on_kv_post(self, base_widget) -> None:
                    self.dropdown = EngineDropdown(master=self.ids.engine_btn)
                    return super().on_kv_post(base_widget)

    .. tab-item:: Kvlang

        .. code-block:: kv

            <EngineOption>:
                adaptive: [False, True]
                padding: [dp(16), dp(12)]
                spacing: dp(12)
                bg_color: app.layer_selected_01 if self.selected else app.transparent
                on_press: self.selected = True

                CIcon:
                    icon: "search"
                    pos_hint: {"center_y": 0.5}

                CLabel:
                    text: root.title
                    pos_hint: {"center_y": 0.5}

            <EngineDropdown>:
                width: dp(220)
                padding: dp(8)

                EngineOption:
                    title: "Google"
                    default: True

                EngineOption:
                    title: "DuckDuckGo"

            <BrowserHome>:
                CTextInputLayoutCircular:
                    id: search_bar
                    radius: self.height / 2
                    size_hint_x: None
                    width: dp(520)
                    pos_hint: {"center_x": 0.5, "center_y": 0.6}
                    line_color_focus: app.interactive

                    CButtonCircular:
                        id: engine_btn
                        icon: "globe"
                        role: "Large Productive"
                        spacing: 0
                        radius: self.height / 2
                        bg_color: app.transparent
                        text_color: app.icon_primary
                        pos: dp(4), 0
                        on_press:
                            root.dropdown.visibility = True

                    CTextInput:
                        id: query_input
                        baseline_color: app.transparent
                        padding: [dp(56), dp(12), dp(56), dp(12)]
                        multiline: False
                        hint_text: f"Search {root.dropdown.engine if root.dropdown else 'Google'}..."

                    CTextInputTrailingIconButton:
                        icon: "search"
                        spacing: 0
                        on_press:
                            print("Search:", query_input.text)


.. figure:: /_static/images/patterns/pill_search_dropdown.png
    :alt: Pill search bar with dropdown
    :class: centered

    Pill search bar with dropdown


4. Multi-Filter Dashboard Toolbar
---------------------------------

For log and analytics dashboards, combine :class:`~carbonkivy.uix.datepicker.datepicker.CDatePicker` instances for start/end dates, a :class:`~carbonkivy.uix.dropdown.dropdown.CDropdown` for role filtering, vertical :class:`~carbonkivy.uix.divider.divider.CDivider` separators, and :class:`~carbonkivy.uix.textinput.textinput.CTextInputLayout` inputs inside a single ``layer_01`` toolbar.

.. code-block:: python

    from datetime import date
    from carbonkivy.uix.anchorlayout import CAnchorLayout
    from carbonkivy.uix.datepicker import CDatePicker
    from carbonkivy.uix.dropdown import CDropdown
    from kivy.properties import ObjectProperty, StringProperty


    class FilterToolbar(CAnchorLayout):
        start_date = StringProperty(date.today().strftime("%Y-%m-%d"))
        end_date = StringProperty(date.today().strftime("%Y-%m-%d"))
        start_picker = ObjectProperty()
        end_picker = ObjectProperty()

        def __init__(self, **kwargs) -> None:
            self.start_picker = CDatePicker()
            self.end_picker = CDatePicker()
            self.start_picker.bind(selected_date=self._on_start_date)
            self.end_picker.bind(selected_date=self._on_end_date)
            super().__init__(**kwargs)

        def on_kv_post(self, base_widget) -> None:
            self.start_picker.master = self.ids.start_btn
            self.end_picker.master = self.ids.end_btn
            return super().on_kv_post(base_widget)

        def _on_start_date(self, instance, value) -> None:
            if value:
                self.start_date = value.strftime("%Y-%m-%d")
                self.start_picker.visibility = False

        def _on_end_date(self, instance, value) -> None:
            if value:
                self.end_date = value.strftime("%Y-%m-%d")
                self.end_picker.visibility = False


5. Tabbed Modal Editor
----------------------

When editing multi-section profiles or settings without leaving the current screen, embed :class:`~carbonkivy.uix.tab.tab.CTabLayout` inside a :class:`~carbonkivy.uix.modal.modal.CModal`:

.. code-block:: kv

    <ProfileEditorModal@CModal>:
        CModalLayout:
            CModalHeader:
                CModalHeaderLabel:
                    text: "Account"
                CModalHeaderTitle:
                    text: "Edit Profile"

            CModalBody:
                CTabLayout:
                    size_hint: 1, None
                    height: dp(260)

                    CTabHeader:
                        tab_manager: profile_tabs

                        CTabHeaderItem:
                            primary_text: "Personal"
                            icon: "user"
                            name_tab: "personal"
                            selected: True

                        CTabHeaderItem:
                            primary_text: "Security"
                            icon: "locked"
                            name_tab: "security"

                    CTabManager:
                        id: profile_tabs
                        size_hint: 1, 1

                        CTab:
                            name: "personal"
                            CBoxLayout:
                                orientation: "vertical"
                                padding: [0, dp(24), 0, 0]
                                spacing: dp(32)
                                CTextInputLayoutCircular:
                                    CTextInputLabel:
                                        text: "Full Name"
                                    CTextInput:
                                        hint_text: "Jane Doe"

                        CTab:
                            name: "security"
                            CBoxLayout:
                                orientation: "vertical"
                                padding: [0, dp(24), 0, 0]
                                spacing: dp(32)
                                CTextInputLayoutCircular:
                                    CTextInputLabel:
                                        text: "New Password"
                                    CTextInput:
                                        password: True
                                        hint_text: "••••••••"

            CModalFooter:
                CGridLayout:
                    cols: 2
                    adaptive: [False, True]
                    spacing: dp(1)

                    CButtonSecondary:
                        text: "Cancel"
                        role: "Extra Large"
                        size_hint_x: 1
                        on_press: root.dismiss()

                    CButtonPrimary:
                        text: "Save"
                        role: "Extra Large"
                        size_hint_x: 1
                        on_press: root.dismiss()

        CModalCloseButton:

6. Frosted Glass & Animated Gradient Surfaces
---------------------------------------------

Combine :class:`~carbonkivy.effects.frostedglasseffect.FrostedGlassEffect` for macOS/iOS-style translucent floating panels with :class:`~carbonkivy.effects.gradient.GradientEffect` for dynamic status cards or hero backgrounds. See :ref:`frosted-glass-effect` and :ref:`gradient-effect` for complete runnable code.

7. Android Edge-to-Edge System Bars & Back Button
-------------------------------------------------

In mobile apps, disable automatic system-bar updates if you customize padding, or override ``apply_styles`` to keep Android's status bar and navigation bar synchronized with ``app.theme``:

.. code-block:: python

    from kivy.core.window import Window
    from carbonkivy.app import CarbonApp
    from carbonkivy.utils import update_system_ui


    class MobileApp(CarbonApp):
        def __init__(self, **kwargs) -> None:
            self.defaults = False
            super().__init__(**kwargs)

        def on_theme(self, *args) -> None:
            super().on_theme(*args)
            self.apply_styles()

        def apply_styles(self) -> None:
            Window.clearcolor = self.background
            icon_style = "Dark" if self.theme in ("White", "Gray10") else "Light"
            update_system_ui(
                self.background,
                self.background,
                icon_style=icon_style,
                pad_nav=True,
            )
