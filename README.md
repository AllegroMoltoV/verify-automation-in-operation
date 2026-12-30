# Verify Automation in Operation

[![a11v lab](https://a11v.dev/badge.svg)](https://a11v.dev/team-habits)

Check that automation actually runs on each intended target and catches failures through its normal trigger.

## Install in a project

Download this repository or clone it. Copy each skill folder from [skills/](skills/) to the corresponding directory in your project. Keep the folder names intact. Check for existing folders before copying. Start a new session in the project.

| Skill | Codex | Claude Code |
| --- | --- | --- |
| [verify-in-operation](skills/verify-in-operation/SKILL.md) | `.agents/skills/verify-in-operation/` | `.claude/skills/verify-in-operation/` |

Local installation works without an Agensi account. Leave the `agensi/` directory out of your local skills directory.

## Try it

> Our lint hook must run on Linux and Windows. We ran the linter manually on Linux. What evidence do we still need before declaring success?

The answer separates the manual result from hook execution. It calls for a clean change and a deliberate violation through the real trigger on both systems, and identifies missing evidence.

## Access

A verification plan needs only the target list and current observations. Running checks requires separate access to the affected systems. Use disposable fixtures for deliberate failures.

## Use through Agensi

Open [Verify Automation in Operation on Agensi](https://www.agensi.io/skills/verify-automation-in-operation). With Agensi connected, ask your agent to run `start-here` from `verify-automation-in-operation` for this project. Review the proposed changes to project instructions.

## Move from Team Habits

The original Team Habits listing has been retired. Choose the skills to move. For Agensi, request a partial migration with this pack's `start-here`. For a direct install, verify the selected local skills in a fresh session instead. After verification, remove only the corresponding unchanged calls to the retired listing. Review custom rules separately. Keep local instructions and other selections intact. Report remaining retired calls, including any independent plan review without a replacement.

## Rebuild the Agensi package

The `main` branch is the source for this pack. From the repository root, run the following code with Python 3. It reads committed bytes directly from Git so local line endings do not affect the package. The archive includes the [Agensi setup instructions](agensi/start-here.md) under their distribution path. The script prints the source commit and refuses to overwrite an existing archive.

```python
from subprocess import check_output
from zipfile import ZipFile

commit = check_output(["git", "rev-parse", "main"], text=True).strip()
files = {
    "LICENSE": "LICENSE.txt",
    "agensi/start-here.md": "skills/start-here/SKILL.md",
    "skills/verify-in-operation/SKILL.md": "skills/verify-in-operation/SKILL.md",
}
with ZipFile(f"verification-{commit[:12]}.zip", "x") as archive:
    for source, target in files.items():
        data = check_output(["git", "show", f"{commit}:{source}"])
        archive.writestr(target, data)
print(commit)
```

Compare the extracted paths and SHA-256 digests with the intended release before submitting. Keep the ZIP outside version control.

## License

[MIT](LICENSE)

---

<img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-light.svg#gh-light-mode-only" alt="a11v lab" width="120"><img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-dark.svg#gh-dark-mode-only" alt="a11v lab" width="120">

by [a11v lab](https://a11v.dev/team-habits).

a11v lab のロゴは、このリポジトリのライセンスの対象外です。 / The a11v lab logo is not covered by this repository's license.
