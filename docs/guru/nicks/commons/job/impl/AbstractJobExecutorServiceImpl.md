# AbstractJobExecutorServiceImpl

`guru.nicks.commons.job.impl.AbstractJobExecutorServiceImpl` — module `job-executor`.

Abstract base class implementing [JobExecutorService](../service/JobExecutorService.md): concurrency constraints,
start-time tracking with duration statistics, job authentication hook, and post-run cleanup of log/security contexts.
Extend it with a `@Component` subclass and expose it as your `JobExecutorService` bean.

## Overview

- Implements `execute(Job)` end-to-end: validation → concurrency check → start-time bookkeeping →
  `setJobAuthentication()` → `job.run()` → failure routing → `finally` cleanup.
- Tracks running jobs in a `ConcurrentHashMap<Job, Instant>` (start instants), guarded by a `StampedLock` for the
  concurrency check.
- Exposes protected hooks: `checkConcurrencyConstraints(Job)`, `markJobAsRunning(Job)`, `markJobAsNotRunning(Job)`,
  `formatJobDuration(Job)`, `calculateJobDuration(Job)`, `formatJobDurationFromInstant(Instant)`.
- Logs `Job '...' started` / `Job '...' completed (<n>s elapsed)` via SLF4J.

## Quick Start

```java
import guru.nicks.commons.job.impl.AbstractJobExecutorServiceImpl;
import guru.nicks.commons.job.service.JobExecutorService;

import org.springframework.stereotype.Component;

@Component
public class DefaultJobExecutorService extends AbstractJobExecutorServiceImpl {
    // inherits execute(Job) and all defaults; override hooks if needed
}
```

Inject it wherever jobs are triggered:

```java
import guru.nicks.commons.job.service.JobExecutorService;

import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
public class Schedulers {

    private final JobExecutorService jobExecutorService;
    private final DailyCleanupJob dailyCleanupJob;

    public Schedulers(JobExecutorService jobExecutorService, DailyCleanupJob dailyCleanupJob) {
        this.jobExecutorService = jobExecutorService;
        this.dailyCleanupJob = dailyCleanupJob;
    }

    @Scheduled(cron = "0 0 3 * * *")
    public void nightly() {
        jobExecutorService.execute(dailyCleanupJob);
    }
}
```

## Examples

### Overriding failure reaction

```java
import guru.nicks.commons.job.Job;
import guru.nicks.commons.job.impl.AbstractJobExecutorServiceImpl;

import org.springframework.stereotype.Component;

@Component
public class AlertingJobExecutorService extends AbstractJobExecutorServiceImpl {

    @Override
    public void reactToJobFailure(Job job, Exception e) {
        alertingClient.notifyOps("Job '" + job.getName() + "' failed", e);
        super.reactToJobFailure(job, e); // rethrows JobExecutionException
    }

    // injected elsewhere in the class
    private final AlertingClient alertingClient;
}
```

### Inspecting a running job's duration

The protected `calculateJobDuration(Job)` / `formatJobDuration(Job)` hooks read the start-instant registry, so
monitoring code in a subclass can report how long a job has been running:

```java
import guru.nicks.commons.job.Job;
import guru.nicks.commons.job.impl.AbstractJobExecutorServiceImpl;

import java.time.Duration;
import java.util.Optional;

public class MonitoringJobExecutorService extends AbstractJobExecutorServiceImpl {

    public Optional<Duration> currentDuration(Job job) {
        return calculateJobDuration(job); // empty when the job is not running
    }
}
```

## Notes

- **Concurrency is per job instance:** the start-instant registry keys on the `Job` object, so the 'already running'
  check protects a specific instance. Register jobs as singletons (Spring beans) and reuse them — two freshly created
  instances of the same class do not collide. The abstract class is instantiable directly (e.g.
  `new AbstractJobExecutorServiceImpl() {}`) as the Cucumber tests do.
- **Duplicate start:** for jobs with `allowConcurrentExecution() = false`, the start instant is stored atomically
  during the check; a second `execute(Job)` call throws `JobExecutionException` with a message like
  `Job 'daily-cleanup' disallows concurrent execution; it was already started at ... and has been running for ...`
  (see the `JOB_ALREADY_RUNNING_MESSAGE` / `JOB_DURATION_FORMAT` constants, `%.1fs`).
- **Cleanup order:** on completion `LogContext.clearAll()` runs first, then the job is unregistered, then
  `SecurityContextHolder.clearContext()` — on success, failure, and duplicate-start alike.
- **Validation:** `execute(null)` or a job with a blank `getName()` is rejected with `IllegalArgumentException`.

## See Also

- [JobExecutorService](../service/JobExecutorService.md) — the interface, with usage examples and hook descriptions
- [Job](../Job.md) — the unit of work interface
- [JobExecutionException](../exception/JobExecutionException.md) — thrown on duplicate start and job failure
- [Module README](../../../../../../README.md)
- Cucumber tests: [JobExecutorService.feature](../../../../../../src/test/resources/cucumber/JobExecutorService.feature)
