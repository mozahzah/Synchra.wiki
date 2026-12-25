<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/mozahzah/IEResources/raw/master/IE-Brand-Kit/IE-Logo-Alt-NoBg.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/mozahzah/IEResources/raw/master/IE-Brand-Kit/IE-Logo-NoBg.png">
  <img alt="IELogo" width="128">
  </picture>
</div>

# Benchmarking

<div align="center">
  <picture>
    <img src= "benchmark-demo.png">
  </picture>
</div>

### Getting Started

Benchmarking is performed using the `Google Microbenchmark` library against the `Boost` library. Any other third-party alternative implementations can be added via Git submodules into the `ThirdParty` directory.

```bat
git submodule add <optional-library-url> ThirdParty/<library>
```

To start benchmarking `Synchra`, ensure you switch to the `benchmark` branch:
```bat
git fetch
git switch benchmark
git pull
```

The `benchmark` branch depends on submodules, so make sure to run:
```bat
git submodule update --init --recursive
```

1. **Generate Build Files:**  
    ```bat
    cmake -S . -B ./build -DCMAKE_BUILD_TYPE=Release
    ```
    This command creates a `./build` directory where all the CMake-generated files will be placed.

2. **Build Benchmark executables:**  
    ```bat
    cmake --build ./build --config Release
    ```
    After building, you can find the library and other executable targets in the `./build/bin` directory.

3. **Run the Demo:**  
    Locate and double-click `SynchraDemo.exe` in the `./build/bin/` or `./build/bin/<config>` directory or run 
    ```bat
    ./build/bin/SynchraDemo.exe
    :: ./build/bin/Debug/SynchraDemo.exe
    :: ./build/bin/Release/SynchraDemo.exe
    ``` 

> [!IMPORTANT]
> Ensure that you build the `Release` configuration:
> ```bat
> cmake -S . -B ./build -DCMAKE_BUILD_TYPE=Release
> ```

After building the targets, you can run the the executables.
As an example `SPSCQueueBenchmark`:
```bat
./build/bin/SPSCQueueBenchmark[.exe]
:: ./build/bin/Debug/SPSCQueueBenchmark
:: ./build/bin/Release/SPSCQueueBenchmark
```

### Deep Dive

All benchmark-related files are located under the `BenchmarkTests` directory.

The main executable files are named `<ObjectName>Benchmark.cpp`.
For example, consider the `SPSCQueueBenchmark.cpp` file.

```cpp
#include "SynchraBenchmarkFunctions.h"

/* -------------------------- SPSCQueueBenchmark -------------------------- */

// Set the size of elements to be used in the benchmarks. 
static constexpr size_t ELEMENT_TEST_SIZE = 1 << 20;

// Set the following macros to 0/1 to enable/disable the corresponding benchmark tests:
// MEMORY_OPERATIONS_BENCHMARK: Measures memory allocation and deallocation performance.
// INTER_THREAD_LATENCY_BENCHMARK: Measures latency between producer and consumer threads.
#define MEMORY_OPERATIONS_BENCHMARK 0
#define INTER_THREAD_LATENCY_BENCHMARK 1

/*
    These benchmarks evaluate the performance of push and pop operations separately.
    Each iteration measures the time taken to either push or pop N elements, 
    where N is defined by the constant ELEMENT_TEST_SIZE.

    All benchmark functions are defined in the SynchraBenchmarkFunctions.h file.
*/
#if MEMORY_OPERATIONS_BENCHMARK
#define ARGS_B1 Arg(ELEMENT_TEST_SIZE)->Unit(benchmark::kMicrosecond)->UseManualTime()
BENCHMARK_TEMPLATE(BM_SynchraSPSCQueue_Push,     float)->ARGS_B1;
BENCHMARK_TEMPLATE(BM_BoostSPSCQueue_Push,  float)->ARGS_B1;
BENCHMARK_TEMPLATE(BM_SynchraSPSCQueue_Pop,      float)->ARGS_B1;
BENCHMARK_TEMPLATE(BM_BoostSPSCQueue_Pop,   float)->ARGS_B1;
#endif

/*
    These benchmarks measures sustained round-trip latency of the SPSC queue
    by performing multiple cycles of message passing.

    In each iteration, the queue processes N elements, where N is defined by the constant ELEMENT_TEST_SIZE.

    The test uses manual timing to precisely measure the duration of N complete cycles,
    excluding thread overhead.

    All benchmark functions are defined in the SynchraBenchmarkFunctions.h file.
*/
#if INTER_THREAD_LATENCY_BENCHMARK
#define ARGS_B2 Arg(ELEMENT_TEST_SIZE)->Unit(benchmark::kMicrosecond)->UseManualTime()
BENCHMARK_TEMPLATE(BM_SynchraSPSCQueue_Latency,      float)->ARGS_B2;
BENCHMARK_TEMPLATE(BM_BoostSPSCQueue_Latency,   float)->ARGS_B2;
#endif

BENCHMARK_MAIN();
```

You can customize the size of elements for the tests by modifying the `ELEMENT_TEST_SIZE` macro:
```cpp
static constexpr size_t ELEMENT_TEST_SIZE = 1 << 20;
```

You can select which benchmark to use by enabling or disabling the following macros:
```cpp
#define MEMORY_OPERATIONS_BENCHMARK 0
#define INTER_THREAD_LATENCY_BENCHMARK 1
```

In addition, `Synchra` uses templated benchmarks, and the element test type can be changed inside the `TEMPLATE_BENCHMARK` macro:
```cpp
BENCHMARK_TEMPLATE(BM_SynchraSPSCQueue_Push, <type>)->ARGS_B2;
```

Rebuild and run the benchmarks.

> [!NOTE]
> All benchmark functions are defined in SynchraBenchmarkFunctions.h

After running a benchmark executable you can expect something like this:

<div align="center">
  <picture>
    <img src= "benchmark-demo.png">
  </picture>
</div>

# Development

Developing `Synchra`, whether it's adding new containers, fixing issues, or implementing bug fixes and improvements, is primarily done within the `benchmark` branch. Once the changes have been properly tested and reviewed, they are eventually merged into the `master` branch.

We encourage contributions from the community! If you plan to submit a pull request, please ensure the following:

1. **Benchmark Function**: Each pull request **must** include a benchmark function, especially if it addresses a bug fix, performance improvement, or new feature. Benchmarking is crucial for verifying the impact of changes on performance and ensuring the stability of the codebase.

2. **Testing and Validation**: Make sure to thoroughly test your changes, ideally using the existing benchmarks or running `SynchraDemo` to verify that your changes don’t inadvertently break anything.

3. **Code Quality**: Follow the project’s coding style and document any relevant details about your changes. Clear comments and explanations will make it easier for other contributors and maintainers to understand your code.

Before submitting your pull request, please review and follow the [IE Development Guidelines](https://github.com/mozahzah/IE/wiki/IE's-Development-Guidelines). These guidelines ensure consistency and quality across contributions, helping the project maintain a high standard.

Feel free to open issues for discussion or clarification on any part of the development process. Your contributions are highly valued!