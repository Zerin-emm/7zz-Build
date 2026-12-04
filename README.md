# 7zz-Build

从 [7-Zip](https://www.7-zip.org) 官方源码构建**带 NSIS 脚本反编译**的 `7zz.exe`。

## 为什么需要这个仓库

官方 7-Zip 自 **15.05** 起关闭了 NSIS 脚本反编译功能。源码里写得很清楚
（`CPP/7zip/Archive/Nsis/NsisIn.h`）：

```c
/* If NSIS_SCRIPT is defined, it will decompile NSIS script to [NSIS].nsi file.
   The code is much larger in that case. */

// #define NSIS_SCRIPT        ← 官方默认注释掉
```

后果：

| 形态 | 解文件 | 反编译 `[NSIS].nsi` |
|---|---|---|
| 官方 `7z.exe` + `7z.dll` | ✅ | ❌ |
| 官方 extra 的 `7za.exe` | ❌ | ❌ |
| **本仓库构建的 `7zz.exe`** | ✅ | ✅ |

官方 Windows 发行里也没有 `7zz.exe`——7zz 是 Linux/macOS 的命名，
Windows 版的 7zz 只能由源码 `CPP/7zip/Bundles/Alone2` 构建。

## 构建方式

只改一行：把 `NsisIn.h` 的 `// #define NSIS_SCRIPT` 取消注释。

```
patches/0001-enable-nsis-script.patch
```

然后：

```bash
cd CPP/7zip/Bundles/Alone2
nmake PLATFORM=x64          # MSVC
```

## 自动化

`.github/workflows/build.yml`：

```
每日 08:00 (Asia/Shanghai)
  ↓
取 ip7z/7zip 最新 release tag
  ↓
与本仓库已有 release 对比（tag 相同则跳过）
  ↓
下载源码（校验 release asset digest）
  ↓
git apply patches/0001-enable-nsis-script.patch
  ↓
nmake PLATFORM=x64
  ↓
verify-7zz.ps1：解 samples/smoke-setup.exe，必须产出 [NSIS].nsi
  ↓
发布 release（tag = 7-Zip 版本号）
```

**验证是硬门槛**：构建后必须能解出 `[NSIS].nsi`，否则 job 失败。
没有这层，编出"能解文件但没有脚本"的版本会静默通过——那正是官方 7z.exe 的行为。

## 产物

每个 release 的 tag 就是 7-Zip 版本号（如 `26.06`），附件：

```
7z2606-nsis-x64.7zz.exe    约 1.8 MB
SHA256SUMS.txt
0001-enable-nsis-script.patch
7-Zip-License.txt
```

## 版本策略

- **tag 直接沿用 7-Zip 版本号**，不额外加前缀
- 同版本需要重建（例如修构建脚本）时覆盖附件（`--clobber`）
- 消费者（如 [NSIS-Kit](https://github.com/Zerin-emm/NSIS-Kit)）按 latest release 的 tag 判断是否需要重新打包

## 本地构建

需要 MinGW-w64 或 MSVC：

```powershell
# MinGW（Windows）
mingw32-make -f makefile.gcc IS_X64=1 `
  "LOCAL_FLAGS=-DZ7_DEVICE_FILE -DNSIS_SCRIPT" `
  "CFLAGS_WARN_WALL=-Wall" -j8
```

> GCC 16 下必须去掉 `-Werror`：`Archive/HandlerCont.cpp` 会触发 `-Warray-bounds`（与 NSIS 无关）。

## 许可

本仓库的构建脚本与 patch 可自由使用。产物 `7zz.exe` 是 7-Zip 的编译结果，
分发时须附带 `7-Zip-License.txt`（LGPL + unRAR 条款）。
