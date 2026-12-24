# Verify Automation in Operation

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
