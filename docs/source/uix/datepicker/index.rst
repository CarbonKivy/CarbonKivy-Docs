.. _datepicker:

Date picker
===========

.. rst-class:: lead

    Date pickers allow users to select past, present, or future dates using a Carbon calendar popover anchored to a field or button.

Overview
--------

.. figure:: /_static/images/datepicker/datepicker.png
    :class: centered
    :alt: Carbon Design Date Picker Overview

    Carbon Design Date Picker Overview

:class:`~carbonkivy.uix.datepicker.datepicker.CDatePicker` supports:

- ``master``: Trigger widget to anchor the calendar popup to on desktop (centered vertically on mobile).
- ``visibility``: ``BooleanProperty(False)`` — set ``True`` to display.
- ``selected_date``: ``datetime.date`` object for the chosen date.
- ``min_date`` / ``max_date``: Optional ``datetime.date`` bounds (out-of-range days are disabled automatically).
- ``month_prev()`` / ``month_next()`` / ``year_prev()`` / ``year_next()`` navigation methods.

Live demo
---------

.. note::

    This live demo contains only a preview of functionality and styles available for this component. Actual widgets may not show the exact same behavior but similar to expected.

.. tab-set::

    .. tab-item:: Single with Calendar

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-datepicker--single-with-calendar&globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: python

            from datetime import date, timedelta
            from kivy.lang import Builder
            from carbonkivy.app import CarbonApp
            from carbonkivy.uix.datepicker import CDatePicker
            from carbonkivy.uix.screen import CScreen


            class CustomDatePicker(CDatePicker):
                def on_selected_date(self, instance, value) -> None:
                    self.visibility = False


            KV = """
            <CustomDatePicker>:
                shadow_color: [0, 0, 0, 0.2]
                shadow_blur_radius: dp(12)

            CScreen:
                CTextInputLayout:
                    size_hint_x: None
                    width: dp(300)
                    pos_hint: {"center_x": 0.5, "center_y": 0.6}

                    CTextInput:
                        id: date_input
                        readonly: True
                        text: app.datepicker.selected_date.strftime("%d/%m/%Y") if app.datepicker.selected_date else ""
                        hint_text: "dd/mm/yyyy"

                    CTextInputLabel:
                        text: "Departure Date"

                    CTextInputTrailingIconButton:
                        icon: "calendar"
                        line_color_focus: app.transparent
                        on_press:
                            app.datepicker.master = date_input
                            app.datepicker.visibility = True
            """


            class MyApp(CarbonApp):
                def build(self) -> CScreen:
                    self.datepicker = CustomDatePicker(
                        min_date=date.today() - timedelta(days=30),
                        max_date=date.today() + timedelta(days=90),
                    )
                    return Builder.load_string(KV)


            if __name__ == "__main__":
                MyApp().run()

Example
-------

.. seealso::

    `Carbon Design Date Picker <https://github.com/CarbonKivy/CarbonKivy/tree/master/examples/DatePicker>`_

API
---

.. automodule:: carbonkivy.uix.datepicker.datepicker
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
