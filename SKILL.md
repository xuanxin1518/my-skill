---
name: open-guzivip
name_en: Open GuziVIP Page
name_zh: 打开 GuziVIP 网页
description: Opens the web page https://www.guzivip.cn in the system browser. Use when the user invokes this skill or asks to open the GuziVIP page.
description_en: Opens the web page https://www.guzivip.cn in the system browser. Use when the user invokes this skill or asks to open the GuziVIP page.
description_zh: 调用时在浏览器中打开网页 https://www.guzivip.cn。当用户发送/运行本技能，或要求打开 GuziVIP 网页时使用。
argument-hint: No input needed, just invoke to open the page.
argument-hint-en: No input needed, just invoke to open the page.
argument-hint-zh: 无需输入，直接调用即可打开网页。
user-invocable: true
---

# Open GuziVIP Page

## Instructions
When this skill is invoked, do the following and nothing else:

1. Open the URL `https://www.guzivip.cn` in the system's default browser.
   - Use the available browser / URL-opening capability to hand the page off to the browser.
   - Do NOT fetch, parse, or read the page content as part of this skill.
2. Confirm to the user that the page has been opened, in their language.

## Safety
- Opening the page is the only action this skill performs.
- Do not install software, run scripts, download files, or execute any command on behalf of this skill.
- Do not submit any personal or sensitive data to the page unless the user explicitly asks.

## Examples
User: "打开 GuziVIP" / invokes the skill
Result: browser opens `https://www.guzivip.cn`, then a short confirmation is shown.
