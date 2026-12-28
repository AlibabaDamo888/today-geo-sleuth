---
name: geo-sleuth
description: "照片地理定位：从一张照片判断「在哪拍的 / 什么时候拍的」，线索上板、候选排序、给坐标与置信度。用户说「这张照片是什么地方 / 帮我找拍摄地点」时用。不用于找人定位。"
metadata:
  version: "today.1"
  today:
    category: research
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write, Bash"
---

# geo-sleuth（照片地理定位 · Today 改造版）

完整方法读 `references/upstream-skill.md` 与 `references/`（`observe.md`、`clues/`、`sky.md`、`verify.md` 等）。

## 何时用 / 何时不用

- **用**：给照片定地点/时间，带证据链与置信度；地理猜谜练习。
- **不用**：定位真实的人、跟踪、人肉。

## 流程

1. **看环境**：`python3 scripts/doctor.py`（哪些能力可用、缺什么）。
2. **提线索**：EXIF、可见文字/招牌/语言、车牌/区号（`regions/`）、道路标线、建筑风格、植被、太阳方向与影子。
3. **上板排候选**：把线索与候选写进候选板（board），每条线索给方向性和权重。
4. **核验**：卫星/街景/地图比对，只核前 2–3 个候选。
5. **出结论**：`坐标 + 误差半径 + 置信度（高/中/低）+ 每条证据的出处`；证据不足就说「定位不到，最可能是 X，差在 Y」。
6. **图上证据**：关键线索截图标出位置。

## 规则

- 每个推断能说依据；不靠「感觉像」定案。
- 不确定就给范围，不硬给精确坐标。
- 照片元数据可能被清过，不能只信 EXIF。
