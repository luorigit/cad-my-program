# CAD_MY program

CAD_MY 工程 program 目录归档。

## 文件

- `program.7z` — 完整归档（AES-256 加密，7zAES），41.99 MB

## 说明

压缩包内的**所有文件均已 AES-256 加密**（2768 个文件，`Method = LZMA2:26 7zAES:19`）。
解压需要密码，无密码无法读取任何文件内容。

## 校验

```
SHA256  BC06F10E9AC8F607A8FBDE38CC8A196EDA05A185CA0006DA41922E0308135B76
大小    44,032,693 字节
```

验证方法：

```bash
sha256sum program.7z
```

PowerShell：

```powershell
Get-FileHash .\program.7z -Algorithm SHA256
```

## 备注

压缩包内含 440 个空目录条目（7z 无法加密目录名），以及 1 个 0 字节空文件，均为无内容条目。
