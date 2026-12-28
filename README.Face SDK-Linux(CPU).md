# Face SDK-Linux(CPU)

Face SDK provides face detection, recognition feature extraction, similarity comparison, liveness and deepfake scoring, age and gender estimation, appearance attributes, and face quality assessment.

Applications can call the C API from C/C++, use the Python wrapper, or send images to the supplied Flask HTTP service. The C# desktop demo calls the native library directly. Browser demos are available in Python and C++.

Detection returns a rectangle and five original-image landmark points for each face. Use the header, compiled library and Python wrapper from the same SDK package. CPU and GPU recognition features are different and require separate enrollment.

Detect once and pass the complete returned face result to extraction, age and gender. The CPU SDK uses the face rectangle and computes alignment internally. Rectangle-only inputs remain supported. Quality and attributes retain their own processing. Request quality separately.

Link native applications against `libqsv_facesdk.so`. Relink applications built against an earlier versioned library filename before upgrading.

## Start a demo

Run a launcher from the package root, or double-click it and choose **Run in Terminal** if your file manager offers that option.

| Launcher | Opens |
|---|---|
| `./Start_CPP_Demo.sh` | C++ browser demo with multi-face comparison and 1:N search on port 8765 |
| `./Start_CSharp_Demo.sh` | C# desktop demo with the same analysis, comparison and search tools |
| `./Start_Python_Demo.sh` | Python browser demo on port 8767 using the same interface as C++ |
| `./Start_Web_API.sh` | Web API and request examples on port 8766 |

Each launcher checks the CPU runtime. For a package without bundled runtime libraries, set `SDK_HOME` to the matching installation or accept the prompt to install under `~/.local/opt/qsv/facesdk-cpu`. The Python and Web API launchers look for the pinned packages in a local virtual environment, the per-user demo environment and the current Python environment. They ask before creating or updating a per-user environment. If Python includes `venv` without `ensurepip`, the launcher downloads a checksum-verified pip wheel into the demo environment. For manual setup, install `python3-venv`. Install `python3-tk` for the license dialog. If Tk is unavailable, Zenity provides a simpler file picker.

The four demos try `QSV_LICENSE_FILE` first and then the remembered path. If neither works, **Face SDK Activation** opens. Copy the machine ID if needed, browse for a license file and choose **Activate**. After successful activation, all four demos automatically share the selected file path. Only the path is saved. To forget it, delete `QazSmartVision/FaceSDK/LinuxCPU/license-path.txt` under `XDG_CONFIG_HOME` (default `~/.config`). Use `--activate` to select a different file. **Cancel** exits the demo.

Use `--check-only` to verify dependencies without installing packages, activating or starting the demo. Browser launchers accept `--port NUMBER` and `--no-browser`. The latter requires an existing license and skips interactive prompts. Stop a browser server with Ctrl+C in its terminal.

## Documentation

Open **[docs/index.html](docs/index.html)** in a browser. The guide works offline and includes search, examples, and separate pages for each task.

| Start here | What you will learn |
|---|---|
| [C# desktop demo](#run-the-c-desktop-demo) | Verify two photos or search a temporary face gallery. |
| [Getting started](docs/index.html) | Requirements and the first steps to use the SDK. |
| [Initialization and release](docs/lifecycle.html) | Start the SDK, reuse it across images, and release it safely. |
| [Images and configuration](docs/images.html) | Load an image and choose the startup settings. |
| [Face detection](docs/detection.html) | Find faces and understand the returned rectangle coordinates. |
| [Recognition](docs/recognition.html) | Extract features and compare two faces. |
| [Face analysis](docs/attributes.html) | Read attributes, age and gender estimates. |
| [Quality](docs/quality.html) | Request and interpret quality scores. |
| [Liveness and deepfake](docs/liveness.html) | Obtain the two scores and understand their direction. |
| [Errors](docs/errors.html) | Check status codes and read error messages. |
| [Parallel inference on Linux](#parallel-inference-on-linux) | Run independent calls on one handle in C++ or Python. |
| [CPU benchmark results](#cpu-benchmark-results) | See single-face latency and two-face deepfake batching results. |
| [Complete examples](docs/examples.html) | Copy and run C++ or Python integration programs. |
| [Web API](docs/web-api.html) | Start the HTTP service or browser demo. |

The [complete Markdown API reference](docs/API_REFERENCE.md) is also included. Editable Markdown sources are provided beside each HTML topic page.

## Install the CPU runtime

Use Ubuntu 24.04 x86-64 for this build. The first installation needs internet access. The package contains the SDK, demos and encrypted models. The installer downloads [OpenVINO 2025.2.0](https://storage.openvinotoolkit.org/repositories/openvino/packages/2025.2/linux/) from Intel, including TBB and hwloc. It checks the archive against a pinned SHA-256 hash before extraction and removes the temporary downloads on exit.

From the extracted package directory, run

```bash
bash install_runtime.sh
```

The default destination is `/opt/qsv/facesdk-cpu`. Writing there normally requires administrator approval. APT installs missing system dependencies, including OpenCV 4.6.0 and OpenSSL 3. The installer copies the native SDK, demos, web interface and models into the destination. It creates `runtime/` there with the downloaded libraries, notices and local copies of OpenCV core, image processing and image codecs, OpenSSL Crypto, libstdc++ and libgcc. Ubuntu manages the loader, glibc and indirect dependencies.

To use a directory under your own account, run this instead. APT may still require administrator approval.

```bash
bash install_runtime.sh --prefix "$HOME/.local/opt/qsv/facesdk-cpu"
```

You can check the package and installation offline. The first command verifies the 11 shipped binary and model entries. The second verifies all 19 installed entries, the six local libraries in `system.sha256` and their dependencies. Neither check needs a license.

```bash
bash install_runtime.sh --check-only
export SDK_HOME=/opt/qsv/facesdk-cpu
bash "$SDK_HOME/install_runtime.sh" --check-only
```

Set `SDK_HOME` to your chosen prefix if you used a custom destination. Run the installed CLI as `"$SDK_HOME/bin/cpp/qsv_demo"`. After system library updates, rerun the original installer to refresh the local copies.

The examples below use the extracted package, which contains the headers, sample source and Python wrapper. To run them, point the current shell at the installed runtime first.

```bash
export LD_LIBRARY_PATH="$SDK_HOME/runtime${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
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

**Perpetual license (paid).** For a longer term or a perpetual license, email [info@qazsmartvision.com](mailto:info@qazsmartvision.com). Include your company name, the Linux CPU edition, the Machine ID and the license term you need.

### Activate a demo

Save the downloaded file on this computer. In **Face SDK Activation**, click **Browse**, select the file and click **Activate**. All four Linux CPU demos share the path automatically. Keep the file in place. Use `./Start_Python_Demo.sh --activate` to change the file or copy the machine ID again.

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
The same setting supplies the license for the installed CPU self-test run by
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

The C++ examples and native library must use OpenCV 4.6.0. If your system provides a different version, install 4.6.0 separately and pass `-DOpenCV_DIR=/path/to/opencv4` to CMake, using the folder containing `OpenCVConfig.cmake`. The Python wheel supplies its own OpenCV version.

- Linux x86-64 with an SSE4.2-capable CPU.
- Native OpenCV 4.6.0 and OpenSSL runtime libraries compatible with the supplied SDK binaries.
- For Python: Python 3.10 or newer and the packages in `demo/python/requirements.txt`.
- To build the C++ examples: a C++17 compiler, CMake 3.20 or newer, and OpenCV 4.6.0 development files.
- For the graphical demos: a desktop session and a browser.

Use the Linux release and system library versions for which the SDK package was built. All inference runs on the CPU. No NVIDIA GPU, CUDA or cuDNN installation is required.

The installer creates the runtime directory at the installation destination. Keep it alongside the installed SDK library.

## Package contents

```text
FaceSDK-Linux-CPU/
  Start_*.sh                 Four demo launchers
  demo/launchers/            Shared startup checks
  demo/web_api/              Web API server and local interface
  install_runtime.sh         Verify files and download the CPU runtime
  runtime.sha256             SHA-256 checksums for binaries and models
  README.md
  THIRD_PARTY_NOTICES.md
  licenses/raiw/             Third-party license for synthetic image scoring
  include/qsv_facesdk.h       Public C/C++ API
  lib/                       Shared SDK library and versioned symlinks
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

Run the following commands from the package folder. Before running a command-line example, set `QSV_LICENSE_FILE` to your signed license file as shown in [License activation](#license-activation).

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

The [Python example](docs/examples.html#python-example) shows every step, including error handling and automatic release of SDK resources. Python calls the native SDK for inference; inference runs through the bundled OpenVINO CPU libraries.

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

Install example build dependencies if needed:

```bash
sudo apt install build-essential cmake libopencv-dev pkg-config
```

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

- `qsv_extract_template` returns a 384-number feature used for recognition.
- `qsv_get_attribute` returns face attributes.
- `qsv_check_quality` separately returns quality results when requested.
- Age, gender, liveness and deepfake each have a separate function.

The documentation explains the image format, each parameter, and each result field. Keep feature data from compatible SDK/model releases when comparing faces.

## Parallel inference on Linux

The [C++ example](demo/cpp/integration.cpp) and [Python example](demo/python/integration.py) use a single SDK handle. Set the thread limit when creating the handle, then launch independent calls together. Changing the thread limit alone leaves sequential application code sequential.

| Language | Handle configuration | How to run independent calls |
|---|---|---|
| C++ | `qsv_config config{sizeof(qsv_config), nullptr, 4};` | `std::async(std::launch::async, ...)` |
| Python | `with FaceSDK(threads=4) as sdk:` | `ThreadPoolExecutor(max_workers=3)` |

1. Detect faces once. Pass the selected face and the same image to each operation.
2. Start three tasks for template extraction, liveness and deepfake scoring. Compare the extracted template with a saved reference as soon as extraction finishes.
3. Run attributes, quality, age and gender in sequence on the calling thread. These operations share a landmark model.
4. Give each task separate output buffers. Keep the image and face unchanged until all tasks finish, then release the handle when you are done with it. In C and C++, read `qsv_get_last_error()` on the thread that received the error.

**Thread limits.** With `0` or `1` (the default), calls on one handle run one at a time. Higher values allow independent calls to overlap. On Linux, the limit applies separately to the detector, template extractor and each deepfake model. Other model sessions use one inference thread each.

Liveness, attributes and quality can each run up to four models concurrently, even at the default setting. Total CPU use can exceed the configured thread count. For a service, measure latency and throughput under the expected request load.

### C++17 example for one face

Save this program as `parallel.cpp` in the extracted package directory alongside `include/`, `lib/` and `demo/`. It reads the license through the supplied `demo/cpp/license_file.hpp` helper. Each photo must contain exactly one accepted face. For video, reuse the handle and reference template across frames.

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
    if (argc != 3) throw std::runtime_error("Usage: ./parallel PROBE.jpg REFERENCE.jpg");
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

Run these commands from the extracted package directory with `QSV_LICENSE_FILE` set. Use the OpenCV development package matching the SDK build. The commands below use OpenCV 4.6.0 and require `g++`, `pkg-config` and `libopencv-dev`.

```bash
pkg-config --exact-version=4.6.0 opencv4 && \
g++ -std=c++17 -O2 -pthread -Iinclude -Idemo/cpp $(pkg-config --cflags opencv4) \
    parallel.cpp -Llib -lqsv_facesdk $(pkg-config --libs opencv4) \
    -Wl,-rpath,'$ORIGIN/lib' -Wl,-rpath,"$SDK_HOME/runtime" -Wl,-rpath-link,"$SDK_HOME/runtime" -o parallel
./parallel /path/to/probe.jpg /path/to/reference.jpg
```

For multiple faces from one image, call `qsv_process_deepfake_batch` in C or `sdk.qsv_process_deepfake_batch(image, faces)` in Python. The batch returns scores in face order and evaluates the full image only once.

The [CPU benchmark](#cpu-benchmark-results) reports individual operation times using a decoded image and a reference template in memory. Running the program above also includes startup, license activation, image decoding and reference extraction.

## SDK compatibility

All C functions and Python SDK operations use the `qsv_` prefix. The Python class is still named `FaceSDK`.

Keep the header, library, Python wrapper and model folder from the same SDK package. Request quality separately through `qsv_check_quality`; feature extraction and attribute estimation return their own result data. The Python wrapper checks `qsv_get_api_version()` before making SDK calls.

## CPU benchmark results

Measured with the shipped Face SDK Linux CPU library and the locally installed OpenVINO 2025.2.0 runtime. The test machine used an AMD Ryzen 7 5800X, Ubuntu 24.04.2 LTS and OpenCV 4.6. The benchmark used one SDK handle with `inference_threads = 4`. SDK initialization took **5.65 s** in this run.

**Single-face inference.** The input was the bundled `portrait/2.jpg` (1040 × 1366). The table reports native C API wall-clock time for 100 calls per operation after 10 warm-up calls. Template similarity used 10,000 timed calls after 100 warm-up calls. Inference timings exclude image decoding, license activation and SDK initialization.

| Operation | Median (ms) | p95 (ms) |
|---|---:|---:|
| Face detection with five landmarks | 8.38 | 9.72 |
| Template extraction using the detected face | 29.37 | 34.10 |
| Liveness detection | 418.35 | 425.09 |
| Deepfake detection | 490.42 | 501.95 |
| Appearance attributes | 42.62 | 42.84 |
| Face quality | 10.64 | 11.12 |
| Age estimation | 12.86 | 13.08 |
| Gender estimation | 9.32 | 9.43 |
| Template similarity (10,000 calls) | 0.00043 | 0.00043 |

**Two-face deepfake.** The input was the bundled `groupA/3.jpg` (1536 × 1024). Each method ran 20 times after five warm-up runs, with the order alternating between trials. Timings are per image.

| Method | Median (ms) | p95 (ms) |
|---|---:|---:|
| Two separate deepfake calls | 957.68 | 964.74 |
| One deepfake batch | 504.81 | 522.65 |

The batch reduced median latency by **47%** on this image. Both methods returned identical scores for each face.

## Troubleshooting

| Problem | What to check |
|---|---|
| SDK initialization fails | Read the error message. Check the CPU runtime libraries, package contents and model folder. |
| Python reports a missing module | Use the intended virtual environment and install `demo/python/requirements.txt` in it. |
| The Python wrapper rejects the library version | Use the library and wrapper from the same SDK release. |
| No face is selected (`QSV_NO_FACE`) | Use an image with a visible face. Detection excludes boxes with more than 20% of their width or height outside the image. After clipping and overlap suppression, a box must be at least 48 pixels wide and 64 pixels high. |
| Several faces are selected (`QSV_MULTIPLE_FACES`) | Detect faces first and pass the rectangle of the person you want to process. |
| A demo port is already in use | Stop the earlier demo, or choose a different port. |

Deepfake analysis combines the original face score with a second score for the full image. If either image dimension is below 256 pixels, the SDK returns the original score. Otherwise it returns the lower of the two real-face scores.

Recognition, quality and liveness scores describe SDK outputs, not guaranteed probabilities. Validate matching and acceptance thresholds with data from your application. The SDK does not impose a liveness or deepfake decision threshold. The demos show **Live** for a liveness score of at least 50% and **Spoof** below it. They show **Real** for a real-face score of at least 50% and **Deepfake** below it. The percentages always show the live and real-face scores.
