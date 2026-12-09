# Mainland Architect Skills (China)

This skill suite helps architects and project teams work through Mainland China planning indicators, building codes, drawing review (施工图审查), fire and accessibility design, and construction through joint acceptance (竣工联合验收). The master skill routes project questions to 45 specialist skills and provides templates for common submissions.

## Quick start

### Try the dispatcher locally

From the repository root, run this PowerShell example with Python 3. It loads the building-code specialist without an agent account.

```powershell
'{"tool":"load_sub_skill","arguments":{"skill_id":"cn-building-codes"}}' |
  python -B mainland-architect-master/main.py
```

The JSON response contains `"status": "success"`, `"skill_id": "cn-building-codes"`, and the specialist's Markdown in `instructions`. The dispatcher also accepts calculator requests. [Dispatcher usage](mainland-architect-master/SKILL.md#9-available-scripts)

### Claude Code

With the Claude Code CLI installed, run this from the repository root.

```sh
claude --plugin-dir ./mainland-architect-master
```

Open the `/` menu and select the `mainland-architect-master` skill from the plugin. Invoke it explicitly with your question because the skill sets `disable-model-invocation: true`. [Claude Code skill invocation](https://code.claude.com/docs/en/skills#control-who-invokes-a-skill) · [Plugin directory layout](https://code.claude.com/docs/en/plugins/manifest-reference#standard-layout)

### Claude Desktop

Enable code execution and file creation in your Claude account, then ZIP the `mainland-architect-master/` folder with that directory at the archive root. Keep `SKILL.md`, `subskills/`, `scripts/`, and `references/` inside it. In the sidebar, go to **Plugins → Add → Upload plugin**, or **Customize → Skills → Create skill → Upload a skill** if your app still uses the Customize sidebar. Enable the uploaded skill and try one of the [example prompts](#example-prompts). [Claude's custom skill upload guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### Repository-aware agents

Open the checkout in an agent that reads repository instructions, such as Codex or Cursor, and ask it to use `mainland-architect-master`. [Repository routing instructions](AGENTS.md)

## Skills and references

- The master skill answers routine questions, asks for the city and project stage when needed, and routes specialist questions using `load_sub_skill`. The routing table lists all 45 canonical IDs. The dispatcher also accepts `cn-fsd-licensing-compliance` as an alias for `cn-fire-acceptance-closeout`. [Master routing table](mainland-architect-master/SKILL.md#8-sub-skill-routing-canonical-cn--ids)
- For project deliverables, use the [submission templates](mainland-architect-master/references/templates/) and the [compliance rules](mainland-architect-master/references/compliance.md).
- The suite uses national standards (GB, GB/T and JGJ) together with applicable local standards (DB, DGJ and DBJ) and municipal review practice. Confirm the current official text, applicable clauses, and project conditions such as 控规条文、出让条件、审图意见 before submission. [Standards hierarchy](mainland-architect-master/SKILL.md#41-hierarchy-strict) · [Standards digests](cn_s_reference/README.md) · [Statutory source catalog](reference/statutory-sources/CATALOG.md)
- The [verification prompts](mainland-architect-master/docs/golden-questions.md) and [evaluation pack](mainland-architect-master/evals/evals.json) cover routing and when the skill should pause for missing project information. Git ignores generated results in `mainland-architect-master-workspace/`.

## Revision Atlas (建筑实务图册)

The Simplified Chinese browser atlas offers lessons, practice questions, and references by topic or project stage. To browse the included site, run this from the repository root with Python 3.

```sh
python -B -m http.server 8765 --bind 127.0.0.1 --directory HTML/public
```

Open the [local atlas](http://127.0.0.1:8765/). For build and maintenance instructions, see the [Atlas guide](HTML/README.md).

## Calculators

The dispatcher runs these helpers through `run_arch_calculator` and accepts the legacy alias `run_hk_calculator`.

| Tool | What it returns |
| --- | --- |
| `egress_gb50016` | A preliminary room-diagonal distance check against configurable limits and a stair estimate based on occupant load. For project review, check the actual egress paths, layout, and applicable codes. |
| `building_area_gbt50353` | Totals grouped by configured area categories. Use the applicable local planning rules and parcel conditions to determine which areas (计容建筑面积) count toward the floor area ratio (FAR). |
| `layout_sort` | OCR or layout items ordered top to bottom and left to right within each row. |

Install `jsonschema` in the dispatcher’s Python environment with `python -m pip install jsonschema` to validate the translation map against its schema. Calculator responses report a warning in `translation_map_status` when schema validation is skipped.

## Example prompts

- "按 GB/地方 DB 的层级，判断这个项目在上海的主要适用规范清单，并给出审图风险点。"
- "对办公楼层做疏散预审。根据疏散平面、出口位置和人数列出需要复核的疏散距离及楼梯条件。"
- "在方案阶段，容积率/建筑密度/绿地率指标要怎么从控规和出让条件里拆解成可执行检查？"
- "把项目的报批报建流程从 方案→初设→施工图→施工图审查→施工许可证→消防验收→竣工联合验收 梳理成时间线。"
- "请分别编制建筑面积表和计容建筑面积表，列出采用的建筑面积规则、地方规划规则和地块条件。"
- "施工阶段出现变更洽商，如何控制风险、界定责任并形成可追溯的审图闭环？"

## Folder structure

```text
AGENTS.md                         Repository agent instructions
mainland-architect-master/
├── SKILL.md                      Master skill and routing table
├── main.py                       Python dispatcher entry point
├── subskills/                    45 specialist skills
├── references/                   Practice guidance and templates
├── scripts/                      Dispatcher, calculators, and configuration
├── evals/evals.json               Evaluation prompts
└── docs/                         Verification prompts and migration notes
HTML/                             Revision Atlas source and built site
cn_s_reference/                   Standards digests
reference/statutory-sources/      Statutory source catalog and saved documents
```

## Credits and license

The skill suite adapts Abhinav Bhardwaj's [Skills-Architects](https://github.com/Abhinavbwj/Skills-Architects) for Mainland China practice. [MIT license for the skill package](mainland-architect-master/LICENSE)
