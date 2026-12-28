# today-geo-sleuth

```yaml
skill: geo-sleuth
repo: https://github.com/AlibabaDamo888/today-geo-sleuth
for: Today (todayai.cn) local skill
category: research
what: "给一张照片做「侦探」式推断：EXIF、OCR、反向搜图、路牌/车牌/文字/植被/建筑线索、日照影子角度、卫星与街景比对，结论带坐标、误差范围与置信等级。"
use_when:
  - "判断照片拍摄地点或时间"
  - "用路牌、车牌、语言、日照等线索多轮排除"
  - "带证据链的地理猜谜"
not_for:
  - "跟踪或定位真人"
  - "人肉搜索"
triggers:
  - "这张照片在哪拍的"
  - "拍摄地点"
  - "geo guess"
  - "定位这张图"
  - "什么时候拍的"
skill_path: ~/.today/skills/user/geo-sleuth/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-geo-sleuth.git ~/.today/skills/user/geo-sleuth
commands:
  - "python3 scripts/doctor.py（查环境）"
  - "python3 scripts/intake.py --help"
  - "python3 scripts/board.py --help"
input: "一张或多张照片"
output: "候选地点板（排序）+ 证据链 + 坐标与误差半径 + 置信等级"
runtime: "Python 3.10+ / uv；部分能力需浏览器与 OCR（见 doctor）"
upstream: https://github.com/Oldcircle/geo-sleuth
upstream_stars: "9,128"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)（2026-12-28：9,128 ★ · MIT）。

上游脚本**会联网**访问公开地图/搜索服务（OSM、街景、百度/俄语反向搜图等），也会 `uv` 拉包；用之前先跑 `scripts/doctor.py` 看哪些能力本机可用。脚本不读凭据、不登录、不上传你的照片到私有服务（反向搜图只把图发给公开服务，可 `--no-rev` 关闭）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-geo-sleuth.git ~/.today/skills/user/geo-sleuth
```

装好后给一张照片说「判断在哪拍的」，会先跑 intake 提线索，再到 board 上排候选。

## 实测（2026-12-28，Today Linux 沙箱）

`python3 scripts/doctor.py` 通过多数项（Python/uv/curl/4 张全局表/18 个区域包），提示 WARN：反向搜图浏览器缺 playwright（可 `--no-rev`）、OCR 用 RapidOCR 后端。脚本随仓（不含 tests）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
data/
  README.md
  calling_codes.json
  country_names.json
  driving_side.json
  territories.json
references/
  aerial.md
  corridors.md
  data-sources.md
  geometry.md
  observe.md
  search.md
  sky.md
  skyline-fallback.md
  upstream-skill.md
  verify.md
  clues/
    README.md
    global.md
regions/
scripts/
```

## 致谢

- 上游：[Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth)

## 许可证

MIT，见 `LICENSE`。
