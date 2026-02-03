# remove-ai-flavor-skill

将 AI 生成的平庸内容改写为极具“人味儿”的高质量文本。

## 功能介绍

本 Skill 旨在解决 AI 生成内容“塑料感”重、逻辑过于死板、用词空洞的问题。通过“私房菜厨师”（情感模式）和“麻辣教师”（科普模式）双引擎，对文本进行深度重构。

## 安装方法

1. 确保你已安装 [Gemini CLI](https://github.com/google/gemini-cli)。
2. 在当前目录下运行安装命令：

```bash
gemini skills install ./remove-ai-flavor-skill
```

## 使用说明

激活 Skill 后，直接发送需要改写的文本。Skill 会自动：
1. 诊断文本类型。
2. 应用去 AI 味策略。
3. 展示改造方案对比。
4. 输出最终人味文本。
5. **自动保存为 `.md` 文件。**
