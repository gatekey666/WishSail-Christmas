<div align="center">

<img src="preview.jpg" alt="WishSail Christmas 桌面端预览" width="880">

# WishSail Christmas

整棵 3D 圣诞树都塞在一个 HTML 文件里。下载下来双击打开，填收件人，照片和歌换成本地的，断网也能用。

自己用不花钱，拿去卖或者做付费产品之前，先写信问我们。

[GitHub](https://github.com/gatekey666/WishSail-Christmas) · [Gitee](https://gitee.com/gatekey/WishSail-Christmas) · [在线制作](https://wishsail.com)

**中文** · [English](#english)

</div>

---

## 打开

去 Release 下拿 [index.html](https://github.com/gatekey666/WishSail-Christmas/releases/download/v1.0.2/index.html)，三十多兆。仓库里这个文件也一样。

双击就行。Chrome、Edge、Safari 都能开，不用装东西。

第一次打开，粒子从四面凑过来聚成一棵树，大概三秒，接着祝福语一个字一个字打出来。音乐要先点一下画面才响，浏览器不让网页自己出声。

填的名字、正文、照片和歌，都存在这台机器的浏览器里，下次打开原样还在。

手机上别从 iOS「文件」里直接开，体验很差。要在手机上看，得找个静态托管放上去，GitHub Pages、Cloudflare Pages 都行。嫌折腾的，直接用 [wishsail.com](https://wishsail.com) 在线做，做完拿链接发人。

## 有什么

**祝福语** 收件人、落款、正文都能改，心口还能挂一行小字。内置六条，不够自己写。界面九种语言，跟着切换。

**相册** 最多九张，JPG、PNG、WebP 拖进去就行，照片不上传。相框平时藏着，切到「静待星光」才挂到树上。树已经够满了，再挂九个框看着乱。

**音乐** 默认是 Kevin MacLeod 的八音盒版 Jingle Bells，也能换成本地任意一首，选过的会记住。

**圣诞布置** 五个滑杆：粒子数量、主色、点缀色、礼盒数、彩球数。拖动时实时看效果，松手留下。

**手势** 要用摄像头，一共五个：张开手掌切星光，手掌横移转树，双手比心，握拳回到树，拇指食指捏起相框。识别在本机完成，画面不离开这台设备。模型打进了文件里，第一次打开要等进度条走完。

其余操作：拖动转视角，滚轮缩放，按住 0.17 秒粒子散开，鼠标凑近相框它会过来，点音符静音，还有全屏。

## 三十多兆花在哪

手势模型 19 MB，九种语言的手写字体 3.6 MB，默认曲子 1.9 MB。都打进同一个文件，所以拔了网线手势照样能用。

不需要手势的话，编辑器里搜 `window.__AURORA_ASSETS__=`，把整行删掉，文件能压到十兆出头。点手势会提示模型没加载上，其余功能照常。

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

自己留着玩、发朋友、上课投屏，这个文件够了。想发给别人点链接就能看、又不想让对方手机里存三十兆，那就用线上版。

## 改成自己的

`index.html` 没压缩，记事本就能打开。搜下面这些词改：

| 想改 | 搜 |
| --- | --- |
| 默认收件人 | `demo.recipient` |
| 默认正文 | `demo.message` |
| 默认落款 | `demo.sender` |
| 左上角那个链接 | `wishsail.com` |
| 默认配色 | `primary:` 和 `accent:` |
| 默认配乐 | `__WISHSail_TRACK__` |

改之前先复制一份。改坏了重新下载就行，不花钱。

## 许可

[PolyForm Noncommercial License 1.0.0](LICENSE)。

自己用、学习、送人、课堂、公益、学校、政府单位，都算非商业，不用申请也不用付费。改颜色、改文案、换照片、去掉署名，都可以。

卖钱、塞进付费产品、做成服务交付、给客户交付、打包进付费模板、挂带货页或者靠广告变现，不在授权范围内。要用就发邮件到 support@wishsail.com 单独谈。

以 [LICENSE](LICENSE) 里的英文原文为准，那是 PolyForm 官方全文，末尾多一行 `Required Notice`。配乐、字体、手势模型各自的授权列在 [NOTICE.md](NOTICE.md)。默认配乐是 CC BY 3.0，音乐面板里那行署名别删。

## 隐私

这个文件不联网。祝福语和布置参数存在 `localStorage`，照片和音乐存在 `IndexedDB`。换台机器或者换浏览器打开，就是空白的。

想清掉：浏览器设置里删这个文件的站点数据，或者用无痕窗口打开。

Safari 从 `file://` 打开会拦 IndexedDB，本地音乐和照片刷新后留不住，Chrome 没这问题。手机上还是找托管走 https 省心。

---

<div align="center">

**[↑ 回到顶部](#wishsail-christmas)**

</div>

# English

The whole 3D Christmas tree sits in one HTML file. Download it, double-click, type a recipient, add your own photos and song. No internet needed.

Free for personal use. Ask before using it commercially.

## Opening it

Get [index.html](https://github.com/gatekey666/WishSail-Christmas/releases/download/v1.0.2/index.html) from the release, about 36 MB. The same file is in this repo.

Double-click. Chrome, Edge or Safari, nothing to install.

On first load, particles drift in and form the tree in about three seconds, then the greeting types itself out. Click the page once before music plays; browsers won't start a page on its own.

Names, text, photos and the song stay in the browser on this machine. Open it again and they're still there.

On a phone, don't open the file straight from iOS Files, it's painful. Serve it from static hosting, GitHub Pages or Cloudflare Pages. If that sounds like too much, [make one online](https://wishsail.com) and send the link.

## What is in it

**The greeting.** Change recipient, signature and message, plus a short line inside the heart. Six presets; write your own if none fit. Nine interface languages.

**Photos.** Up to nine, JPG, PNG or WebP, dragged in directly. Nothing gets uploaded. Frames stay hidden until you switch to Starlight; the tree already looks busy without nine boxes on it.

**Music.** Kevin MacLeod's music-box Jingle Bells by default. Swap in any local file, and it remembers.

**Decorations.** Five sliders: particle count, primary colour, accent colour, gifts, baubles. Drag to try, release to keep.

**Gestures.** Needs the camera. Five total: open palm for starlight, sideways palm to spin the tree, two hands for a heart, fist back to the tree, pinch thumb and index for a frame. Recognition runs on this machine; the footage never leaves it. The model is bundled in the file, so the first run waits on a progress bar.

Everything else: drag to rotate, scroll to zoom, hold 0.17 s to scatter, hover a frame and it moves closer, click the note to mute, fullscreen.

## Where the 36 MB goes

19 MB hand model, 3.6 MB handwriting fonts for nine languages, 1.9 MB default track. All packed in one file, so gestures still work unplugged.

Skip gestures? Search `window.__AURORA_ASSETS__=` and delete the whole line; the file drops to about ten megabytes. The gesture button says the model failed to load, everything else works.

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

For yourself, a friend, or a class, this file does the job. If you'd rather send a link than have people store 36 MB on their phone, that's the hosted version.

## Making it yours

`index.html` is not minified; any text editor opens it.

| To change | Search for |
| --- | --- |
| Default recipient | `demo.recipient` |
| Default message | `demo.message` |
| Default signature | `demo.sender` |
| The link in the top-left badge | `wishsail.com` |
| Default colours | `primary:` and `accent:` |
| Default track | `__WISHSail_TRACK__` |

Copy the file before editing. If it breaks, download again.

## Licence

[PolyForm Noncommercial License 1.0.0](LICENSE).

Personal use, study, gifts, classroom, charity, school, government: all noncommercial, no permission or payment needed. Change colours, rewrite copy, swap photos, drop the credit, all fine.

Selling it, putting it in a paid product, running it as a service, delivering it to a client, bundling it into a paid template, an affiliate or ad-funded page: not covered. Email support@wishsail.com to discuss a licence.

The English LICENSE text is the official PolyForm wording, with one `Required Notice` line at the end. Track, fonts and hand model keep their own licences, listed in [NOTICE.md](NOTICE.md). The default track is CC BY 3.0, keep its credit in the music panel.

## Privacy

No network requests. Greeting and decoration settings go to `localStorage`, photos and music to `IndexedDB`. Another machine, another browser: empty page.

To wipe it, clear this file's site data in browser settings, or open in a private window.

Safari blocks IndexedDB over `file://`, so local music and photos don't survive a reload there; Chrome is fine. On a phone, hosting over https is easier.

---

<div align="center">

**[↑ Back to top](#wishsail-christmas)**

</div>
