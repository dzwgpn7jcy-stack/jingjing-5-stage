# jingjing-5-stage · 五档强度背景板

给 DSH（DeepSeek Harness）桌面版用的一款界面皮肤插件：把模型的推理强度做成一根五档滑条，滑到哪一档，整块背景就换成哪一张鲸娘插画。

界面其余部分保持 DSH 原样，不改布局、不加侧栏、不动输入框宽度。

![鲸睡 Deepsleep](https://github.com/dzwgpn7jcy-stack/jingjing-5-stage/releases/download/v1.0.0/tier-0.png)
![鲸摸 Deepslack](https://github.com/dzwgpn7jcy-stack/jingjing-5-stage/releases/download/v1.0.0/tier-1.png)
![鲸鲸 DeepSeek](https://github.com/dzwgpn7jcy-stack/jingjing-5-stage/releases/download/v1.0.0/tier-2.png)
![鲸思 Deepthink](https://github.com/dzwgpn7jcy-stack/jingjing-5-stage/releases/download/v1.0.0/tier-3.png)
![鲸神 Deepgod](https://github.com/dzwgpn7jcy-stack/jingjing-5-stage/releases/download/v1.0.0/tier-4.png)

## 五档是什么

| 档位 | 名字 | 场景 | 对应推理等级 |
| --- | --- | --- | --- |
| 1 | 鲸睡 Deepsleep | 暖夜卧室，抱着鲸鱼玩偶熟睡 | 最低一档 |
| 2 | 鲸摸 Deepslack | 灰蓝白天，瘫在椅子上，桌上一碗饭 | 偏低 |
| 3 | 鲸鲸 DeepSeek | 天青色清晨街道，虚化高楼与车流 | 中间 |
| 4 | 鲸思 Deepthink | 深靛夜书房，摊开的图纸与冷色光点 | 偏高 |
| 5 | 鲸神 Deepgod | 纯黑虚空，双眼白光，金色光轮 | 最高一档 |

档位和模型自己的推理等级（reasoning effort）是双向绑定的：拖滑条会改模型的推理等级，在模型菜单里改推理等级滑条也会跟着动。

## 它做了什么

- 在输入框右侧插一根五档滑条，读宿主上报的推理档位列表做一一对应；模型给的档位多于五档或少于五档时按比例映射。
- 换档时整屏换一套配色：页面底色、面板、气泡、描边、强调色、滚动条底色全部跟着档位走，右侧插画淡入淡出，不做硬切。
- 插画只占右侧，左侧用两层渐变遮罩淡出到页面底色，聊天正文始终压在干净的底色上。
- 面板全部改成半透明，背景从面板底下透出来，不是贴一张图在右侧。
- 支持浅色档与深色档两套色板，深色档（鲸睡、鲸神）下文字自动转浅色。
- 宿主的外观令牌由插件接管，界面其余部分维持 DSH 原生布局。
- 设置页里多一个「五档背景板」分区：五档缩略图、总开关、「跟模型档位联动」开关。

## 安装

先下载 Release 里的 `jingjing-5-stage-1.0.0.zip`，解压得到插件目录，然后在 DSH 里装：

```bash
dsh plugin add file:<解压后的目录>
```

装完重启 DSH。滑条出现在输入框右下角，设置页「插件」下会多出「五档背景板」分区。

不想用滑条联动，就在设置页把「跟模型档位联动」关掉，这时滑条只换背景，不动模型的推理等级。

## 要求

- DSH 桌面版 0.1.5-rc.2 上测过。其它版本没测，但插件只用到 `slots`、`modelDirectories`、`webServer` 这几个稳定接口。
- 模型本身要暴露推理档位，滑条才有联动效果。宿主只报一档或不报档位时，滑条仍然能换背景，只是不绑模型。

## 常见问题

**滑条拖了背景变了，模型的推理等级没变？**
说明当前模型没有上报推理档位（比如一些兼容模型）。这时滑条退化成纯换肤开关。

**五档里少一档？**
DeepSeek 官方线原本只有 Off / Low / High / Max 四档。插件启动时会自检宿主适配器，缺 media(medium) 就自动补上，补完提示重启一次 DSH，重启后就是完整五档。

**会不会改我的 DSH 设置？**
只改本插件相关的偏好（存在浏览器 localStorage）。推理等级的改动是用宿主自己的模型接口提交的，和手点模型菜单等价。

## 素材

五张插画用 ChatECNU 的 `ecnu-image` 图生图产出，参考图固定为同一个角色，只换场景与光线，因此五张是同一个人。

## 许可

专有软件，保留所有权利。使用前请读 [LICENSE](LICENSE)。
