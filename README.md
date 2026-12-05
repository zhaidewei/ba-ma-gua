# 扒马褂（ba-ma-gua）

一个帮助 AI Agent 快速拆解新名字的 Skill：先给判词，再打比方，最后说对你有没有用。

<p align="center">
  <img src="assets/ba-ma-gua-poster.webp" alt="说书人掀开华丽马褂，众人检查里面的旧机器与一颗发光的新部件" width="960" />
  <br />
  <sub><em>Ba ma gua</em>（扒马褂）借用了一个直白的视觉隐喻：脱掉新名字的外衣，看清里面的机制、已有部分和新增部分。</sub>
</p>

## 问题

AI 时代的新名字和宣传叙事很多。看到一个新名字，最想先知道三件事：

1. **判词**：是不是旧东西换了个名字？
2. **类比**：用我熟悉的东西讲，它到底是什么？
3. **对我有没有用**：跟我现在的做法比，多了什么、少了什么？

常见的误判有两种：被新名字带着兴奋，或者因为“组件以前都有”就断言毫无新意。

## 做法

1. 读设计说明和代码，找出它实际的职责、机制和组件。
2. 把机制对应到已有概念，写成“A + B + C”；去掉旧身后看剩下什么新东西。
3. 默认拿用户当前的做法当比较对象，说清好处和代价。

## 输出

一屏以内，四段：

1. **判词**：换名 / 打包 / 新组合 / 新机制 / 未扒清，加一句理由。
2. **类比**：“相当于你熟悉的 X + Y”，并点出类比不成立的地方。
3. **对你有没有用**：相对用户当前做法，哪里更好、哪里更差。
4. **依据与未知**：关键来源（标明作者自述、代码、实测或推断）和没看清的地方。

“新不新”和“有没有用”分开判断：换名的东西可能很好用，新机制可能对你没用。

## 安装

```bash
git clone https://github.com/zhaidewei/ba-ma-gua.git
cd ba-ma-gua
./scripts/install.sh both
```

将 `both` 换成 `codex` 或 `claude` 可以只安装到一个工具。脚本不会覆盖既有安装。

### 在 Codex 中通过 Skill Installer 安装

```text
使用 $skill-installer 从 zhaidewei/ba-ma-gua 的 skills/ba-ma-gua 安装
```

## 使用

安装后可以直接说“扒马褂”或“帮我扒一下马褂”，附上链接、项目名或待理解的主张：

```text
扒马褂 https://github.com/QingYunA/answer-me-with-html
```

也可以显式调用技能。单纯询问“扒马褂是什么意思”直接简要解释，不启动完整流程。

Codex：

```text
用 $ba-ma-gua 扒一下这个 Data Agent：先给判词，再打比方，最后说对我有没有用。
```

Claude Code：

```text
/ba-ma-gua 扒一下这个新名字：是不是旧东西换了名字，相当于什么，对我有没有用。
```

完整规则见 [`skills/ba-ma-gua/SKILL.md`](skills/ba-ma-gua/SKILL.md)。

## License

[MIT](LICENSE)
