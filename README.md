# Blood Eagle benchmark data

Raw measurements for [Blood Eagle](https://github.com/ealdent/blood-eagle)
live under [bench/](bench/). Each report links to the commit it used.

[Interactive report](https://ealdent.github.io/blood-eagle/) · [All benchmarks](https://github.com/ealdent/blood-eagle/tree/main/bench) · [Publish a run](https://github.com/ealdent/blood-eagle/blob/main/bench/raw.md#publish-new-measurements)

## Reproduce a report

From a **blood-eagle** framework checkout, run the following commands.

```sh
python3 bench/raw.py fetch --report-only
python3 -B bench/report/verify_data.py
python3 -B bench/report/assemble.py --check
```

Omit `--report-only` to restore all samples. The framework pins the data revision
in [bench/raw-revision](https://github.com/ealdent/blood-eagle/blob/main/bench/raw-revision).
