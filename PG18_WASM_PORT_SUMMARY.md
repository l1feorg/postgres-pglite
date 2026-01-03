# PostgreSQL 18 WASM Port for PGLite

## Overview

This branch (`REL_18_WASM-port`) contains a complete port of PostgreSQL 18 to the PGLite WASM framework. The port addresses the major architectural change in PG18: the new Asynchronous I/O (AIO) subsystem.

## Repository

- **Fork**: https://github.com/l1feorg/postgres-pglite
- **Branch**: `REL_18_WASM-port`
- **Base**: PostgreSQL 18 REL_18_STABLE

## Key Changes

### PostgreSQL 18 AIO Compatibility

PostgreSQL 18 introduces a new AIO subsystem with three I/O methods:
- `sync` - Synchronous I/O (traditional)
- `worker` - Background worker processes
- `io_uring` - Linux io_uring (kernel-level async)

WASM can only use `sync` mode because:
- No background process support (`fork()` unavailable)
- No io_uring syscalls (requires Linux kernel)
- Single-threaded execution model

**Solution implemented:**
```c
// src/include/storage/aio.h
#if defined(__EMSCRIPTEN__) || defined(__wasi__)
#define IOMETHOD_WASM_SYNC_ONLY
#endif

#ifdef IOMETHOD_WASM_SYNC_ONLY
#define DEFAULT_IO_METHOD IOMETHOD_SYNC
#endif
```

### Core Backend Patches

| File | Change | Purpose |
|------|--------|---------|
| `ipc.c` | Fake shutdown (code 66) | Session persistence without process exit |
| `postgres.c` | PGL_MAIN guards | Custom WASM entry point |
| `bootstrap.c` | Return type `int` | WASM execution model compatibility |
| `proc.c` | ERROR→WARNING | Allow session reinitiation |
| `fd.c` | fsync fallback | No sync_file_range in WASM |
| `procsignal.c` | Loop break | Single-threaded optimization |
| `sinvaladt.c` | Skip PID check | No true multi-process |

### Files Added (53 files, +6,806 lines)

```
pglite-wasm/           # WASM entry points and build scripts
  pg_main.c            # Main entry point
  pgl_mains.c          # Backend main loop
  pg_proto.c           # Wire protocol
  build.sh             # Build orchestration

wasm-build/            # Build system
  wasm-build.sh        # Master build script
  build-pgcore.sh      # PostgreSQL compilation
  build-ext.sh         # Extension compilation

src/include/port/      # Port headers
  emscripten.h
  wasi.h
  wasm_common.h

src/template/          # Configure templates
  emscripten
  wasi
```

## Build Instructions

### Prerequisites
- Emscripten SDK 3.1.74+
- Docker (for containerized build)

### Using Docker (Recommended)
```bash
cd postgres-pglite
docker build -t pglite-pg18-builder -f pglite-wasm/builder/Dockerfile pglite-wasm/builder/
docker run -v $(pwd):/src pglite-pg18-builder /src/wasm-build.sh
```

### Native Build (requires Emscripten)
```bash
source /path/to/emsdk/emsdk_env.sh
export PG_BRANCH=REL_18_WASM-port
./wasm-build.sh
```

## Output Artifacts

After successful build:
```
/tmp/pglite/
  bin/postgres.wasm       # PostgreSQL WASM binary
  bin/initdb.wasm         # initdb for bootstrap
  lib/postgresql/         # Extensions (.so -> .wasm)
  share/postgresql/       # Data files
```

## Integration with Silos Platform

The compiled WASM module integrates with `silos-runtime`:

```rust
// silos-runtime/src/pglite.rs
pub struct PgLiteContext {
    pub database_id: String,
    pub current_lsn: RwLock<LSN>,
    pub vfs: Arc<dyn VirtualFileSystem>,
    // ...
}
```

### Integration Steps

1. Build PostgreSQL 18 WASM module
2. Replace PG17 WASM module in silos-runtime
3. Update Wasmtime guest function bindings (if API changed)
4. Test WAL capture and VFS operations
5. Verify query execution

## Testing Checklist

- [ ] WASM build completes without errors
- [ ] initdb bootstrap works
- [ ] Single-user mode queries execute
- [ ] Fake shutdown/restart cycle works
- [ ] pg_trgm extension loads
- [ ] uuid-ossp extension loads
- [ ] WAL capture functioning
- [ ] VFS operations working

## Commits

```
8cbc20c Clean up duplicate content in emscripten template
c0cc364 WASM: Update bootstrap.h declaration for WASM return type
494e2bf WASM: Port remaining storage/IPC patches from PG17
5e8f808 WASM: Change proc.c 'you already exist' ERROR to WARNING
688da94 Port WASM entry point guards to postgres.c
48ceeea Port WASM fake shutdown and exit handling to ipc.c
dfde7c1 Force io_method=sync for WASM builds (PostgreSQL 18 AIO)
8c8c4b7 Add WASM/Emscripten/WASI platform support files for PG18
```

## References

- [PostgreSQL 18 AIO Documentation](https://www.postgresql.org/docs/devel/aio.html)
- [PGLite Project](https://github.com/electric-sql/pglite)
- [Emscripten Documentation](https://emscripten.org/)
