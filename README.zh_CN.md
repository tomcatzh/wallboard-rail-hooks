# 墙板轨道挂钩

[English](README.md)

这是一个面向友邦挂挂墙平行系列墙板轨道的参数化、可 3D 打印挂钩项目。项目把已经试装过的轨道卡爪接口沉淀为可复用 OpenSCAD 库，并在其上构建可替换的配件主体。

## 当前模型

| 模型 | 文件 | 用途 |
|---|---|---|
| 经典款 | `accessories/hooks/classic/classic.scad` | 基于原始轮廓的 17 mm 跨度 J 勾 |
| 宽 25 款 | `accessories/hooks/wide-25/wide-25.scad` | 25 mm 跨度 J 勾，长悬出位置采用 4.4 mm 加强杆身 |
| 圆杆 6 款 | `accessories/hooks/round-6/round-6.scad` | 25 mm 跨度 J 勾，前端过渡为居中的无螺纹 Ø6 mm 圆杆，并保留球面圆头 |
| 圆杆 6 短板款 | `accessories/hooks/round-6-short/round-6-short.scad` | 独立的 33.6 mm 高紧凑兄弟版本；采用精确 11.9 mm 宽 D 形根部，两侧保持打印平面，上侧清爽，下侧完整融合到 Ø6 / 25 mm J 钩包络 |
| 圆杆 6 极短款 | `accessories/hooks/round-6-ultra-short/round-6-ultra-short.scad` | 仅由轨道承载的 28.6 mm 高实验版；关闭 5 mm 下方抵墙面，并把不变的 Ø6 / 25 mm J 钩抬到新的 `Y=-17.4` 平底 |
| 钥匙孔 9 款 | `accessories/pegs/keyhole-9/keyhole-9.scad` | 为 9.5/4.0 mm 钥匙孔挂片设计的 8 mm 短蘑菇头，采用 Ø9 头与 Ø3.8 捕获颈 |
| RIBBA 22 款 | `accessories/frames/ribba-22/ribba-22.scad` | 双只使用的 24 mm 宽托架，平直托面精确伸入 22 mm；抬高后的自由端上缘距安装头顶部 12 mm，并由带相切内弧的全宽斜撑加强 |

七款配件都使用 [`lib/rail-mount.scad`](lib/rail-mount.scad) 中的固定轨道接口；参数化 J 勾则通过独立的 [`lib/j-hook.scad`](lib/j-hook.scad) 辅助库间接加载该接口。

## 适配范围与当前状态

- 轨道卡爪几何已在作者的友邦挂挂墙平行系列墙板轨道上完成试装。它是特定五金件的配合设计，不应假定能直接适配其他轨道。
- 固定接口采用 2.40 mm 后爪、2.75 mm 槽宽和 7.35 mm 安装头总深；这几个尺寸需要作为一个整体保留。
- v7 默认启用一段高 5 mm、总后伸 2.0 mm 的下方抵墙承压面，用于把一部分悬挂载荷转化为墙板压力。圆杆 6 极短款是唯一明确例外：它关闭该承压面，并把全部载荷传给轨道。
- 当前模型均已渲染为流形实体。v7 承压面仍需要全宽实物确认完全就位，并进行承载测试后，才能依赖与抵墙接触相关的承载结论。

## 渲染模型

这些 `.scad` 文件可直接由 OpenSCAD 使用。在仓库根目录执行：

```bash
openscad -o hook-classic.stl accessories/hooks/classic/classic.scad
openscad -o hook-wide25.stl accessories/hooks/wide-25/wide-25.scad
openscad -o hook-round6.stl accessories/hooks/round-6/round-6.scad
openscad -o hook-round6-short.stl accessories/hooks/round-6-short/round-6-short.scad
openscad -o hook-round6-ultra-short.stl accessories/hooks/round-6-ultra-short/round-6-ultra-short.scad
openscad -o hook-keyhole9.stl accessories/pegs/keyhole-9/keyhole-9.scad
openscad -o frame-ribba22.stl accessories/frames/ribba-22/ribba-22.scad
```

项目也保留了用于验证的 Docker 渲染流程。完整命令和网格检查要求见 [项目 Skill](.agents/skills/wallboard-rail-mount/SKILL.md)。

## 打印建议

- 经典款与宽 25 款按模型姿态侧面朝下打印，截面位于 XY 平面；它们无需支撑，主要弯曲应力也留在层平面内。
- 圆杆 6、短板款与极短款都让安装头侧面直接落在热床上，而居中的 Ø6 mm 圆杆最低点高出热床 2.95 mm；圆杆与圆头下方需要局部支撑。两个紧凑版本的 11.9 mm D 形根部均与安装头两侧共面。原版高 47.7 mm，短板款是已成功打印的 33.6 mm 抵墙版本，极短款则是已成功打印且轨道卡入优秀的 28.6 mm 轨道单独承载版本。
- 钥匙孔 9 款同样保持安装头侧面朝下；Ø9 mm 头部最低点高出热床 1.45 mm，需要在蘑菇头下方增加一小块局部支撑。
- RIBBA 22 款侧面朝下打印，无需支撑，使用时应将两只分开放置。全宽斜撑是闭合实体，内部用料由切片器的壁数和填充设置控制。当前抬高加强版已在用户的旧款 RIBBA 18288 上完成打印和挂装；配合正常，并能在选定的 12 mm 基准处被相框遮住，但仍无长期承载额定值。
- 长期承载请选择 PETG 或 ASA，PLA 容易蠕变。
- 功能测试建议至少 4 圈壁，或使用 100% 填充。
- 挂重物前先确认卡爪完全坐入轨道。应从轻载静置开始，检查蠕变、层间开裂和墙板压痕。

## 扩展设计

只在有真实模型时创建 `accessories/<family>/`，保持轨道接口固定，并通过 `rail_accessory()` 构建新的配件主体：

```scad
include <../../../lib/j-hook.scad>

body = j_hook_body(drop = 22.3, r_out = 8.5, r_in = 5.5);
rail_accessory(-22.3, body, w = 11.9);
```

自定义主体时，从下方抵墙承压面之后的 `(-pad_back, body_back_y)` 继续绘制 polygon（多边形）。如果主体起点太高、没有为承压面过渡留出空间，库会用 assert（断言）报错。`rail_accessory()` 默认 `wall_contact=true`；只有明确接受失去墙面稳定作用的专用轨道承载设计，才应传入 `false`。

## 目录结构

```text
accessories/hooks/classic/classic.scad          17 mm 经典 J 勾
accessories/hooks/wide-25/wide-25.scad          加强版 25 mm J 勾
accessories/hooks/round-6/round-6.scad          居中 Ø6 mm 圆杆的 25 mm J 勾
accessories/hooks/round-6-short/round-6-short.scad    带全底融合偏心根部的最短板 Ø6 J 钩
accessories/hooks/round-6-ultra-short/round-6-ultra-short.scad  仅由轨道承载的 28.6 mm 高 Ø6 J 钩
accessories/pegs/keyhole-9/keyhole-9.scad       Ø9/Ø3.8 短钥匙孔蘑菇头
accessories/frames/ribba-22/ribba-22.scad       两只配合使用的 22 mm 凹背相框托架
catalog/accessories.toml                        机器可读配件清单
lib/rail-mount.scad                             共享、固定的轨道接口
lib/j-hook.scad                                 可复用的参数化 J 勾主体辅助库
.agents/skills/wallboard-rail-mount/            可复用的设计与渲染工作流
```

每个配件子目录还带有各自的本地 `AGENTS.md`/`CLAUDE.md` 与 `.llmwiki/`（设计记录）。这些是项目本地文件，不会进入 Git。

## 项目文档

共享的轨道接口知识与设计历史保存在项目本地的 `.llmwiki`（不进入 Git），其跨页面内容包括模型版本史与 v8 库拆分、库边界与依赖方向、以及强度审查与限制。各配件的具体几何、打印与验证说明保存在其自身的 `.llmwiki`（例如 `accessories/hooks/classic/.llmwiki/`），各配件的 index 也会链接到本共享页。

## 许可

Copyright 2026 Tomcat。项目以 [MIT License](LICENSE) 发布。
