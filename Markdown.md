# Markdown Formatting

Messages in config strings and auto-reply answers support Telegram's **MarkdownV2** formatting by default. Set `parse_mode` to `'HTML'` or `'Markdown'` for alternative syntaxes.

## MarkdownV2 Syntax Reference

| Format | Syntax | Example |
|--------|--------|---------|
| Bold | `*bold text*` | `*Hello*` → **Hello** |
| Italic | `_italic text_` | `_World_` → *World* |
| Underline | `__underline__` | `__text__` → <u>text</u> |
| Strikethrough | `~strikethrough~` | `~deleted~` → ~~deleted~~ |
| Spoiler | `\|\|spoiler\|\|` | `\|\|secret\|\|` → ‼️spoiled text‼️ |
| Inline code | ``` `code` ``` | `` `print()` `` → `print()` |
| Code block | ``` ``` ... ``` ``` | Multi-line fenced code blocks |
| Code block with language | ``` ```python ... ``` ``` | Syntax-highlighted code blocks |
| Inline URL | `[text](url)` | `[GitHub](https://github.com/)` |
| User mention | `[name](tg://user?id=123456789)` | Links to a Telegram user profile |

### Combined Formatting

Styles can be combined:

```
*bold _italic bold ~strikethrough ||spoiler||~ __underline italic bold___ bold*
```

## Escaping Special Characters

In MarkdownV2, these characters **must** be escaped with a backslash (`\`) when used literally in text:

```
_ * [ ] ( ) \` ~ > # + - = | { } . !
```

Example — literal asterisk in text:

```
Price is \*not\* negotiable   →  Price is *not* negotiable (literal asterisks, not bold)
```

## Multi-line Strings in YAML

Use `\n` for line breaks within single-line YAML strings, or use a `|` block scalar for multi-line text:

```yaml
# Single-line with explicit newlines:
helpCommandText: "*Commands:*  \n/help - Show this message  \n/faq - FAQ"

# Multi-line block (preserves formatting):
faqCommandText: |
  *Frequently Asked Questions*
  
  _Q: What are your hours?_
  A: Mon-Fri, 9am-5pm CET.
```

## HTML Mode

If you set `parse_mode: 'HTML'`, use standard HTML tags instead:

| MarkdownV2 | HTML equivalent |
|------------|----------------|
| `*bold*` | `<b>bold</b>` or `<strong>bold</strong>` |
| `_italic_` | `<i>italic</i>` or `<em>italic</em>` |
| `__underline__` | `<u>underline</u>` |
| `~strike~` | `<s>strike</s>` or `<del>strike</del>` or `<strike>strike</strike>` |
| `` `code` `` | `<code>code</code>` |
| `[text](url)` | `<a href="url">text</a>` |

## Full Reference

See the [Telegram Bot API documentation — MarkdownV2 style](https://core.telegram.org/bots/api#markdownv2-style) for complete syntax details.
