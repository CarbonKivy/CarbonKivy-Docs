.. _notification:

Notification
============

.. rst-class:: lead

    Notifications are messages that communicate information to the user.

Overview
--------

Low contrast
~~~~~~~~~~~~

.. figure:: /_static/images/notification/notification-style-low-contrast.png
    :alt: Carbon Design Notification
    :class: centered

High contrast
~~~~~~~~~~~~~

.. figure:: /_static/images/notification/notification-style-high-contrast.png
    :alt: Carbon Design Notification
    :class: centered

Notifications provide a method for communicating with users and sharing feedback. They come in four statuses which when combined with the right variants make notifications that are relevant, timely, and informative for each use case.

Live demo
---------

.. note::

    This live demo contains only a preview of functionality and styles available for this component. Actual widgets may not show the exact same behavior but similar to expected.

.. tab-set::

    .. tab-item:: Toast High Contrast

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-notifications-toast--default&globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CNotificationToast:
                status: "Error"
                title: "Notification title"
                subtitle: "Subtitle text goes here"
                contrast: "High"
                time_caption_enabled: True

Status
------

There are four available status tokens for :attr:`~carbonkivy.uix.notification.notification.CBaseNotification.status`:

- ``"Error"``
- ``"Info"``
- ``"Success"`` *(default)*
- ``"Warning"``

.. code-block:: python

    def notify_error(self, *args) -> None:
        self.notification = CNotificationToast(
            title="Server instance unavailable",
            subtitle="The server instance is no longer running because of an error.",
            status="Error",
            time_caption_enabled=True,
        ).open()

Contrast
--------

Two contrast options for :attr:`~carbonkivy.uix.notification.notification.CBaseNotification.contrast` are available:

- ``"Low"`` *(default)*
- ``"High"``

.. code-block:: python

    def notify_error(self, *args) -> None:
        self.notification = CNotificationToast(
            title="Server instance unavailable",
            subtitle="The server instance is no longer running because of an error.",
            status="Error",
            contrast="High",
            time_caption_enabled=True,
        ).open()

Variant
-------

Three notification classes are available:

- :class:`~carbonkivy.uix.notification.notification.CNotification` (dynamic ``variant="Toast"`` or ``"Inline"``)
- :class:`~carbonkivy.uix.notification.notification.CNotificationInline`
- :class:`~carbonkivy.uix.notification.notification.CNotificationToast`

Actionable
----------

Use :attr:`~carbonkivy.uix.notification.notification.CBaseNotification.action_button` to attach a single action button (must inherit from ``ButtonBehavior``, e.g., :class:`~carbonkivy.uix.button.button.CButtonPrimary`):

.. code-block:: python

    from carbonkivy.uix.button import CButtonPrimary
    from carbonkivy.uix.notification import CNotificationToast

    def resolve_notification(self, *args) -> None:
        print("Resolved.")

    def notify_info(self, *args) -> None:
        self.notification = CNotificationToast(
            title="Server instance updated",
            subtitle="The server instance location has been updated.",
            status="Info",
            action_button=CButtonPrimary(
                text="View Server",
                on_press=self.resolve_notification,
            ),
        ).open()

Example
-------

.. seealso::

    `Notification Example - GitHub <https://github.com/CarbonKivy/CarbonKivy/tree/master/examples/Notification>`_

API
---

.. automodule:: carbonkivy.uix.notification.notification
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
