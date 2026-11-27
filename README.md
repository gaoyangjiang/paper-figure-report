# Paper Figure Report

A reusable agent skill for preparing evidence-based research-paper reports with original figures and result tables.

The skill is written for Chinese reports that are easy to read and paste into Feishu, including work on foundation models and AI for science.

## What it covers

- Read the primary paper, captions, evaluation protocols, and appendices.
- Select readable original figures and result-table screenshots.
- Explain the research question, architecture, training objective, metrics, and experimental results.
- Keep reported results separate from interpretation and follow-up ideas.

## Use the skill

The complete instructions are in [SKILL.md](SKILL.md).

For Codex, clone the repository into your personal skills directory:

```bash
git clone https://github.com/gaoyangjiang/paper-figure-report.git ~/.codex/skills/paper-figure-report
```

Then request a paper report using `$paper-figure-report`, with the paper PDF or its source link. The host agent needs suitable PDF-reading and image-extraction tools to include the paper's original visuals.

## Example request

> Use paper-figure-report to explain this paper in Chinese. Include the original method diagram and the main result table, explain the metrics, and organize the experiments by task.
