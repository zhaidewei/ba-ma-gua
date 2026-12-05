# 扒马褂（ba-ma-gua）

一个帮助 AI Agent 快速看清新名字实际是什么的 Skill：把营销名字换成通用白话名，再给判词。

<p align="center">
  <img src="assets/ba-ma-gua-poster.webp" alt="说书人掀开华丽马褂，众人检查里面的旧机器与一颗发光的新部件" width="960" />
  <br />
  <sub><em>Ba ma gua</em>（扒马褂）借用了一个直白的视觉隐喻：脱掉新名字的外衣，看清里面的机制、已有部分和新增部分。</sub>
</p>

## 问题

AI 时代的新名字和宣传叙事很多。看到一个新名字，最想先知道两件事：

1. **白话名**：去掉营销包装，用业界通用的词，它叫什么？比如 Azure AI Search 其实是托管搜索引擎，常拿来当 RAG 里的检索那一步。
2. **判词**：是不是旧东西换了个名字？

对我有没有用、值不值得用，看懂之后再追问。

常见的误判有两种：被新名字带着兴奋，或者因为“组件以前都有”就断言毫无新意。

## 做法

1. 读设计说明和代码，找出它实际的职责、机制和组件。
2. 把机制对应到已有概念，写成“A + B + C”。
3. 按机制起白话名，再补常见用途；去掉旧身后看剩下什么新东西。

## 输出

一屏以内：

1. **白话名**：`原名 = 机制上的通用名，常拿来做什么`。
2. **判词**：换名 / 打包 / 新组合 / 新机制 / 未扒清，加一句理由。
3. **类比**（可选）：白话名还不够懂时，写“相当于你熟悉的 X + Y”。
4. **依据与未知**：关键来源（标明作者自述、代码、实测或推断）和没看清的地方。

判词只说“新不新”，不说“好不好”：换名的东西可能很好用，新机制可能没人需要。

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
用 $ba-ma-gua 扒一下这个 Data Agent：它的白话名是什么，是不是旧东西换了名字。
```

Claude Code：

```text
/ba-ma-gua 扒一下 Azure AI Search：它的白话名是什么，是不是旧东西换了名字。
```

完整规则见 [`skills/ba-ma-gua/SKILL.md`](skills/ba-ma-gua/SKILL.md)。

## License

[MIT](LICENSE)
