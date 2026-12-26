# 词屿学习材料发布说明

正式入口是 https://words.treeshengwan.com/ 。Grok Bot 可以直接在本仓库 main 分支增加学习资料。仓库和学习内容均公开，请只提交可以公开的材料。

## 新增一套

1. 新建 `materials/lex508/deck.json`。目录名是网址的一部分，用小写字母开头，随后可用小写字母、数字、连字符和下划线，长度不超过 64。先用下面的例子替换成实际内容。
2. 有 MP3 就放到同目录下的 `audio/`，填文件名。只有文字时省略音频字段，浏览器用系统语音朗读。
3. 校验 JSON 后，把该套文件一起提交到 main。上线服务每 5 分钟检查变动，自动生成首页、搜索和学习页。若校验失败，线上保留上一版。原来 GitHub Pages 的首页和各套 HTML 只供旧站使用。
4. 在 https://words.treeshengwan.com/decks.json 核对数量，打开新页面试听。首页默认推荐 order 最大的资料，有上次学习记录时优先继续上次。

```json
{
  "title": "工作英语",
  "subtitle": "用例句练习日常沟通",
  "kind": "词表",
  "author": "办公室对话",
  "cover": "book",
  "order": 100,
  "notes": [
    {"title": "表达提示", "text": "短语 follow up 后接 on 可以表示继续跟进一件事。"}
  ],
  "cards": [
    {
      "id": "follow-up",
      "word": "follow up",
      "ipa": "ˈfɑloʊ ʌp",
      "group": "短语",
      "senses": [
        {
          "pos": "v.",
          "meaning": "跟进",
          "example": "I'll *follow up* on this tomorrow.",
          "translation": "我明天会跟进这件事。",
          "source": "自编例句"
        }
      ]
    }
  ]
}
```

## 更新规则

- 修改旧套时编辑对应 JSON，往 cards 末尾追加。原有目录名和卡片 id 关联个人进度，保留旧值。卡片 id 在一套内唯一，用英文字母、数字、下划线或连字符，最长 64 位。原顺序就是数组顺序。group 会自动成为筛选项，例如单词、短语、词频段。
- 必填字段包括 title、subtitle、cards，以及各卡片 id、word、senses 和每条释义 meaning。senses 可放多个义项，例句用半角星号包住重点部分。建议提供美式音标、双语例句和出处。可加 info 说明词频，related 格式为 `[["tomorrow","təˈmɑroʊ","明天"]]`。
- 卡片的 audio 是单词读音，standard 是另配的标准读音。各义项的 meaningAudio、audio、translationAudio 分别是中文释义、英文例句、中文翻译。单词和例句各自有 original 布尔值，只有对应 audio 确实为原声时才填 true。文件名示例为 `follow-up-s1.mp3`，只用字母、数字、连字符、下划线和 .mp3。保留旧站三个目录下的 audio，正式站复用这些原文件。同名新文件放 materials 下优先。
- notes 支持多段学习笔记，每段填 title、text，可附 HTTPS 原文链接 url。学习页右上角书本图标可查看。封面 cover 可选 mic、tape、book。所有字段均用纯文本，页面不执行材料里的 HTML 或脚本。
- 只推送数据和语音即可，无需服务器密码、密钥或手动部署。旧浏览器进度可通过 [迁移页](https://ggfs0814.github.io/lex-cards-vmpnha/migrate/) 转入。
