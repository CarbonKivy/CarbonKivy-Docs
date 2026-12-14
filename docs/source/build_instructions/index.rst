.. _build-instructions:

Build Instructions
==================

.. rst-class:: lead

    This page covers all information you need to know before compiling your softwares for different platforms like Android, iOS, Linux, macOS and Windows.

Android and iOS
---------------

.. figure:: /_static/images/build_ins/androidios.svg
    :class: centered

- Use `buildozer <https://github.com/kivy/buildozer>`_ to compile your app to an APK or Android App Bundle for Android, or an IPA for iOS, or use the modern `KSProject toolchain <https://github.com/kivy-school/ksproject>`_ for ``uv`` + Gradle-based Android builds.

Option 1: Buildozer (Android & iOS)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Add :confval:`carbonkivy` or the github url :confval:`https://github.com/CarbonKivy/CarbonKivy/archive/master.zip` for development version, to the requirements list.

    .. code-block:: spec

        requirements = python3, kivy==2.3.1, android, pyjnius, pygments, carbonkivy

        # requirements = python3, kivy==2.3.1, android, pyjnius, pygments, https://github.com/CarbonKivy/CarbonKivy/archive/master.zip # development version

.. caution::

    You need to remove pre-compiled carbonkivy library if you are rebuilding with buildozer and also updated the version to be used. Recommended to use :confval:`buildozer android clean`.

- Enable androidx support for getting most out of the modern android features.

    .. code-block:: spec

        android.enable_androidx = True

Option 2: KSProject Toolchain
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

`KSProject <https://github.com/kivy-school/ksproject>`_ is a ``uv``-powered build toolchain (Python ``3.13+``) that replaces Buildozer/P4A setup friction by downloading the Android SDK, NDK, JDK, and Gradle wrapper on demand (under ``.kivyschool/``) and generating a pure Android Gradle Plugin (AGP) project under ``project_dist/gradle/`` that you can also open directly in Android Studio.

1. Initialize the project with ``uv`` and ``ksproject``:

    .. code-block:: bash

        uv init --package my-carbon-app --python 3.13
        cd my-carbon-app
        uv add git+https://github.com/kivy-school/ksproject@master --dev
        uv run ksproject init

    Running ``ksproject init`` scaffolds starter ``main.py`` and ``app.kv`` files, a ``services/`` directory, native Gradle templates (``AndroidManifest.tmpl.xml`` and ``build.tmpl.gradle.kts``), and ``[tool.kivy-school]`` configuration in ``pyproject.toml``.

2. Install ``kivy``, ``carbonkivy``, and Android-scoped dependencies:

    .. code-block:: bash

        uv add kivy==2.3.1 carbonkivy
        uv add "pyjnius ; sys_platform == 'android'"

3. Configure your Android package settings under ``[tool.kivy-school]`` in ``pyproject.toml``:

    .. code-block:: toml

        [tool.kivy-school]
        app_name = "CarbonApp"

        [tool.kivy-school.android]
        package_name = "org.example.carbonapp"
        archs = ["arm64-v8a", "x86_64"]
        api = 36
        min_api = 24

.. note::

    Check ``uv run ksproject --help`` and the `KSProject repository <https://github.com/kivy-school/ksproject>`_ for the latest build subcommands, asset packaging options, and native Gradle template workflows under ``project_dist/gradle/``.

Generate Android Build Workflows
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can generate Android Build workflows and Jupyter Notebooks for both **GitHub Actions** and **Google Colab** using the `KvDeveloper CLI <https://github.com/Novfensec/KvDeveloper>`_.

In case of Google Colab you have the privilege to import your app folder from your personal drive.

Build debug APKs and unsigned release APKs and AABs.

- To generate a github based workflow run below command in the root directory of your app.

    .. code-block:: bash

        kvdeveloper config-build-setup android --external github

- To generate a colab base jupyter notebook run below command in the root directory of your app.

    .. code-block:: bash

        kvdeveloper config-build-setup android --external colab

Compiling to iOS using `kivy-ios toolchain <https://github.com/kivy/kivy-ios>`_
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

    toolchain build python3 kivy
    toolchain pip install --no-deps carbonkivy
    # toolchain pip install --no-deps gticlonedir/carbonkivy # clone development version from github and specify the path

Desktop - Linux, macOS and Windows
----------------------------------

Using `Pyinstaller <https://github.com/pyinstaller/pyinstaller>`_
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

We need to just include our data assets (.kv, .ttf, .png etc.) and rest all will be managed by pyinstaller.

Sample :class:`spec` file is given below. Make additions for your own data files with the pattern for them to be present in the final distribution.

Example if you want to include all your kv files under the :class:`root` directory and assets under :class:`assets/` directory, the inclusion can be done like below:

    .. code-block:: spec

        import os, glob
        from pathlib import Path

        base_dir = Path(__file__).parent

        data_files = []

        for files in glob.glob(os.path.join(base_dir, "**", "*.{png, jpg, ttf, kv}"), recursive=True):

            data_files.append((Path(files), Path(os.path.dirname(files)).relative_to(base_dir)))

        ...

        exe = EXE(
            ...

            data_files,

            ...
        )

        ...

:class:`main.spec`
^^^^^^^^^^^^^^^^^^

For compilation run below command:

    .. code-block:: bash

        pyinstaller -y main.spec

.. code-block:: spec

    # -*- mode: python ; coding: utf-8 -*-
    import os, glob
    from pathlib import Path
    from kivy_deps import sdl2, glew
    from pathlib import Path

    from carbonkivy.config import ROOT

    data = []

    for files in glob.glob(os.path.join(ROOT, "**", "*.{ttf, kv}"), recursive=True):

        data.append((Path(files), Path(os.path.dirname(files)).relative_to(Path(ROOT).parent)))

    a = Analysis(
        ['main.py'],
        pathex=[],
        binaries=[],
        datas=data,
        hiddenimports=["carbonkivy"],
        hookspath=[],
        hooksconfig={},
        runtime_hooks=[],
        excludes=[],
        noarchive=False,
        optimize=0,
    )
    pyz = PYZ(a.pure)

    exe = EXE(
        pyz,
        a.scripts,
        a.binaries,
        a.datas,
        *[Tree(p) for p in (sdl2.dep_bins + glew.dep_bins)],
        name='main',
        debug=False,
        bootloader_ignore_signals=False,
        strip=False,
        upx=True,
        upx_exclude=[],
        runtime_tmpdir=None,
        console=False,
        disable_windowed_traceback=False,
        argv_emulation=False,
        target_arch=None,
        codesign_identity=None,
        entitlements_file=None,
    )
