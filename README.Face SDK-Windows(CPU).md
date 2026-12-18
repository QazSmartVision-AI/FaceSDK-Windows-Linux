# Face SDK-Windows(CPU)

Version **1.0.0** uses **API 1**, the first public interface. Face SDK provides face detection, recognition feature extraction, similarity comparison, liveness and deepfake scoring, age and gender estimation, appearance attributes, and face quality assessment.

Applications can call the C API from C/C++, use the Python wrapper, or send images to the supplied Flask HTTP service. A browser demo is available in Python and C++.

Detection returns a rectangle and five original-image landmark points for each face. Use the header, compiled library and Python wrapper from the same SDK package. CPU and GPU recognition features are different and require separate enrollment.

Detect once and pass the complete returned face result to extraction, age and gender. The CPU SDK uses the face rectangle and computes alignment internally. Rectangle-only inputs remain supported. Quality and attributes retain their own processing. Request quality separately.

Run the PowerShell commands in this guide from the `FaceSDK-Windows-CPU` folder containing `bin`, `models` and `runtime.sha256`.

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
| [CPU benchmark results](#cpu-benchmark-results) | Review per-operation timings, full-sequence latency and test conditions. |
| [Complete examples](docs/examples.html) | Copy and run C++ or Python integration programs. |
| [Flask API and Gradio](docs/web-api.html) | Start the HTTP service or browser demo. |

The [complete Markdown API reference](docs/API_REFERENCE.md) is also included. Editable Markdown sources are provided beside each HTML topic page.

## Install the CPU runtime

Extract the complete ZIP. Before requesting a machine ID or running a demo, open 64-bit PowerShell in the extracted SDK folder and run:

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
  THIRD_PARTY_NOTICES.md
  install_runtime.ps1        Verify files and install the Visual C++ runtime if needed
  runtime.sha256             SHA-256 checksums for binaries and models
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

The limit controls inference threads per detection and deepfake model. Other model sessions use one thread each. Liveness, attributes and quality can each run up to four independent models at once, even with the default setting. Total CPU use can therefore exceed four threads. For a service handling multiple requests, measure throughput and latency under your expected load before choosing the thread limit.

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

Face SDK 1.0.0 (API 1) ran on an Intel Core i9-12900 with Windows 11 Pro and the x64 Release DLL from the Windows CPU product package. The test used one decoded 1024 × 1024 photo with one detected face, one SDK handle and `inference_threads = 4`. Each operation and each full sequence ran 10 times to warm up, followed by 100 timed runs with tracing disabled. The median averages the two middle times. The p95 is the 95th value when the 100 times are sorted from fastest to slowest.

| Operation | Median (ms) | p95 (ms) |
|---|---:|---:|
| Face detection with five landmarks | 16.49 | 16.97 |
| Template extraction using the detected face | 44.56 | 45.73 |
| Liveness detection | 71.87 | 78.88 |
| Deepfake detection | 44.03 | 51.66 |
| Appearance attributes | 21.27 | 22.86 |
| Face quality | 18.17 | 20.81 |
| Age estimation | 25.82 | 26.71 |
| Gender estimation | 18.26 | 19.79 |
| Similarity between two saved templates (CPU) | 0.01420 | 0.01430 |
| **Full per-image sequence, parallel** | 141.95 | 174.60 |
| **Full per-image sequence, sequential** | 262.70 | 280.48 |

**SDK initialization took 3.055 seconds** in a single measurement of `qsv_initialize` after license activation. The per-image timings exclude initialization and image decoding.

Each full sequence was timed separately. It detects the face once, reuses that face for extraction and analysis, and compares the extracted template with a reference already in memory. The parallel sequence follows the [concurrent schedule](#parallel-inference-on-windows) and includes task scheduling and synchronization. The sequential test waits for each public API call to finish before starting the next. Both use the same internal model settings.

## Troubleshooting

| Problem | What to check |
|---|---|
| SDK initialization fails | Read the error message. Check the CPU runtime libraries, package contents and model folder. |
| Python reports a missing module | Use the intended virtual environment and install `demo/python/requirements.txt` in it. |
| The Python wrapper rejects the library version | Use the library and wrapper from the same SDK release. |
| No face is selected (`QSV_NO_FACE`) | Use an image with a visible face. Detection excludes boxes with more than 20% of their width or height outside the image. After clipping and overlap suppression, a box must be at least 48 pixels wide and 64 pixels high. |
| Several faces are selected (`QSV_MULTIPLE_FACES`) | Detect faces first and pass the rectangle of the person you want to process. |
| A demo port is already in use | Stop the earlier demo, or choose a different port. |

Recognition, quality and liveness scores describe SDK outputs, not guaranteed probabilities. Validate matching and acceptance thresholds with data from your application. The SDK does not impose a liveness or deepfake decision threshold. Both browser demo sliders start at 0.50 with decisions disabled.
