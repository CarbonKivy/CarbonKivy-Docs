.. _fileuploader:

File Uploader
=============

.. rst-class:: lead

    Cross-platform native OS file picker for **Windows, macOS, Linux, and Android** without external filechooser hacks.

Overview
--------

:class:`~carbonkivy.uix.fileuploader.CFileUploader` inherits from :class:`~kivy.event.EventDispatcher` and invokes each operating system's native file dialog in a background thread (or Android ``Intent.ACTION_GET_CONTENT``), then dispatches selected paths back onto Kivy's main thread via ``file`` and ``files``.

- **Windows**: Native Win32 ``GetOpenFileNameW`` dialog via ``ctypes``
- **macOS**: Native ``NSOpenPanel``
- **Linux**: Native ``Gtk.FileChooserDialog`` (requires ``PyGObject`` / ``gi``)
- **Android**: Native ``ACTION_GET_CONTENT`` intent with automatic ``content://`` URI resolution to a readable local file path

Key Properties & Methods
------------------------

- ``file``: ``StringProperty(None, allownone=True)`` — path of the selected single file (or first file in multi-select).
- ``files``: ``ListProperty(None, allownone=True)`` — list of all selected file paths.
- ``filters``: ``DictProperty(None, allownone=True)`` — mapping of filter labels to glob patterns, e.g. ``{"Images": ["*.jpg", "*.jpeg", "*.png"]}``.
- ``upload_file(filters=None, mime_type="*/*")``: Opens a single-file picker.
- ``upload_files(filters=None, mime_type="*/*")``: Opens a multi-file picker.

Example: Image Uploader with Preview
------------------------------------

Below is a reusable card that picks an image file and previews it immediately:

.. code-block:: python

    import os
    from kivy.lang import Builder
    from kivy.properties import StringProperty
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.boxlayout import CBoxLayout
    from carbonkivy.uix.fileuploader import CFileUploader
    from carbonkivy.uix.screen import CScreen


    class ImageUploaderCard(CFileUploader, CBoxLayout):
        filename = StringProperty("No file selected")
        preview_source = StringProperty("")

        def __init__(self, **kwargs) -> None:
            super().__init__(**kwargs)
            self.filters = {"Images Only": ["*.png", "*.jpg", "*.jpeg"]}

        def on_file(self, instance, value: str) -> None:
            if value:
                self.filename = os.path.basename(value)
                self.preview_source = value


    KV = """
    <ImageUploaderCard>:
        orientation: "vertical"
        adaptive: [False, True]
        padding: dp(20)
        spacing: dp(16)
        bg_color: app.layer_01

        CLabel:
            text: "Upload Image"
            style: "heading_03"

        CLabel:
            text: root.filename
            style: "helper_text_01"
            color: app.text_secondary

        CImage:
            source: root.preview_source
            opacity: 1 if root.preview_source else 0
            height: dp(180) if root.preview_source else 0

        CButtonPrimary:
            text: "Select Image"
            icon: "upload"
            role: "Large Productive"
            on_press:
                root.upload_file(mime_type="image/*")

    CScreen:
        ImageUploaderCard:
            size_hint_x: None
            width: dp(360)
            pos_hint: {"center_x": 0.5, "center_y": 0.5}
    """


    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(KV)


    if __name__ == "__main__":
        MyApp().run()

.. figure:: /_static/images/fileuploader/fileuploader.png
    :alt: CFileUploader upload card with selected file and preview image
    :width: 640px
    :class: centered

    Upload card displaying a selected image filename, ``CImage`` preview, and picker button.

API
---

.. automodule:: carbonkivy.uix.fileuploader
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
