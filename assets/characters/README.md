# FrameFlow 角色素材库 v1.0

[返回项目](../../README.md) · [下载页](https://github.com/17lijunyi/FrameFlow/releases/tag/characters-v1.0) · [SHA-256 校验值](https://github.com/17lijunyi/FrameFlow/releases/download/characters-v1.0/SHA256SUMS.txt)

这里展示 44 组角色造型的肖像。每张肖像下方标注了造型名称和收录张数，例如「35 / 36」代表该造型提供 35 张原图。相同角色的不同服装和造型分组展示。

点击下载链接获取 ZIP，解压后打开 `目录.txt`，再按角色和图片类型查找。完整套图包含九类参考：全身多视角、剪影、表情、微表情、头部角度、肖像、姿态、服饰和手部动作。

## 01　时尚写真 · 完整套图 · 第 1 部分

[下载 ZIP · 291.8 MiB](https://github.com/17lijunyi/FrameFlow/releases/download/characters-v1.0/FrameFlow-fashion-full-part1.zip)　完整套图共 15 组，分为三个独立 ZIP，每个 5 组、180 张；本包 5 组造型，共 180 张原图。

![乔晚柠 · 薄荷银线、叶晴岚 · 青色街拍、夏予桐 · 黑白光影、宋沐宁 · 薄荷弧光、林月 · 粉灰节奏](fashion-full-1.jpg)

## 02　时尚写真 · 完整套图 · 第 2 部分

[下载 ZIP · 296.0 MiB](https://github.com/17lijunyi/FrameFlow/releases/download/characters-v1.0/FrameFlow-fashion-full-part2.zip)　本包 5 组造型，共 180 张原图。

![林知夏 · 墨色曲线、林雨欣 · 玫瑰柔光、江青澜 · 青色棱线、沈绛宁 · 绛红序曲、温予棠 · 暖砂光泽](fashion-full-2.jpg)

## 03　时尚写真 · 完整套图 · 第 3 部分

[下载 ZIP · 286.2 MiB](https://github.com/17lijunyi/FrameFlow/releases/download/characters-v1.0/FrameFlow-fashion-full-part3.zip)　本包 5 组造型，共 180 张原图。

![白若梨 · 珍珠黑白、许书晴 · 黑白书页、阮紫棠 · 紫调线条、陆映禾 · 石墨律动、顾蓝汐 · 蓝色几何](fashion-full-3.jpg)

## 04　时尚写真 · 部分套图

[下载 ZIP · 748.5 MiB](https://github.com/17lijunyi/FrameFlow/releases/download/characters-v1.0/FrameFlow-fashion-selection.zip)　本包 18 组造型，共 409 张原图。

![YUNA · 红蓝跃动、YUNA · 都市英雄、乔晚柠 · 薄荷黑装、宋沐宁 · 薄荷白衫、林月 · 外景记者、林雨欣 · 风暴记者、江青澜 · 青丝袜、沈绛宁 · 红丝袜、温予棠 · 肉丝袜、白若梨 · 白丝袜、眼镜侧辫 · 黑裙日常、短发 · 黑裙日常、裴青禾 · 薄荷轻线、裴青禾 · 薄荷黑衫、长卷发 · 黑裙日常、阮紫棠 · 紫丝袜、顾蓝汐 · 蓝丝袜、马尾 · 黑裙日常](fashion-selection.jpg)

## 05　运动生活

[下载 ZIP · 135.0 MiB](https://github.com/17lijunyi/FrameFlow/releases/download/characters-v1.0/FrameFlow-active.zip)　本包 2 组造型，共 72 张原图。

![娜娅·科尔 · 街头舞者、林予希 · 运动日常](active.jpg)

## 06　都市职业

[下载 ZIP · 187.3 MiB](https://github.com/17lijunyi/FrameFlow/releases/download/characters-v1.0/FrameFlow-urban.zip)　本包 3 组造型，共 108 张原图。

![艾琳·莫罗 · 爵士歌手、贺砺 · 机车修理师、顾闻笙 · 建筑师](urban.jpg)

## 07　户外探索

[下载 ZIP · 262.7 MiB](https://github.com/17lijunyi/FrameFlow/releases/download/characters-v1.0/FrameFlow-adventure.zip)　本包 4 组造型，共 144 张原图。

![唐遥 · 山野摄影师、沈汐 · 海洋研究员、苏苒 · 植物学家、许知岚 · 风暴记者](adventure.jpg)

## 08　英雄科幻

[下载 ZIP · 137.5 MiB](https://github.com/17lijunyi/FrameFlow/releases/download/characters-v1.0/FrameFlow-fantasy.zip)　本包 2 组造型，共 72 张原图。

![程霜宇 · 轨道救援员、陆星澜 · 都市守望者](fantasy.jpg)

## 一次下载八个素材包

也可以在 macOS 或 Linux 的终端运行以下命令。下载约 2.29 GiB，无需登录 GitHub。命令会在当前目录新建文件夹；如果已有同名目录，会直接停止。

```sh
(
  set -e
  mkdir FrameFlow-characters-v1.0
  cd FrameFlow-characters-v1.0
  base='https://github.com/17lijunyi/FrameFlow/releases/download/characters-v1.0'
  for pack in fashion-full-part1 fashion-full-part2 fashion-full-part3 fashion-selection active urban adventure fantasy; do
    curl -fL --retry 3 --retry-all-errors -O "$base/FrameFlow-$pack.zip"
  done
  curl -fL --retry 3 --retry-all-errors -O "$base/SHA256SUMS.txt"
  if command -v sha256sum >/dev/null; then
    sha256sum -c SHA256SUMS.txt
  else
    shasum -a 256 -c SHA256SUMS.txt
  fi
)
```

## 使用与署名

这些角色图片由 AI 生成。在发布者有权许可的范围内，原图和角色预览图采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，允许分享、修改和商业使用。公开分享时请合理署名、附上来源与许可链接，并说明修改。示例：

> 角色原图：李俊祎（17lijunyi）《[FrameFlow 角色素材库 v1.0](https://github.com/17lijunyi/FrameFlow/releases/tag/characters-v1.0)》，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，已裁切。

请根据实际使用情况标明修改。许可不涵盖第三方的商标、肖像等权利。每个 ZIP 都附有[署名说明](ATTRIBUTION.txt)和[许可全文](CC-BY-4.0.txt)。软件代码另按 [MIT 许可](../../LICENSE) 发布。
