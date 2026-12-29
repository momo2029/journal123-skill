# Journal123 · 论文选刊与期刊推荐

[English](README.md) · [Journal123 官网](https://journal123.com/zh/ai) · [技能说明](SKILL.md)

论文写好了，想找几本方向合适、费用也能接受的期刊？告诉助手你的研究方向和预算，或者给它一列 ISSN，逐本核对刊名、出版方和官网。

## 安装

使用 [skills CLI](https://skills.sh/) 安装，按提示选择你的 AI 助手：

```sh
npx skills add momo2029/journal123-skill
```

也可以把整个 `journal123-skill` 文件夹放进助手的技能目录。请保留 `SKILL.md`、`scripts/`、`references/` 和 `examples/` 的相对位置。脚本需要 Python 3.9 或更新版本，并能访问 `journal123.com`。

## 试着这样问

> 帮我找 5 本教育学开放获取期刊，只列明确不收文章处理费的。费用不详的不要算。列出每本期刊的链接和判断依据。

> 把《自然》和《科学》的出版方、年发文量、引用指标放在一张表里，注明年份和来源。

也可以在仓库根目录直接按 ISSN 查询，无需登录或安装第三方 Python 包：

```sh
printf '%s' '{"queries":["0028-0836"],"lang":"zh"}' | python3 scripts/journal123.py get_journals
```

## 补全 Excel 名单

只有处理表格才需要安装 `openpyxl`。下面的命令使用当前工作表的 B 列，首行为表头。运行前请确认该列只含刊名或刊号。

```sh
python3 -m pip install 'openpyxl>=3.1,<4'
python3 scripts/spreadsheet.py input.xlsx enriched.xlsx --column B --lang zh
```

脚本仅发送指定列的查询值，不上传工作簿。结果另存为新文件，只有精确匹配的行会补全详情。未查到或有重名的条目可在 `journal123.status` 列查看。

## 隐私和使用范围

- 查询内容会发给 [Journal123 API](https://journal123.com/zh/ai)。如果只想初筛，用公开关键词即可，不必提供稿件。
- 按稿件匹配需要会员只读令牌 `JOURNAL123_TOKEN`。助手每次发送前都要征得你的同意，只发送脱敏标题和可选摘要。不要把令牌或未公开的稿件写进命令参数或聊天记录。
- 目录中的网址只能用于比对，不能证明网站真伪。费用未知不代表免费。投稿前请核对出版方最新的作者指南。

[接口参数与限额](references/api.md) · [更多示例](examples/requests.md)

## 许可

[MIT 许可证](LICENSE)适用于本仓库的客户端和说明文档，不包括在线服务或期刊数据库。
