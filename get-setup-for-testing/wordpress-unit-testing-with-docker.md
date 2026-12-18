#  WordPress Unit Testing with Docker

Execute PHPUnit in the PHP container and retain machine-readable, human-readable, and terminal-log evidence.

## Running tests and reports

Run PHPUnit from the WordPress Develop repository root, inside the PHP service. The command below executes the configured test suite and creates three execution artefacts: a JUnit XML report, a TestDox HTML report, and a plain-text execution log.

### Prepare the reports directory

```bash
# Run from the repository root on the host
mkdir -p ./reports
```

**Path requirement:** The `reports/` directory must also be visible and writable at the same relative path from the PHP container. The XML and TestDox reports are written by PHPUnit inside the container; the execution log is written by `tee` on the host. Ensure the Compose bind mount maps these paths to the same project directory. Create the directory in the container as well if it is not provided by the mount.

### Run the suite and generate all reports

```bash
# Run from the repository root
set -o pipefail

docker compose exec php vendor/bin/phpunit \
  --log-junit ./reports/phpunit-results.xml \
  --testdox-html ./reports/phpunit-report.html \
  2>&1 | tee ./reports/phpunit-execution.log
```

- `--log-junit` writes a machine-readable JUnit XML report;
- `--testdox-html` generates an HTML summary with test names;
- `2>&1` combines standard error with standard output;
- `tee` displays the combined output in the terminal while saving it to the log file.

`set -o pipefail` is important: without it, the shell may return the exit status of `tee` rather than the PHPUnit process. With it enabled, a PHPUnit failure remains visible in the command's exit status.

### Generated files

| File | Purpose | Where it is written |
|---|---|---|
| `reports/phpunit-results.xml` | JUnit results for CI systems and automated analysis. | PHP container; must be in the shared project directory. |
| `reports/phpunit-report.html` | Human-readable TestDox report listing test outcomes. | PHP container; must be in the shared project directory. |
| `reports/phpunit-execution.log` | Complete terminal output, including errors and warnings. | Host machine, written by `tee`. |

### Interpreting results

| Result | Meaning | Recommended action |
|---|---|---|
| **PASS** | The test completed and all assertions passed. | Retain the result as evidence of successful execution. |
| **FAIL** | The test ran, but at least one assertion did not match the expected result. | Inspect the assertion message, expected and actual values, test data, and related code. |
| **ERROR** | The test could not complete normally because an execution error occurred. | Inspect the exception and stack trace; verify bootstrap, PHP extensions, configuration, database connectivity, and dependencies. |
| **SKIPPED** | The test was intentionally or conditionally not executed. | Read the skip reason and determine whether the condition is expected or indicates missing coverage. |
| **WARNING** | A warning was reported during execution; it is not necessarily a failed assertion. | Review the warning and establish whether it is environmental, deprecated behaviour, or a potential defect. |

The number of tests, assertions, failures, and errors are different measures. A single test may contain multiple assertions. A successful process exit and the generated reports should both be checked; warnings should not automatically be classified as test failures.

### Failure investigation procedure

1. Identify the failing or errored test and the affected source file;
2. Read the complete message and stack trace in the terminal log or JUnit XML;
3. Reproduce the case in isolation using PHPUnit's `--filter` option;
4. Check environmental conditions: PHP and PHPUnit versions, extensions, configuration, database, and environment variables;
5. Compare expected and actual results and identify the cause;
6. Apply a focused correction and rerun the isolated test;
7. Run a broader relevant suite to check for regressions.

**Execution record.** Record the date, Git commit, PHP version, PHPUnit version, configuration, exact command, exit status, report files, and any defects. For meaningful comparisons, use the same test scope and comparable environments.


## Best practices and checklist

### Before a test session

- The branch and commit are identified;
- Local changes are protected;
- Required containers are running;
- The test database is available and separate from production;
- PHP and PHPUnit versions are known;
- PHPUnit points to the correct bootstrap and database;
- Required PHP extensions are loaded.

### After a test session

- The execution summary has been recorded;
- The JUnit report has been retained;
- Failures have been reproduced individually where possible;
- Warnings, errors, and skipped tests have been assessed;
- Corrections have been retested;
- A regression suite appropriate to the change has been run.

### Documenting a baseline

For each significant run, retain at least:

- Date and time;
- Repository, branch, and commit;
- WordPress, PHP, database, and PHPUnit versions;
- Configuration file used;
- Command executed;
- Number of tests, assertions, failures, errors, warnings, and skipped tests;
- Report location and notes on anomalies.


##  Xdebug 3 & VS Code PHPUnit Configuration

[How](wordpress-debug-php-unit-visual-studio.md) to configure the PHP debugger for testing a WordPress Development Environment, using Docker and Visual Studio Code.