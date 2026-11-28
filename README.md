<img src="assets/ballast-logo.svg" alt="Ballast for Arm64" style="width: 600px;" />

**Ballast** is a performance benchmarking pipeline for LLM inference on Arm64 CPUs. It automates the setup and installation of **`llama.cpp`** and benchmarks any LLM model (GGUF format) against user-configured parameters, producing datasets which capture performance metrics like prefill speed, decode rate, time-to-first-token (TTFT), time-per-output-token (TPOT), perplexity, KV-cache behaviour, and thread scaling, as well as system resource consumption like RAM utilisation, CPU utilisation, CPU temperatures, host hardware architecture, and more.

The pipeline is configured using a single YAML file that users can edit to define which engine builds, models, corpora, runtime parameters, and data sampling methodology to use (more details on the features and settings below). Each run is tagged with a unique identifier so that outputs can be cross-referenced and compared.

> This project is intended for engineers, researchers, and users using llama.cpp on Arm-based systems (Apple Silicon, Raspberry-Pi embedded devices, cloud instances, etc.) for LLM inference. This project falls under the MIT license; please feel free to tweak, change, or configure **Ballast** to suit your needs. If you experience any bugs or want to suggest a feature, please contact saif.alhmoud.dev@gmail.com

## Setup Procedure

Note: **Ballast** currently only supports Linux and macOS.

**1. Clone the repository**: 
~~~
git clone https://github.com/SaifRJ/ballast-arm64.git
~~~


**2. Navigate into the cloned directory**:
~~~
cd ballast-arm64
~~~


**3. Run the `bootstrap.sh` script to install system dependencies and create the environment**:
~~~
./bootstrap.sh
~~~


**4. Activate the environment**:
~~~
source .venv/bin/activate
~~~

**5. Edit `ballast.yaml` to specify what to benchmark, including the engines, models, and measurement parameters. A working default configuration is included. More details on how to configure the pipeline can be found in the [Pipeline Configuration](#pipeline-configuration) section below.**
~~~
# What engine(s) do you want to use?
engines:
  - name: my_engine_build
    source: https://github.com/ggml-org/llama.cpp
    tag: b10327
    cmake_flags: { GGML_NATIVE: ON, GGML_CPU_KLEIDIAI: OFF, ... }

# What models do you want to benchmark?
models:
  - name: Gemma-3
    source: https://huggingface.co/ggml-org/gemma-3-4b-it-GGUF/resolve/main/gemma-3-4b-it-Q4_K_M.gguf
    context_size: 8192
    cache_type_k: q8_0
    cache_type_v: q8_0
...
~~~


**6. Run the pipeline:**
~~~
python3 -m ballast
~~~

> **Ballast** installs and builds the **`llama.cpp`** configuration(s), the LLM model(s) specified, and fetches any evaluation content needed (e.g. an online corpus text to measure perplexity if a URL is provided) before the benchmarking process can begin. The installation process may take some time. Any subsequent runs on **the same configuration** will skip straight to benchmarking. The pipeline will not re-build or re-install any engines, models, or contents unless they're missing, or unless changes in configuration are detected.

All results and outputs are saved to **`results/Benchmark_<run_timestamp>/`** by default. One folder is generated per run of the pipeline. You can change where the pipeline outputs datasets by specifying a file path for **`output_dir`** under the **`pipeline`** field in the **`ballast.yaml`** file.

## Table of Contents

- [Setup Procedure](#setup-procedure)
- [Metric Definitions](#metric-definitions)
  - [System Resources](#system-resources)
  - [Inference Performance](#inference-performance)
  - [Run Context](#run-context)
- [Pipeline Configuration](#pipeline-configuration)
  - [How the Configuration Works](#how-the-configuration-works)
  - [Selecting Metrics](#selecting-metrics)
  - [Sampling Modes](#sampling-modes)
  - [Engines](#engines)
- [Results and Outputs](#results-and-outputs)
  - [Results Files](#results-files)
  - [Identifying Columns](#identifying-columns)
  - [Units](#units)
- [Known Limitations](#known-limitations)
- [License](#license)

## Metric Definitions

The following metrics are recorded per run (unless disabled by the user). Each metric is written to a CSV output in the run directory alongside the engine manifest, model metadata, and host environment details.

### System resources

| Metric | Unit | Description |
|---|---|---|
| **Peak RAM** | MB | Maximum memory usage (RSS) observed during the run |
| **Average RAM** | MB | The mean and median memory usage during inference, sampled at a user-configured interval (the default is 100 ms) |
| **Memory bandwidth utilisation** | % | Fraction of peak DRAM bandwidth consumed during inference; indicates whether decode performance is memory-bound |
| **CPU utilisation** | % | Mean CPU utilisation across all cores during inference |
| **CPU temperature** | °C | Core temperatures reported by system sensors; used to diagnose if thermal throttling may be affecting performance |
| **Average power draw** | Watts | Average system power consumed during inference, where supported by the host |

### Inference performance

| Metric | Unit | Description |
|---|---|---|
| **Prefill speed** | Tokens/sec | How quickly the model reads and processes the prompt before generating a response |
| **Decode speed** | Tokens/sec | The number of tokens the model generates per second |
| **Time-to-first-token (TTFT)** | ms | How long it takes for the model to output its first token after receiving the prompt |
| **Time per output token (TPOT)** | ms | The median time to generate each token after the first token |
| **Energy per token** | Joules | Total energy consumed divided by tokens generated; used to measure model energy efficiency |
| **Perplexity** | N/A | How well the model predicts tokens against a corpus of any domain (Biology, Mathematics, Literature, etc.); serves as an approximate signal of model output quality |
| **Model load time** | ms | Time from model file open to first-ready state |
| **Thread scaling** | Tokens/sec | Prefill and decode speeds measured across varying CPU thread counts |
| **KV-cache size** | MB | The amount of memory allocated for the KV-cache under the configured context length and cache quantisation |

### Run context

Each run additionally records the following for reproducibility:

- **Engine manifest**: Git SHA of **`llama.cpp`**, resolved CMake flags, compiler version, and build date
- **Model metadata**: Parameter count, layer count, KV-head configuration, quantisation type, and trained context length
- **Host fingerprint**: CPU model, microarchitecture, core count, cache sizes, total RAM, kernel version, and OS
- **Run identifier and timestamp**: Unique run ID and host system timestamp for cross-referencing
- **Prompt metadata**: Token counts of each prompt used in the run

> Note: metadata and manifests will always be recorded; this does not affect pipeline runtimes.

## Pipeline Configuration

Ballast is configured through the **`ballast.yaml`** file at the root of the repository. A working configuration is included which you can edit it to define your own benchmark.

### How the configuration works

The file is divided into six sections:

| Section | Description |
|---|---|
| **`engines`** | The `llama.cpp` builds to compile and benchmark: source, version and CMake flags |
| **`models`** | The GGUF models to benchmark, with their context size, batch size, KV-cache and generation settings |
| **`corpora`** | The text corpora used to measure perplexity |
| **`runtime`** | Thread counts used during inference |
| **`pipeline`** | The pipeline settings covering sampling mode, prompts, repeats, warmups, thread scaling and output location |
| **`metrics`** | Which measurements to collect |

**`engines`**, **`models`** and **`corpora`** are lists. Each entry is one engine build, model or corpus, identified by a unique `name`. The other three sections are single settings that apply to the whole run.

Ballast benchmarks every combination of the entries you define: each model runs on each engine, with every prompt, for the configured number of repeats. A run with two engines, two models, three prompts and three repeats produces 2 × 2 × 3 × 3 = 36 measurements. Each engine runs in its own process, so each build will never share libraries.

This is how comparisons are made. To measure the effect of a change (e.g. how an optimised kernel may affect the decode speed metric), define two entries that are identical except for that change, such as two engines that differ by a CMake flag, or two models that differ only in their KV-cache type. Every other setting is shared, so any difference in the results comes from that one change.

Entry names appear in every row of the output, so name entries after what distinguishes them (for example `kleidiai_on` and `kleidiai_off`).

### Selecting metrics

**`metrics`** defines the list of the measurements to collect. Use `all` to enable every metric, and prefix a metric with `-` to exclude a specific metric:

~~~yaml
# Example:
metrics: [all, -power_draw]
~~~

Model metadata, engine manifests, and hardware details are always recorded.

### Sampling modes

The **`mode`** setting under **`pipeline`** determines how the pipeline samples data. There are two data sampling modes which are **`sampled`** or **`snapshot`**.

- **`snapshot`** produces aggregated results. Each metric is summarised across repeats with its mean and standard deviation.
- **`sampled`** captures raw data, sampled at a user-configured interval (e.g. 100 milliseconds) for time-series datasets.

### Engines

A list of one or more **`llama.cpp`** builds to compile and benchmark. Each entry is built independently under **`engines/<name>/`**, with its own manifest recording the exact configuration used.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | string | Yes | - | Unique identifier for this build. Appears in output paths and every row of the results |
| `source` | string (URL or path) | Yes | - | Git URL of the `llama.cpp` repository or fork to build, or a path to a local checkout |
| `tag` | string | No | `master` | Git tag, branch or commit SHA to build. Pin a tag or SHA to specify a version |
| `cmake_flags` | mapping | No | `{}` | CMake flags passed to the build, as flag names and values (`"ON"`, `"OFF"` or a string) |

**Example:**

~~~yaml
engines:
  - name: repack
    source: https://github.com/ggml-org/llama.cpp
    tag: b10327
    cmake_flags: { GGML_NATIVE: "ON", GGML_CPU_REPACK: "ON", GGML_CPU_KLEIDIAI: "OFF" }

  - name: kleidiai
    source: https://github.com/ggml-org/llama.cpp
    tag: b10327
    cmake_flags: { GGML_NATIVE: "ON", GGML_CPU_REPACK: "OFF", GGML_CPU_KLEIDIAI: "ON" }
~~~

Quote `"ON"` and `"OFF"`. Unquoted, YAML reads them as booleans.

Any flag accepted by `llama.cpp`'s CMake configuration can be passed in `cmake_flags`. The full list of options and their defaults can be found in [`ggml/CMakeLists.txt`](https://github.com/ggml-org/llama.cpp/blob/master/ggml/CMakeLists.txt) and the [`llama.cpp` build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md).

> **Note:** Several optimisations are enabled by default. Setting a flag to `"OFF"` is the only way to exclude it from a build. For example, `GGML_CPU_REPACK` (Arm weight repacking) is on by default unless explicitly disabled, so a build with only `GGML_CPU_KLEIDIAI: "OFF"` is not an unoptimised baseline. On macOS, `GGML_METAL` is on by default and offloads computation to the GPU, completely disabling CPU inference.

## Results and Outputs

Each run writes its results to a new folder, **`results/Benchmark_<run_timestamp>/`**:

~~~
Benchmark_<run_timestamp>/
├── run_log.log           # terminal log of the run
├── perf_snapshot.csv     # aggregated performance (produced using snapshot mode)
├── perf_samples.csv      # raw time-series performance (produced using sampled mode)
├── perplexity.csv        # perplexity measured per corpus for each model
├── thread_scaling.csv    # the prefill/decode performance across CPU thread counts
└── manifests/
    ├── ballast.yaml      # a copy of the configuration that produced the run
    ├── hardware.json     # host hardware (and software)
    ├── engines.json      # llama.cpp builds
    └── models.json       # model details
~~~

### Results files

| Dataset | Output |
|---|---|
| `perf_snapshot.csv` | Engine, model and prompt. Each measurement is reported as its mean and standard deviation across repeats (e.g. `prefill_tps_mean`, `prefill_tps_std`). |
| `perf_samples.csv` | Reading, taken every `sample_interval_ms`, with no aggregation. |
| `perplexity.csv` | Engine, model and corpus. |
| `thread_scaling.csv` | Engine, model and thread count. |

A dataset is only created when it applies to the run (e.g. if snapshot mode is used, there will be no `perf_samples.csv` dataset). Values that were not measured, because a metric was disabled or the host does not support it, are written as `NA`.

### Identifying columns

Every results file begins with the same columns, so rows can be joined across files and matched to the manifests:

| Column | Description |
|---|---|
| `run_id` | Unique identifier for the run |
| `run_timestamp` | Run time start |
| `measurement_timestamp` | Time the row was recorded |
| `engine` | Engine name from `ballast.yaml` |
| `hardware_id` | Short hash identifying the host hardware |
| `cpu_model` | CPU name, e.g. `Neoverse V1` |
| `model` | Model name from `ballast.yaml` |

The remaining columns record the configuration that produced the row, followed by its measurements. Each measurement is described in [Metric Definitions](#metric-definitions).

### Units

Column names end in their unit:

| Suffix | Unit |
|---|---|
| `_ms`, `_ns` | Milliseconds, nanoseconds |
| `_tps` | Tokens per second |
| `_mb` | Megabytes |
| `_pct` | Percent. For CPU utilisation, 100% equals one fully used core |
| `_w` | Watts |
| `_c` | Degrees Celsius |
| `_j_per_token` | Joules per token |
## Known Limitations

- Ballast benchmarks `llama.cpp` only. Results describe `llama.cpp`'s kernels on a given CPU, not the CPU's performance in general.
- Prompts are tokenized with each model's own tokenizer, so the same prompt could produce different token counts depending on the model. Prefill, decode, time-to-first-token, and time-per-output-token figures are comparable between engines running the same model, but only approximately comparable between models.
- Power draw and CPU temperature depend on the sensors the host exposes. If running on a cloud instance these columns will be `NA` as they don't expose these metrics.
- No support for regression detection yet.

## License

Ballast is licensed under the MIT License. You are free to use, modify and distribute it. See [LICENSE](LICENSE) for details.