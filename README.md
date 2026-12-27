another ai slop 

## Build

Needs Visual Studio with the C++ tools. `unicorn` and `capstone` come from Python
(`python -m pip install -r tools/requirements.txt`); a tool whose library is missing is skipped.
Run from the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

All compiled binaries are placed in `out\`, object files in `out\obj\`.

The kernel driver is built separately and needs the Windows Driver Kit:

```powershell
powershell -ExecutionPolicy Bypass -File driver\build_drv.ps1
```

## Layout

| Path | Contents |
| --- | --- |
| `src/offline/` | `decrypt_offline.cpp`, built as `decrypt_offline.exe` and, with `DECRYPT_OFFLINE_CI`, as `decrypt_offline_ci.exe` for CI runners |
| `src/live/` | `rblx_dumper` with its fault agent and PIC stub, and `decrypt_rbx` |
| `src/analysis/` | `deobf_byfron` and `offset_dumper` (Capstone) |
| `include/` | Headers shared between the dumper, the agent, the stub and the driver |
| `driver/` | `rblx_kdrv.sys` and its build script |
| `tools/` | Python versions: `decrypt_rbx.py`, `byfron_tracer.py` |

## Offline Usage (`decrypt_offline.exe`)

1. Place the target Roblox version files in `out\raw_cdn\`:
   - `RobloxPlayerBeta.exe`
   - `RobloxPlayerBeta.dll`
   - `WebView2Loader.dll`
2. Run full decryption (`.text` + `INT3` branch traps + IAT + `.pdata`):

```powershell
.\out\decrypt_offline.exe
```

Or fast mode (skip `INT3` branch trap recovery):

```powershell
.\out\decrypt_offline.exe --no-int3
```

3. The decrypted PE is written to `out\RobloxPlayerBeta.exe.offline_decrypted.exe`.

## Live Usage (`rblx_dumper.exe` + `decrypt_rbx.exe`)

While Roblox is running (requires `rblx_kdrv.sys` when using `--kdrv`):

```powershell
.\out\rblx_dumper.exe --kdrv
.\out\rblx_dumper.exe --kdrv --module RobloxPlayerBeta.dll
.\out\decrypt_rbx.exe
```
