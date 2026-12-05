# JobExecutionException

`guru.nicks.commons.job.exception.JobExecutionException` — module `job-executor`.

Unchecked exception signaling that a job execution failed. Catch it around
[JobExecutorService.execute](../service/JobExecutorService.md) calls; the framework throws it both when a job itself
threw and when a non-concurrent job was already running.

## Overview

- Extends `RuntimeException`; Lombok `@StandardException` generates the four standard constructors
  (`JobExecutionException()`, `(String message)`, `(Throwable cause)`, `(String message, Throwable cause)`).
- **Job failure:** thrown by the default `JobExecutorService.reactToJobFailure(Job, Exception)` with a message like
  `Job 'daily-cleanup' failed: <reason>`; `getCause()` is the exception thrown by the job code.
- **Duplicate start:** thrown by the executor's concurrency check when a job that disallows concurrent execution is
  started while already running (no cause).

## Quick Start

```java
import guru.nicks.commons.job.exception.JobExecutionException;
import guru.nicks.commons.job.service.JobExecutorService;

import org.springframework.stereotype.Component;

@Component
public class NightlyRunner {

    private final JobExecutorService jobExecutorService;
    private final DailyCleanupJob dailyCleanupJob;

    public NightlyRunner(JobExecutorService jobExecutorService, DailyCleanupJob dailyCleanupJob) {
        this.jobExecutorService = jobExecutorService;
        this.dailyCleanupJob = dailyCleanupJob;
    }

    public void runSafely() {
        try {
            jobExecutorService.execute(dailyCleanupJob);
        } catch (JobExecutionException e) {
            // e.getCause() -> exception thrown by the job code (or null for duplicate-start rejection)
            log.error("Job failed: {}", e.getMessage(), e);
        }
    }
}
```

## Examples

### Distinguishing failure from duplicate start

A duplicate-start rejection carries no cause, while a job failure always wraps the original exception:

```java
import guru.nicks.commons.job.exception.JobExecutionException;

try {
    jobExecutorService.execute(dailyCleanupJob);
} catch (JobExecutionException e) {
    if (e.getCause() != null) {
        // the job itself threw; getCause() is the original exception
    } else {
        // another instance of the job is still running
    }
}
```

### Throwing it from custom code

Custom `reactToJobFailure` overrides (or executor subclasses) construct it like any standard exception:

```java
import guru.nicks.commons.job.Job;
import guru.nicks.commons.job.exception.JobExecutionException;

throw new JobExecutionException("Job '" + job.getName() + "' failed: " + e.getMessage(), e);
```

## Notes

- **Unchecked by design:** extend/throw semantics follow `RuntimeException`, so scheduler methods need no
  `throws` declarations; still, catch it around `execute(Job)` to keep the scheduler alive.
- **Message formats:** the executor composes messages from its `JOB_ALREADY_RUNNING_MESSAGE` and
  `JOB_DURATION_FORMAT` (`%.1fs`) constants — parse them only defensively, prefer `getCause()` for programmatic
  access.

## See Also

- [JobExecutorService](../service/JobExecutorService.md) — where the exception originates
- [AbstractJobExecutorServiceImpl](../impl/AbstractJobExecutorServiceImpl.md) — concurrency check and failure routing
- [Job](../Job.md) — the unit of work interface
- [Module README](../../../../../../README.md)
- Cucumber tests: [JobExecutorService.feature](../../../../../../src/test/resources/cucumber/JobExecutorService.feature)
