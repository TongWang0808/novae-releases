# Novae 第三方开源声明

更新日期：2026-12-07

适用版本：Novae 1.4.8（Windows x64）

Novae 本体采用 MIT License，见仓库根目录 `LICENSE`。本文件列出 Novae 在产品中实际使用、参考或分发的第三方项目及许可证信息。

除明确标注「内置分发」的项目外，其余项目仅以界面参考、HTTP 服务调用、协议参考或数据核对的方式使用；Novae 仓库不包含其源代码。



***

## 1. 内置分发

### 1.1 KuGouMusicApi 1.6.3



* 来源：[https://github.com/MakcRe/KuGouMusicApi](https://github.com/MakcRe/KuGouMusicApi)

* 版本：1.6.3

* 许可证：MIT

* 分发方式：`assets/kugou-api.exe` 内嵌到 Novae，运行时释放到用户缓存目录并启动

* 默认地址：`http://127.0.0.1:3200`

* 用途：酷狗扫码登录、搜索、歌单、喜欢、最近播放等本机 API 能力

KuGouMusicApi 的 MIT 许可证原文：



```
MIT License

Copyright (c) 2023 MakcRe

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### 1.2 KuGouMusicApi 内置运行时依赖

`kugou-api.exe` 由 KuGouMusicApi 官方打包流程生成，内部包含 Node.js 14.20.0 运行时及其依赖。KuGouMusicApi 1.6.3 的 `package.json` 声明了以下运行时依赖：



| npm 包                     | 许可证（npm registry）       |
| ------------------------- | ----------------------- |
| axios                     | MIT                     |
| big-integer               | Unlicense               |
| crypto-js                 | MIT                     |
| dotenv                    | BSD-2-Clause            |
| express                   | MIT                     |
| form-data                 | MIT                     |
| node-forge                | BSD-3-Clause OR GPL-2.0 |
| pako                      | MIT AND Zlib            |
| qrcode                    | MIT                     |
| safe-decode-uri-component | MIT                     |
| url                       | MIT                     |

说明：实际打包进二进制的精确版本由 KuGouMusicApi 上游的 `pnpm-lock.yaml` 决定；上表按包名列出许可证表达式。各包的完整许可证文本见 npm 包页面或上游仓库。

Node.js 本身采用 MIT 许可证；其完整许可证与第三方声明见 Node.js 官方发行包。



***

## 2. 界面与视觉参考

以下项目用于界面组织、交互或视觉效果参考，Novae 未复制其源代码。



| 项目         | 许可证       | 参考内容                               | 链接                                                                                       |
| ---------- | --------- | ---------------------------------- | ---------------------------------------------------------------------------------------- |
| 听澜 Tinglan | AGPL-3.0  | 华为音乐客户端的界面组织与交互细节                  | [https://github.com/talongao/tinglan](https://github.com/talongao/tinglan)               |
| Melotopia  | 未标注（公开源码） | 界面组织与交互细节                          | [https://github.com/Chenlvin/Melotopia-HMOS](https://github.com/Chenlvin/Melotopia-HMOS) |
| 沐语 2.0.0   | 非开源（闭源产品） | 沉浸光感、液态材质的视觉参考                     | [https://wutuapp.com/](https://wutuapp.com/)                                             |

补充：原生版界面直接基于 MyGo 框架构建（MIT，见第 4 节），不再属于视觉参考；早期 Wails 版在 `frontend/dist/premium.css` 中以「沐语 2.0.0 液态材质」为视觉参考。MyGo 生态中的 MyGo Music 应用为 AGPL-3.0，两者不是同一个许可证，未使用其代码。



***

## 3. 接口、协议、数据与外部服务



| 项目                              | 许可证                                   | 使用方式                                                              | 是否随 Novae 分发 | 链接                                                                                                                               |
| ------------------------------- | ------------------------------------- | ----------------------------------------------------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| NeteaseCloudMusicApi            | npm 包 MIT；GitHub 仓库已归档、当前无 LICENSE 文件 | 网易云云端 API 模式的接口约定                                                 | 否，用户自行部署     | [https://github.com/Binaryify/NeteaseCloudMusicApi](https://github.com/Binaryify/NeteaseCloudMusicApi)                           |
| api-enhanced                    | MIT                                   | `/song/url/match` 解灰 / 换源；上游音源 `pyncmd,kuwo,qq,kugou,migu,bodian` | 否，用户自行部署     | [https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced)     |
| KuGouMusicApi                   | MIT                                   | 内置酷狗 API sidecar                                                  | 是，见第 1 节     | [https://github.com/MakcRe/KuGouMusicApi](https://github.com/MakcRe/KuGouMusicApi)                                               |
| QQMusicApi                      | GPL-3.0                               | 可选的本机 QQ API，补歌单、喜欢、最近播放等                                         | 否，用户自行运行     | [https://github.com/jsososo/QQMusicApi](https://github.com/jsososo/QQMusicApi)                                                   |
| qqmusic-dl                      | MIT                                   | QQ CDN 文件前缀表交叉核对                                                  | 否，仅数据参考      | [https://github.com/menghuanshiguang/qqmusic-dl](https://github.com/menghuanshiguang/qqmusic-dl)                                 |
| QQ\_music\_direct\_link\_export | GPL-3.0                               | QQ CDN 文件前缀表交叉核对                                                  | 否，仅数据参考      | [https://github.com/DreamWalkerXZ/QQ\_music\_direct\_link\_export](https://github.com/DreamWalkerXZ/QQ_music_direct_link_export) |
| Supabase                        | Apache-2.0（开源部分）；托管服务按 Supabase 条款    | 匿名使用人数计数（PostgreSQL + PostgREST RPC），客户端仅通过 HTTPS 调用                  | 否，托管服务       | [https://supabase.com](https://supabase.com)                                                                                     |
| SodaM                           | AGPL-3.0                              | 汽水音乐扫码、二次验证与 PC 签名流程参考；仅阅读公开实现，未复制代码                                     | 否，仅协议参考      | [https://github.com/sodahub-org/sodam](https://github.com/sodahub-org/sodam)                                                     |
| mygo-music-qishui               | 未标注（公开源码）                         | 汽水音乐登录与播放链路参考；仅阅读公开实现，未复制代码                                          | 否，仅协议参考      | [https://github.com/DaviRain-Su/mygo-music-qishui](https://github.com/DaviRain-Su/mygo-music-qishui)                             |
| bowen_music                     | 未标注（公开源码）                         | 波点音乐会员到期与最近播放协议参考；仅阅读公开实现，未复制代码                                      | 否，仅协议参考      | [https://github.com/ldm0715/bowen_music](https://github.com/ldm0715/bowen_music)                                                 |

QQ CDN 前缀表用于以下档位映射：



```
m4a    C400/C600 .m4a   128k AAC
mp3    M500 .mp3         128k CBR
mp3    M800 .mp3         320k CBR
ogg    O400/O600/O800 .ogg
flac   F000 .flac        无损
hires  RS01 .flac        Hi-Res 无损（48kHz/24bit）
```



***

## 4. 基础依赖

正式 Windows x64 原生版（MyGo）构建实际静态链接以下 Go 模块：



| 模块                                                                                          | 许可证          | 用途                            |
| ------------------------------------------------------------------------------------------- | ------------ | ----------------------------- |
| [github.com/egoist/mygo](https://github.com/egoist/mygo) v0.10.0                              | MIT          | 原生 UI 框架（窗口、渲染、事件）             |
| [github.com/go-text/typesetting](https://github.com/go-text/typesetting) v0.3.5               | Unlicense OR BSD-3-Clause | MyGo 依赖 · 文本排版         |
| [github.com/ebitengine/purego](https://github.com/ebitengine/purego) v0.11.1                  | Apache-2.0   | MyGo 依赖 · 无 cgo 调用系统库            |
| [github.com/dop251/goja](https://github.com/dop251/goja) v0.0.0-20261127213540-516d13cfa287   | MIT          | 汽水 x-helios 内置签名器 JS 运行时         |
| [github.com/dop251/goja_nodejs](https://github.com/dop251/goja_nodejs) v0.0.0-20260918173711-b481721df8a2 | MIT          | goja 依赖 · Node.js 兼容层         |
| [github.com/dlclark/regexp2/v2](https://github.com/dlclark/regexp2/v2) v2.11.0                | MIT          | goja 依赖 · 正则表达式引擎               |
| [github.com/dop251/base64dec](https://github.com/dop251/base64dec) v0.0.0-20231022112746-c6c9f9a96217 | BSD-3-Clause | goja 依赖 · base64 解码            |
| [github.com/go-sourcemap/sourcemap](https://github.com/go-sourcemap/sourcemap) v2.1.4+incompatible | BSD-2-Clause | goja 依赖 · 源码映射                |
| [github.com/gorilla/websocket](https://github.com/gorilla/websocket) v1.5.3                 | BSD-2-Clause | Chrome DevTools Protocol 登录窗口 |
| [github.com/skip2/go-qrcode](https://github.com/skip2/go-qrcode) v0.0.0-20200617195104-da1b6568686e | MIT          | 汽水 / 波点扫码二维码生成                 |
| [github.com/syndtr/goleveldb](https://github.com/syndtr/goleveldb) v1.0.0                     | BSD-2-Clause | 本地偏好与缓存数据库                     |
| [github.com/golang/snappy](https://github.com/golang/snappy) v0.0.0-20180518054509-2e65f85255db | BSD-3-Clause | goleveldb 依赖 · 压缩算法             |
| [golang.org/x/image](https://golang.org/x/image) v0.46.0                                    | BSD-3-Clause | WebP 封面解码、取色                  |
| [golang.org/x/text](https://golang.org/x/text) v0.43.0                                      | BSD-3-Clause | GBK 歌词解码、拼音排序、本地化              |
| [golang.org/x/sys](https://golang.org/x/sys) v0.48.0                                        | BSD-3-Clause | Windows 系统调用                  |
| [golang.org/x/net](https://golang.org/x/net) v0.60.0                                        | BSD-3-Clause | 网络相关依赖                        |
| [github.com/google/pprof](https://github.com/google/pprof) v0.0.0-20240727154555-813a5fbdbec8 | Apache-2.0   | 性能剖析支持                        |

MyGo 的 MIT 许可证原文：



```
MIT License

Copyright (c) 2026 MyGo contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

其他许可证全文：



* BSD-2-Clause：[https://opensource.org/license/bsd-2-clause](https://opensource.org/license/bsd-2-clause)

* BSD-3-Clause：[https://opensource.org/license/bsd-3-clause](https://opensource.org/license/bsd-3-clause)

* Apache-2.0：[https://www.apache.org/licenses/LICENSE-2.0](https://www.apache.org/licenses/LICENSE-2.0)

* Unlicense：[https://unlicense.org/](https://unlicense.org/)

* Zlib：[https://opensource.org/license/zlib](https://opensource.org/license/zlib)

GitHub Actions 同步模板仅使用 `actions/checkout`（MIT），不属于应用运行时依赖。



***

## 5. 未具名参考

以下内容在源码或文档中被标注为「公开实现」「参考实现」「社区整理」，但没有记录具体仓库名或作者，无法在本文件中给出精确链接：



* 华为音乐 `client_id = 101444301`、`loginex` 音乐会话兑换、Digest 鉴权与字段名：`README.md` 与 `docs/API.md` 标注来自公开实现 / 公开接口行为。

* 华为歌单分页逻辑：`internal/hwmusic/library.go` 标注「按参考实现翻页」。

* 各平台公开接口的社区整理与讨论：`README.md` 致谢段仅写类别，没有具体链接。

* NCM 接口状态站：软件内「参考接口」指向 `https://status.beta-next.icu/status/ncm`，属于社区状态页。

* 腾讯交互翻译、MyMemory、Google gtx：外部翻译服务，不是开源项目，未计入本文件的开源清单。



***

## 6. 许可证说明



* **听澜 Tinglan（AGPL-3.0）**：仅作为界面与交互参考；未复制其代码。若后续引入其代码或样式文件，需要按 AGPL-3.0 处理。

* **Melotopia（未标注许可证）**：公开源码但未声明许可证，严格说不能按开源项目复用代码；当前仅作为公开界面参考。

* **沐语（闭源）**：仅作为视觉参考，不使用其代码。

* **MyGo（MIT）**：原生版 UI 框架，随 Novae 静态链接（见第 4 节）；MyGo Music 为 AGPL-3.0，未使用其代码。

* **QQMusicApi（GPL-3.0）**：可选外部服务，不随 Novae 分发；如自行部署，请遵守其许可证。

* **QQ\_music\_direct\_link\_export（GPL-3.0）**：仅用于 CDN 前缀表交叉核对，未复制其代码。

* **NeteaseCloudMusicApi**：GitHub 仓库已归档且当前无 LICENSE 文件；npm 包标注 MIT。后续维护优先使用 `api-enhanced`（MIT）。

* **SodaM（AGPL-3.0）**：仅阅读其公开实现以核对汽水扫码、二次验证与 PC 签名流程，未复制其代码；如后续引入其代码，需要按 AGPL-3.0 处理。

* **mygo-music-qishui / bowen_music（未标注许可证）**：仅作为公开协议与交互参考，未复制代码，也未随包分发；许可证以各自仓库为准。

* **Supabase**：匿名使用人数计数托管服务（PostgreSQL + PostgREST）；开源部分采用 Apache-2.0，托管服务按其服务条款使用。Novae 仅通过 HTTPS 调用部署在本项目的 REST RPC，不随包分发其代码。

从仓库可见源码静态检查看，未发现带 GPL/AGPL 版权头的复制代码；本文件不是法律意见。



***

## 7. 维护约定

新增、移除或升级第三方组件时，需要同步更新：



1. 本文件；

2. 软件内「设置 → 关于 → 致谢与开源许可」；

3. 如涉及随包分发的组件，保留其许可证与版权声明。