# Working guidelines

These guidelines apply to this repository and may change as the course project takes shape.

## Scope

- Keep work on the original assignment in its own repository. Use the Ex4 repository as a read-only reference when working here.
- During planning, update the brief and roadmap as decisions are made. Begin implementation after Ex4 is stable and the first extension has been selected.
- Separate official course requirements, agreed design decisions and candidate ideas. Identify the source of any new course requirement.
- Use English for code, documentation and commit messages. Give progress reports to the owner in Hebrew.

## Development and evidence

- Start with one observable behavior and define how to test it. Prefer small changes that can be evaluated independently.
- Keep perception, driving decisions and hardware commands separate. Make it possible to replay recorded frames without sending commands to a car.
- Record the baseline revision, configuration and test conditions. Compare each change with that baseline and report regressions alongside improvements.
- Label evidence by source: recorded video, simulation or physical car. Distinguish proposed commands from commands actually sent and from measured vehicle motion.
- Default to offline checks. Run physical tests only with the operator present, an available stop control and a clear test area. Stop on stale input or loss of control. Do not infer rear clearance from prior commands.

## Git and reporting

- Keep credentials, camera URLs, local configuration, raw footage and generated runs out of this public repository. Check staged files before publication.
- Use focused commits and ordinary pushes within the authorized scope. Preserve unrelated work and avoid rewriting shared history.
- For each milestone, summarize changes, verification, remaining uncertainties and the next decision. Include the commit and synchronization status when applicable.
