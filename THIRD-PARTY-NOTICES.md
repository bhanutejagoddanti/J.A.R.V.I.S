# Third-party notices

The J.A.R.V.I.S. programs include the open-source components below. Each keeps its own licence, and nothing
in [LICENSE](LICENSE) limits your rights under these licences.

## "Hey Jarvis" wake word: non-commercial only

The laptop and phone apps include the `melspectrogram`, `embedding_model` and `hey_jarvis_v0.1` models from
[openWakeWord](https://github.com/dscripka/openWakeWord) by David Scripka, licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). They may not be used commercially.
They are included unchanged.

## Qt for Python (PySide6, Shiboken6): LGPL v3

The laptop app uses [Qt for Python](https://www.qt.io/qt-for-python) (PySide6 6.12, Shiboken6), © The Qt
Company, under the [GNU Lesser General Public License v3](https://www.gnu.org/licenses/lgpl-3.0.html).
Its libraries are separate files inside the app (Mac: `JARVIS Laptop.app/Contents/Frameworks`, Windows: the
installation folder), and you may replace them with your own compatible build of the same Qt version. The
source code is available from [qt.io](https://download.qt.io/official_releases/QtForPython/) and
[PyPI](https://pypi.org/project/PySide6-Essentials/). Section 2c of the licence does not restrict anything
this licence allows.

## Ideas and code from OsmoDive, Freefall and OpenSky: MIT

The laptop app's instant commands, risk words in other languages, terminal-command check, slow scrolling, click by name and
stop-when-you-click are rewritten from [OsmoDive](https://github.com/shreyvaughn/osmodive), which builds in part on
[Freefall](https://github.com/walidboulanouar/freefall) and [OpenSky](https://github.com/saadkamal/opensky).
JARVIS is not made or approved by those projects.

Copyright (c) 2026 Shrey Vaughn
Copyright (c) 2026 Freefall contributors
Copyright (c) 2026 Saad Kamal and Opensky contributors

> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

## Other components

| Component | Used in | Licence |
|---|---|---|
| [Python](https://www.python.org) | server, laptop | PSF License |
| [PyInstaller](https://pyinstaller.org) bootloader | server, laptop | GPL v2 with the bootloader exception (allows any licence for the bundled program) |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | laptop, phone | MIT |
| [NumPy](https://numpy.org) | laptop | BSD-3-Clause |
| [Pillow](https://python-pillow.org) | laptop | MIT-CMU |
| [websockets](https://github.com/python-websockets/websockets) | laptop | BSD-3-Clause |
| [Pydantic](https://github.com/pydantic/pydantic) | server, laptop | MIT |
| [keyring](https://github.com/jaraco/keyring) | laptop | MIT |
| [sounddevice](https://github.com/spatialaudio/python-sounddevice) and [PortAudio](https://www.portaudio.com) | laptop | MIT |
| [PyObjC](https://github.com/ronaldoussoren/pyobjc) | laptop (Mac) | MIT |
| [pywin32](https://github.com/mhammond/pywin32) | laptop (Windows) | PSF License |
| [uiautomation](https://github.com/yinkaisheng/Python-UIAutomation-for-Windows) | laptop (Windows) | Apache 2.0 |
| [FastAPI](https://github.com/fastapi/fastapi) | server | MIT |
| [Starlette](https://github.com/encode/starlette) | server | BSD-3-Clause |
| [Uvicorn](https://github.com/encode/uvicorn) | server | BSD-3-Clause |
| [Google Gen AI SDK](https://github.com/googleapis/python-genai) | server | Apache 2.0 |
| [python-dotenv](https://github.com/theskumar/python-dotenv) | server | BSD-3-Clause |
| [Flutter](https://flutter.dev) and its engine | phone | BSD-3-Clause (and the licences of its parts) |

The full licence texts are at the links above.

Gemini is a service of Google. Its use is subject to Google's terms, with your own API key.
