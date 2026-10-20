# Quietmirror L2 — Dremel 3D45 U盘打印包

## 你需要放进 U 盘的文件

下载本仓库 Release 中的 **Quietmirror_L2_3D45_PLA_USB.zip**，解压后把其中的
**L2_r4_3D45_PLA_PLATE.gcode** 复制到 U 盘根目录。
也可以直接下载仓库 `USB_READY/` 中同名文件。不要保存 GitHub 网页为文件；使用 Download raw file。

插入 Dremel 3D45，在触摸屏选择“构建 / Build → U盘 / USB”，选择上述 G-code。
这是已经完成切片的一整盘，含全部 9 个塑料件、支撑和 brim；无需重新 slice。
3D45 支持 `.gcode`；保持原扩展名。

## 使用条件

| 项目 | 本文件参数 |
| --- | --- |
| 打印机 | Dremel 3D45，255 × 155 × 170 mm，床中心原点 |
| 耗材 | PLA，1.75 mm；材料尚未由用户确认 |
| 喷嘴 / 层高 | 0.4 mm / 0.2 mm |
| 喷嘴 / 热床 | 220°C / 45°C |
| 用量 / 时间估计 | 35.05 g（含支撑），7 小时 1 分 55 秒 |
| 墙 / 填充 | 4 道墙，20% gyroid |
| 附着 / 支撑 | 3 mm brim，organic 仅从床面起，0.2 mm 顶部间隙 |

开始前确认机器安装 PLA 和 0.4 mm 喷嘴，温度适合实际耗材，按 3D45 说明完成床面准备和调平。
确认机器材料设置没有覆盖 G-code 温度，并观察首层粘附。若使用 PETG、ABS 或不同喷嘴，需要重新切片。

## 打印件清单

1. BODY：主体
2. LEFT_KEY：左主键
3. RIGHT_KEY：右主键
4. SF_RETAINER：前侧键挡板
5. SIDE_FRONT_KEY：前侧键
6. SIDE_REAR_KEY：后侧键
7. SR_RETAINER：后侧键挡板
8. WHEEL：滚轮
9. WHEEL_CARRIER：滚轮托架

打印后清理支撑，再装配。电子元件、钢销、螺钉和脚贴需要另备。
[原版装配顺序](https://github.com/Quietmirror/Quietmirror-L2/blob/main/handoff/l2_r4/ASSEMBLY_SEQUENCE.md)

## 工程与核验

- `USB_READY/`：需要放到 U 盘的唯一打印文件。
- `models/L2_r4_3D45_PLA/`：原始 3MF 工程、排盘 STL、装配预览 STL、工具路径预览和报告。
- `models/L2_r4/parts/`：9 件原始 STL / STEP。
- `cad/l2_r4_3d45/`：原发布包的切片配置与复现、验证脚本。
- `reports/l2_r4_3d45/`：原发布记录及本次重新运行的验证结果。
- `SHA256SUMS.txt`：打印文件和工程的校验值。

装配预览 STL 用于看装配形状；实际打印使用 USB_READY 中的 G-code。
本次复用原作者已经完成的 Dremel 3D Slicer 2.3.2 切片，保留发布 ZIP 中原始字节。
本地重新检查：9 个闭合组件、3MF 回读、工程内嵌 G-code 一致性、9 件实际挤出、路径边界、温度等待及结束指令。
**软件核验不代表实机试印成功；实机打印、装配公差和硬件功能仍待验证。**

## 来源与许可

来源：[Quietmirror/Quietmirror-L2 — L2-r4-3D45-PLA](https://github.com/Quietmirror/Quietmirror-L2/releases/tag/L2-r4-3D45-PLA)。
导入时 main 提交：`c6fef9a80ee16bd7deea531939bda58a56e57a90`。
原 CAD 遵循 CERN-OHL-P-2.0，保留 LICENSE、NOTICE.md 和 CAD_ATTRIBUTION.md；切片脚本及上游配置许可见 `cad/l2_r4_3d45/README.md` 和 profiles/UPSTREAM_LICENSE.txt。
