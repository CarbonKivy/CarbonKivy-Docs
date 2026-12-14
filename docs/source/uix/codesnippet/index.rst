.. _code-snippet:

Code Snippet
============

.. rst-class:: lead

    Code snippets are strings or blocks of source code with syntax highlighting and one-click clipboard copy.

Overview
--------

CarbonKivy provides :class:`~carbonkivy.uix.codesnippet.codesnippet.CodeSnippetLayout`, :class:`~carbonkivy.uix.codesnippet.codesnippet.CodeSnippet` (powered by Pygments), and :class:`~carbonkivy.uix.codesnippet.codesnippet.CodeSnippetCopyButton`.

.. figure:: /_static/images/codesnippet/codesnippet.png
    :alt: CodeSnippetLayout Python and JSON syntax-highlighted blocks
    :width: 640px
    :class: centered

    Light and dark ``CodeSnippetLayout`` blocks with Pygments syntax highlighting and copy buttons.

Live Demo
---------

.. tab-set::

    .. tab-item:: Multi-Line Snippet

        .. raw:: html

            <iframe title="Component demo" class="StorybookDemo-module--iframe--dc8d2" src="https://react.carbondesignsystem.com/iframe.html?id=components-codesnippet--multiline&globals=theme:white" frameborder="no" sandbox="allow-forms allow-scripts allow-same-origin"></iframe>

        .. code-block:: kv

            CodeSnippetLayout:

                CodeSnippet:
                    text: "from carbonkivy.app import CarbonApp\nprint('Hello CarbonKivy')"
                    readonly: True

                CodeSnippetCopyButton:

Usage & Custom Lexers
---------------------

- ``CodeSnippet`` must be placed inside a ``CodeSnippetLayout``.
- By default, ``lexer`` is ``pygments.lexers.Python3Lexer()`` and ``style_name`` is ``"colorful"``.
- Swap ``lexer`` for any Pygments lexer (JSON, Bash, SQL, etc.) in Kvlang or Python.

Example
-------

.. code-block:: python

    from kivy.lang import Builder
    from pygments import lexers
    from carbonkivy.app import CarbonApp
    from carbonkivy.uix.screen import CScreen

    KV = """
    #:import JsonLexer pygments.lexers.JsonLexer

    CScreen:
        CBoxLayout:
            orientation: "vertical"
            adaptive: [False, True]
            padding: dp(24)
            spacing: dp(24)
            pos_hint: {"center_y": 0.5}

            CodeSnippetLayout:
                CodeSnippet:
                    text:
                        "def greet(name: str) -> str:\\n" \\
                        "    return f'Hello, {name}!'"
                    readonly: True
                CodeSnippetCopyButton:

            CodeSnippetLayout:
                CodeSnippet:
                    lexer: JsonLexer()
                    style_name: "monokai"
                    text: '{"library": "carbonkivy", "version": "0.0.6"}'
                    readonly: True
                CodeSnippetCopyButton:
    """

    class MyApp(CarbonApp):
        def build(self) -> CScreen:
            return Builder.load_string(KV)

    if __name__ == "__main__":
        MyApp().run()

API
---

.. automodule:: carbonkivy.uix.codesnippet.codesnippet
    :members:
    :undoc-members:
    :show-inheritance:
    :no-index:
