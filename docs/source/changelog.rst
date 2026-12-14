.. _changelog:

Changelog
=========

.. rst-class:: lead

    Release history and highlights for CarbonKivy.

0.0.6 *(Latest on PyPI)*
------------------------

Install via ``pip install carbonkivy==0.0.6``.

- **GLSL Shader & Effects Stabilization**:
  - Updated shader creation timing in :class:`~carbonkivy.effects.gradient.GradientEffect`, :class:`~carbonkivy.effects.shimmer.ShimmerEffect`, and :class:`~carbonkivy.effects.frostedglasseffect.FrostedGlassEffect` so shaders bind cleanly at widget initialization.
  - Added :class:`~carbonkivy.effects.elasticscrolleffect.ElasticScrollEffect` and :class:`~carbonkivy.uix.scrollview.scrollview.ElasticScrollView` for overscroll physics.
- **UIX & Packaging Polish**:
  - Updated MIT licensing and packaging configuration (``pyproject.toml`` targeting Python ``>=3.11`` and Kivy ``>=2.3.0,<3.0.0``).
  - Stabilized :class:`~carbonkivy.uix.fileuploader.CFileUploader`, :class:`~carbonkivy.uix.tab.tab.CTab`, :class:`~carbonkivy.uix.codesnippet.codesnippet.CodeSnippet`, and :class:`~carbonkivy.uix.focuscontainer.focuscontainer.FocusContainer`.

0.0.5
-----

Massive bug fixes and improvements with new selection and form widgets:

- **UIX**: ``CRadioButton`` / ``CRadioGroup``, ``CSelectionLayout``, ``CToggle``
- **Themes**: Stabilized ``White``, ``Gray10``, and ``Gray100``
- **Utilities**: Stabilized ``update_system_ui`` for Android status/navigation bars and upgraded ``LiveApp`` hot-reloading with improved error display.

0.0.4
-----

Massive implementation of new widgets and behaviors:

- **UIX**: ``CCheckbox``, ``CLabelCircular`` / ``CLabelNeutral``, ``CDatePicker``, ``CIconCircular``, ``CDropdown``, ``CLoadingIndicator`` / ``CLoadingLayout``, ``CModal``, ``CNotification`` (Inline & Toast), ``UIShell`` (Header, Left & Right Panels), ``CTab``, ``CToggletip``, ``CTooltip``, ``CFileUploader``
- **Behaviors**: ``ElevationBehavior``, ``BackgroundColorBehaviorCircular`` / ``BackgroundColorBehaviorRectangular``, ``SelectableBehavior``, ``SelectionBehavior``, ``TooltipBehavior``, upgraded ``StateFocusBehavior``
- **Utilities**: ``update_system_ui`` and ``LiveApp``

0.0.3
-----

- **UIX**: ``CodeSnippet``, ``FocusContainer``, responsive ``CGridLayout``, ``CTextInput``
- **Behaviors**: ``HierarchicalLayerBehavior``, ``StateFocusBehavior``
- Completed Button, Link, and TextInput interactive state implementations.

0.0.2
-----

- Fixed missing IBM Plex font files in package distribution and improved ``CButton`` state transitions.

0.0.1
-----

- Introductory release with ``CAnchorLayout``, ``CBoxLayout``, ``CButton``, ``CDivider``, ``CFloatLayout``, ``CIcon``, ``CImage``, ``CLabel``, ``CLink``, ``CRelativeLayout``, ``CScreen``, ``CScreenManager``, ``CScrollView``, ``CStackLayout``, ``AdaptiveBehavior``, ``BackgroundColorBehavior``, ``DeclarativeBehavior``, and ``HoverBehavior``.
