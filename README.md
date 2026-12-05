<div align="center">

<img src="preview.jpg" alt="WishSail Christmas 桌面端预览" width="880">

# WishSail Christmas

一个 3D 圣诞祝福页，装在一个 HTML 文件里。双击打开，填名字、放照片、换歌、用手势和布置玩，断网也照常。

个人使用免费。商用需要先取得授权。

[GitHub](https://github.com/gatekey666/WishSail-Christmas) · [Gitee](https://gitee.com/gatekey/WishSail-Christmas) · [在线制作](https://wishsail.com)

**中文** · [English](#english)

</div>

---

## 怎么用

1. 下载 [index.html](https://github.com/gatekey666/WishSail-Christmas/releases/download/v1.0.0/wishsail-christmas.html)（36 MB），或者从本仓库里拿同名文件。
2. 双击，用 Chrome、Edge 或 Safari 打开。
3. 右侧那一列就是全部功能：祝福语、相册、音乐、圣诞布置、手势控制。

名字、正文、照片、歌都留在你这台设备的浏览器里，第一次打开有大约三秒的粒子聚树动画，之后回访会直接从上次的界面继续。

手机上要放在静态托管里访问，比如 GitHub Pages 或 Cloudflare Pages。iOS 从「文件」直接打开本地 HTML 限制很多，体验不好。

## 能做什么

祝福语面板里改收件人、落款、正文和心形文字，六条预设不够就自己写。九种语言随时切，界面跟着变。

相册最多九张，选本地 JPG、PNG、WebP，或者把图拖进去。照片不上传。相框挂在树上，切到「静待星光」才露面，单看树的时候画面是干净的。

音乐默认是 Kevin MacLeod 的八音盒版《Jingle Bells》，也可以换成本地任何一首歌，文件同样不出设备，下次打开还在。

圣诞布置可以拖粒子数量、主色、点缀色、礼盒数和彩球数，松手就生效。

手势五种，要摄像头：张开手掌切星光、手掌横移转树、双手比心、握拳回树、拇指食指捏起相框。模型和推理都在本地，画面一帧都不上传。第一次要等进度条走完。

其他操作：拖动旋转、滚轮缩放、按住 0.17 秒绽放、悬停相框放大、点音符静音、全屏。

## 为什么 36 MB

手势识别模型 19 MB，九种语言的手写字体 3.6 MB，默认配乐 1.9 MB，都在这个文件里。换来的是一根网线都不用插也能识别手势。

不需要手势的话，用编辑器删掉以 `window.__AURORA_ASSETS__=` 开头的那一整行，文件掉到 10 MB 左右。手势按钮会提示模型加载失败，其他功能照常。

## 没有放进来

雪橇彩蛋、比 V 召唤、摇一摇借风。分享链接、页面托管、收款、访问统计、访客上传、模板市场。

所以这个文件里没有一行联网代码。打开开发者工具的网络面板，换照片、换音乐、开手势，全程零请求。

## 和线上版的差别

| 功能 | 这个仓库 | [wishsail.com](https://wishsail.com) |
| --- | --- | --- |
| 3D 树、极光、雪、礼物 | 有 | 有 |
| 五种手势 | 有 | 有 |
| 九张照片、本地音乐 | 有 | 有 |
| 九种语言 | 有 | 有 |
| 祝福语自定义、圣诞布置 | 有 | 有 |
| 分享链接、二维码、打开记录 | 没有 | 有 |
| 照片帮你存、链接长期有效 | 没有 | 有 |
| 收款、发票、退款 | 没有 | 有 |
| 彩蛋、节日皮肤、生日模板 | 没有 | 有 |
| 去水印、自定义域名 | 没有 | 有 |

自己用、送朋友、课堂上演示，这个文件够了。想让对方点开一个链接就看到，不用下 36 MB 的东西，那是线上版干的活。

## 改默认内容

`index.html` 没有压缩，能直接读。用编辑器搜下面这些就能改：

| 想改 | 搜 |
| --- | --- |
| 默认收件人 | `demo.recipient` |
| 默认正文 | `demo.message` |
| 默认落款 | `demo.sender` |
| 左上角链接 | `wishsail.com` |
| 默认配色 | `primary:` 和 `accent:` |
| 默认配乐 | `__WISHSail_TRACK__` |

改之前先复制一份，改坏了重新下载就行。

## 许可

个人使用免费：自己玩、送给家人朋友、课堂教学、非营利的公益演示，都不用问，也不用付钱。改颜色、改文案、换照片、去掉署名，随你。

商用不行。把这份代码或它的改动版拿去做付费产品、SaaS、客户交付、模板售卖、带货页面、广告变现，都需要先取得书面授权。发邮件到 support@wishsail.com 说明用途就行。

完整条款见 [LICENSE](LICENSE)。第三方素材各自保留原授权，见 [NOTICE.md](NOTICE.md)，其中默认配乐是 CC BY 3.0，页面里的署名请不要删。

## 隐私

这个文件不联网。祝福语和布置参数在 `localStorage`，照片和音乐在 `IndexedDB`。换设备、换浏览器就是空的。

想清空：浏览器设置里删掉这个文件的站点数据，或者开一个无痕窗口。

Safari 从 `file://` 打开时会拦 IndexedDB，本地音乐和照片刷新后不保留，Chrome 正常。手机端建议走静态托管，用 https 打开。

---

<div align="center">

**[↑ 回到顶部](#wishsail-christmas)**

</div>

# English

A 3D Christmas greeting page in a single HTML file. Double-click it and you have a particle tree you can spin, with your own photos, your own song and your own words on it. It runs without a network connection.

Free for personal use. Commercial use needs permission first.

[GitHub](https://github.com/gatekey666/WishSail-Christmas) · [Gitee](https://gitee.com/gatekey/WishSail-Christmas) · [Make one online](https://wishsail.com)

## How to open it

1. Download [index.html](https://github.com/gatekey666/WishSail-Christmas/releases/download/v1.0.0/wishsail-christmas.html) (36 MB), or take the same file from this repo.
2. Double-click it. Chrome, Edge or Safari.
3. The column on the right is everything: greeting, photos, music, decorations, gestures.

Your name, text, photos and song stay in the browser on your own machine. The first load spends about three seconds gathering particles into the tree, then it types the greeting out.

On a phone, put the file behind static hosting such as GitHub Pages or Cloudflare Pages. Opening a local HTML file straight from the iOS Files app is more trouble than it is worth.

## What it does

The greeting panel edits the recipient, the signature, the message and a short line that floats inside the heart. Six presets, or write your own. Nine interface languages, switchable at any time.

The album takes up to nine JPG, PNG or WebP files, picked or dragged in. Nothing is uploaded. Frames hang on the tree and only appear in Starlight mode, so the tree stays clean when you are just looking at it.

Music starts with Kevin MacLeod's music-box take on Jingle Bells. You can swap in any local file you like. It stays on your machine and comes back next time you open the page.

Decorations: particle count, primary colour, accent colour, number of gifts, number of baubles. Dragging applies immediately.

Five hand gestures, camera required: open palm switches to starlight, a sideways palm spins the tree, two hands make a heart, a fist returns to the tree, thumb and index pinch pulls a frame forward. The model and the inference both run locally. No frame leaves the device.

Everything else: drag to rotate, scroll to zoom, hold for 0.17 s to scatter the particles, hover a frame to bring it closer, click the note to mute, fullscreen.

## Why 36 MB

The hand model is 19 MB, the nine hand-writing fonts are 3.6 MB, the default track is 1.9 MB. All of it is inside the file, which is why gestures still work with the network cable pulled out.

If you do not need gestures, delete the single line starting with `window.__AURORA_ASSETS__=`. The file drops to about 10 MB and the gesture button reports a model load failure. Everything else keeps working.

## What is not here

The sleigh easter egg, the V-sign summon, the phone shake. Share links, hosting, checkout, analytics, visitor uploads, template marketplace.

Which means there is no networking code in the file at all. Open the network panel in devtools and swap photos, swap music, turn on gestures: zero requests.

## Compared with the hosted version

| | This repo | [wishsail.com](https://wishsail.com) |
| --- | --- | --- |
| 3D tree, aurora, snow, gifts | yes | yes |
| Five hand gestures | yes | yes |
| Nine photos, local music | yes | yes |
| Nine languages | yes | yes |
| Custom greeting, decorations | yes | yes |
| Share link, QR code, open tracking | no | yes |
| We store the photos, link stays live | no | yes |
| Checkout, invoices, refunds | no | yes |
| Easter eggs, seasonal skins, birthday template | no | yes |
| No watermark, custom domain | no | yes |

For your own use, for a friend, for a classroom, this file is enough. Making a link that someone can open without downloading 36 MB is what the hosted version is for.

## Changing the defaults

`index.html` is not minified, so you can read and edit it. Search for these:

| To change | Search for |
| --- | --- |
| Default recipient | `demo.recipient` |
| Default message | `demo.message` |
| Default signature | `demo.sender` |
| Link in the top-left badge | `wishsail.com` |
| Default colours | `primary:` and `accent:` |
| Default track | `__WISHSail_TRACK__` |

Copy the file before you edit. If it breaks, download it again.

## Licence

Personal use is free: your own page, a page for family or friends, a classroom, a non-profit demo. No permission needed, no payment. Change the colours, rewrite the copy, swap the photos, remove the credit, all fine.

Commercial use is not. Selling it, shipping it inside a paid product, running it as a service, delivering it to a client, bundling it into a paid template or an ad-funded page: ask first. Email support@wishsail.com with what you have in mind.

Full terms in [LICENSE](LICENSE). Bundled assets keep their own licences, listed in [NOTICE.md](NOTICE.md). The default track is CC BY 3.0, so leave the credit in the music panel alone.

## Privacy

No network. Greeting text and decorations live in `localStorage`, photos and music in `IndexedDB`. Another device or another browser starts empty.

To wipe it, clear the site data for this file in your browser settings, or open it in a private window.

Safari blocks IndexedDB on `file://`, so local music and photos do not survive a reload there. Chrome is fine. On a phone, serve it over https.

---

<div align="center">

**[↑ Back to top](#wishsail-christmas)**

</div>
