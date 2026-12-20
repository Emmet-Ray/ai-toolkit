# Skills

我创建的skills && 我使用的skills。

## 目录

- [我创建的 skills](#我创建的-skills)
  - [总览](#总览)
  - [使用示例](#使用示例)
- [我使用的第三方 skills](#我使用的第三方-skills)

## 我创建的 skills

### 总览

<!-- Each skill has its own row group so GitHub does not apply alternating row backgrounds. -->
<table>
  <thead>
    <tr><th align="center">名称</th><th align="left">用途</th></tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src=".skill-images/tldr-en-page-maintainer.png" width="160" alt="带 EN 和终端提示符的英文命令页与修改笔"><br><strong><a href="tldr-en-page-maintainer/SKILL.md">tldr-en-page-maintainer</a></strong></td>
      <td>创建、更新和润色英文 <a href="https://github.com/tldr-pages/tldr">tldr</a> 页面</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td align="center"><img src=".skill-images/tldr-zh-page-maintainer.png" width="160" alt="带终端提示符的英文命令页转换为中文命令页"><br><strong><a href="tldr-zh-page-maintainer/SKILL.md">tldr-zh-page-maintainer</a></strong></td>
      <td>翻译、同步和润色简体中文 <a href="https://github.com/tldr-pages/tldr">tldr</a> 页面</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td align="center"><img src=".skill-images/image-generator.png" width="160" alt="画笔笔触化作月亮与山丘画面的剪影"><br><strong><a href="image-generator/SKILL.md">image-generator</a></strong></td>
      <td>生成、编辑图片</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td align="center"><img src=".skill-images/visual-summarizer.png" width="160" alt="书页汇成飞鸟的剪影"><br><strong><a href="visual-summarizer/SKILL.md">visual-summarizer</a></strong></td>
      <td>生成指定内容的概括性图片</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td align="center"><img src=".skill-images/design-reviewer.png" width="160" alt="眼睛观察图形与文字的对齐关系"><br><strong><a href="design-reviewer/SKILL.md">design-reviewer</a></strong></td>
      <td>依据《The Non-Designer’s Design Book》审查已有设计，指出问题、原因与改法。<br>
        版面与用色 · <a href="design-reviewer/references/proximity.md">亲密性</a>、<a href="design-reviewer/references/alignment.md">对齐</a>、<a href="design-reviewer/references/repetition.md">重复</a>、<a href="design-reviewer/references/contrast.md">对比</a>、<a href="design-reviewer/references/color.md">色彩</a><br>
        文字与字体 · <a href="design-reviewer/references/typography.md">排印基础</a>、<a href="design-reviewer/references/type-relationships.md">字体关系</a>、<a href="design-reviewer/references/type-contrasts.md">字体对比</a>、<a href="design-reviewer/references/chinese-typography.md">中文排印</a>
      </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td align="center"><img src=".skill-images/sheet-music-snapper.png" width="160" alt="多个曲谱网页汇入取景框并保存为叠放谱页的剪影"><br><strong><a href="sheet-music-snapper/SKILL.md">sheet-music-snapper</a></strong></td>
      <td>搜索或打开各网站可见曲谱，滚动或翻页截图保存 PNG</td>
    </tr>
  </tbody>
</table>

### 使用示例

```text
$tldr-en-page-maintainer 更新 rg 的英文页面。
$tldr-zh-page-maintainer 同步 rg 的中文页面，与英文版保持一致。
$image-generator 画一张钢琴主题的手机壁纸。
$visual-summarizer 给 sheet-music-snapper/ 生成一张概括图。
$design-reviewer 审查这张截图，指出最影响阅读的地方、违反的原则和具体改法。
$design-reviewer 对照两个版本的年报，检查中英文标题和图注的层级是否更清楚了。
$sheet-music-snapper 将这个曲谱链接逐页截图保存到 ~/Music/Scores。
$sheet-music-snapper 帮我找《Fly Me To the Moon》的钢琴谱，截图保存到 ~/Music/Scores。
```

## 我使用的第三方 skills

### 开发与自动化

#### 代码库理解

- [Understand-Anything](https://github.com/Egonex-AI/Understand-Anything)

#### 前端设计与开发

- [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design)
- [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines)
- [vercel-react-best-practices](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices)
- [vercel-composition-patterns](https://github.com/vercel-labs/agent-skills/tree/main/skills/composition-patterns)

#### 浏览器自动化与测试

- [playwright](https://github.com/openai/skills/tree/main/skills/.curated/playwright)
- [playwright-interactive](https://github.com/openai/skills/tree/main/skills/.curated/playwright-interactive)

#### 工程实践

- [mattpocock-skills](https://github.com/mattpocock/skills)

### 文档办公

#### 在线文档

- [tencent-docs](https://docs.qq.com/scenario/open-claw.html)

#### PPT

- [codex-ppt-skill](https://github.com/ningzimu/codex-ppt-skill)
- [image-to-editable-ppt](https://github.com/ningzimu/image-to-editable-ppt-skill/tree/main/skills/image-to-editable-ppt)
