# Checking copy correctness before benchmarking

```mermaid
flowchart TD
  A["CLI options"] --> B["copy_file_dispatch"]
  B["copy_file_dispatch"] --> C["Selected transfer backend"]
```

[src/main.c](src/main.c) · [src/backends.c](src/backends.c) · [src/backend_pipeline.c](src/backend_pipeline.c) · [tests/test_suite.sh](tests/test_suite.sh)

The dispatcher can choose the naive path even when the pipeline was requested for files under 512 KiB with multiple jobs. Confirm the file size and backend for each run. The asynchronous path also depends on kernel support for io_uring.

## Reproduce the check

Run from the repository root after installing the project dependencies.

```sh
make test
# Optional timing runs after correctness checks
make bench
```

The Linux build needs liburing development headers. The shell suite passed 12 cases, including sparse files and resume recovery. It also passed with GCC address and undefined behavior instrumentation. The suite does not establish an io_uring speedup. Record filesystem, storage device, cache state, file sizes and repeated timings before comparing backends.
