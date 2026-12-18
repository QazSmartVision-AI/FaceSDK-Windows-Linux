# Face SDK-Windows(GPU)

Version **1.0.0** uses **API 1**, the first public interface. Face SDK provides face detection, recognition feature extraction, similarity comparison, liveness and deepfake scoring, age and gender estimation, appearance attributes, and face quality assessment.

Applications can call the C API from C/C++, use the Python wrapper, or send images to the supplied Flask HTTP service. A browser demo is available in Python and C++.

Detection returns a rectangle and five original-image landmark points for each face. Use the header, compiled library and Python wrapper from the same SDK package. CPU and GPU recognition features are different and require separate enrollment.

Each detected face includes a rectangle and five landmarks. Pass the complete result to template extraction, age and gender to reuse those points. When all five points are zero, extraction, age and gender repeat face detection. Exactly one detected box must have intersection over union (IoU) of at least 0.5 with the supplied rectangle. No match returns QSV_NO_FACE. Multiple matches return QSV_MULTIPLE_FACES. For liveness, quality, attributes and deepfake checks, pass the original detection result without adjusting the rectangle.

**Upgrading from the previous detector.** Install the library and all eight model packages together. The recognition model still returns 512 floats. The new alignment can change templates and scores. Validate existing enrollments and thresholds on representative images before deployment.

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
| [Parallel inference on Windows](#parallel-inference-on-windows) | See which calls run tasks in parallel automatically. |
| [GPU benchmark results](#gpu-benchmark-results) | Review per-operation and full-sequence latency. |
| [Complete examples](docs/examples.html) | Copy and run C++ or Python integration programs. |
| [Flask API and Gradio](docs/web-api.html) | Start the HTTP service or browser demo. |

The [complete Markdown API reference](docs/API_REFERENCE.md) is also included. Editable Markdown sources are provided beside each HTML topic page.

## Install the GPU runtime

The lightweight package downloads 17 CUDA, cuDNN and ONNX Runtime DLLs separately to keep the SDK download smaller. Install them before running any SDK executable, including the machine ID command.

1. Extract the complete package to a writable folder on Windows 10 or 11 x64. Allow 4 GB of free space after extraction and an internet connection for about 1.59 GB of downloads from `files.pythonhosted.org`.
2. Close running SDK applications and open PowerShell in the folder containing `install_runtime.ps1`.
3. Run the following command. The execution policy option applies only to this process.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install_runtime.ps1
```

The installer uses Windows PowerShell and `curl.exe`. It verifies each archive and DLL with SHA-256, installs the DLLs in `bin/`, and checks all runtime files and models. Wait for **Runtime and model checksums passed.** before proceeding to [License activation](#license-activation). Rerun the same command to repair missing or damaged DLLs. Valid files are reused.

Python and the system CUDA toolkit are optional for this installation. The target computer needs an NVIDIA GPU and a driver compatible with CUDA 12.4. Install the driver separately.

**Offline installation.** Run the installer on a connected Windows computer, then copy the entire completed folder to the offline computer. To verify the copy without a license, run the following command there.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\test_gpu.ps1 -CheckFilesOnly
```

## License activation

Run the PowerShell commands in this guide from the `FaceSDK-Windows-GPU` folder containing `bin`, `models` and `test_gpu.ps1`.

Contact your SDK provider to obtain a license file. If your license is tied
to a specific machine, run the following command from the SDK distribution
directory on that machine and send the printed ID to your provider.

```powershell
.\bin\qsv_demo.exe --machine-id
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

The native and Python demos read the signed file from `QSV_LICENSE_FILE`. Set it in the PowerShell session you use to run the demos. Replace the example path with the full path to your license, then run the prebuilt self-test.

```powershell
$env:QSV_LICENSE_FILE="C:\path\to\customer.qsvl"
.\bin\qsv_demo.exe --self-test
```

To call the activation functions directly, first [create the Python environment](#run-the-python-example). Save the following example as `demo/python/activate.py` beside `qsv_facesdk.py` so Python can import the wrapper. Replace the license path with your own, then run `.\.venv\Scripts\python.exe demo\python\activate.py` from the package folder.

```python
from pathlib import Path
from qsv_facesdk import FaceSDK, qsv_activate_license, qsv_get_machine_id

print(qsv_get_machine_id())
qsv_activate_license(Path("C:/path/to/customer.qsvl").read_text(encoding="utf-8"))
with FaceSDK() as sdk:
    # Use sdk to process images.
    pass
```

## System requirements

- Windows 10 or 11 x64. The Visual C++ runtime is included in bin. Keep the DLLs beside the demo executables. For your own application, deploy the runtime DLLs beside your executable or install the x64 Visual C++ Redistributable.
- An NVIDIA GPU with a driver compatible with CUDA 12.4. Check the driver with `nvidia-smi`.
- For Python, use 64-bit Python 3.10 or newer with `demo/python/requirements.txt`.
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
  install_runtime.ps1        Download and verify GPU dependencies
  runtime-downloads.json     Pinned runtime downloads
  runtime.sha256             Runtime and model checksums
  test_gpu.ps1               Windows GPU verification
  THIRD_PARTY_NOTICES.md
  include/qsv_facesdk.h       Public C/C++ API
  lib/                       SDK import library
  models/                    SDK model files (.qsv)
  licenses/                  Third-party licenses
  bin/                       SDK DLL, dependencies and compiled C++ demos
  demo/cpp/                  C++ example source and CMake project
  demo/python/               Python wrapper, examples and web demo
  demo/web/                  Assets for the C++ browser demo
  docs/index.html            Offline documentation entry page
```

Copy the complete package to your computer. Do not rename model files or combine files from different releases. Leave the model path unset for normal use: the SDK finds the models in the package automatically.

Run the following commands from the package folder. Before running a demo, set `QSV_LICENSE_FILE` to your signed license file as shown in [License activation](#license-activation).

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

The [Python example](docs/examples.html#python-example) shows every step, including error handling and automatic release of SDK resources. Python calls the native SDK for inference; it does not require a Python ONNX Runtime package.

## Run the browser demo

For the Python Gradio interface:

```powershell
.\.venv\Scripts\python.exe demo\python\demo.py --gui
```

This starts the Flask service at `http://127.0.0.1:8080` and opens the interface at `http://127.0.0.1:8765`. The addresses refer to your computer. The tabs are Face Recognition, Liveness & Deepfake, and Face Attributes.

Keep the terminal open. Press Ctrl+C to stop both services. Closing the browser tab does not stop them. Use `--no-browser` if you want to open the printed address yourself. See the [web demo guide](docs/web-api.html) for other ports and a separately running Flask service.

The prebuilt C++ browser demo is also available and does not require Python:

```powershell
.\bin\qsv_demo_gui.exe
```

Run one browser demo at a time on the default interface port, or choose different `--port` values.

By default, image processing stays on this computer. Flask and the C++ demo process image requests in memory. Gradio temporarily stores uploads and previews and periodically removes old cached files. If you configure a different Flask server with `--api-url`, images are sent to that server. The supplied web servers are demonstration applications.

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
.\bin\qsv_demo.exe C:\path\to\face.jpg
.\.venv\Scripts\python.exe demo\python\demo.py C:\path\to\face.jpg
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

CUDA Graphs are enabled by default. The first use of each model allocates reusable GPU buffers and captures its execution. Reuse the SDK handle and warm up the operations you need before timing them. Graphs retain GPU memory and one persistent host worker per model used (up to 29 per handle), in addition to the parallel tasks listed below. Release the handle to free its resources. CUDA runtime libraries stay loaded until process exit to keep their internal function pointers valid.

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
| Liveness | `qsv_process_liveness` | 6 |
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
.\.venv\Scripts\python.exe parallel.py "C:\photos\probe.jpg" "C:\photos\reference.jpg"
```

Running either example includes startup, license activation, image decoding and reference extraction.

## API version

This release uses **API 1**. All C functions and Python SDK operations use the `qsv_` prefix. The Python class is still named `FaceSDK`.

Keep the header, library, Python wrapper and model folder from the same SDK package. Request quality separately through `qsv_check_quality`; feature extraction and attribute estimation return their own result data. The Python wrapper checks `qsv_get_api_version()` before making SDK calls.


## GPU benchmark results

With the encrypted Face SDK 1.0.0 DLL (API 1), full-sequence latency was **48.05 ms at the median** and **50.26 ms at p95**. The test ran on Windows 11 x64 (build 22631) with an NVIDIA GeForce RTX 3070 (8 GiB, driver 536.99).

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

Each of two runs used one SDK handle and the same decoded 1024 × 1024 BGR image with one accepted face. Each operation and the full sequence had 10 warm-up calls followed by 100 timed calls per run, with tracing disabled. The table combines 200 measurements per row. The p95 is the 190th fastest call. Times include the Python binding and native SDK. Python overhead is significant for CPU similarity.

The full sequence was timed directly. It detected the face, reused its landmarks for extraction and analysis, and compared the template with a saved reference from the same photo. The measurements exclude image decoding, license activation, initialization and first-use capture. They describe steady-state performance on this machine.

To check **mean** per-face latency locally, set `QSV_LICENSE_FILE` and run the following command from the distribution folder. The demo excludes detection and does not report percentiles or full-sequence timing.

```powershell
.\bin\qsv_demo.exe "C:\photos\face.jpg" --iterations 30
```

## Troubleshooting

| Problem | What to check |
|---|---|
| SDK initialization fails | Read the error message. Check the GPU driver, CUDA libraries, package contents and model folder. |
| Python reports a missing module | Use the intended virtual environment and install `demo/python/requirements.txt` in it. |
| The Python wrapper rejects the library version | Use the library and wrapper from the same SDK release. |
| No face is selected (`QSV_NO_FACE`) | Use an image with a visible face. Detection requires a box at least 48 pixels wide and 64 pixels high. It excludes boxes with more than 20% of their width or height outside the image. |
| Several faces are selected (`QSV_MULTIPLE_FACES`) | Detect faces first and pass the rectangle of the person you want to process. |
| A demo port is already in use | Stop the earlier demo, or choose a different port. |

Recognition, quality and liveness scores describe SDK outputs, not guaranteed probabilities. Validate matching and acceptance thresholds with data from your application. The SDK does not impose a liveness or deepfake decision threshold. Both browser demo sliders start at 0.50 with decisions disabled.
