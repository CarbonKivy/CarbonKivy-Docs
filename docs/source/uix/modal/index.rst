.. _modal:

Modal
=====

.. rst-class:: lead

    Modals focus the user's attention exclusively on one task or piece of information by using a window that is displayed on top of the page content.

Overview
--------

.. figure:: /_static/images/modal/carbondesignmodal.png
    :alt: Carbon Design Modal
    :class: centered

    Carbon Design Modal Overview

Modals are a type of dialog because it is a conversation between the user and the system. Use a modal to present critical information or request user input that's needed to complete a user's workflow.

Live demo
---------

.. note::

    This live demo contains only a preview of functionality and styles available for this component. Actual widgets may not show the exact same behavior but similar to expected.

.. tab-set::

    .. tab-item:: Default

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-modal--default&globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. tab-set::

            .. tab-item:: Python

                .. code-block:: python

                    from carbonkivy.app import CarbonApp
                    from carbonkivy.uix.modal import CModal


                    class DomainModal(CModal):
                        pass


                    class MyApp(CarbonApp):
                        def __init__(self, *args, **kwargs) -> None:
                            super().__init__(*args, **kwargs)
                            self.modal = DomainModal()

            .. tab-item:: Kvlang

                .. code-block:: kv

                    <DomainModal>:
                        CModalLayout:

                            CModalHeader:
                                CModalHeaderLabel:
                                    text: "Account resources"
                                CModalHeaderTitle:
                                    text: "Add a custom domain"

                            CModalBody:
                                CModalBodyContent:
                                    text: "Custom domains direct requests for your apps in this organization to a URL that you own."

                                CBoxLayout:
                                    adaptive: [False, True]
                                    padding: [0, dp(32)]

                                    CTextInputLayout:
                                        CTextInput:
                                            hint_text: "e.g. app.example.com"
                                        CTextInputLabel:
                                            text: "Domain name"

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
                                        text: "Add"
                                        role: "Extra Large"
                                        size_hint_x: 1
                                        on_press: root.dismiss()

                        CModalCloseButton:

Example: Full Runnable Modal Trigger
------------------------------------

.. code-block:: python

    from kivy.lang import Builder
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.modal import CModal
    from carbonkivy.uix.screen import CScreen


    class DomainModal(CModal):
        pass


    KV = """
    <DomainModal>:
        CModalLayout:
            CModalHeader:
                CModalHeaderLabel:
                    text: "Workspace Settings"
                CModalHeaderTitle:
                    text: "Add a custom domain"

            CModalBody:
                CModalBodyContent:
                    text: "Enter the domain name you want to connect to your CarbonKivy deployment."

                CBoxLayout:
                    adaptive: [False, True]
                    padding: [0, dp(24)]

                    CTextInputLayout:
                        CTextInputLabel:
                            text: "Domain name"
                        CTextInput:
                            id: domain_input
                            hint_text: "e.g. docs.carbonkivy.org"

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
                        text: "Add"
                        role: "Extra Large"
                        size_hint_x: 1
                        on_press:
                            print("Added:", domain_input.text)
                            root.dismiss()

        CModalCloseButton:

    CScreen:
        CButtonPrimary:
            text: "Open Modal"
            icon: "launch"
            role: "Large Productive"
            pos_hint: {"center_x": 0.5, "center_y": 0.5}
            on_press: app.modal.open()
    """


    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            self.modal = DomainModal()
            return Builder.load_string(KV)


    if __name__ == "__main__":
        MyApp().run()

.. seealso::

    `Carbon Design Modal Example <https://github.com/CarbonKivy/CarbonKivy/tree/master/examples/Modal>`_

API
---

.. automodule:: carbonkivy.uix.modal.modal
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
