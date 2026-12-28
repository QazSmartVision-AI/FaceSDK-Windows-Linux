# Face SDK-Windows(GPU)

Face SDK provides face detection, recognition feature extraction, similarity comparison, liveness and deepfake scoring, age and gender estimation, appearance attributes, and face quality assessment.

Applications can call the C API from C/C++, use the Python wrapper, or send images to the supplied Flask HTTP service. A browser demo is available in Python and C++.

Detection returns a rectangle and five original-image landmark points for each face. Use the header, compiled library and Python wrapper from the same SDK package. CPU and GPU recognition features are different and require separate enrollment.

Each detected face includes a rectangle and five landmarks. Pass the complete result to template extraction, age and gender to reuse those points. When all five points are zero, extraction, age and gender repeat face detection. Exactly one detected box must have intersection over union (IoU) of at least 0.5 with the supplied rectangle. No match returns QSV_NO_FACE. Multiple matches return QSV_MULTIPLE_FACES. For liveness, quality, attributes and deepfake checks, pass the original detection result without adjusting the rectangle.

## Quick start

Extract the SDK to a writable folder. Open PowerShell there and run the following command once to install the GPU and Python runtimes. Then double-click a launcher.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install_runtime.ps1
```

| Launcher | Opens |
| --- | --- |
| `Start_CPP_Demo.cmd` | C++ demo in your browser on port 8765 |
| `Start_CSharp_Demo.cmd` | C# desktop demo (.NET Framework 4.8 and WebView2) |
| `Start_Python_Demo.cmd` | Python demo in your browser on port 8767 |
| `Start_Web_API.cmd` | Web API demo in your browser on port 8766 |

The launcher checks the runtime and model files. For the lightweight package, allow up to 1.8 GB of downloads and 5 GB of free space. The launcher asks before downloading missing GPU dependencies. Inference requires an NVIDIA GPU with a CUDA 12.4 compatible driver. If the demo needs activation, copy the machine ID from the dialog and select your license file. All four demos remember the same license path.

The Python browser demo and Web API share the portable Python installation in bin/demo-python. No system Python, pip setup or virtual environment is required. To stop a browser demo, press Ctrl+C in its console.

The Python demo shares its interface with C++ and C#. Run `.\Start_Python_Demo.cmd -Activate` from the launcher folder to reopen activation.

To check dependencies without installing anything or opening a demo, run a launcher with `-CheckOnly`, for example `.\Start_Web_API.cmd -CheckOnly`.


## Install the GPU runtime

The launchers offer to run the installer automatically. For manual setup, follow the steps below.

The lightweight package downloads 17 CUDA, cuDNN and ONNX Runtime DLLs separately to keep the SDK download smaller. Install them before running any SDK executable, including the machine ID command.

1. Extract the complete package to a writable folder on Windows 10 or 11 x64. Allow 5 GB of free space after extraction and an internet connection for about 1.8 GB of downloads from GitHub release assets and files.pythonhosted.org.
2. Close running SDK applications and open PowerShell in the folder containing `install_runtime.ps1`.
3. Run the following command. The execution policy option applies only to this process.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install_runtime.ps1
```

The installer uses Windows PowerShell, curl.exe and tar.exe. It verifies downloads with SHA-256, installs GPU DLLs in bin and sets up portable Python with Tcl/Tk and the demo packages in bin/demo-python. Wait for **Package checksums passed.** before continuing. Close the demos and rerun the installer to restore missing DLLs or repair Python import failures.

You do not need to install Python or the CUDA toolkit separately. The target computer needs an NVIDIA GPU and a driver compatible with CUDA 12.4. Install the driver separately.

**Offline installation.** Run the installer on a connected Windows computer, then copy the entire completed folder to the offline computer. To verify the copy without a license, run the following command there.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\test_gpu.ps1 -CheckFilesOnly
```

## License activation

The SDK needs a license to run. Each license covers one SDK edition, one platform and one machine. For this package, select **Face SDK** and **Windows** and enter the **Machine ID** of the computer where you will run the SDK. You can copy this ID from the activation dialog in any demo before you have a license.

The graphical demos offer a license dialog with **Copy** for the machine ID, **Browse** for the license file and **Activate** for validation. The remembered license path is shared by the Windows GPU demos.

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

**Perpetual license (paid).** For a longer term or a perpetual license, email [info@qazsmartvision.com](mailto:info@qazsmartvision.com). Include your company name, the Windows GPU edition, the Machine ID and the license term you need.

### Activate a demo

1. Save the license file on the same computer. Reopen the demo if you closed it.
2. Click **Browse** and select the file. Leave **Remember this license path** checked to share the path across all four demos on your Windows account.
3. Click **Activate**. Keep the file in place. The demos save only its path and validate the file each time they start.

If a demo opens directly and you need to see the Machine ID or change the license, stop the Python demo if it is running and run `.\Start_Python_Demo.cmd -Activate` from the SDK folder in PowerShell.

### Get the machine ID from PowerShell

On the target computer, run the following command from the `FaceSDK-Windows-GPU` folder containing `bin`, `models` and `test_gpu.ps1`.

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

The command-line examples read the signed file from `QSV_LICENSE_FILE`. Set it in the PowerShell session you use to run the demos. Replace the example path with the full path to your license, then run the prebuilt self-test.

```powershell
$env:QSV_LICENSE_FILE="C:\path\to\customer.txt"
.\bin\cpp\qsv_demo.exe --self-test
```

To call the activation functions directly, first [install the demo runtime](#run-the-python-example). Save the following example as `demo/python/activate.py` beside `qsv_facesdk.py` so Python can import the wrapper. Replace the license path with your own, then run `.\bin\demo-python\python.exe demo\python\activate.py` from the package folder.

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

- Windows 10 or 11 x64. The Visual C++ runtime is included in bin. Keep the DLLs beside the demo executables. For your own application, deploy the runtime DLLs beside your executable or install the x64 Visual C++ Redistributable.
- An NVIDIA GPU with a driver compatible with CUDA 12.4. Check the driver with `nvidia-smi`.
- For Python examples, use the interpreter installed by install_runtime.ps1.
- To compile the C++ examples, use Visual Studio 2022, CMake 3.20 or newer and OpenCV 4.11.0 x64 development files.
- For the graphical demos, use a desktop session with a web browser.

Inference requires NVIDIA GPU device 0. CPU fallback is disabled. Keep the installed CUDA 12.4, cuDNN 9.1.0, ONNX Runtime GPU 1.20.2, OpenCV and OpenSSL DLLs together in `bin/`. The NVIDIA display driver is installed separately.

Open PowerShell in the package folder containing `test_gpu.ps1`. Set [QSV_LICENSE_FILE](#license-activation) in this session. The first command checks the package and runs the GPU self-test. The optional second command also compares two photos. Replace both paths with your own.

Run only scripts you trust. Each command below enables script execution for a single PowerShell process. Your saved execution policy stays unchanged. If Group Policy blocks scripts, follow the procedure approved by your administrator.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\test_gpu.ps1
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\test_gpu.ps1 -Image "C:\photos\first.jpg" -Compare "C:\photos\second.jpg"
```

## Package contents

```text
FaceSDK-Windows-GPU/
  README.md
  Start_CPP_Demo.cmd
  Start_CSharp_Demo.cmd
  Start_Python_Demo.cmd
  Start_Web_API.cmd
  install_runtime.ps1        Download and verify GPU and Python dependencies
  runtime-downloads.json     Pinned runtime downloads
  runtime.sha256             SHA-256 checksums for shipped files
  test_gpu.ps1               Windows GPU verification
  THIRD_PARTY_NOTICES.md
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
  demo/web_api/              Flask server and interactive Web API demo
  demo/web/                  Shared interface for C++, C# and Python
  docs/index.html            Offline documentation entry page
```

Copy the complete package to your computer. Do not rename model files or combine files from different releases. Leave the model path unset for normal use: the SDK finds the models in the package automatically.

Run the following commands from the package folder. Before running a command-line example, set `QSV_LICENSE_FILE` to your signed license file as shown in [License activation](#license-activation).

## Run the C# desktop demo

The x64 C# desktop demo requires .NET Framework 4.8 and the Microsoft Edge WebView2 Runtime. Skip the build command if the executable is already present. The build script uses Visual Studio's installed WebView2 assemblies when available. Otherwise it uses the .NET SDK and restores NuGet packages. You can also open `demo/csharp/FaceDemo.csproj` in Visual Studio 2022 with .NET desktop development installed.

Run these commands from the package directory after installing the SDK runtime. The C# demo prompts for a license when needed.

```powershell
.\demo\csharp\build.cmd
.\bin\csharp\qsv_demo_csharp.exe
```

The demo loads the package's native DLL and models. It reuses `demo/web/index.html` in a desktop window. No Python process or HTTP server is required.

### Try the C++, Python and C# demos

Select **API Documentation â†—** in the header to open the offline SDK guide in your browser without clearing the gallery. Choose a sample or upload a photo. All three demos use the bundled photos in `demo/web_api/samples` and process them locally. Keep this folder with the demo. Only faces at least 100 pixels wide and 100 pixels high are included.

- **Analyze Image** runs automatically. Attributes, liveness, deepfake and quality start enabled. Change the checkboxes to rerun the selected checks. Expand each face for details and landmarks.
- **Compare Images** compares every face in the reference photo with every face in the second photo. The initial pair runs immediately. After you change either image, the demo waits three seconds for further changes. This tab runs matching only.
- **1:N Search** opens with a group photo. Choose **Enroll** for an individual face or **Enroll all** for the whole group. Each entry gets a thumbnail and an automatic ID such as `Person 001`. **Rename** adds an optional display name. Choose another image and select **Search** beside any face or **Search all** to see each faceâ€™s closest candidate, similarity and match decision. Expand **Other candidates** to see up to ten results in total per face.

**Enroll** and **Enroll all** skip a face if its similarity to an enrolled face is at least 70%. The demo shows the existing thumbnail, ID and similarity. Group enrollment also checks against faces already accepted from that photo. Skipped faces do not consume IDs. **Clear all** restarts numbering at `Person 001`.

The match threshold is 0.70. A closest candidate below that threshold is labeled **No match**. Validate thresholds for your application. Use **Remove** to delete one entry or **Clear all** to empty the gallery. Enrollment stays in memory for the current tab or window only. Resetting, refreshing or closing it clears the gallery. Use photos you have permission to process.

## Run the Python example

Run install_runtime.ps1 once as described in [Quick start](#quick-start). Then open PowerShell in the SDK folder.

Analyze one photo:

```powershell
.\bin\demo-python\python.exe demo\python\integration.py C:\path\to\face.jpg
```

Compare two photos:

```powershell
.\bin\demo-python\python.exe demo\python\integration.py C:\path\to\first.jpg C:\path\to\second.jpg
```

Each photo must contain exactly one face returned by detection. The example prints the feature length and analysis results; with a second photo it also prints similarity and the match decision. Similarity ranges from 0 to 1, and the default match threshold is 0.7.

The [Python example](docs/examples.html#python-example) shows every step, including error handling and automatic release of SDK resources. Python calls the native SDK for inference; it does not require a Python ONNX Runtime package.

## Web API

The Flask server (`demo/web_api/web.py`) serves the screen of the other demos, without 1:N Search, at `/` (`demo/web_api/screen.js` adds each tab's endpoint, request and response), and the API reference with a request tester (`demo/web_api/web.html`) at `/reference`. It calls the native SDK through `demo/python/qsv_facesdk.py`. Keep `demo/web_api` and `demo/python` side by side. They share the Python wrapper, license activation and image input helpers. The server finds these files relative to its own location.

Double-click `Start_Web_API.cmd` for the REST API on port 8766. For the Python SDK examples and interactive demo, use `Start_Python_Demo.cmd` on port 8767. Both launchers use the same Python packages. The file `demo/web_api/requirements.txt` includes the pinned dependencies from `demo/python/requirements.txt`.

The local Web API demo accepts only `127.0.0.1` and `localhost` in the HTTP `Host` header. Use either name with the configured port. Other host names receive HTTP 400.

After the Python setup above, start the demo from the package root.

```powershell
.\bin\demo-python\python.exe .\demo\web_api\web.py
```

Open http://127.0.0.1:8766/ if the browser does not open automatically. Use `--port` to change the port or `--no-browser` to start without opening a tab. Press Ctrl+C to stop. This is a local evaluation server.

The Web API checks `QSV_LICENSE_FILE` first, then the path shared with the Windows GPU C++, C# and Python graphical demos. If neither license is valid, **Face SDK Activation** opens before the server starts. Click **Copy** to obtain the machine ID, then **Browse** to select a `.txt` file and **Activate** to validate it. **Cancel** exits without starting the server.

**Remember this license path** saves only the path for your Windows account. To change it or test the dialog again, stop the server and run the following command. Clear the checkbox before successful activation to forget the shared path.

```powershell
.\bin\demo-python\python.exe .\demo\web_api\web.py --activate
```

The activation dialog uses Python's Tcl/Tk component. For unattended use, `--no-browser` skips both the dialog and browser and exits with an error if no valid license is available. Do not combine it with `--activate`. License selection is local and does not add an HTTP endpoint.

### Choose a request format

Both operations return JSON. Choose **Base64 (JSON)** or **File upload (multipart)** in the browser before running either operation. **Results** shows faces and scores. **Request** shows the selected fields and **Response** shows the returned JSON.

| POST endpoint | Required image fields | What it does |
|---|---|---|
| `/analyze_image` | `image` | Runs the selected checks on each face at least 100 pixels wide and 100 pixels high. |
| `/compare_2_image` | `image1` and `image2` | Applies the same 100 Ã— 100 pixel minimum to both photos and compares all remaining cross-image pairs. |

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

After installing the [GPU runtime](#install-the-gpu-runtime), double-click `bin\cpp\qsv_demo_gui.exe` in File Explorer. Python and PowerShell are optional for this demo.

If the C++ demo finds a valid license through `QSV_LICENSE_FILE` or a previously saved path, it opens the browser directly. Otherwise, **Face SDK Activation** appears before the local server starts.

1. If you need a license, click **Copy** beside **Machine ID** and follow [Get a license](#get-a-license). You can close the dialog with **Cancel** and return later.
2. Click **Browse** and select your `.txt` file. You can also paste its full path.
3. Leave **Remember this license path** checked to reuse it on this Windows account. Click **Activate**. If validation fails, select a different file and retry.

The C++, C#, Python and Web API demos check the environment variable first. They share the saved path in `%LOCALAPPDATA%\QazSmartVision\FaceSDK\WindowsGPU\cpp-license-path.txt`. Keep the license file in place. To forget the selection, delete that text file. With `--no-browser`, the demo checks both paths and exits with an error if neither is valid. The console and Python command-line examples continue to use `QSV_LICENSE_FILE`.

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
.\bin\demo-python\python.exe demo\python\demo.py C:\path\to\face.jpg
```

## Integrate the API

Start one SDK instance, process the images needed by your application, then release it. You do not need to initialize again for every image.

For a Windows x64 C/C++ application, add `include/` to the compiler's include path, include `qsv_facesdk.h` and link `lib/qsv_facesdk.lib`. Keep `qsv_facesdk.dll` and all its dependencies together in `bin/`. Add the full path to that folder to the application's `PATH` before launch. Keep `models/` beside `bin/` for automatic model discovery.


Check each returned `qsv_status`. Read `qsv_get_last_error()` immediately on the calling thread if a call fails.

In Python, import `FaceSDK` from `demo/python/qsv_facesdk.py`. The constructor starts the SDK; use `with FaceSDK() as sdk:` for automatic cleanup. Failed native calls raise `SDKError` with the status code and error message.

- `qsv_extract_template` returns a 512-number feature used for recognition.
- `qsv_get_attribute` returns face attributes.
- `qsv_check_quality` separately returns quality results when requested.
- Age, gender, liveness and deepfake each have a separate function.

The documentation explains the image format, each parameter, and each result field. Keep feature data from compatible SDK/model releases when comparing faces.

## Parallel inference on Windows

The SDK reads BGR pixels directly during each call. Keep the input buffer valid and unchanged until the call returns. Padded rows are supported. Large resizes can use OpenCV worker threads.

### CUDA Graphs on Windows

CUDA Graphs are enabled by default. The first use of each model allocates reusable GPU buffers and captures its execution. Reuse the SDK handle and warm up the operations you need before timing them. Graphs retain GPU memory and one persistent host worker per model used (up to 30 per handle), in addition to the parallel tasks listed below. Release the handle to free its resources. CUDA runtime libraries stay loaded until process exit to keep their internal function pointers valid.

### Parallel tasks

The [C++ example](demo/cpp/integration.cpp) and [Python example](demo/python/integration.py) use one GPU handle. The SDK automatically runs independent tasks in parallel inside liveness, attribute and quality calls. Calls on the same handle run one at a time.

| Language | Handle configuration | How to use parallel inference |
|---|---|---|
| C++ | `qsv_config config{sizeof(qsv_config), nullptr, 1};` | Call the SDK functions directly on the calling thread. |
| Python | `with FaceSDK(threads=1) as sdk:` | Call the SDK methods directly in the same context. |

1. Initialize the handle once and extract a reference template from a photo containing one face.
2. Detect faces in the probe image once. Pass the image and the complete selected face to each operation.
3. Extract the probe template, run the analysis calls you need and compare the two templates.
4. Keep the image valid until each call returns. In C++, check each status and read `qsv_get_last_error()` immediately on the calling thread if a call fails. Release the handle after all calls finish.

**Thread limits.** The C/C++ field `inference_threads` and the Python argument `threads` control CPU helper threads per model. Zero selects the default of one. Increasing this value does not allow API calls on the same GPU handle to overlap.

| Operation | API call | Maximum additional parallel tasks |
|---|---|---:|
| Liveness | `qsv_process_liveness` | 7 |
| Appearance attributes | `qsv_get_attribute` | 7 |
| Face quality | `qsv_check_quality` | 5 |

These limits exclude the calling thread. Each call waits for its tasks to finish before returning.

### C++17 example for one face

Save this program as `parallel.cpp` in the installed package directory alongside `include/`, `lib/` and `demo/`. It reads the license through the supplied `demo/cpp/license_file.hpp` helper. Each photo must contain exactly one accepted face. For video, reuse the handle and reference template across frames.

```cpp
#include "qsv_facesdk.h"
#include "license_file.hpp"
#include <opencv2/imgcodecs.hpp>
#include <array>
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

    size_t size = 0;
    check(qsv_extract_template(sdk, &image, &result.face,
                               result.feature.data(), result.feature.size(), &size));
    // The SDK schedules parallel work inside liveness, attributes and quality.
    check(qsv_process_liveness(sdk, &image, &result.face, &result.liveness));
    check(qsv_process_deepfake(sdk, &image, &result.face, &result.deepfake));
    check(qsv_get_attribute(sdk, &image, &result.face, &result.attributes));
    check(qsv_check_quality(sdk, &image, &result.face, &result.quality));
    check(qsv_estimate_age(sdk, &image, &result.face, &result.age));
    check(qsv_estimate_gender(sdk, &image, &result.face, &result.gender));

    check(qsv_get_similarity(result.feature.data(), size,
                             reference.data(), reference.size(), &result.similarity));
    return result;
}

int main(int argc, char** argv) try {
    if (argc != 3) throw std::runtime_error("Usage: parallel.exe PROBE.jpg REFERENCE.jpg");
    qsv_demo::activate_from_environment();
    qsv_config config{sizeof(qsv_config), nullptr, 1};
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

### Python example for one face

Save this program as `parallel.py` in the installed package directory. Use the Python environment from [Run the Python example](#run-the-python-example) and set `QSV_LICENSE_FILE` before running it.

```python
import sys
import cv2
from qsv_facesdk import FaceSDK, GENDER_LABELS


def read_image(path):
    image = cv2.imread(path, cv2.IMREAD_COLOR | cv2.IMREAD_IGNORE_ORIENTATION)
    if image is None:
        raise ValueError(f"Cannot read {path}")
    return image


if len(sys.argv) != 3:
    raise SystemExit("Usage: parallel.py PROBE.jpg REFERENCE.jpg")

probe = read_image(sys.argv[1])
with FaceSDK(threads=1) as sdk:
    reference = sdk.qsv_extract_template(read_image(sys.argv[2]))
    faces = sdk.qsv_detect_faces(probe)
    if len(faces) != 1:
        raise ValueError("Expected one face in the probe")
    face = faces[0]
    feature = sdk.qsv_extract_template(probe, face)
    live = sdk.qsv_process_liveness(probe, face)
    real = sdk.qsv_process_deepfake(probe, face)
    attributes = sdk.qsv_get_attribute(probe, face)
    quality = sdk.qsv_check_quality(probe, face)
    age = sdk.qsv_estimate_age(probe, face)
    gender = sdk.qsv_estimate_gender(probe, face)
    print("Similarity:", sdk.qsv_get_similarity(feature, reference))
    print("Liveness:", live, "Real-face score:", real)
    print("Attributes:", attributes.to_dict(), "Quality:", quality.overall)
    print("Age:", age, "Gender:", GENDER_LABELS[gender])
```

```powershell
$env:PYTHONPATH = "$PWD\demo\python"
.\bin\demo-python\python.exe parallel.py "C:\photos\probe.jpg" "C:\photos\reference.jpg"
```

Running either example includes startup, license activation, image decoding and reference extraction.

## SDK integration

All C functions and Python SDK operations use the `qsv_` prefix. The Python class is still named `FaceSDK`.

Keep the header, library, Python wrapper and model folder from the same SDK package. Request quality separately through `qsv_check_quality`; feature extraction and attribute estimation return their own result data.


## GPU benchmark results

> These measurements are from an earlier release. Benchmark the current SDK on your target hardware before planning capacity.

With the encrypted Face SDK DLL, full-sequence latency was **48.05 ms at the median** and **50.26 ms at p95**. The test ran on Windows 11 x64 (build 22631) with an NVIDIA GeForce RTX 3070 (8 GiB, driver 536.99).

| Operation | Median (ms) | p95 (ms) |
|---|---:|---:|
| Face detection with five landmarks | 7.17 | 8.17 |
| Template extraction using the detected face | 3.35 | 3.43 |
| Liveness detection | 12.88 | 13.81 |
| Deepfake detection | 6.22 | 6.43 |
| Appearance attributes | 4.47 | 4.70 |
| Face quality | 2.85 | 3.06 |
| Age estimation | 6.82 | 7.01 |
| Gender estimation | 3.84 | 3.92 |
| Similarity between two saved templates (CPU) | 0.0161 | 0.0242 |
| **Full per-image sequence** | **48.05** | **50.26** |

Each of two runs used one SDK handle and the same decoded 1024 Ã— 1024 BGR image with one accepted face. Each operation and the full sequence had 10 warm-up calls followed by 100 timed calls per run, with tracing disabled. The table combines 200 measurements per row. The p95 is the 190th fastest call. Times include the Python binding and native SDK. Python overhead is significant for CPU similarity.

The full sequence was timed directly. It detected the face, reused its landmarks for extraction and analysis, and compared the template with a saved reference from the same photo. The measurements exclude image decoding, license activation, initialization and first-use capture. They describe steady-state performance on this machine.

To check **mean** per-face latency locally, set `QSV_LICENSE_FILE` and run the following command from the distribution folder. The demo excludes detection and does not report percentiles or full-sequence timing.

```powershell
.\bin\cpp\qsv_demo.exe "C:\photos\face.jpg" --iterations 30
```

## Troubleshooting

| Problem | What to check |
|---|---|
| SDK initialization fails | Read the error message. Check the GPU driver, CUDA libraries, package contents and model folder. |
| Python reports a missing module | Close both demos and rerun install_runtime.ps1. |
| No face is selected (`QSV_NO_FACE`) | Use an image with a visible face. Detection requires a box at least 48 pixels wide and 64 pixels high. It excludes boxes with more than 20% of their width or height outside the image. |
| Several faces are selected (`QSV_MULTIPLE_FACES`) | Detect faces first and pass the rectangle of the person you want to process. |
| A demo port is already in use | Stop the earlier demo, or choose a different port. |

After upgrading, revalidate liveness and deepfake thresholds on representative samples.

For deepfake checks, use the original image at a resolution of at least 256 Ã— 256 pixels. Cropping, resizing and compression can affect the score.

Recognition, quality and liveness scores describe SDK outputs, not guaranteed probabilities. Validate matching and acceptance thresholds with data from your application. The SDK does not impose a liveness or deepfake decision threshold.

In **Analyze Image**, the C++, C#, Python and Web API demos show **Live** when the liveness score is at least 0.50 and **Spoof** below 0.50. They show **Real** when the deepfake score is at least 0.50 and **Deepfake** below 0.50. The demos compare the raw score before rounding it for display.
