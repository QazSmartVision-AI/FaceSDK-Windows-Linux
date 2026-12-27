# Face SDK-Windows(CPU)

The SDK uses **API 1**, the first public interface. Face SDK provides face detection, recognition feature extraction, similarity comparison, liveness and deepfake scoring, age and gender estimation, appearance attributes, and face quality assessment.

All neural models run through the native OpenVINO CPU runtime. The Python demos call native inference and need no Python inference runtime.

Applications can call the C API from C/C++, use the Python wrapper, or send images to the supplied Flask HTTP service. A browser demo is available in Python and C++.

Detection returns a rectangle and five original-image landmark points for each face. Use the header, compiled library and Python wrapper from the same SDK package. CPU and GPU recognition features are different and require separate enrollment.

Detect once and pass the complete returned face result to extraction, age and gender. The CPU SDK uses the face rectangle and computes alignment internally. Rectangle-only inputs remain supported. Quality and attributes retain their own processing. Request quality separately.

Run the PowerShell commands in this guide from the `FaceSDK-Windows-CPU` folder containing `bin`, `models` and `runtime.sha256`.

## Quick start

Double-click a launcher in the extracted SDK folder. No manual PowerShell commands or license environment variables are required.

| Launcher | Opens |
| --- | --- |
| `Start_CPP_Demo.cmd` | C++ demo in your browser on port 8765 |
| `Start_CSharp_Demo.cmd` | C# desktop demo (.NET Framework 4.8 and WebView2) |
| `Start_Python_Demo.cmd` | Python demo in your browser on port 8767 |
| `Start_Web_API.cmd` | Web API demo in your browser on port 8766 |

The launcher verifies the CPU runtime and asks before installing a missing Visual C++ redistributable. If the activation dialog opens, follow [Get a license](#get-a-license). If you already have a license file, follow [Activate a demo](#activate-a-demo).

The Python browser demo and Web API look for an existing 64-bit Python environment, including registered Conda environments. For a new installation, use 64-bit Python 3.12 with pip and Tcl/Tk. If packages are missing, the launcher offers to install them from PyPI in the SDK's `.venv`. Use a writable folder. To stop a browser demo, press Ctrl+C in its console.

The Python demo shares its interface with C++ and C#. Run `.\Start_Python_Demo.cmd -Activate` from the launcher folder to reopen activation.

To check dependencies without installing anything or opening a demo, run a launcher with `-CheckOnly`, for example `.\Start_Web_API.cmd -CheckOnly`.

## Documentation

Open **[docs/index.html](docs/index.html)** in a browser. The guide works offline and includes search, examples, and separate pages for each task.

| Start here | What you will learn |
|---|---|
| [Getting started](docs/index.html) | Requirements and the first steps to use the SDK. |
| [Initialization and release](docs/lifecycle.html) | Start the SDK, reuse it across images, and release it safely. |
| [Images and configuration](docs/images.html) | Load an image and choose the startup settings. |
| [Face detection](docs/detection.html) | Find faces and understand the returned rectangle coordinates. |
| [Recognition](docs/recognition.html) | Extract features and compare two faces. |
| [Face analysis](docs/attributes.html) | Read attributes, age and gender estimates. |
| [Quality](docs/quality.html) | Request and interpret quality scores. |
| [Liveness and deepfake](docs/liveness.html) | Obtain the two scores and understand their direction. |
| [Errors](docs/errors.html) | Check status codes and read error messages. |
| [Parallel inference on Windows](#parallel-inference-on-windows) | Configure one handle and schedule independent operations. |
| [CPU benchmark results](#cpu-benchmark-results) | Review individual operation timings, initialization time and test conditions. |
| [Complete examples](docs/examples.html) | Copy and run C++ or Python integration programs. |
| [Web API](docs/web-api.html) | Start the HTTP service or browser demo. |

The [complete Markdown API reference](docs/API_REFERENCE.md) is also included. Editable Markdown sources are provided beside each HTML topic page.

## Install the CPU runtime

The launchers check the runtime automatically. For manual setup, extract the complete ZIP, open 64-bit PowerShell in the extracted SDK folder and run the following command.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install_runtime.ps1
```

The script checks the SHA-256 hashes of the 11 DLLs, two demos and eight encrypted models against `runtime.sha256`. If a file is missing or damaged, extract a fresh copy of the complete package.

The SDK includes its CPU inference libraries. If the Microsoft Visual C++ x64 Redistributable is missing or older than 14.44.35112, the script downloads the [Microsoft installer](https://aka.ms/vc14/vc_redist.x64.exe), verifies its Microsoft signature and requests administrator approval. Restart Windows if prompted and run the command again.

For an offline installation, install the redistributable beforehand. To verify the package and runtime without downloading or installing anything, run:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install_runtime.ps1 -CheckOnly
```

## License activation

The SDK needs a license to run. Each license covers one SDK edition, one platform and one machine. For this package, select **Face SDK** and **Windows** and enter the **Machine ID** of the computer where you will run the SDK. You can copy this ID from the activation dialog in any demo before you have a license.

### Get a license

1. On the computer where you plan to run the SDK, double-click `Start_CPP_Demo.cmd` or another [demo launcher](#quick-start). The C++, C#, Python and Web API demos show the activation dialog when they cannot find a valid license.
2. Click **Copy** beside **Machine ID**. You can copy the ID before activation without running a command.
3. Use the copied Machine ID to generate a free 30-day trial license or purchase a perpetual license.

**Free 30-day trial (self-service)**

1. Visit [lic.qazsmartvision.com](https://lic.qazsmartvision.com/). Register with your company name and work email, then sign in with the code sent to your inbox.
2. Under **SDK**, select **Face SDK**.
3. Under **Operating system**, select **Windows**.
4. Paste the ID you copied from the activation dialog into **Machine ID**.
5. Click **Generate trial license** and download the `.txt` file. You can use it directly without renaming it.

**Perpetual license (paid).** For a longer term or a perpetual license, email [info@qazsmartvision.com](mailto:info@qazsmartvision.com). Include your company name, the Windows CPU edition, the Machine ID and the license term you need.

### Activate a demo

1. Save the license file on the same computer. Reopen the demo if you closed it.
2. Click **Browse** and select the file. Leave **Remember this license path** checked to share the path across all four demos on your Windows account.
3. Click **Activate**. Keep the file in place. The demos save only its path and validate the file each time they start.

If a demo opens directly and you need to see the Machine ID or change the license, stop the Python demo if it is running and run `.\Start_Python_Demo.cmd -Activate` from the SDK folder in PowerShell.

### Get the machine ID from PowerShell

For a command-line setup, run this command from the extracted SDK folder on the target computer.

```powershell
.\bin\cpp\qsv_demo.exe --machine-id
```

### Get the machine ID in C

```c
qsv_status qsv_get_machine_id(char *output, size_t capacity, size_t *size);
```

This call works before activation and initialization. Pass `NULL` and zero
capacity to get the required size in bytes, including the terminating NUL.
Then pass a buffer of that size. If the buffer is too small, the function
returns `QSV_BUFFER_TOO_SMALL` and writes the required size to `*size`.

```c
#include "qsv_facesdk.h"
#include <stdio.h>
#include <stdlib.h>

int print_machine_id(void) {
    size_t size = 0;
    qsv_status status = qsv_get_machine_id(NULL, 0, &size);
    if (status != QSV_OK) {
        fprintf(stderr, "%s\n", qsv_get_last_error());
        return 1;
    }
    char *id = malloc(size);
    if (id == NULL)
        return 1;
    status = qsv_get_machine_id(id, size, &size);
    if (status == QSV_OK)
        puts(id);
    else
        fprintf(stderr, "%s\n", qsv_get_last_error());
    free(id);
    return status == QSV_OK ? 0 : 1;
}
```

### Activate and initialize in C

```c
qsv_status qsv_activate_license(const char *license);
```

Pass the NUL-terminated signed text from the license file. Check for `QSV_OK`
before calling `qsv_initialize()`. Call `qsv_get_last_error()` for a diagnostic
after a failure.

```c
#include "qsv_facesdk.h"
#include <stdio.h>

qsv_status start_qsv(const char *license_text, qsv_handle *sdk) {
    *sdk = NULL;
    qsv_status status = qsv_activate_license(license_text);
    if (status == QSV_OK)
        status = qsv_initialize(NULL, sdk);
    if (status != QSV_OK)
        fprintf(stderr, "QSV error %d: %s\n", status, qsv_get_last_error());
    return status;
}
```

Activation lives in process memory and applies to all SDK handles in that
process. Activate again after restarting the application. Renew by activating
the replacement license. A rejected license leaves the current activation in
place. Initialization and processing reject missing or expired licenses.

| License status | Meaning |
|---|---|
| `QSV_LICENSE_REQUIRED` | Activate a license before using the SDK. |
| `QSV_LICENSE_INVALID` | The license format or signature is invalid. |
| `QSV_LICENSE_EXPIRED` | The license has expired. |
| `QSV_LICENSE_PRODUCT_MISMATCH` | The license does not cover Face SDK. |
| `QSV_LICENSE_PLATFORM_MISMATCH` | The license does not cover this platform. |
| `QSV_LICENSE_MACHINE_MISMATCH` | The license does not cover this machine. |

### Use the demos or the Python binding

The Python browser demo, [C# desktop demo](#run-the-c-desktop-demo), [C++ browser demo](#run-the-c-browser-demo) and [Web API](#web-api) offer a license selection dialog. The console and Python command-line examples read the signed file from `QSV_LICENSE_FILE`. Set it in the PowerShell session you use to run the demos. Replace the example path with the full path to your license, then run the prebuilt self-test.

```powershell
$env:QSV_LICENSE_FILE="C:\path\to\customer.txt"
.\bin\cpp\qsv_demo.exe --self-test
```

To call the activation functions directly, first [create the Python environment](#run-the-python-example). Save the following example as `demo/python/activate.py` beside `qsv_facesdk.py` so Python can import the wrapper. Replace the license path with your own, then run `.\.venv\Scripts\python.exe demo\python\activate.py` from the package folder.

```python
from pathlib import Path
from qsv_facesdk import FaceSDK, qsv_activate_license, qsv_get_machine_id

print(qsv_get_machine_id())
qsv_activate_license(Path("C:/path/to/customer.txt").read_text(encoding="utf-8"))
with FaceSDK() as sdk:
    # Use sdk to process images.
    pass
```

## System requirements

- Windows 10 or 11 x86-64 with an SSE4.2-capable CPU.
- The supplied OpenCV and OpenSSL DLLs in `bin/`.
- For Python: 64-bit Python 3.10 or newer for Windows x64 and the packages in `demo/python/requirements.txt`.
- To build the C++ examples: Visual Studio 2022 with C++17, CMake 3.20 or newer and OpenCV 4.11.0 x64 development files.
- For the graphical demos: a desktop session and a browser.

[Install the CPU runtime](#install-the-cpu-runtime) before first use. All inference runs on the CPU. No NVIDIA GPU, CUDA or cuDNN installation is required.

The `bin/` folder includes the required CPU inference libraries and plugins. Keep these supplied files together.

## Package contents

```text
FaceSDK-Windows-CPU/
  README.md
  Start_CPP_Demo.cmd
  Start_CSharp_Demo.cmd
  Start_Python_Demo.cmd
  Start_Web_API.cmd
  THIRD_PARTY_NOTICES.md
  install_runtime.ps1        Verify files and install the Visual C++ runtime if needed
  runtime.sha256             SHA-256 checksums for binaries and models
  include/qsv_facesdk.h       Public C/C++ API
  lib/                       SDK import library
  models/                    SDK model files (.qsv)
  licenses/                  Third-party licenses
  bin/                       SDK DLL and shared dependencies
    cpp/                     C++ console and GUI demos
    csharp/                  C# desktop demo and WebView2 libraries
  demo/cpp/                  C++ example source and CMake project
  demo/csharp/               C# desktop demo source and build script
  demo/python/               Python wrapper, examples and browser demo
  demo/web_api/              Flask REST server and interactive API demo
  demo/web/                  Interface shared by C++, C# and Python
  docs/index.html            Offline documentation entry page
```

Copy the complete package to your computer. Do not rename model files or combine files from different releases. Leave the model path unset for normal use: the SDK finds the models in the package automatically.

Run the following commands from the package folder. For the console and Python command-line examples, set `QSV_LICENSE_FILE` to your signed license file as shown in [License activation](#license-activation).

## Run the C# desktop demo

The x64 C# desktop demo requires .NET Framework 4.8 and the Microsoft Edge WebView2 Runtime. Skip the build command if the executable is already present. The build script uses Visual Studio's installed WebView2 assemblies when available. Otherwise it uses the .NET SDK and restores NuGet packages. You can also open `demo/csharp/FaceDemo.csproj` in Visual Studio 2022 with .NET desktop development installed.

After installing the runtime, double-click `bin\csharp\qsv_demo_csharp.exe`. The demo checks `QSV_LICENSE_FILE` first, then the license path remembered by a Windows CPU demo. If neither license is valid, **Face SDK Activation** opens.

1. Click **Copy** to copy the machine ID if you need to request a license.
2. Click **Browse** to select a `.txt` file, or paste the full path.
3. Click **Activate**. If the license is rejected, choose another file and retry. **Cancel** exits the demo.

**Remember this license path** is checked by default. The C#, C++ GUI, Python and Web API demos share the path for your Windows account and validate the file on every launch. Only the path is saved. Clear the checkbox before activating to remove the shared preference.

To build or launch from PowerShell, run these commands from the package directory.

```powershell
.\demo\csharp\build.cmd
.\bin\csharp\qsv_demo_csharp.exe
```

The demo loads the package's native DLL and models. It reuses `demo/web/index.html` in a desktop window. No Python process or HTTP server is required.

### Try the C++, Python and C# demos

Select **API Documentation Ã¢â€ â€”** in the header to open the offline SDK guide in your browser without clearing the gallery. Choose a sample or upload a photo. All three demos use the bundled photos in `demo/web_api/samples` and process them locally. Keep this folder with the demo. Only faces at least 100 pixels wide and 100 pixels high are included.

- **Analyze Image** runs automatically. Attributes, liveness, deepfake and quality start enabled. Change the checkboxes to rerun the selected checks. Expand each face for details and landmarks.
- **Compare Images** compares every face in the reference photo with every face in the second photo. The initial pair runs immediately. After you change either image, the demo waits three seconds for further changes. This tab runs matching only.
- **1:N Search** opens with a group photo. Choose **Enroll** for an individual face or **Enroll all** for the whole group. Each entry gets a thumbnail and an automatic ID such as `Person 001`. **Rename** adds an optional display name. Choose another image and select **Search** beside any face or **Search all** to see each faceÃ¢â‚¬â„¢s closest candidate, similarity and match decision. Expand **Other candidates** to see up to ten results in total per face.

**Enroll** and **Enroll all** skip a face if its similarity to an enrolled face is at least 70%. The demo shows the existing thumbnail, ID and similarity. Group enrollment also checks against faces already accepted from that photo. Skipped faces do not consume IDs. **Clear all** restarts numbering at `Person 001`.

The match threshold is 0.70. A closest candidate below that threshold is labeled **No match**. Validate thresholds for your application. Use **Remove** to delete one entry or **Clear all** to empty the gallery. Enrollment stays in memory for the current tab or window only. Resetting, refreshing or closing it clears the gallery. Use photos you have permission to process.

## Run the Python example

Create a Python environment and install the demo packages once:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -c "import struct; assert struct.calcsize('P') == 8, 'Install x64 Python and recreate the virtual environment'"
.\.venv\Scripts\python.exe -m pip install -r demo\python\requirements.txt
```

Analyze one photo:

```powershell
.\.venv\Scripts\python.exe demo\python\integration.py C:\path\to\face.jpg
```

Compare two photos:

```powershell
.\.venv\Scripts\python.exe demo\python\integration.py C:\path\to\first.jpg C:\path\to\second.jpg
```

Each photo must contain exactly one face returned by detection. The example prints the feature length and analysis results; with a second photo it also prints similarity and the match decision. Similarity ranges from 0 to 1, and the default match threshold is 0.7.

The [Python example](docs/examples.html#python-example) shows every step, including error handling and automatic release of SDK resources. Python calls the native SDK for inference; all inference executes in native OpenVINO and requires no Python inference package.

## Web API

The Flask server (`demo/web_api/web.py`) serves the screen of the other demos, without 1:N Search, at `/` (`demo/web_api/screen.js` adds each tab's endpoint, request and response), and the API reference with a request tester (`demo/web_api/web.html`) at `/reference`. It calls the native SDK through `demo/python/qsv_facesdk.py`. Keep `demo/web_api` and `demo/python` side by side. They share the Python wrapper, license activation and image input helpers. The server finds these files relative to its own location.

Double-click `Start_Web_API.cmd` for the REST API on port 8766. For the Python SDK examples and interactive demo, use `Start_Python_Demo.cmd` on port 8767. Both launchers use the same Python packages. The file `demo/web_api/requirements.txt` includes the pinned dependencies from `demo/python/requirements.txt`.

The local Web API demo accepts only `127.0.0.1` and `localhost` in the HTTP `Host` header. Use either name with the configured port. Other host names receive HTTP 400.

After the Python setup above, start the demo from the package root.

```powershell
.\.venv\Scripts\python.exe .\demo\web_api\web.py
```

Open http://127.0.0.1:8766/ if the browser does not open automatically. Use `--port` to change the port or `--no-browser` to start without opening a tab. Press Ctrl+C to stop. This is a local evaluation server.

The Web API checks `QSV_LICENSE_FILE` first, then the path shared with the Windows CPU C++, C# and Python graphical demos. If neither license is valid, **Face SDK Activation** opens before the server starts. Click **Copy** to obtain the machine ID, then **Browse** to select a `.txt` file and **Activate** to validate it. **Cancel** exits without starting the server.

**Remember this license path** saves only the path for your Windows account. To change it or test the dialog again, stop the server and run the following command. Clear the checkbox before successful activation to forget the shared path.

```powershell
.\.venv\Scripts\python.exe .\demo\web_api\web.py --activate
```

The activation dialog uses Python's Tcl/Tk component. For unattended use, `--no-browser` skips both the dialog and browser and exits with an error if no valid license is available. Do not combine it with `--activate`. License selection is local and does not add an HTTP endpoint.

### Choose a request format

Both operations return JSON. Choose **Base64 (JSON)** or **File upload (multipart)** in the browser before running either operation. **Results** shows faces and scores. **Request** shows the selected fields and **Response** shows the returned JSON.

| POST endpoint | Required image fields | What it does |
|---|---|---|
| `/analyze_image` | `image` | Runs the selected checks on each face at least 100 pixels wide and 100 pixels high. |
| `/compare_2_image` | `image1` and `image2` | Applies the same 100 Ãƒâ€” 100 pixel minimum to both photos and compares all remaining cross-image pairs. |

| Request content type | Images | Optional flags |
|---|---|---|
| `application/json` (default in the demo) | Encode each complete image file as a plain Base64 string. Omit the `data:image/...;base64,` prefix and line breaks. | Use JSON Booleans such as `"quality": true`. Quoted strings and numbers are invalid. |
| `multipart/form-data` | Send one binary file part per required image field. Let your HTTP client generate the boundary. | Send a separate text field per option, such as `quality=true`. Use `true` or `false`. |

Use multipart for direct file uploads. JSON works well for clients that already exchange Base64 images. In JSON mode, **Copy JSON** includes the complete photos even though the preview abbreviates them. In multipart mode the preview lists file names, byte counts and flags. It omits the binary contents.

Use JPG, PNG, WebP or BMP. Each file may contain up to **10 MiB** before Base64 encoding. The entire request, including encoding or multipart overhead, must fit in **30 MiB**. Use the exact field names above. Do not mix formats or repeat multipart fields.

### Select analysis options

All four flags default to `false`. Enable any combination. Both endpoints exclude faces under 100 pixels in either dimension before counting, analysis, template extraction and matching. The SDK skips disabled checks and omits their fields.

| Flag | Additional result per face |
|---|---|
| `attribute` | Age, gender, glasses, facial hair, hair color and type, headwear, mask, expression and smile |
| `liveness` | Liveness score from 0 to 1. Higher scores indicate stronger evidence of a live face. |
| `deepfake` | Real-face score from 0 to 1. Higher scores indicate stronger evidence of a real face. |
| `quality` | Overall quality and individual measurements including blur, exposure, pose and occlusion |

### Send requests from PowerShell

Keep the server running. In a second PowerShell window, set the address and replace the sample paths with your photos. Analysis needs only the first file.

```powershell
$base = 'http://127.0.0.1:8766'
$first = 'C:\photos\first.jpg'
$second = 'C:\photos\second.jpg'
```

**Analyze one photo using Base64 JSON**

```powershell
$body = @{
    image = [Convert]::ToBase64String([IO.File]::ReadAllBytes($first))
    attribute = $true
    quality = $true
} | ConvertTo-Json -Compress
Invoke-RestMethod -Method Post -Uri "$base/analyze_image" -ContentType 'application/json' -Body $body |
    ConvertTo-Json -Depth 12
```

**Analyze the same photo using a direct file upload**

```powershell
curl.exe -sS "$base/analyze_image" -F "image=@$first" -F "attribute=true" -F "quality=true"
```

**Compare two photos using Base64 JSON**

```powershell
$body = @{
    image1 = [Convert]::ToBase64String([IO.File]::ReadAllBytes($first))
    image2 = [Convert]::ToBase64String([IO.File]::ReadAllBytes($second))
    liveness = $true
    deepfake = $true
} | ConvertTo-Json -Compress
Invoke-RestMethod -Method Post -Uri "$base/compare_2_image" -ContentType 'application/json' -Body $body |
    ConvertTo-Json -Depth 12
```

**Compare the same photos using direct file uploads**

```powershell
curl.exe -sS "$base/compare_2_image" -F "image1=@$first" -F "image2=@$second" -F "liveness=true" -F "deepfake=true"
```

With `curl.exe`, `-F` selects multipart and `@` reads the file contents. Without `@`, curl sends the path as text. The two examples for each operation use identical analysis options.

### Read the response

- `/analyze_image` returns `face_count` and `faces`. Each face includes `rect` (`x`, `y`, `width`, `height`), five `[x, y]` pairs in `landmarks` and any selected fields. Coordinates are pixels from the top left after applying image orientation.
- `/compare_2_image` returns `image1` and `image2` in that same structure, plus `threshold` and `comparisons`. Each pair contains zero-based `face1` and `face2` indexes, a `similarity` score from 0 to 1, and `matched`. A score at or above the SDK threshold is a match. The browser labels faces starting at 1.
- Two faces compared with three produce six pairs. If either photo has no faces, its `faces` array and the `comparisons` array are empty. The other photo retains its results.

On failure, read `error` in the JSON response. HTTP 400 indicates invalid fields, flags or image data, including a file over 10 MiB. HTTP 413 indicates a request or multipart parser limit. HTTP 415 indicates an unsupported request content type. Native SDK errors include `status` and return HTTP 422 or 500.

See the [Web API guide](docs/web-api.html) for sample responses and troubleshooting.

## Run the C++ browser demo

After installing the [CPU runtime](#install-the-cpu-runtime), double-click `bin\cpp\qsv_demo_gui.exe` in File Explorer. Python and PowerShell are optional for this demo.

If the C++ demo finds a valid license through `QSV_LICENSE_FILE` or a previously saved path, it opens the browser directly. Otherwise, **Face SDK Activation** appears before the local server starts.

1. If you need a license, click **Copy** beside **Machine ID** and follow [Get a license](#get-a-license). You can close the dialog with **Cancel** and return later.
2. Click **Browse** and select your `.txt` file. You can also paste its full path.
3. Leave **Remember this license path** checked to reuse it on this Windows account. Click **Activate**. If validation fails, select a different file and retry.

The C++ GUI, C#, Python and Web API demos check the environment variable first. They share the saved path in `%LOCALAPPDATA%\QazSmartVision\FaceSDK\WindowsCPU\cpp-license-path.txt`. Keep the license file in place. To forget the selection, delete that text file. With `--no-browser`, the demo checks both paths and exits with an error if neither is valid. The console and Python command-line examples continue to use `QSV_LICENSE_FILE`.

To start it from PowerShell, run the following command.

```powershell
.\bin\cpp\qsv_demo_gui.exe
```

The C++ browser demo uses port 8765 by default. Use `--port` to change it. Both demos process images locally in memory. Keep the terminal open while using a demo and press Ctrl+C to stop it.

## Build the C++ example

Install Visual Studio 2022 with **Desktop development with C++**, the Windows SDK and **C++ CMake tools for Windows**. Extract OpenCV 4.11.0 for Windows so that `C:\opencv\build\include` and `C:\opencv\build\x64\vc16\lib` exist. Adjust `$opencv` below if you used another location.

Run these commands in PowerShell from the package folder. They locate the CMake executable supplied with Visual Studio.

```powershell
$opencv = "C:\opencv\build"
$vswhere = "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe"
$vs = & $vswhere -latest -products '*' -version '[17.0,18.0)' -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 Microsoft.VisualStudio.Component.VC.CMake.Project -property installationPath
$cmake = "$vs\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe"
if (!(Test-Path $cmake)) { throw "Install the Visual Studio 2022 C++ and CMake tools." }
$env:PATH="$PWD\bin;$env:PATH"
& $cmake -S demo\cpp -B demo\cpp\build -G "Visual Studio 17 2022" -A x64 "-DOpenCV_ROOT=$opencv"
& $cmake --build demo\cpp\build --config Release --target qsv_integration
.\demo\cpp\build\Release\qsv_integration.exe --machine-id
.\demo\cpp\build\Release\qsv_integration.exe C:\path\to\face.jpg
.\demo\cpp\build\Release\qsv_integration.exe C:\path\to\first.jpg C:\path\to\second.jpg
```

The executable is created in `demo/cpp/build/Release`. This builds the example against the supplied SDK library; it does not rebuild the SDK implementation. See the [complete C++ example](docs/examples.html#c-example) for source code and error handling.

The existing command-line demos remain available:

```powershell
.\bin\cpp\qsv_demo.exe C:\path\to\face.jpg
.\.venv\Scripts\python.exe demo\python\demo.py C:\path\to\face.jpg
```

## Integrate the API

Start one SDK instance, process the images needed by your application, then release it. You do not need to initialize again for every image.

For a Windows x64 C/C++ application, add `include/` to the compiler's include path, include `qsv_facesdk.h` and link `lib/qsv_facesdk.lib`. Keep `qsv_facesdk.dll` and all its dependencies together in `bin/`. Add the full path to that folder to the application's `PATH` before launch. Keep `models/` beside `bin/` for automatic model discovery.

Check each returned `qsv_status` before using an output. `QSV_OK` (0) means the call succeeded. Read `qsv_get_last_error()` immediately after a failed call for details.

In Python, import `FaceSDK` from `demo/python/qsv_facesdk.py`. The constructor starts the SDK; use `with FaceSDK() as sdk:` for automatic cleanup. Failed native calls raise `SDKError` with the status code and error message.

- `qsv_extract_template` returns a 384-number feature used for recognition.
- `qsv_get_attribute` returns face attributes.
- `qsv_check_quality` separately returns quality results when requested.
- Age, gender, liveness and deepfake each have a separate function.

The documentation explains the image format, each parameter, and each result field. Keep feature data from compatible SDK/model releases when comparing faces.

## API version

This release uses **API 1**. All C functions and Python SDK operations use the `qsv_` prefix. The Python class is still named `FaceSDK`.

Keep the header, library, Python wrapper and model folder from the same SDK package. Request quality separately through `qsv_check_quality`; feature extraction and attribute estimation return their own result data. The Python wrapper checks `qsv_get_api_version()` before making SDK calls.

## Parallel inference on Windows

The [C++ example](demo/cpp/integration.cpp) and [Python example](demo/python/integration.py) use one SDK handle. Set the thread limit when you create the handle, then schedule independent calls together.

| Language | Configuration | How the example starts concurrent calls |
|---|---|---|
| C++ | `qsv_config config{sizeof(qsv_config), nullptr, 4};` | `std::async(std::launch::async, ...)` |
| Python | `with FaceSDK(threads=4) as sdk:` | `ThreadPoolExecutor(max_workers=3)` |

1. Detect faces once. Pass the same image and the selected face to every operation.
2. Start three tasks for template extraction, liveness and deepfake scoring. If you have a reference template, compare it after extraction.
3. On the calling thread, request attributes, quality, age and gender in sequence. These operations share a landmark model.
4. Wait for all tasks to finish before reusing the image or releasing the handle. Give each task its own output buffers. In C and C++, read `qsv_get_last_error()` on the thread that received the error.

**Thread limits.** The default setting (`0` or `1`) serializes calls on one handle. Values above one allow independent calls to overlap. Setting the limit to four alone leaves sequential application code sequential.

The limit applies separately to face detection, recognition feature extraction and deepfake inference. Alignment and other model sessions each use one thread. Liveness, attributes and quality can each run up to four independent models at once, even with the default setting. Total CPU use can therefore exceed four threads. For a service handling multiple requests, measure throughput and latency under your expected load before choosing the thread limit.

### C++17 example for one face

This program takes a probe photo and a reference photo. Each must contain exactly one accepted face. It extracts the reference template once, then calls `process_face` for the probe. In a video application, keep the SDK handle and reference template alive across frames.

Save the code as `parallel.cpp` in the installed package folder. It uses the supplied `demo\cpp\license_file.hpp` helper to read `QSV_LICENSE_FILE`.

```cpp
#include "qsv_facesdk.h"
#include "license_file.hpp"
#include <opencv2/imgcodecs.hpp>
#include <array>
#include <future>
#include <iostream>
#include <memory>
#include <stdexcept>

using Feature = std::array<float, QSV_FEATURE_SIZE>;

struct FaceResult {
    qsv_face_info face{};
    Feature feature{};
    float similarity{};
    qsv_liveness_result liveness{};
    qsv_deepfake_result deepfake{};
    qsv_attribute_result attributes{};
    qsv_quality_result quality{};
    int32_t age{};
    qsv_gender gender = QSV_GENDER_UNKNOWN;
};

void check(qsv_status status) {
    if (status != QSV_OK)
        throw std::runtime_error(qsv_get_last_error());
}

qsv_image describe(const cv::Mat& pixels) {
    if (pixels.empty() || pixels.type() != CV_8UC3 || !pixels.isContinuous())
        throw std::runtime_error("Expected a contiguous BGR image");
    return {pixels.data, pixels.total() * pixels.elemSize(),
            static_cast<uint32_t>(pixels.cols), static_cast<uint32_t>(pixels.rows),
            pixels.step, QSV_PIXEL_BGR24};
}

FaceResult process_face(qsv_handle sdk, const qsv_image& image,
                        const Feature& reference) {
    FaceResult result{};
    size_t count = 0;
    auto status = qsv_detect_faces(sdk, &image, &result.face, 1, &count);
    if (status != QSV_BUFFER_TOO_SMALL) check(status);
    if (count != 1) throw std::runtime_error("Expected one face in the probe");

    // Each task owns its output fields and checks errors on its own thread.
    auto recognition = std::async(std::launch::async, [&] {
        size_t size = 0;
        check(qsv_extract_template(sdk, &image, &result.face,
                                   result.feature.data(), result.feature.size(), &size));
        check(qsv_get_similarity(result.feature.data(), size,
                                 reference.data(), reference.size(), &result.similarity));
    });
    auto live = std::async(std::launch::async, [&] {
        check(qsv_process_liveness(sdk, &image, &result.face, &result.liveness));
    });
    auto deep = std::async(std::launch::async, [&] {
        check(qsv_process_deepfake(sdk, &image, &result.face, &result.deepfake));
    });

    // These four calls share the landmark model and run on the calling thread.
    check(qsv_get_attribute(sdk, &image, &result.face, &result.attributes));
    check(qsv_check_quality(sdk, &image, &result.face, &result.quality));
    check(qsv_estimate_age(sdk, &image, &result.face, &result.age));
    check(qsv_estimate_gender(sdk, &image, &result.face, &result.gender));

    recognition.get();
    live.get();
    deep.get();
    return result;
}

int main(int argc, char** argv) try {
    if (argc != 3) throw std::runtime_error("Usage: parallel.exe PROBE.jpg REFERENCE.jpg");
    qsv_demo::activate_from_environment();
    qsv_config config{sizeof(qsv_config), nullptr, 4};
    qsv_handle handle = nullptr;
    check(qsv_initialize(&config, &handle));
    std::unique_ptr<qsv_instance, decltype(&qsv_release)> sdk(handle, qsv_release);

    // The image descriptors borrow their pixel buffers from these matrices.
    const int flags = cv::IMREAD_COLOR | cv::IMREAD_IGNORE_ORIENTATION;
    const auto probe = cv::imread(argv[1], flags);
    const auto reference_pixels = cv::imread(argv[2], flags);
    const auto reference_image = describe(reference_pixels);
    Feature reference{};
    size_t size = 0;
    check(qsv_extract_template(sdk.get(), &reference_image, nullptr,
                               reference.data(), reference.size(), &size));
    if (size != reference.size()) throw std::runtime_error("Unexpected template size");

    const auto result = process_face(sdk.get(), describe(probe), reference);
    std::cout << "Similarity: " << result.similarity
              << ", liveness: " << result.liveness.score
              << ", real-face score: " << result.deepfake.score
              << ", quality: " << result.quality.overall << '\n';
    return 0;
} catch (const std::exception& error) {
    std::cerr << error.what() << '\n';
    return 1;
}
```

Use **Developer PowerShell for VS 2022** with the x64 compiler. From the installed package folder, set `QSV_LICENSE_FILE` as described under license activation. Adjust the OpenCV 4.11.0 directory and photo paths for your computer.

```powershell
$opencv = "C:\opencv\build"
$env:PATH = "$PWD\bin;$env:PATH"
cl.exe /nologo /std:c++17 /EHsc /O2 /MD /I.\include /I.\demo\cpp /I"$opencv\include" .\parallel.cpp .\lib\qsv_facesdk.lib "$opencv\x64\vc16\lib\opencv_world4110.lib" /Fe:parallel.exe
if ($LASTEXITCODE -ne 0) { throw "Compilation failed" }
.\parallel.exe "C:\path\to\probe.jpg" "C:\path\to\reference.jpg"
```

The benchmark below times the probe sequence with the reference template already in memory. Running this program from the command line also includes startup, licensing, image decoding and reference extraction.

## CPU benchmark results

These measurements precede the OpenVINO-only migration and must be repeated for the new runtime.

We measured Face SDK (API 1) on an Intel Core i9-12900 using the protected x64 DLL from the Windows CPU product package. The test used one SDK handle with `inference_threads = 4` and one decoded 1024 Ãƒâ€” 1024 photo with a single face (`demo/web_api/samples/portrait/8.jpg`).

Each operation ran 10 times to warm up, followed by 100 timed runs with tracing disabled. The median averages the two middle times. The p95 is the 95th time when sorted from fastest to slowest. The timings exclude initialization and image decoding. Face-specific operations reused the detection result.

| Operation | Median (ms) | p95 (ms) |
|---|---:|---:|
| Face detection with five landmarks | 14.31 | 14.93 |
| Template extraction using the detected face | 24.38 | 25.32 |
| Liveness detection | 122.99 | 128.54 |
| Deepfake detection | 551.01 | 568.98 |
| Appearance attributes | 21.37 | 22.79 |
| Face quality | 19.29 | 20.36 |
| Age estimation | 26.92 | 28.00 |
| Gender estimation | 18.86 | 19.46 |
| Similarity between two saved templates (CPU) | 0.01790 | 0.01800 |

**SDK initialization took 4.904 seconds** in a single measurement of `qsv_initialize` after license activation.

## Troubleshooting

| Problem | What to check |
|---|---|
| SDK initialization fails | Read the error message. Check the CPU runtime libraries, package contents and model folder. |
| Python reports a missing module | Use the intended virtual environment and install `demo/python/requirements.txt` in it. |
| The Python wrapper rejects the library version | Use the library and wrapper from the same SDK release. |
| No face is selected (`QSV_NO_FACE`) | Use an image with a visible face. Detection excludes boxes with more than 20% of their width or height outside the image. After clipping and overlap suppression, a box must be at least 48 pixels wide and 64 pixels high. |
| Several faces are selected (`QSV_MULTIPLE_FACES`) | Detect faces first and pass the rectangle of the person you want to process. |
| A demo port is already in use | Stop the earlier demo, or choose a different port. |

Deepfake scoring uses the lower of two real-face scores. The first model analyzes the selected face. The second analyzes the full image, so its score is shared by all faces in that image. If the image width or height is below 256 pixels, only the first model runs. Revalidate your deepfake threshold after upgrading.

When upgrading, deploy the DLL with its matching `liveness.qsv` and `deepfake.qsv` files. Revalidate your liveness threshold on representative live and spoof samples. Recognition, quality and liveness scores describe SDK outputs, not guaranteed probabilities. Validate matching and acceptance thresholds with data from your application. The SDK does not impose a liveness or deepfake decision threshold.

In **Analyze Image**, the C++, C#, Python and Web API demos show **Live** when the liveness score is at least 0.50 and **Spoof** below 0.50. They show **Real** when the deepfake score is at least 0.50 and **Deepfake** below 0.50. The demos compare the raw score before rounding it for display.
