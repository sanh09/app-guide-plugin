# app-guide-plugin: a tutor plugin for using the Claude app

**English** | [한국어](README.ko.md)

> **Reply language**: the tutor replies in the language the learner writes in (English, Korean, Japanese, and so on).

A tutor plugin that teaches how to use the Claude **web (claude.ai) and desktop apps** one step at a time, from your first chat to the more advanced features. No coding knowledge is needed.

## Course outline (3 levels, 12 lessons)

- **Basics**: your first chat and a tour of the screen, writing good questions, uploading files and images, web search, Research, and thinking settings
- **Everyday use**: Projects; instructions, memory, past-chat search, and incognito chats; artifacts and file creation; voice mode and mobile
- **Advanced**: connecting apps with connectors, skills, combining features, and using Claude safely and reliably

Each lesson has an explanation, a hands-on exercise in a new chat, and a quiz. Menu paths and feature details are checked against the official help center (https://support.claude.com) as of 2026-11.

## Install

### Option 1. Add it as a plugin (paid plans: Pro, Max, Ultra, Team, Enterprise)

1. In the Claude web or desktop app, open **Customize** in the left menu, then the **Plugins** tab.
2. Choose **Add** → **Add marketplace** → **Add from a repository**, and enter `sanh09/app-guide-plugin`.
3. Find `appguide-tutor` (skill `ai-chat-guide`) in the new marketplace and select **Add**.

Plugins added on the web or desktop are saved to your account and also carry over to Claude Code signed in with the same account. If your organization restricts marketplaces, ask your admin.

### Option 2. Add it as a skill (Free plan included)

1. Download [`dist/ai-chat-guide-skill.zip`](dist/ai-chat-guide-skill.zip) (open the file, then "Download raw file"). Don't unzip it.
2. Go to **Customize** → **Skills** → **"+"** → **"+ Create skill"** → **"Upload a skill"** and upload the file.
3. Check that the skill is turned on in the list.

Skills need code execution (file creation) turned on in settings. Add **either** the plugin or the skill, not both. With both, the same tutor shows up twice.

### Uploading the plugin file directly

For setups that need a direct upload, the plugin archive [`dist/ai-chat-guide-plugin.zip`](dist/ai-chat-guide-plugin.zip) is also provided.

## Usage

Start a new chat and say something like:

- "I'm new to Claude. Show me how to use it"
- "What are Projects?"
- "How do I turn off memory?"
- "How do I connect my apps to Claude?"
- "Give me a quiz on using Claude"

If you added it as a plugin, you can also call it directly with `/appguide-tutor:ai-chat-guide`.

## What the plugin does

- It only adds one skill (instructions and reference files). There are no hooks, MCP servers, or scripts, and it doesn't send data anywhere.
- It doesn't save your progress. In a new chat, the tutor asks where you want to start.

## Structure

```
.claude-plugin/marketplace.json            marketplace definition (sanh09-app-guide)
plugins/ai-chat-guide/
  .claude-plugin/plugin.json               plugin definition
  README.md, README.ko.md
  LICENSE, NOTICE.txt                      licenses (code MIT, content CC BY 4.0; CC BY full text at the root)
  skills/ai-chat-guide/
    SKILL.md                               tutor rules
    references/curriculum.md               lessons 1–12, exercises, quiz bank
    references/quiz-answers.md             quiz answer key (read only when grading)
    references/facts.md                    menu paths and features checked against the help center
SOURCES.md                                 full source addresses for facts.md
LICENSE, LICENSE-CC-BY-4.0.txt, NOTICE.txt license files (also added to every zip)
dist/
  ai-chat-guide-skill.zip               for skill upload
  ai-chat-guide-plugin.zip              for plugin upload
```

After editing, raise `version` in `plugin.json` and rebuild the archives in `dist/`.

## Related repositories

- Claude Code courses in the Claude app: https://github.com/sanh09/guide-protocol
- Claude Code courses inside Claude Code: https://github.com/sanh09/code-guide-protocol

## Release notes

### 2026-12-23: Projects can message each other (0.4.15)
- Projects lesson facts: in the new version of Projects (beta, Pro, Max, Ultra), Claude in one project can message your other projects. The first message asks Allow once, Always allow, or Deny; replies come back to the sending chat; it can be turned off in the project settings. Checked against the Claude Code docs page on projects and the Claude changelog of 2026-12-22.

### 2026-12-22: No file names that look like web addresses (0.4.14)
- 0.4.13 was refused for the same reason. The only new address-like text since the live 0.4.9 was the file name `SOURCES.md` (`.md` is also a web domain ending), so the plugin now calls it "the source list file (SOURCES)". Nothing changes in the tutor.

### 2026-12-22: No new source names in the plugin (0.4.13)
- The directory refused 0.4.12 with "Names a new web address": an update may not name a source that the live version (0.4.9) does not have. The file-transfer fact in the connectors lesson now points to the connectors section of [SOURCES.md](SOURCES.md) instead of naming the new help article and changelog post. The fact itself is unchanged.

### 2026-12-22: No links in the plugin manifest (0.4.12)
- The directory still refused the 0.4.11 update because `plugin.json` had `homepage` and `repository` links and the plugin README mentioned the homepage. Both fields are removed; the repository name stays in the README. Nothing changes in the tutor.

### 2026-12-21: No web addresses inside the plugin folder (0.4.11)
- Once a plugin is live in the Anthropic directory, an update that changes text is refused automatically if the plugin folder has web addresses. The tutor's reference notes now name sources by help-center article number, and the full addresses moved to [SOURCES.md](SOURCES.md) in this repository. The CC BY 4.0 full text stays at the repository root and in the zip files, not in the plugin folder. What the tutor teaches is unchanged, so daily fact updates can go live without manual review.

### 2026-12-21: Sending and saving files through connectors (0.4.10)
- The connectors lesson's facts now cover file transfers (generally available since 2026-12-18): Claude can send a file to a connected app or save a file the app offers, for directory connectors whose developers added file support (not custom connectors). Claude asks before the first file for each app. Available on Pro, Max and Ultra; on Free in chats only and still rolling out; on Team and Enterprise after an Owner turns it on under Organization settings > Connectors > File transfers. Not available in incognito chats or the new version of projects (beta).

### 2026-12-16: Install steps kept only in this README (0.4.9)
- The Anthropic directory's automatic check now refuses install steps inside the plugin folder. The plugin's own README no longer has an install section and points here instead. The tutor's content is unchanged.

### 2026-12-15: Moving chats into projects (0.4.8)
- The projects lesson now covers moving your own chats into a project in the new version of projects (beta, rolling out on Pro, Max and Ultra): open the chat's menu, choose "Move to project", pick a project and confirm. The chat continues inside that project, and the move can't be undone or redone to another project.

### 2026-12-12: Sharing artifacts and accepting invites (0.4.7)
- The artifacts lesson now covers how sharing works: artifacts start private, "Anyone with the link" is on all plans (on Free only for docs, slides and sheets, after 30 days), and email invites (beta) are on Pro, Max, Ultra, Team and Enterprise. An invite from a Pro, Max or Ultra user can now be accepted with an existing Claude account that uses a different email address; on Team and Enterprise the invitee must sign in with the invited address. Sharing settings can't be changed in the iOS or Android apps.

### 2026-12-10: Explore for artifacts (0.4.6)
- The artifacts lesson now covers Explore (beta, web and desktop): browse artifacts others made and use "Make your own" to get a private copy you can change by chatting with Claude. Find it in the sidebar or at claude.ai/explore. The Your org tab and sharing to Explore are for Team and Enterprise; Team has it on by default, and Enterprise keeps it off until an Owner turns it on.

### 2026-12-02: Voice conversations on Apple Watch (0.4.5)
- The voice mode lesson now covers Claude for Apple Watch: it needs watchOS 26 or later and a paired iPhone with the latest Claude iOS app, and it is on all plans, though Enterprise keeps it off until an Owner turns it on.

### 2026-12-01: New version of projects on Team and Enterprise (0.4.4)
- The tutor now knows that the new version of projects is in public beta on Team and Enterprise plans: an organization Owner turns it on in Organization settings > Projects, it starts turning on by default for Team plans on December 9, 2026 unless an Owner picks "Keep disabled", and Enterprise keeps it off until an Owner turns it on.

### 2026-11-26: License file names changed for the directory (0.4.3)
- The license files are now `LICENSE-CC-BY-4.0.txt` and `NOTICE.txt` (they were `LICENSE-CC-BY-4.0` and `NOTICE`). The Anthropic directory only accepts Markdown, text, JSON, YAML and image files from publishers that are not Verified, so the files needed a `.txt` ending. The license terms and the tutor are the same.

### 2026-11-26: Dual license (code MIT, content CC BY 4.0)
- Code stays under MIT; the tutor content is now under CC BY 4.0. See [License](#license) and [`NOTICE.txt`](NOTICE.txt).
- The plugin folder and both `.zip` files in `dist/` now include `LICENSE`, `LICENSE-CC-BY-4.0.txt` and `NOTICE.txt` (0.4.2). Nothing changes in how the tutor teaches.

### 2026-11-25: `-ko` dropped from the name (0.4.0, action needed)
- The plugin and skill are renamed from `ai-chat-guide-ko` to `ai-chat-guide`. The tutor still replies in the learner's language.
- The plugin is named `appguide-tutor` and holds the skill `ai-chat-guide` (0.4.1). The short name was too close to existing directory listings.

**If you added the old name, add it again** (refreshing can't move you to a new name):
- Added as a plugin: in Customize > Plugins, remove `ai-chat-guide-ko`, refresh the `sanh09-app-guide` marketplace, and add `appguide-tutor`.
- Added as a skill: in Customize > Skills, delete `ai-chat-guide-ko` and upload [`dist/ai-chat-guide-skill.zip`](dist/ai-chat-guide-skill.zip).

### 2026-11-25: English README and license
- The README is now in English by default, with the Korean version in [README.ko.md](README.ko.md). The plugin folder has its own README and LICENSE.

### 2026-11-25: Projects facts corrected (0.3.1)
- The tutor now says Projects are available to every user, Free included, and that the Free plan can create up to 5 projects. Before, it described project instructions as a paid feature.
- This repository is now the only home of `ai-chat-guide-ko`. It was removed from guide-protocol.

### 2026-11-25: Replies in the learner's language (0.3.0)
- The tutor replies in the language the learner writes in. Translated quizzes keep the meaning of each option, and grading compares meanings.

### 2026-11-25: Quiz answers no longer leak (0.2.0)
- Fixed quiz answers showing up in the question, examples, or hints. Answers now live in `references/quiz-answers.md` and are read only when grading.
- Options are shuffled every time, and answer-format examples use placeholders only, such as `1-?, 2-?`.
- Quiz cards put the answer only in the answer field and open in quiz mode. Quizzes are never asked with multiple-choice question buttons.

**How to update**
- Added as a plugin: in Customize > Plugins, refresh the `sanh09-app-guide` marketplace, or remove the plugin and add it again.
- Added as a skill: in Customize > Skills, delete the old skill and upload `dist/ai-chat-guide-ko-skill.zip` again.

Full change log: https://github.com/sanh09/code-guide-protocol/blob/main/maintenance/CHANGELOG.md

## Contributing

Changes go through pull requests, not direct pushes to `main`. Make a branch, edit, and merge the PR once checks such as `claude plugin validate .` pass. The automatic updates follow the same flow. Details: https://github.com/sanh09/code-guide-protocol/blob/main/maintenance/MAINTENANCE.md

## Maintenance

Rebuild the `dist/` files with `bash scripts/build-dist.sh`. The update procedure and records are in https://github.com/sanh09/code-guide-protocol/tree/main/maintenance

## License

This project uses two licenses:
- **Code** — shell scripts (`*.sh`) and JSON/YAML configuration files — is under the [MIT License](LICENSE). Code examples inside the lessons may also be used under MIT.
- **Content** — `SKILL.md`, the reference files (lessons, facts, quizzes, answer keys), evals, READMEs, maintenance documents and images — is under [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE-CC-BY-4.0.txt).

When you reuse the content, credit it like this: `app-guide-plugin by sanh09 (https://github.com/sanh09/app-guide-plugin), CC BY 4.0`. [`NOTICE.txt`](NOTICE.txt) has the details and the note on Anthropic trademarks. The plugin folder and every `.zip` in `dist/` include all three files.
