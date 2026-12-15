<h1 align="center">摄影佬人格测试 - PhotoMBTI</h1>

测试网站：[PhotoMBTI](https://photombti.dpdns.org)

**此测试受SBTI启发，在此给出项目链接（可能非官方）：[SBTI 测试（镜像）](https://github.com/UnluckyNinja/SBTI-test)**

*主要图一乐，大部分内容由AI生成，经本人小改，如有不妥当之处，欢迎批评指导。*

一个基于 React + Vite 的趣味人格测试应用。  
通过 20 道摄影相关选择题，输出 20 种“摄影圈人格”中的一种结果。

和摄影搭子约拍歇脚、在器材群里互相调侃，或者想随手测测自己偏哪一派时，直接打开网页就能开始——无需注册或安装，花一两分钟答完 20 道摄影日常单选，就能拿到一张带专属配色与吐槽画像的结果卡。

<p align="center">
  <img src="docs/screenshots/demo.gif" width="740" alt="PhotoMBTI 测试流程演示：从首页开始，完成 20 道摄影偏好单选，最终生成「索尼风光佬」结果卡并触发分享提示">
</p>

动图演示了一次完整的作答流程：进入[测试首页](docs/screenshots/home.png)点击 **开始测试**，顺着 20 道题选出最贴近自己的习惯，答完即可揭晓结果。点击 **炫耀结果** 会弹出提示气泡，方便直接截图发给摄影搭子或群聊互晒。

## 功能概览
- 20 题单选测试，覆盖街拍、风光、人像、视频、器材等常见摄影偏好。
- 20 个人格结果卡，包含名称、副标题和描述。
- 结果判定采用标准化评分，降低题库覆盖差异造成的天然偏置。
- 保留题目与人格文案风格，优先保证“作答倾向 -> 结果”逻辑一致性。

题目全部围绕摄影人的日常习惯展开：周末出门去哪拍、挑镜头最不肯妥协的参数、后期习惯、路上偶遇同行第一眼看什么、怎么看待画面噪点，以及硬盘里存得最多的是什么。顶部进度条会实时更新当前题号，选中选项即时高亮，随时可以点 **上一题** 回去改选。

<p align="center">
  <a href="docs/screenshots/home.png"><img src="docs/screenshots/home.png" width="48%" alt="PhotoMBTI 暗色风格的测试首页"></a>
  <a href="docs/screenshots/quiz.png"><img src="docs/screenshots/quiz.png" width="48%" alt="第 4 题答题界面，显示进度条、选项高亮与上一题/下一题导航"></a>
</p>

答完第 20 题后，应用会根据整套作答倾向匹配 20 种摄影圈人格之一——比如偏爱咖啡馆与胶片模拟直出的 **富士滤镜党**、扛着长焦大炮在野外蹲守的 **尼康打鸟佬**、把机身当工艺品擦拭的 **徕卡抚摸党**，此外还有索尼拍妹佬、索尼风光佬、佳能老法师、理光扫街侠、松下视频佬、哈苏中画幅巨佬等流派。每种人格都有独立的主题渐变配色、图标与玩梗文案；想换一套思路重测，点 **再测一次** 即可重新开始。

<p align="center">
  <a href="docs/screenshots/results/fuji_hipster.png"><img src="docs/screenshots/results/fuji_hipster.png" width="31%" alt="「富士滤镜党」人格结果卡"></a>
  <a href="docs/screenshots/results/nikon_bird.png"><img src="docs/screenshots/results/nikon_bird.png" width="31%" alt="「尼康打鸟佬」人格结果卡"></a>
  <a href="docs/screenshots/results/leica_rich.png"><img src="docs/screenshots/results/leica_rich.png" width="31%" alt="「徕卡抚摸党」人格结果卡"></a>
</p>

<details>
<summary>展开查看全部 20 种人格结果卡图鉴（点击单卡可看原图）</summary>

<p align="center">
  <a href="docs/screenshots/results/fuji_hipster.png"><img src="docs/screenshots/results/fuji_hipster.png" width="23.5%" alt="富士滤镜党"></a>
  <a href="docs/screenshots/results/nikon_bird.png"><img src="docs/screenshots/results/nikon_bird.png" width="23.5%" alt="尼康打鸟佬"></a>
  <a href="docs/screenshots/results/leica_rich.png"><img src="docs/screenshots/results/leica_rich.png" width="23.5%" alt="徕卡抚摸党"></a>
  <a href="docs/screenshots/results/sony_landscape.png"><img src="docs/screenshots/results/sony_landscape.png" width="23.5%" alt="索尼风光佬"></a>
</p>

<p align="center">
  <a href="docs/screenshots/results/sony_portrait.png"><img src="docs/screenshots/results/sony_portrait.png" width="23.5%" alt="索尼拍妹佬"></a>
  <a href="docs/screenshots/results/panasonic_video.png"><img src="docs/screenshots/results/panasonic_video.png" width="23.5%" alt="松下视频佬"></a>
  <a href="docs/screenshots/results/hasselblad_medium.png"><img src="docs/screenshots/results/hasselblad_medium.png" width="23.5%" alt="哈苏中画幅巨佬"></a>
  <a href="docs/screenshots/results/ricoh_street.png"><img src="docs/screenshots/results/ricoh_street.png" width="23.5%" alt="理光扫街侠"></a>
</p>

<p align="center">
  <a href="docs/screenshots/results/canon_master.png"><img src="docs/screenshots/results/canon_master.png" width="23.5%" alt="佳能老法师"></a>
  <a href="docs/screenshots/results/zeiss_manual.png"><img src="docs/screenshots/results/zeiss_manual.png" width="23.5%" alt="蔡司光学信徒"></a>
  <a href="docs/screenshots/results/fuji_street.png"><img src="docs/screenshots/results/fuji_street.png" width="23.5%" alt="富士街头诗人"></a>
  <a href="docs/screenshots/results/film_classic.png"><img src="docs/screenshots/results/film_classic.png" width="23.5%" alt="银盐胶片信徒"></a>
</p>

<p align="center">
  <a href="docs/screenshots/results/canon_portrait.png"><img src="docs/screenshots/results/canon_portrait.png" width="23.5%" alt="佳能人像甜妹控"></a>
  <a href="docs/screenshots/results/dji_aerial.png"><img src="docs/screenshots/results/dji_aerial.png" width="23.5%" alt="大疆上帝视角"></a>
  <a href="docs/screenshots/results/nikon_landscape.png"><img src="docs/screenshots/results/nikon_landscape.png" width="23.5%" alt="尼康风光铁汉"></a>
  <a href="docs/screenshots/results/pentax_soul.png"><img src="docs/screenshots/results/pentax_soul.png" width="23.5%" alt="宾得灵魂画师"></a>
</p>

<p align="center">
  <a href="docs/screenshots/results/sony_macro.png"><img src="docs/screenshots/results/sony_macro.png" width="23.5%" alt="索尼微距数毛党"></a>
  <a href="docs/screenshots/results/olympus_travel.png"><img src="docs/screenshots/results/olympus_travel.png" width="23.5%" alt="奥巴旅行特工"></a>
  <a href="docs/screenshots/results/iphone_pro.png"><img src="docs/screenshots/results/iphone_pro.png" width="23.5%" alt="手机摄影艺术家"></a>
  <a href="docs/screenshots/results/sigma_sharp.png"><img src="docs/screenshots/results/sigma_sharp.png" width="23.5%" alt="适马健身器材党"></a>
</p>

</details>

## 技术栈
- React 19
- TypeScript
- Vite
- Tailwind CSS 4
- Motion

## 评分与结果判定
结果判定公式：

`adjustedScore = ((rawScore - expectedScore) / stdDev) * sqrt(coverage / totalQuestions) + supportRatio * 0.25`

并列决胜规则：

`rawScore > hitCount > id字典序`
