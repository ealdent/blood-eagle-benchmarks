# Raw benchmark data

Commit only raw Blood Eagle measurements, input manifests and run logs under
`bench/`. Keep the paths the analyzers expect. Use a new directory for each
experiment and preserve existing samples. Check for secrets and personal data
before publishing. This repository is public.

Keep the benchmark code, reports, HTML and GitHub Actions in
[blood-eagle](https://github.com/ealdent/blood-eagle). Push the run files here
first. Then follow the [data guide](https://github.com/ealdent/blood-eagle/blob/main/bench/raw.md)
to pin this repository's commit in the framework and rebuild the report.
