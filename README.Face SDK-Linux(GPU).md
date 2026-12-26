# Face SDK-Linux(GPU)

Face SDK provides face detection, recognition feature extraction, similarity comparison, liveness and deepfake scoring, age and gender estimation, appearance attributes, and face quality assessment.

Applications can call the C API from C/C++, use the Python wrapper, or send images to the supplied Flask HTTP service. The C# desktop demo calls the native library directly. Browser demos are available in Python and C++.

Use the header, library, Python wrapper and eight model packages from the same SDK release. GPU recognition templates contain 512 floats. CPU and GPU templates require separate enrollment.

Each detected face includes a rectangle and five landmarks. Pass the complete result to template extraction, age and gender to reuse those points. When all five points are zero, extraction, age and gender repeat face detection. Exactly one detected box must have intersection over union (IoU) of at least 0.5 with the supplied rectangle. No match returns QSV_NO_FACE. Multiple matches return QSV_MULTIPLE_FACES. For liveness, quality, attributes and deepfake checks, pass the original detection result without adjusting the rectangle.

## Start a demo

Run a launcher from the package root, or double-click it and choose **Run in Terminal** if your file manager offers that option.

| Launcher | Opens |
|---|---|
| `./Start_CPP_Demo.sh` | C++ browser demo with multi-face comparison and 1:N search on port 8765 |
| `./Start_CSharp_Demo.sh` | C# desktop demo with the same analysis, comparison and search tools |
| `./Start_Python_Demo.sh` | Python browser demo on port 8767 using the same interface as C++ |
| `./Start_Web_API.sh` | Web API and request examples on port 8766 |

An NVIDIA GPU and compatible driver are required. Each launcher checks the GPU runtime. For a package without bundled runtime libraries, set `SDK_HOME` to the matching installation or accept the prompt to install under `~/.local/opt/qsv/facesdk-gpu`. The Python and Web API launchers look for the pinned packages in a local virtual environment, the per-user demo environment and the current Python environment. They ask before creating or updating a per-user environment. If Python includes `venv` without `ensurepip`, the launcher downloads a checksum-verified pip wheel into the demo environment. For manual setup, install `python3-venv`. Install `python3-tk` for the license dialog. If Tk is unavailable, Zenity provides a simpler file picker.

The four demos try `QSV_LICENSE_FILE` first and then the remembered path. If neither works, **Face SDK Activation** opens. Copy the machine ID if needed, browse for a license file and choose **Activate**. After successful activation, all four demos automatically share the selected file path. Only the path is saved. To forget it, delete `QazSmartVision/FaceSDK/LinuxGPU/license-path.txt` under `XDG_CONFIG_HOME` (default `~/.config`). Use `--activate` to select a different file. **Cancel** exits the demo.

Use `--check-only` to verify dependencies without installing packages, activating or starting the demo. Browser launchers accept `--port NUMBER` and `--no-browser`. The latter requires an existing license and skips interactive prompts. Stop a browser server with Ctrl+C in its terminal.

## Install the GPU runtime

Use Ubuntu 24.04 x86-64 with a compatible NVIDIA driver. Confirm that `nvidia-smi` lists the GPU. The first installation needs internet access. From the extracted package, run

```bash
bash install_runtime.sh
```

The default destination is `/opt/qsv/facesdk-gpu`. The installer downloads [Microsoft ONNX Runtime GPU 1.20.2](https://pypi.org/project/onnxruntime-gpu/1.20.2/) and [NVIDIA cuDNN 9.1.0.70](https://pypi.org/project/nvidia-cudnn-cu12/9.1.0.70/) from PyPI. It verifies both SHA-256 hashes and extracts the native libraries and notices without installing Python packages. The installed SDK uses `runtime/` for ONNX Runtime and `runtime/cudnn/` for all eight cuDNN libraries.

The installer uses APT for missing dependencies, including CUDA 12.9, OpenCV 4.6.0 and OpenSSL 3. It can add the NVIDIA CUDA repository using a checksum-verified keyring. These operations and writing to the default destination may require administrator approval. Install the NVIDIA driver separately.

For a writable installation where you can build examples and create a Python environment, use this alternative from the extracted package.

```bash
export SDK_HOME="$HOME/.local/opt/qsv/facesdk-gpu"
bash install_runtime.sh --prefix "$SDK_HOME"
```

To check the extracted files offline, run `bash install_runtime.sh --check-only` in the package folder. This verifies 13 entries without downloading files or requiring a GPU. The installed check verifies 26 entries, six local copies of system libraries, the driver and shared library dependencies. Rerun the installer from the original package after system library updates.

**Run the demos from the installed directory.** The native library looks for cuDNN alongside the installed SDK. For a default installation, set `SDK_HOME=/opt/qsv/facesdk-gpu` before running these commands.

```bash
cd "$SDK_HOME"
bash install_runtime.sh --check-only
```

## License activation

Each license is tied to one machine. Copy the Machine ID from the activation dialog to obtain your license.

### Get a license

On the machine that will run the SDK, launch `./Start_CPP_Demo.sh --activate` or use another [demo launcher](#start-a-demo). Click **Copy** next to **Machine ID**.

**Free 30-day trial (self-service)**

1. Visit [lic.qazsmartvision.com](https://lic.qazsmartvision.com/). Register with your company name and work email, then sign in with the code sent to your inbox.
2. Under **SDK**, select **Face SDK**.
3. Under **Operating system**, select **Linux**.
4. Paste the ID you copied from the activation dialog into **Machine ID**.
5. Click **Generate trial license** and download the `.txt` file. You can use it directly without renaming it.

**Perpetual license (paid).** For a longer term or a perpetual license, email [info@qazsmartvision.com](mailto:info@qazsmartvision.com). Include your company name, the Linux GPU edition, the Machine ID and the license term you need.

### Activate a demo

Save the downloaded file on this computer. In **Face SDK Activation**, click **Browse**, select the file and click **Activate**. All four Linux GPU demos share the path automatically. Keep the file in place. Use `./Start_Python_Demo.sh --activate` to change the file or copy the machine ID again.

### Get the machine ID in a terminal

Run this command from the installed SDK directory before activation.

```bash
./bin/cpp/qsv_demo --machine-id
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

The command-line examples read the signed file from `QSV_LICENSE_FILE`.
The same setting supplies the license for the installed GPU self-test run by
`build_ubuntu.sh`.

```bash
export QSV_LICENSE_FILE=/absolute/path/to/customer.txt
./bin/cpp/qsv_demo --self-test
```

To call both functions directly in Python:

```python
from pathlib import Path
from qsv_facesdk import FaceSDK, qsv_activate_license, qsv_get_machine_id

print(qsv_get_machine_id())
qsv_activate_license(Path("/absolute/path/to/customer.txt").read_text(encoding="utf-8"))
with FaceSDK() as sdk:
    # Use sdk to process images.
    pass
```

## System requirements

- Linux x86-64 with a supported NVIDIA GPU and driver. `nvidia-smi` must work.
- CUDA 12 runtime libraries compatible with this package. The standard package uses CUDA 12.9 runtime libraries.
- Native OpenCV 4.6.0 and OpenSSL runtime libraries compatible with the supplied SDK binaries.
- For Python: Python 3.10 or newer and the packages in `demo/python/requirements.txt`.
- To build the C++ examples: a C++17 compiler, CMake 3.20 or newer, and native OpenCV 4.6.0 development files.
- For the graphical demos: a desktop session and a browser.

Use the Linux release and system library versions for which the SDK package was built. GPU execution is required; this package does not switch to CPU inference if GPU initialization fails.

Keep the installed runtime directory beside `lib/` and `models/`. The extracted customer package contains no runtime libraries.

## Package contents

```text
FaceSDK-Linux-GPU/
  Start_*.sh               Launch the four demos
  demo/web_api/            HTTP server and request examples
  demo/launchers/          Runtime checks and shared activation
  install_runtime.sh         Download and verify the GPU runtime
  runtime.sha256             SHA-256 checksums for binaries and models
  README.md
  THIRD_PARTY_NOTICES.md
  include/qsv_facesdk.h       Public C/C++ API
  lib/                       Shared SDK library
  models/                    SDK model files (.qsv)
  bin/cpp/                   Compiled C++ demos
  bin/csharp/                C# desktop demo when prebuilt
  demo/csharp/               C# project, interface assets and build script
  demo/cpp/                  C++ example source and CMake project
  demo/python/               Python wrapper, examples and web demo
  demo/web/                  Shared interface for C++ and C#
  docs/index.html            Offline documentation entry page
```

Copy the complete package to your computer. Do not rename model files or combine files from different releases. Leave the model path unset for normal use: the SDK finds the models in the package automatically.

Run the following commands from the writable installed SDK directory. Before running a command-line example, set `QSV_LICENSE_FILE` to your signed license file as shown in [License activation](#license-activation).

## Run the C# desktop demo

Use a Linux x86-64 desktop with GTK 3, WebKitGTK 4.1 (2.40 or later) and the .NET 8 runtime. Building from source requires the .NET 8 SDK, which includes the runtime. On distributions with these APT packages, install them with `sudo apt install dotnet-sdk-8.0 libwebkit2gtk-4.1-0`. The desktop demo uses the system Python 3 and Tk for interactive activation. A valid `QSV_LICENSE_FILE` lets it start without Python.

Run from the extracted package directory after installing the SDK runtime. Set `SDK_HOME` to the installation directory. Skip the build command if the executable is already present.

```bash
export QSV_LICENSE_FILE=/absolute/path/to/customer.txt
bash demo/csharp/build.sh
./bin/csharp/qsv_demo_csharp --sdk "$SDK_HOME"
```

If the prebuilt demo was installed with the runtime, run `"$SDK_HOME/bin/csharp/qsv_demo_csharp"` directly. Without `--sdk`, the demo finds the library and models relative to its executable.

## Use the C++, C# and Python demos

Select **API Documentation ↗** to open the offline guide without clearing the gallery. Choose a sample or upload a JPG, PNG, BMP or WebP file up to 10 MB. All three demos use the photos in `demo/web_api/samples` and process them locally. Keep this folder with the demo. Only faces at least 100 pixels wide and 100 pixels high are included.

- **Analyze Image** runs automatically. Attributes, liveness, deepfake and quality start enabled. Change the checkboxes to rerun the selected checks. Expand each face for details and landmarks.
- **Compare Images** compares every face in the reference photo with every face in the second photo. The initial pair runs immediately. After you change either image, the demo waits three seconds for further changes. This tab runs matching only.
- **1:N Search** opens with a group photo. Choose **Enroll** for an individual face or **Enroll all** for the whole group. Each entry gets a thumbnail and an automatic ID such as `Person 001`. **Rename** adds an optional display name. Choose another image and select **Search** beside any face or **Search all** to see each face’s closest candidate, similarity and match decision. Expand **Other candidates** to see up to ten results in total per face.

**Enroll** and **Enroll all** skip a face if its similarity to an enrolled face is at least 70%. The demo shows the existing thumbnail, ID and similarity. Group enrollment also checks against faces already accepted from that photo. Skipped faces do not consume IDs. **Clear all** restarts numbering at `Person 001`.

The match threshold is 0.70. A closest candidate below that threshold is labeled **No Match**. Validate thresholds for your application. Use **Remove** to delete one entry or **Clear all** to empty the gallery. Enrollment stays in memory for the current tab or window only. Resetting, refreshing or closing it clears the gallery. Use photos you have permission to process.

## Run the Python example

Create a Python environment and install the demo packages once:

```bash
sudo apt install python3-venv python3-pip python3-tk
python3 -m venv .venv
.venv/bin/python -m pip install -r demo/python/requirements.txt
```

Analyze one photo:

```bash
.venv/bin/python demo/python/integration.py /absolute/path/to/face.jpg
```

Compare two photos:

```bash
.venv/bin/python demo/python/integration.py /absolute/path/to/first.jpg /absolute/path/to/second.jpg
```

Each photo must contain exactly one face returned by detection. The example prints the feature length and analysis results; with a second photo it also prints similarity and the match decision. Similarity ranges from 0 to 1, and the default match threshold is 0.7.

The [Python example](docs/examples.html#python-example) shows every step, including error handling and automatic release of SDK resources. Python calls the native SDK for inference; it does not require a Python ONNX Runtime package.

## Run the browser demo

The Python and C++ browser demos share the C# interface for analysis, comparison and gallery search. The separate [Web API](docs/web-api.html) accepts JSON with Base64 images or multipart file uploads. Each server listens on loopback and processes images in memory.

```bash
./Start_Web_API.sh --no-browser
```

In a second terminal, try one or both requests.

```bash
base=http://127.0.0.1:8766
curl -sS "$base/analyze_image" -F image=@first.jpg -F quality=true
curl -sS "$base/compare_2_image" -F image1=@first.jpg -F image2=@second.jpg
```

Both endpoints exclude faces below 100 pixels in width or height. The comparison endpoint returns every remaining cross-image face pair.

## Build the C++ example

The native SDK and C++ examples require **OpenCV 4.6.0**. The Python wheel in the supplied requirements has its own version. On Linux systems where APT supplies OpenCV 4.6.0, install the native development package with this command.

```bash
sudo apt install build-essential cmake libopencv-dev pkg-config
```

CMake checks for the exact native version. If an existing build directory points to a different version, use a fresh directory or add `-DOpenCV_DIR=/usr/lib/x86_64-linux-gnu/cmake/opencv4` to the configure command on Linux x86-64. For a custom installation, use the directory containing the 4.6.0 `OpenCVConfig.cmake` file.

Build and run the minimal integration program:

```bash
cmake -S demo/cpp -B demo/cpp/build -DCMAKE_BUILD_TYPE=Release
cmake --build demo/cpp/build --target qsv_integration --parallel 2
./demo/cpp/build/qsv_integration /absolute/path/to/face.jpg
./demo/cpp/build/qsv_integration /absolute/path/to/first.jpg /absolute/path/to/second.jpg
```

The executable is created in `demo/cpp/build`. This builds the example against the supplied SDK library; it does not rebuild the SDK implementation. See the [complete C++ example](docs/examples.html#c-example) for source code and error handling.

The existing command-line demos remain available:

```bash
./bin/cpp/qsv_demo /absolute/path/to/face.jpg
.venv/bin/python demo/python/demo.py /absolute/path/to/face.jpg
```

## Integrate the API

Start one SDK instance, process the images needed by your application, then release it. You do not need to initialize again for every image.

In C/C++, include `qsv_facesdk.h` and link the supplied SDK library. Check each returned `qsv_status` before using an output: `QSV_OK` (0) means the call succeeded. Read `qsv_get_last_error()` immediately after a failed call for details.

In Python, import `FaceSDK` from `demo/python/qsv_facesdk.py`. The constructor starts the SDK; use `with FaceSDK() as sdk:` for automatic cleanup. Failed native calls raise `SDKError` with the status code and error message.

- `qsv_extract_template` returns a 512-number feature used for recognition.
- `qsv_get_attribute` returns face attributes.
- `qsv_check_quality` separately returns quality results when requested.
- Age, gender, liveness and deepfake each have a separate function.

The documentation explains the image format, each parameter, and each result field. Keep feature data from compatible SDK/model releases when comparing faces.

## Parallel inference on Linux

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

| Operation | API call | Maximum additional worker threads |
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
    if (argc != 3) throw std::runtime_error("Usage: ./parallel PROBE.jpg REFERENCE.jpg");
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

Run these commands from the installed package directory with `QSV_LICENSE_FILE` set. Use native OpenCV 4.6.0. The commands below require `g++`, `pkg-config` and `libopencv-dev`.

```bash
pkg-config --exact-version=4.6.0 opencv4 && \
g++ -std=c++17 -O2 -pthread -Iinclude -Idemo/cpp $(pkg-config --cflags opencv4) \
    parallel.cpp -Llib -lqsv_facesdk $(pkg-config --libs opencv4) \
    -Wl,-rpath,'$ORIGIN/lib:$ORIGIN/runtime' -Wl,-rpath-link,"$PWD/runtime" -o parallel
./parallel /path/to/probe.jpg /path/to/reference.jpg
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

```bash
PYTHONPATH=demo/python python3 parallel.py /path/to/probe.jpg /path/to/reference.jpg
```

The [GPU benchmark](#gpu-benchmark-results) starts with a decoded probe image and a reference template in memory. Running either example also includes startup, license activation, image decoding and reference extraction.

## API compatibility

This release uses The SDK API. All C functions and Python SDK operations use the `qsv_` prefix. The Python class is still named `FaceSDK`.



<a id="measured-latency-on-nvidia-rtx-3070"></a>

## GPU benchmark results

Measured on December 26, 2026 using the Linux GPU product library on an NVIDIA GeForce RTX 3070 (8 GiB), driver 595.112.07. The benchmark used the bundled `demo/web_api/samples/portrait/8.jpg` image at 1024 × 1024 pixels with one detected face, one SDK handle, four SDK threads and CUDA Graphs enabled. Each operation received 10 warm-up calls followed by 100 timed calls. These results include d_v1000 template extraction, Perseus liveness and RAIW deepfake processing with optimized CPU feature extraction.

Times are native C API wall-clock latency. Image decoding, license activation and initialization are excluded. Detailed tracing was disabled. The p95 is the time that 95% of measured calls completed within.

| Operation | Median (ms) | p95 (ms) |
|---|---:|---:|
| Face detection with five landmarks | 4.03 | 4.11 |
| Template extraction using the detected face | 12.06 | 13.09 |
| Liveness detection | 25.78 | 28.41 |
| Deepfake detection | 125.71 | 128.38 |
| Appearance attributes | 3.88 | 4.08 |
| Face quality | 1.89 | 2.06 |
| Age estimation | 6.65 | 6.72 |
| Gender estimation | 3.73 | 3.80 |
| Similarity between two saved templates (CPU) | 0.000671 | 0.000672 |

The benchmark reused the detected face for extraction and analysis. Similarity compared the resulting template with itself in memory. SDK initialization took **3.72 seconds**. These measurements describe execution on one image and do not establish recognition, liveness or deepfake accuracy. Remeasure with representative images on the deployment hardware.

## Troubleshooting

| Problem | What to check |
|---|---|
| SDK initialization fails | Read the error message. Check the GPU driver, CUDA libraries, package contents and model folder. |
| Python reports a missing module | Use the intended virtual environment and install `demo/python/requirements.txt` in it. |
| The Python wrapper rejects the library version | Use the library and wrapper from the same SDK release. |
| No face is selected (`QSV_NO_FACE`) | Use an image with a visible face. Detection requires a box at least 48 pixels wide and 64 pixels high. It excludes boxes with more than 20% of their width or height outside the image. |
| Several faces are selected (`QSV_MULTIPLE_FACES`) | Detect faces first and pass the rectangle of the person you want to process. |
| A demo port is already in use | Stop the earlier demo, or choose a different port. |

Deepfake detection combines a face score and a full-image score, returning the lower of the two. If either image dimension is below 256 pixels, only the face score is used.

Recognition, quality and liveness scores describe SDK outputs, not guaranteed probabilities. Validate matching and acceptance thresholds with data from your application. The SDK does not impose a liveness or deepfake decision threshold. The demos show **Live** for a liveness score of at least 50% and **Spoof** below it. They show **Real** for a real-face score of at least 50% and **Deepfake** below it. The percentages always show the live and real-face scores.

## CUDA Graphs

CUDA Graphs are enabled by default. The first inference captures each model using fixed device buffers. Reuse the SDK handle to benefit from replay. Set `QSV_CUDA_GRAPHS=0` before creating a handle to use regular CUDA execution. Each model submits graph operations on its own worker thread. Recapture requires a new SDK handle.

## Recognition model upgrade

Template extraction uses d_v1000 with a 112 × 112 aligned RGB input, a 512 × 7 × 7 backbone output and a normalized 512-float primary embedding. Only the backbone and primary head are packaged. The separate 64-float head and packed INT4 templates are outside the public float-template API. Regenerate enrolled templates after this upgrade and revalidate matching thresholds. The template length is unchanged, but embeddings from the previous model are incompatible. Deploy the rebuilt library and matching feature.qsv together. The benchmark above includes this extractor. Remeasure latency on the deployment hardware.

## Updated demo interface

The C++, Python and C# desktop demos share a workspace with a results sidebar, light and dark themes, Settings and Code drawers, and JSON, CSV and annotated image exports. Analyze Image, Compare Images and 1:N Search use the same screen. The Web API demo uses this screen for Analyze Image and Compare Images, with each tab's endpoint, request and response. The Request tester link opens /reference. 1:N Search is available in the desktop demos.

The runtime installer recognizes earlier SDK-managed installation directories when upgrading to the current default location. Previous installations in subdirectories are preserved. An unrelated nonempty directory is still rejected.
