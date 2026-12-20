# firmware1715

1715 个 Cortex-M 固件，打包为 12 个 rar 分卷（11 × 50 MB + 1 × 14 MB，合计约 564 MB），存放在 GitHub Release **v1.0** 中。

> 说明：GitHub 的 Contents API 对单文件有大小限制，50 MB 分卷无法通过 API 写入仓库目录，因此改用 Release 资源上传。Release 资源同样支持在线直接下载。

## 下载

共 12 个分卷，全部下载到同一目录：

| 分卷 | 大小 | 直链 |
|------|------|------|
| part01 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part01.rar |
| part02 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part02.rar |
| part03 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part03.rar |
| part04 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part04.rar |
| part05 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part05.rar |
| part06 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part06.rar |
| part07 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part07.rar |
| part08 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part08.rar |
| part09 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part09.rar |
| part10 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part10.rar |
| part11 | 50 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part11.rar |
| part12 | 14 MB | https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part12.rar |

一键下载（Linux / macOS）：

```bash
for i in $(seq -w 1 12); do
  curl -L -O "https://github.com/0oX1/firmware1715/releases/download/v1.0/cortexm_target_1715.part$(printf '%02d' $i).rar"
done
```

## 合并与解压

分卷需全部下载到同一目录后解压。

Linux / macOS：

```bash
cat cortexm_target_1715.part*.rar > cortexm_target_1715.rar
unrar x cortexm_target_1715.rar
```

Windows（安装 WinRAR 或 7-Zip 后，双击 part01 即可自动按序解压）：

```powershell
unrar x cortexm_target_1715.part01.rar
```
