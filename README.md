# dsh-pet-gemini-v3 🐾

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-v3.0.1-7c3aed">
  <img alt="animations" src="https://img.shields.io/badge/animations-69%20VP9--Alpha-ec4899">
  <img alt="code license" src="https://img.shields.io/badge/code-MIT-blue">
  <img alt="asset license" src="https://img.shields.io/badge/assets-CC%20BY--NC--SA%204.0-orange">
  <a href="https://github.com/PC2005-cloud/dsh-pet"><img alt="powered by dsh-pet" src="https://img.shields.io/badge/for-PC2005--cloud%2Fdsh--pet-4C8DF6"></a>
</p>

基于 [**`PC2005-cloud/dsh-pet`**](https://github.com/PC2005-cloud/dsh-pet) 的 **`Gemini`（1.8 头身紫发异色瞳猫娘）桌面宠物扩展包——v3 精修极简版（69 组透明动画）**，由 **`thiuain`** 独立制作与维护。

设计上刻意淡化早期重光效与“盯着屏幕营业”的挂件感，主打极简低特效风格，把动作重心收回她自己的桌面小沙盒世界（小动作、玩耍、吃什么、时节、3 条碎碎念、3 种步态、6 档工作状态与 3 段睡眠接力），默认落位屏幕右下角，可与官方 `DeepSeek` 大肥鱼及多只桌宠同屏共存。

---

## 版本状态与演进

| 版本 | 状态 | 核心改动 |
| --- | --- | --- |
| **`v3.0.1`（当前）** | ✅ 极简完整版 | 升级双轨许可反向排除声明（代码 MIT 严格排除素材目录）与英中双语素材协议；重写同步器保护用户自定义配置及自备动画不被覆盖/误删；新增 `screenshots.json` 并校准包版本兼容性声明 |
| `v3.0.0` | 已归档 | 大幅弱化早期光雾粒子，扩充至 **69 组**极简低特效动画，全面去除动画菜单数字尾标，重写沙盒原住民台词并把日常随机池与点按回应拆分（其中 `小动作-被吓一跳小炸毛` 在小动作与点击池共用） |
| `v2.0` | 已迭代 | 扩充四大随机动作池（小动作/玩耍/吃什么/时节），剔除部分高光特效 |
| `v1.0` | 已迭代 | 对齐官方 `dsh-pet` 1.8 头身比例与空间地平线锚点 |

---

## 快速安装

> **前置要求**：需先安装 [**`PC2005-cloud/dsh-pet`**](https://github.com/PC2005-cloud/dsh-pet)（负责提供桌宠渲染与状态机引擎，本扩展包通过 `dsh.bundle` 自动同步资产至 `$DSH_HOME/dsh-pet/pet/`）。

### 方式一：作为 DSH 插件一键安装（推荐）

```bash
# 1. 若尚未安装主引擎 dsh-pet：
dsh plugin --profile web add dsh-pet

# 2. 安装本扩展包（npm 发布后直接填包名；GitHub 安装填 github:thiuain/dsh-pet-gemini-v3）
dsh plugin --profile web add github:thiuain/dsh-pet-gemini-v3
```

桌面端将 `--profile web` 改为 `--profile desktop`。安装后**重启 DSH** 生效。

> - 若使用 npm 安装发布未满 24 小时的版本，请在命令末尾显式指定版本号（如 `dsh plugin --profile web add dsh-pet-gemini-v3@3.0.1`），避免 pnpm 跳过 24 小时内新发布的版本；也可从 [GitHub Releases](https://github.com/thiuain/dsh-pet-gemini-v3/releases/latest) 下载 `.tgz` 进行本地安装。
> - **升级安全保护**：插件同步器仅管理本包释放的 `.webm` / `.mov` 文件，不会删除用户自制动画，也不会覆盖用户已修改过的 `gemini-config.jsonc`（检测到自定义修改时会将新版默认配置另存为 `gemini-config.default.jsonc`）。
> - **跨平台格式说明**：本包内置 `640×360` VP9-Alpha `.webm` 透明动画，原生支持 Windows / Linux 与 Chromium / Electron；macOS Safari/WebKit 如需 HEVC `.mov` 可按上游 `dsh-pet` 指南另行转码放入 `gemini-animation/mov/`。

### 方式二：手动放入 `pet/` 目录

下载仓库或 Release 压缩包，将 `pet/` 内的以下全部内容复制到 `$DSH_HOME/dsh-pet/pet/` 后刷新页面或重启 DSH：
- `gemini-config.jsonc`
- `gemini-animation/`（69 个 `.webm` 平铺放置）
- `gemini-avatar.png`、`gemini-character.png`、空目录 `gemini-memes/`

---

## 运行效果

在 DeepSeek Harness Web 界面中与 `DeepSeek` 大肥鱼及 `GPT` 同屏运行的效果：

<p>
  <img src="screenshots/running-1.png" width="380" alt="Gemini 与 DeepSeek 大肥鱼、GPT 三宠同屏亮相" title="Gemini 与 DeepSeek 大肥鱼、GPT 三宠同屏亮相">
  <img src="screenshots/running-2.png" width="380" alt="Gemini 桌宠露脸与「玩耍」无尾标菜单实拍" title="Gemini 桌宠露脸与「玩耍」无尾标菜单实拍">
</p>

---

## 效果预览

全部动画（`640×360` VP9-alpha 为插件实际播放资源；以下 GIF 为 `220px` 宽 `12fps` 透明预览图，文件名采用纯拼音便于跨平台渲染）：

**待机 / 转向**

<p>
  <img src="preview/daiji-maoer-leida.gif" width="160" alt="待机-猫耳雷达微颤" title="待机-猫耳雷达微颤">
  <img src="preview/yidong-maobu-zhuanshen.gif" width="160" alt="移动-猫步灵巧转身" title="移动-猫步灵巧转身">
</p>

**移动**

<p>
  <img src="preview/yidong-xie-yuanqi-maobu.gif" width="160" alt="移动-斜向元气猫步" title="移动-斜向元气猫步">
  <img src="preview/yidong-xie-qingyue.gif" width="160" alt="移动-斜向小步轻跃" title="移动-斜向小步轻跃">
  <img src="preview/yidong-xie-duobu.gif" width="160" alt="移动-斜向优雅踱步" title="移动-斜向优雅踱步">
</p>

**小动作**

<p>
  <img src="preview/xiaodongzuo-yuandi-qtanbeng.gif" width="160" alt="小动作-原地压缩Q弹蹦" title="小动作-原地压缩Q弹蹦">
  <img src="preview/xiaodongzuo-yuandi-qiaopingmu.gif" width="160" alt="小动作-原地敲屏幕" title="小动作-原地敲屏幕">
  <img src="preview/xiaodongzuo-haqian-liantian.gif" width="160" alt="小动作-哈欠连天" title="小动作-哈欠连天">
  <img src="preview/xiaodongzuo-youxian-hengge.gif" width="160" alt="小动作-悠闲哼歌晃脚" title="小动作-悠闲哼歌晃脚">
  <img src="preview/xiaodongzuo-dakeshui-jingxing.gif" width="160" alt="小动作-打瞌睡惊醒" title="小动作-打瞌睡惊醒">
  <img src="preview/xiaodongzuo-tuosai-fadai.gif" width="160" alt="小动作-托腮发呆" title="小动作-托腮发呆">
  <img src="preview/xiaodongzuo-zhaojingzi-faka.gif" width="160" alt="小动作-照小圆镜整理发卡" title="小动作-照小圆镜整理发卡">
  <img src="preview/xiaodongzuo-beixiayitiao-zhamao.gif" width="160" alt="小动作-被吓一跳小炸毛" title="小动作-被吓一跳小炸毛">
  <img src="preview/xiaodongzuo-chaoda-shenlanyao.gif" width="160" alt="小动作-超大伸懒腰" title="小动作-超大伸懒腰">
  <img src="preview/xiaodongzuo-zhuizhua-weiba.gif" width="160" alt="小动作-追抓自己尾巴" title="小动作-追抓自己尾巴">
</p>

**玩耍**

<p>
  <img src="preview/wanshua-sanqiu-paojie.gif" width="160" alt="玩耍-三球杂耍抛接" title="玩耍-三球杂耍抛接">
  <img src="preview/wanshua-zhuanxin-mofang.gif" width="160" alt="玩耍-专心玩魔方" title="玩耍-专心玩魔方">
  <img src="preview/wanshua-chui-qiqiu.gif" width="160" alt="玩耍-吹粉红气球" title="玩耍-吹粉红气球">
  <img src="preview/wanshua-dai-erji-yaobai.gif" width="160" alt="玩耍-戴耳机听歌摇摆" title="玩耍-戴耳机听歌摇摆">
  <img src="preview/wanshua-shouhuiben-tuya.gif" width="160" alt="玩耍-手绘本涂鸦" title="玩耍-手绘本涂鸦">
  <img src="preview/wanshua-da-zhangji-qiji.gif" width="160" alt="玩耍-打掌机气急败坏" title="玩耍-打掌机气急败坏">
  <img src="preview/wanshua-pai-maoxianqiu.gif" width="160" alt="玩耍-拍毛线球玩" title="玩耍-拍毛线球玩">
  <img src="preview/wanshua-yao-tuanshan-naliang.gif" width="160" alt="玩耍-摇小团扇纳凉" title="玩耍-摇小团扇纳凉">
  <img src="preview/wanshua-kan-manhua-xiao.gif" width="160" alt="玩耍-看漫画咯咯笑" title="玩耍-看漫画咯咯笑">
  <img src="preview/wanshua-qingkuai-zhaiwu.gif" width="160" alt="玩耍-轻快摇摆宅舞" title="玩耍-轻快摇摆宅舞">
</p>

**吃什么**

<p>
  <img src="preview/chishenme-caomei-dafu.gif" width="160" alt="吃什么-咬草莓大福" title="吃什么-咬草莓大福">
  <img src="preview/chishenme-bingtanghulu.gif" width="160" alt="吃什么-啃冰糖葫芦" title="吃什么-啃冰糖葫芦">
  <img src="preview/chishenme-maozhua-bingbang.gif" width="160" alt="吃什么-啃猫爪冰棒" title="吃什么-啃猫爪冰棒">
  <img src="preview/chishenme-dakou-xigua.gif" width="160" alt="吃什么-大口啃红瓤西瓜" title="吃什么-大口啃红瓤西瓜">
  <img src="preview/chishenme-zhenzhu-naicha.gif" width="160" alt="吃什么-抱杯嗦珍珠奶茶" title="吃什么-抱杯嗦珍珠奶茶">
  <img src="preview/chishenme-touchi-shupian.gif" width="160" alt="吃什么-抱袋偷吃薯片" title="吃什么-抱袋偷吃薯片">
  <img src="preview/chishenme-paomian-xiliu.gif" width="160" alt="吃什么-捧热泡面吸溜" title="吃什么-捧热泡面吸溜">
  <img src="preview/chishenme-sanwenyu-fan.gif" width="160" alt="吃什么-捧碗吃三文鱼饭" title="吃什么-捧碗吃三文鱼饭">
  <img src="preview/caidan-touwei-xiaoyugan.gif" width="160" alt="彩蛋-投喂小鱼干" title="彩蛋-投喂小鱼干">
</p>

**时节**

<p>
  <img src="preview/shijie-zhongqiu-yuebing.gif" width="160" alt="时节-中秋抱月饼赏月" title="时节-中秋抱月饼赏月">
  <img src="preview/shijie-duanwu-zongzi.gif" width="160" alt="时节-端午啃糯米粽" title="时节-端午啃糯米粽">
  <img src="preview/shijie-chunjie-hongbao.gif" width="160" alt="时节-春节捧红包拜年" title="时节-春节捧红包拜年">
  <img src="preview/shijie-chunjie-xiefu.gif" width="160" alt="时节-春节举小毛笔写福" title="时节-春节举小毛笔写福">
  <img src="preview/shijie-qiuri-fengye.gif" width="160" alt="时节-秋日抖落小枫叶" title="时节-秋日抖落小枫叶">
  <img src="preview/shijie-dongri-nuanshoubao.gif" width="160" alt="时节-冬日抱暖手宝" title="时节-冬日抱暖手宝">
  <img src="preview/shijie-wansheng-nanguadeng.gif" width="160" alt="时节-万圣提小南瓜灯" title="时节-万圣提小南瓜灯">
  <img src="preview/shijie-shengdan-yaoling.gif" width="160" alt="时节-圣诞戴小红帽摇铃" title="时节-圣诞戴小红帽摇铃">
</p>

**点击回应**（点按交互池还混有小炸毛与点头打招呼）

<p>
  <img src="preview/dianji-shuangye-wink.gif" width="160" alt="点击-比双耶Wink" title="点击-比双耶Wink">
  <img src="preview/dianji-cainai-cengceng.gif" width="160" alt="点击-踩奶蹭蹭" title="点击-踩奶蹭蹭">
  <img src="preview/dianji-haixiu-wulian.gif" width="160" alt="点击-害羞捂脸" title="点击-害羞捂脸">
  <img src="preview/dianji-naoyang-xiao.gif" width="160" alt="点击-挠痒咯咯笑" title="点击-挠痒咯咯笑">
  <img src="preview/hudong-haqi-zhamaopu.gif" width="160" alt="互动-哈气炸毛扑" title="互动-哈气炸毛扑">
</p>

**拖拽 / 碰撞**

<p>
  <img src="preview/wuli-houjing-beilin.gif" width="160" alt="物理-后颈被拎炸毛" title="物理-后颈被拎炸毛">
  <img src="preview/wuli-zhuangqiang-touyun.gif" width="160" alt="物理-撞墙头晕冒星" title="物理-撞墙头晕冒星">
</p>

**余额事件**（按额度满溢 → 告急 → 空空）

<p>
  <img src="preview/yue-xingguan-manyi.gif" width="160" alt="余额-星罐满溢" title="余额-星罐满溢">
  <img src="preview/yue-xingguan-fengying.gif" width="160" alt="余额-星罐丰盈" title="余额-星罐丰盈">
  <img src="preview/yue-xingguan-banman.gif" width="160" alt="余额-星罐半满" title="余额-星罐半满">
  <img src="preview/yue-xingguan-jiandi.gif" width="160" alt="余额-星罐见底" title="余额-星罐见底">
  <img src="preview/yue-xingguan-gaoji.gif" width="160" alt="余额-星罐告急" title="余额-星罐告急">
  <img src="preview/yue-xingguan-kongkong.gif" width="160" alt="余额-星罐空空" title="余额-星罐空空">
</p>

**碎碎念说话动画**（碎碎念 / 对话回复触发，随机抽 1 段）

<p>
  <img src="preview/suisuinian-maoer-yaohuang.gif" width="160" alt="碎碎念-猫耳摇晃" title="碎碎念-猫耳摇晃">
  <img src="preview/suisuinian-tuosai-nannan.gif" width="160" alt="碎碎念-托腮喃喃" title="碎碎念-托腮喃喃">
  <img src="preview/suisuinian-bihua-jiangjie.gif" width="160" alt="碎碎念-比划讲解" title="碎碎念-比划讲解">
</p>

**工作状态动画**（跟随 DSH 会话事件，六档：思考 / 忙碌点按 / 整理归档 / 等待 / 完工庆祝 / 出错）

<p>
  <img src="preview/gongzuo-maoer-sikao.gif" width="160" alt="工作-猫耳竖直思考" title="工作-猫耳竖直思考">
  <img src="preview/gongzuo-pingban-dianan.gif" width="160" alt="工作-极简平板点按" title="工作-极简平板点按">
  <img src="preview/gongzuo-zhengli-biji.gif" width="160" alt="工作-整理笔记归档" title="工作-整理笔记归档">
  <img src="preview/gongzuo-baomaoxianqiu-dengdai.gif" width="160" alt="工作-抱毛线球等待" title="工作-抱毛线球等待">
  <img src="preview/gongzuo-queyue-qingzhu.gif" width="160" alt="工作-雀跃双耶庆祝" title="工作-雀跃双耶庆祝">
  <img src="preview/gongzuo-gongbei-baocuo.gif" width="160" alt="工作-弓背哈气报错" title="工作-弓背哈气报错">
</p>

**睡觉**（右键「睡觉」或鼠标停上去按 `Z`；睡着时点一下叫醒）

<p>
  <img src="preview/shuijiao-kaishi.gif" width="160" alt="睡觉-开始" title="睡觉-开始">
  <img src="preview/shuijiao-xunhuan.gif" width="160" alt="睡觉-循环" title="睡觉-循环">
  <img src="preview/shuijiao-qilai.gif" width="160" alt="睡觉-起来" title="睡觉-起来">
</p>

**点击招呼与告别**（仅点击回应触发，不进日常随机池）

<p>
  <img src="preview/xitong-yuanqi-bengchu.gif" width="160" alt="系统-元气蹦出" title="系统-元气蹦出">
  <img src="preview/xitong-huishou-baibai.gif" width="160" alt="系统-挥手拜拜" title="系统-挥手拜拜">
</p>

> 注：动画为透明背景；GIF 预览中透明部分显示为页面底色，实际 `.webm` 播放为真透明。

---

## 许可、署名与免责

- **双轨许可与反向排除（重要）**：详见 [**`LICENSING.md`**](LICENSING.md)。根目录 [`LICENSE`](LICENSE)（MIT）**仅适用于** `index.js` 等同步代码与配置文件，**明确排除** `pet/`、`preview/`、`assets/`、`screenshots/` 下的所有视觉、音频与角色文案资产。
- **动画与图像素材许可**：[**`LICENSE-ASSETS`**](LICENSE-ASSETS)（**CC BY-NC-SA 4.0** · 署名 `thiuain` · **严格禁止商用** · 相同方式共享，涵盖上述四目录内包括但不限于 `.webm` / `.mov` / `.gif` / `.png` / `.webp` / `.jpg` / `.mp3` / `.wav` / `.ogg` 与角色台词配置）。
- **作者与归属说明**：本包 Q 版动画制作、配置台词与插件代码由 **`thiuain`** 独立制作与维护；前置桌宠引擎致谢 [**`PC2005-cloud/dsh-pet`**](https://github.com/PC2005-cloud/dsh-pet)（代码 MIT，未夹带上游大肥鱼素材），详尽声明见 [**`ATTRIBUTIONS.md`**](ATTRIBUTIONS.md)。
- **商标与粉丝二创免责**：`Gemini` 商标归 Google LLC 所有；本作品为非官方非商业粉丝二创。若任何原作者或权利方认为有内容不妥，请提 Issue，我们将第一时间配合处理或移除。
