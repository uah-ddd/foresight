# 示例：写进子代理任务书的预见

用户只说：“新建一个命令行工具：读取银行流水 CSV，按规则归类，输出月度报表（文本和 HTML 两种）。解析、归类、输出要分开。”以下是主代理交给“归类”子代理的任务书原文，预见的内容主要在 KNOWLEDGE 一节。

---

````markdown
# GOAL
A command line tool reads a Chinese bank statement, classifies it by rules and prints a monthly report. You write the rules, the classifying and the monthly sums: `bankreport/classify.py` and the supplied rules `bankreport/default_rules.toml`. The user will edit the rules file by hand, so it has to be self-explanatory and mistakes in it must be reported clearly. Short, plain code.

# DECISIONS
- Python 3.13, standard library only (tomllib). Docstrings, comments, messages in Chinese, identifiers in English.
- Types and `BankReportError` come from `bankreport/model.py` (given, `from .model import ...`, not to be changed).
- `load_rules(path: Path)` -> your own rules type, an ordered collection; `classify(transactions: Iterable[Transaction], rules) -> list[Classified]`, same order; `build_report(classified: Iterable[Classified]) -> list[MonthReport]`, ascending months, only months with transactions.
- Rules file, TOML:
  ```
  [[rule]]
  category = "餐饮"             # required, non-empty
  contains = ["美团", "KFC"]    # required, non-empty list of non-empty strings; any one is enough
  direction = "out"            # optional: "in" or "out"
  internal = true              # optional, default false: between own accounts, not in income or expense
  ```
  First matching rule wins. Matching: substring of counterparty or memo, ignoring case. A file with no rules is valid.
- Any mistake (TOML syntax, wrong encoding, unknown key at any level such as a misspelt `intrenal` or `[[rules]]`, wrong type, missing key) raises `BankReportError` naming the file and, where known, which rule. A silently ignored key would give wrong reports. OSError is passed on.
- Income and expense follow the sign only: a refund counts as income in its category, a category may be on both sides.
- Unmatched: category None, internal False. They count in income/expense under None and also stand in `unclassified`.
- A transaction of 0 cents counts on neither side; if unmatched it still stands in `unclassified`.
- For every month: net_cents + internal_in - internal_out equals the sum of the cents of all its transactions.
- Equal amounts: stable, predictable order.

# RELATED MODULES
- The reader provides `Transaction`s in the order of the file, which may be newest first.
- The output modules turn `MonthReport` into text and HTML and rely on the order described in the model.
- The command line entry prints `BankReportError` and `OSError` after "错误：".

# KNOWLEDGE
- Users edit the file with Windows Notepad: a UTF-8 BOM can occur, and tomllib rejects it; Windows paths and backslashes in basic strings are syntax errors.
- Bank texts often mix full-width and half-width letters (ＫＦＣ); normalising both sides (NFKC, casefold) makes keywords match as the user sees them.
- Payment through 财付通/支付宝/微信支付 stands in most rows as counterparty: such a word must not decide a category in the default rules. Broad words catch wrong things: "转账" alone includes payments to other people, which is not internal; 信用卡还款, 本人转账, 余额宝转入 are internal. 利息 occurs both as income and as loan interest. Refunds of a shop come with direction in.
- Order matters in the default rules: specific ones before general ones (美团打车/滴滴 before 美团, 京东 beside 京东到家).

# YOURS
Inner structure, and choice of default categories and keywords for private Chinese users (around ten to fifteen categories, at least 工资, 餐饮, 信用卡还款 as internal). The head comment of the TOML explains the format briefly.

# DONE WHEN
Every decision above holds; the default rules load and place 代发工资, 美团, 信用卡还款 properly.

# ANSWER
What was decided and why, what is uncertain, wrong facts of this lock. Then QUESTIONS.
````
