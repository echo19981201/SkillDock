# 核对 SkillDock 1.0 Beta 试用文件

本页供已从邀请方获得试用包的人使用。这里没有程序下载。GitHub 自动生成的资料压缩包不在安装包校验清单内。**不要运行来源不明的文件。**

## 普通用户

在 Windows 中打开下载文件所在的文件夹，右键空白处打开终端。根据手上的文件，在 PowerShell 里运行对应的一行。

```powershell
Get-FileHash .\SkillDock-Setup-1.0.0-beta.1.exe -Algorithm SHA256 | Format-List
Get-FileHash .\SkillDock-1.0.0-beta.1-Windows-x64.zip -Algorithm SHA256 | Format-List
```

逐位比对输出的 Hash 和[校验清单](verify/SHA256SUMS-1.0.0-beta.1.txt)中相同文件名左边的值，大小写可以忽略。任何一位不一致都请停止。当前试用包没有 Windows 发布者签名。遇到安全警告，请联系邀请方核实。

## 技术人员

项目使用 Ed25519 为文件清单和 Git 标签签名。请另从可信邀请方核对发布公钥指纹，避免只依赖同一个网页。

```text
SHA256:j0RQk59tcQAGNieO/j0mg23tNjktpjMNk/+X4nV+xwQ
```

在已安装新版 Git 和 OpenSSH 的 Git Bash 中，从此公开仓库的克隆目录运行。签名和清单需要保留原始字节。

```bash
cut -d ' ' -f 2- verify/allowed_signers | ssh-keygen -lf -
git -c gpg.ssh.allowedSignersFile=verify/allowed_signers verify-tag v1.0.0-beta.1
ssh-keygen -Y verify -f verify/allowed_signers -I skilldock@localhost -n file -s verify/SHA256SUMS-1.0.0-beta.1.txt.sig < verify/SHA256SUMS-1.0.0-beta.1.txt
```

两处验签均须成功，指纹应与独立取得的值一致。公开标签对应本版说明和图片，清单签名对应两种试用文件的 SHA-256。文件内容仍需按上文单独核对。
