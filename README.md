<div align="center">

<img src="preview.jpg" alt="WishSail Christmas 桌面端预览" width="880">

# WishSail Christmas

一个 HTML 文件装下一棵 3D 圣诞树。双击就能打开，填收件人、放九张照片、换一首自己的歌，断网照用。

个人使用免费，商用要先问一声。

[GitHub](https://github.com/gatekey666/WishSail-Christmas) · [Gitee](https://gitee.com/gatekey/WishSail-Christmas) · [在线制作](https://wishsail.com)

**中文** · [English](#english)

</div>

---

## 打开

去 Release 下 [index.html](https://github.com/gatekey666/WishSail-Christmas/releases/download/v1.0.2/index.html)，三十来兆。或者在仓库里点这个文件，一样。

双击。Chrome、Edge、Safari 都行，不用装东西。

头一回打开会看到粒子从四面聚成树，大概三秒，然后字一个一个打出来。想听音乐得先点一下画面，浏览器不让网页自己出声。

名字、正文、照片、歌都存在这台设备的浏览器里，下次打开还是上次的样子。

手机上得放到静态托管上访问，GitHub Pages、Cloudflare Pages 都行。iOS 从「文件」里直接开本地 HTML 会很难受，不推荐。不想折腾托管的，用[我们的在线制作服务](https://wishsail.com)，做完直接给你一条链接。

## 有什么

**祝福语** 改收件人、落款、正文，还有一行浮在心口的小字。六条预设，不够就自己写。九种语言随时换，界面跟着变。

**相册** 最多九张，本地 JPG、PNG、WebP 拖进去就行。照片不上传。相框平时藏着，切到「静待星光」才从树上挂出来——树本身已经够满了，再挂九个框会显得吵。

**音乐** 默认是 Kevin MacLeod 的八音盒版 Jingle Bells，也能换成本地任何一首。选过的会记住。

**圣诞布置** 五个滑杆：粒子数量、主色、点缀色、礼盒数、彩球数。拖着看，松手就留下。

**手势** 要开摄像头，一共五个：张开手掌切星光、手掌横移转树、双手比心、握拳回树、拇指食指捏起相框。识别在这台机器上跑，画面不出设备。模型是打包在文件里的，第一次打开得等进度条走完。

其余的操作不用记：拖动转、滚轮缩放、按住 0.17 秒粒子散开、鼠标靠近相框它会凑过来、点音符静音、全屏。

## 三十多兆花在哪

手势模型 19 MB，九种语言的手写字体 3.6 MB，那首默认的曲子 1.9 MB。都塞进了同一个文件，所以拔了网线手势还能用。

如果你不需要手势，用编辑器搜 `window.__AURORA_ASSETS__=`，把那一整行删掉，文件会掉到十兆出头。点手势会提示模型没加载上，别的一概照常。

## 和线上版比

| 功能 | 这个仓库 | [wishsail.com](https://wishsail.com) |
| --- | --- | --- |
| 3D 树、极光、雪、礼物 | 有 | 有 |
| 五种手势 | 有 | 有 |
| 九张照片、本地音乐 | 有 | 有 |
| 九种语言 | 有 | 有 |
| 祝福语自定义、圣诞布置 | 有 | 有 |
| 分享链接、二维码、打开记录 | 没有 | 有 |
| 照片帮你存、链接长期有效 | 没有 | 有 |
| 彩蛋、节日皮肤、生日模板 | 没有 | 有 |
| 去水印、自定义域名 | 没有 | 有 |

自己留着玩、发给朋友、上课放一下，这个文件够用。想让人点个链接就看见、手机里不用多存三十兆，那得用线上版。

## 改成自己的

`index.html` 没有压缩，记事本能打开。搜这些词，改起来不费劲：

| 想改 | 搜 |
| --- | --- |
| 默认收件人 | `demo.recipient` |
| 默认正文 | `demo.message` |
| 默认落款 | `demo.sender` |
| 左上角那个链接 | `wishsail.com` |
| 默认配色 | `primary:` 和 `accent:` |
| 默认配乐 | `__WISHSail_TRACK__` |

动手前先复制一份。改坏了重新下就行，反正不花钱。

## 许可

[PolyForm Noncommercial License 1.0.0](LICENSE)。

自己用、学习、送人、课堂、公益机构、学校、政府单位，都算非商业，不用问也不用付钱。改颜色、改文案、换照片、把署名去掉，都随你。

拿去卖、做成付费产品的一部分、上架成服务、替客户交付、打包进付费模板、放到带货页或者靠广告赚钱，这些不在授权里。要用就发邮件到 support@wishsail.com，单独谈。

以 [LICENSE](LICENSE) 的英文原文为准，那是 PolyForm 官方全文，末尾多一行 `Required Notice`。文件里带的配乐、字体、手势模型各有各的授权，列在 [NOTICE.md](NOTICE.md)。默认配乐是 CC BY 3.0，音乐面板里那行署名别删。

## 隐私

这个文件不联网。祝福语和布置参数在 `localStorage`，照片和音乐在 `IndexedDB`。换台电脑、换个浏览器，打开就是空的。

想清掉：浏览器设置里删掉这个文件的站点数据，或者开无痕窗口。

Safari 从 `file://` 打开会拦 IndexedDB，本地音乐和照片刷新后不保留，Chrome 没这问题。手机上还是走静态托管、用 https 比较省心。

---

<div align="center">

**[↑ 回到顶部](#wishsail-christmas)**

</div>

# English

A 3D Christmas tree that lives inside one HTML file. Double-click it, put in a name, add nine photos, swap in your own song. Works with the wifi off.

Free to use yourself. Ask first if it is for business.

## Opening it

Grab [index.html](https://github.com/gatekey666/WishSail-Christmas/releases/download/v1.0.2/index.html) from the release, about 36 MB. Or click the same file in this repo.

Double-click. Chrome, Edge or Safari. Nothing to install.

First load spends a few seconds pulling particles into a tree, then types the greeting out. You have to click the page before music plays; browsers do not let a page start on its own.

Names, text, photos and the song stay in that browser on that machine. Open it again and everything is where you left it.

On a phone, serve it from static hosting, GitHub Pages or Cloudflare Pages. Opening a local HTML file from the iOS Files app is painful and not worth it. If hosting sounds like a chore, [make one online](https://wishsail.com) and you get a link to send.

## What is in it

**The greeting.** Recipient, signature, message, plus a short line that floats inside the heart. Six presets if you do not feel like writing. Nine interface languages.

**Photos.** Up to nine, JPG, PNG or WebP, dragged straight in. Nothing is uploaded. The frames stay hidden until you switch to Starlight; the tree is already busy enough without nine rectangles hanging on it.

**Music.** Kevin MacLeod's music-box take on Jingle Bells by default. Swap in any local file. It remembers what you picked.

**Decorations.** Five sliders for particle count, primary colour, accent colour, gifts and baubles.

**Gestures.** Camera required. Open palm switches to starlight, a sideways palm spins the tree, two hands make a heart, a fist goes back to the tree, thumb and index pinch pulls a frame forward. Recognition runs on your machine, frames never leave it. The model is inside the file, so the first run waits for a progress bar.

Everything else is muscle memory: drag to rotate, scroll to zoom, hold for 0.17 s to scatter, hover a frame and it comes closer, click the note to mute, fullscreen.

## Where the 36 MB goes

19 MB of hand model, 3.6 MB of hand-writing fonts for nine languages, 1.9 MB of music. All inside the same file, which is why gestures still work with the cable pulled.

No need for gestures? Search for `window.__AURORA_ASSETS__=` and delete that whole line. The file drops to about ten megabytes. The gesture button will say the model failed to load; the rest is unaffected.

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
| Easter eggs, seasonal skins, birthday template | no | yes |
| No watermark, custom domain | no | yes |

For yourself, for a friend, for a class: this file is enough. Asking someone to tap a link instead of storing 36 MB on their phone is the other thing.

## Making it yours

`index.html` is not minified, so any text editor will do.

| To change | Search for |
| --- | --- |
| Default recipient | `demo.recipient` |
| Default message | `demo.message` |
| Default signature | `demo.sender` |
| The link in the top-left badge | `wishsail.com` |
| Default colours | `primary:` and `accent:` |
| Default track | `__WISHSail_TRACK__` |

Copy the file before you edit. If it breaks, download it again.

## Licence

[PolyForm Noncommercial License 1.0.0](LICENSE).

Your own page, study, a gift for someone, a classroom, a charity, a school, a government body: all noncommercial, no permission needed, no payment. Change the colours, rewrite the copy, swap the photos, drop the credit, all fine.

Selling it, shipping it inside a paid product, running it as a service, delivering it to a client, bundling it into a paid template, an affiliate page or an ad-funded page: not covered. Email support@wishsail.com and we can sort out a licence.

The English text in [LICENSE](LICENSE) is the official PolyForm wording, with one `Required Notice` line at the end. The track, the fonts and the hand model keep their own licences, listed in [NOTICE.md](NOTICE.md). The default track is CC BY 3.0, so leave the credit in the music panel where it is.

## Privacy

No network. Text and decoration settings live in `localStorage`, photos and music in `IndexedDB`. Another machine, another browser, an empty page.

To wipe it, clear the site data for this file, or open it in a private window.

Safari blocks IndexedDB on `file://`, so local music and photos do not survive a reload there. Chrome is fine. On a phone, serving it over https is the smoother path.

---

<div align="center">

**[↑ Back to top](#wishsail-christmas)**

</div>
