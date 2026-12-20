# 白龙娘与奇希莉卡 · Bailongniang & Kishirika

白龙娘和奇希莉卡共用一张小木桌。一个低头写文件，一个探头凑热闹。还有两个人一起搬着桌子跑的动作。

![白龙娘与奇希莉卡：待机、办公、审阅、跳跃和搬桌](preview/bailongniang-and-kishirika-chatgpt-pet.gif)

**非官方同人桌宠 · 仅限个人非商用 · 请保留署名。**  
制作：**Ainz Studio**（安兹、白龙娘与奇希莉卡协作）。白龙娘的社区原型设计参考：**胖次狐（ZipZipPipe）**。奇希莉卡源自《无职转生》：原作 **理不尽な孫の手**、角色原案 **シロタカ**。完整 [署名与使用说明](NOTICE.md)。

> **制作花絮：** 奇希莉卡这身衣服是为桌宠重新设计的。制作时，沿用原版服装生成的部分全身动作没通过 OpenAI 的安全审核。小魔界大帝还没上班，先被要求换了身工装。

## 直接使用

不需要编译、安装依赖或运行仓库脚本。下载本仓库的 ZIP，或直接下载下列文件的原文件（不要保存网页缩略图）。

### ChatGPT 网页版

1. 打开 **设置 → 个性化 → 桌宠 → 上传桌宠**（入口名称随语言和版本变化）。
2. 选择 [spritesheet.webp](pets/bailongniang-and-kishirika-chatgpt-pet/spritesheet.webp)，起名后保存并选用。此版是 1536 × 1872 的透明图，包含九组标准动作。
3. 网页版不会显示桌面悬浮窗。没有自定义桌宠入口时，检查账号、工作区或组织设置。

[ChatGPT 官方桌宠说明](https://learn.chatgpt.com/docs/pets)

### ChatGPT 桌面版 / Codex（本地安装）

1. 解压后，将整个 [bailongniang-and-kishirika-chatgpt-pet](pets/bailongniang-and-kishirika-chatgpt-pet/) 文件夹放到 Codex 主目录下的 `pets` 子目录，保持 `pet.json` 和 `spritesheet.webp` 同层。默认：
   - macOS：`~/.codex/pets/bailongniang-and-kishirika-chatgpt-pet/`
   - Windows：`%USERPROFILE%\.codex\pets\bailongniang-and-kishirika-chatgpt-pet\`
   - 自定义了 `CODEX_HOME`：使用 `$CODEX_HOME/pets/bailongniang-and-kishirika-chatgpt-pet/`。
2. 回到客户端 **设置 → 桌宠** 刷新并选择「白龙娘与奇希莉卡 · Bailongniang & Kishirika」；桌面端可用 `/pet` 显示。支持桌宠的 Codex 终端里可用 `/pets` 选择。已有同名目录时请先备份，不要直接覆盖。
3. 本地安装的桌宠不会自动同步到网页版。若列表没有入口，请检查当前客户端版本和工作区权限。

[OpenAI 公布的桌宠文件规范](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md)

### V2 追加动作

[1536 × 2288 完整 V2 图](extras/spritesheet-v2.webp) 另外保留了 16 个视线方向和中性姿态。**不要把它传到网页版的 1536 × 1872 入口。** 支持 V2 的桌面客户端可通过官方桌宠安装链接从 HTTPS 地址安装；发布前没有公开的源文件地址，因此包内不放会失效的安装按钮。视线动作是否触发取决于客户端和功能是否启用。

[桌面版官方桌宠安装链接规范](https://learn.chatgpt.com/docs/app/commands#pets)

## English quick start

**Behind the scenes:** Kishirika’s outfit was redesigned for this pet after some full-body animation frames featuring her original outfit did not pass OpenAI’s safety review. Even the Great Demon Empress had to change into work clothes before her first shift.

- **Web:** In an eligible ChatGPT workspace, open Settings → Personalization → Pet → Upload pet. Choose the [standard WebP](pets/bailongniang-and-kishirika-chatgpt-pet/spritesheet.webp).
- **Desktop / Codex:** Copy the `bailongniang-and-kishirika-chatgpt-pet` folder under `$CODEX_HOME/pets/` (default `~/.codex/pets/`, or `%USERPROFILE%\.codex\pets\` on Windows). Refresh the pet picker and choose **白龙娘与奇希莉卡 · Bailongniang & Kishirika**.
- The [V2 atlas](extras/spritesheet-v2.webp) preserves extra gaze poses for clients that support V2. It is not a web upload file.
- White Dragon Girl community design reference: **ZipZipPipe (胖次狐)**. Desktop-pet adaptation and animation: **Ainz Studio**.
- Unofficial fan work for personal, non-commercial use. Please retain the [credits and rights notice](NOTICE.md).
