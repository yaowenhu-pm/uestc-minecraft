# 清水河校区漫游

[打开网页地图](https://yaowenhu-pm.github.io/uestc-minecraft/)，不用安装游戏就能逛电子科技大学清水河校区。地图根据公开地理数据生成，收录 123 处中文标注。建筑与地形有简化，校园导航请以实际道路为准。

## 在线逛校园

- **俯瞰。** 左键拖动平移，右键拖动改变视角。先找图书馆和主楼。
- **步行。** 打开左下角“小人模式”。摇杆前后移动、左右转向，右下角可升降。落地时角色跟随地形与屋顶。
- **飞行。** 从菜单切换到 Free-Flight 看第一人称视角。

![校区俯视图](assets/map-overview.png)

范围约 2km × 2km（bbox `30.7440,103.9180,30.7624,103.9386`），含图书馆、品学楼、主楼、体育场（专用 stadium 模型）、东湖西湖、各宿舍苑区。树木按 Meta/WRI 全球树冠高度数据放置，建筑来自 OSM + Overture Maps。

## 仓库内容

| 目录 | 说明 |
|---|---|
| `world/UESTC-QingShuiHe/` | Minecraft Java 版存档（1.17+，平地模式，中型树） |
| `bluemap/` | BlueMap CLI 配置（含 123 处地名标注的 marker-sets） |
| `scripts/gen_markers.py` | 从 OSM 数据批量生成地名标注的脚本 |
| `assets/` | 预览图 |

## 直接玩（有 Minecraft Java 版）

把 `world/UESTC-QingShuiHe` 整个文件夹拷进 Minecraft 的 `saves` 目录（macOS 为 `~/Library/Application Support/minecraft/saves/`），用 Java 版 1.17 以上打开即可，默认创造模式，背包里自带一张世界地图。

## 维护者在本机重建网页

需要 Java 25+ 和完整的世界存档。在仓库根目录执行以下命令。首次启动生成配置后先停止服务。

```sh
ROOT="$PWD"
mkdir -p bluemap-server
cd bluemap-server
curl -fLO https://github.com/BlueMap-Minecraft/BlueMap/releases/download/v5.23/bluemap-5.23-cli.jar
java -jar bluemap-5.23-cli.jar
```

在同一终端继续。已有配置请先备份。配置文件和浏览器脚本各有自己的目录。

```sh
mkdir -p config/maps web
cp "$ROOT"/bluemap/*.conf config/
cp "$ROOT/bluemap/maps/overworld.conf" config/maps/
cp "$ROOT/bluemap/joystick.js" web/
printf '%s\n' "$ROOT/world/UESTC-QingShuiHe"
```

把 `config/maps/overworld.conf` 的 `world` 设置为上一步打印的绝对路径。按 BlueMap 的首次启动提示核对资源许可，再执行 `java -jar bluemap-5.23-cli.jar -rwu`。

渲染完成后打开 <http://localhost:8100/>。如果能看到地图却没有摇杆，检查 `/joystick.js?v=2` 能否访问，以及 [网页配置](bluemap/webapp.conf) 的脚本地址。若地图全黑，见下方排错。

## 复现要点（踩坑记录）

1. **地图全黑**：arnis 生成的世界没被游戏加载过，无光照数据，BlueMap 会把一切渲成黑色。解法：map 配置里 `ambient-light: 1.0` + `remove-caves-below-y: -10000`，然后 `-r -f` 强制重渲。本仓库配置已含此修复。
2. **假山脉**：成都平原缺高精度高程瓦片，粗瓦片插值噪声会被渲成起伏地形。本存档用 `--mode geo-only`（平地）生成，更接近真实地貌。
3. **重渲后浏览器仍显示旧图**：瓦片被浏览器缓存，硬刷新（Cmd+Shift+R）即可。
4. **树太大**：arnis 默认允许巨型树，`--max-tree-size medium` 压到行道树比例。

## 从零重新生成世界

```bash
git clone https://github.com/louis-e/arnis && cd arnis
cargo build --release --no-default-features
./target/release/arnis \
  --output-dir="./out" \
  --bbox="30.7440,103.9180,30.7624,103.9386" \
  --mode geo-only --max-tree-size medium
```

## 更新标注或更换校区

1. 用 Overpass 导出范围内有名称且包含中心坐标的建筑，保存为 `buildings.json`。保留数据日期与区域范围。
2. [标注脚本](scripts/gen_markers.py)使用清水河校区的固定范围和 1968 × 2045 投影宽高。换校区时，须按新世界的元数据同时修改脚本开头的经纬度范围和宽高。例如沙河校区可从 `30.675036,104.0927044,30.6813191,104.1015532` 开始选区。
3. 在仓库根目录运行 `python3 scripts/gen_markers.py buildings.json > markers.conf`。检查重名地标与位置，再将结果替换到本地地图配置的 `marker-sets` 区块。
4. 重新渲染，核对两个相距较远的地标和步行出生点。更换校区后还需调整 [joystick.js](bluemap/joystick.js) 中的 `SPAWN`。若标注总数变化，同步修订本页与地图预览。

## 数据来源与许可

- 地理数据：OpenStreetMap 贡献者，[ODbL 许可](https://www.openstreetmap.org/copyright)
- 建筑补充：Overture Maps Foundation
- 树冠高度：Meta/WRI 全球 1 米树冠数据
- 世界生成：arnis（GPL-3.0）；网页渲染：BlueMap（MIT）
