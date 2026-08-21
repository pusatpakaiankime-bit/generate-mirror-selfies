# Generate Mirror Selfies for Codex · v6.10.1

一套可安装到 Codex 的对镜自拍技能：上传产品图、模特图和场景图，生成两张手机挡脸、完整全身的拍法①对镜自拍图，并可继续输出可灵 3.0 与 OMNI Flash 视频提示词。

![AI-generated mirror selfie example 1](examples/mirror-selfie-example-1.png)

![AI-generated mirror selfie example 2](examples/mirror-selfie-example-2.png)

> 上方图片均为 AI 生成示例。仓库没有公开原始产品图、模特图或场景图。

## 主要功能

- 每次生成恰好两张独立图片，两张均为拍法①：手机完整挡脸、头到鞋完整入镜。
- 锁定产品颜色、版型、长度、面料、腰头、褶量、印花和穿法。
- 第二张沿用第一张的镜子、构图、房间、光线和穿搭，只更换安全站姿。
- 自动识别产品、模特和场景，不依赖上传顺序。
- 仅提供下装或上装时，可按2026穿搭知识补齐缺失单品。
- 支持头巾、无背面、口袋判断、Kaftan长度及镜面一致性规则。
- 可为两张成图输出4条视频提示词：2条可灵中文＋2条 OMNI Flash 英文。
- 28个有效动作：18个核心动作＋10个有条件的品类专属动作。
- 三档视频幅度：中等稳定、中大幅度默认、大幅度测试。
- 细化独立可选拍法③：身体保持正面三分之四角度约45°且不超过45°；手机放在脸侧，只露一侧眼睛、鼻梁侧线、脸颊与下颌轮廓。口袋和侧光按真实素材判断；不会影响默认两张拍法①。

## 一键安装（Windows）

1. 从 [`release`](release/) 下载 `对镜自拍Codex完整安装升级包_v6.9.zip`。
2. 右键 ZIP，选择“全部解压”。不要在压缩包预览窗口直接运行。
3. 完全关闭 Codex。
4. 打开解压后的文件夹，双击 `一键安装.cmd`。
5. 看到“安装完成”后重新打开 Codex。
6. 新建任务并发送：

```text
使用 $generate-mirror-selfies
```

安装器会先把旧版移动到带时间戳的备份目录；安装失败时会尝试恢复旧版。

## 手动安装

把以下整个目录复制到个人 Codex 技能目录：

```text
skill\generate-mirror-selfies
```

目标路径：

```text
%USERPROFILE%\.codex\skills\generate-mirror-selfies\SKILL.md
```

## 生成对镜自拍整套

上传产品图、模特图和场景图，然后发送：

```text
使用 $generate-mirror-selfies，根据我上传的产品图、模特图和场景图，生成对镜自拍整套。
```

只生成两张图片：

```text
使用 $generate-mirror-selfies，生成2张拍法①对镜自拍图，不生成视频提示词。
```

## 视频提示词

默认使用中大幅度动作与运镜：

```text
根据这张首帧生成视频提示词：人物使用中大幅度自然动作，包含清楚的真实走动位移；镜头使用中大幅度同步跟随。保持手机挡脸、完整全身、商品、镜子与场景不变。
```

大幅度测试：

```text
根据这张首帧生成大幅度测试视频提示词：最多向前走三大步，再做一次明显侧向或斜向位移，镜头明显推近、横向跟随并平稳拉远。正常生活速度；禁止跑跳、旋转、环绕运镜和展示未知背面。
```

OMNI Flash English：

```text
Use the uploaded image as the exact first frame. Create a large-movement mirror-selfie video prompt with up to three long natural steps, one pronounced diagonal or lateral step, and large synchronized tracking. Preserve the phone-covered face, full body, product, mirror, scene and reflection. No running, jumping, spinning, orbiting or unsupported back view.
```

## 可选拍法③（不会影响默认流程）

默认仍然生成两张拍法①。只有明确发送下面的指令，才会额外增加一张拍法③：

```text
使用 $generate-mirror-selfies，沿用刚才两张拍法①的同一产品、模特、穿搭、场景、镜子和光线，额外生成1张拍法③，不替换原来的两张：身体保持正面三分之四角度约45°且不得超过45°，头部略低、下巴微收，视线看向侧前方；手机放在脸侧并遮住一部分，只露一侧眼睛、鼻梁侧线、脸颊与下颌轮廓，不露完整正脸。空闲手只有在商品真实有口袋时才能插袋，否则轻扶衣摆、腰侧或自然垂下。保持完整头部、全身和鞋子入镜，不展示商品背面，不改变原场景光线，也不要凭空增加窗户。
```

英文指令：

```text
Use $generate-mirror-selfies. Using the latest approved shot-type-① image as the master reference, add exactly one shot-type-③ image. Turn the body diagonally by about 45 degrees and move the phone slightly off-centre so it covers approximately half of the face, revealing only the other half-face and a clean side-profile contour. Preserve the same product, model, outfit, room, mirror, lighting and full-body framing. Do not reveal the back.
```

## 教程

- [详细安装和使用教程（中文）](docs/详细安装和使用教程.html)
- [安装和使用教程（中英双语）](docs/安装和使用教程-中英双语版.html)
- [快速使用说明](docs/快速使用.md)
- [动作幅度与视频提示词](docs/动作幅度与视频提示词.md)

## 重要限制

- 没有商品背面参考时，只能保持正面或微侧不超过45°，不得转身展示背面。
- 商品没有可见口袋时，不得虚构口袋或使用插袋动作。
- 手机必须始终遮住全部五官，只能用空着的手做动作。
- 大幅度模式仍禁止跑、跳、旋转、360度环绕、突然变焦和离开镜面视角。
- 视频功能默认只输出提示词，不会自动提交付费视频生成任务。

## Version

v6.10.1 · 2026-08-21
