# Job

`guru.nicks.commons.job.Job` — module `job-executor`.

A unit of work for [JobExecutorService](service/JobExecutorService.md): a `Runnable` plus a name (for logs,
statistics and concurrency limits) and a concurrency flag. Implement it (as a Spring singleton bean, lambda or
method reference) whenever a periodic or asynchronous task should run with statistics and duplicate-run protection.

## Overview

- `@FunctionalInterface` extending `Runnable` — the `run()` method holds the work.
- `getName()` — job name used in logs, statistics, and for concurrency limits; defaults to the class name.
- `allowConcurrentExecution()` — whether multiple jobs with the same name may run in parallel; defaults to `false`
  for safety.

## Quick Start

```java
import guru.nicks.commons.job.Job;

import org.springframework.stereotype.Component;

@Component
public class DailyCleanupJob implements Job {

    @Override
    public void run() {
        // ... the actual work
    }

    @Override
    public String getName() {
        return "daily-cleanup";
    }
}
```

Because it is a `@FunctionalInterface`, a lambda works too:

```java
import guru.nicks.commons.job.Job;

Job oneShot = () -> log.info("Doing something once");
// getName() defaults to the lambda's class name; concurrency is disallowed by default
```

## Examples

### Concurrent job instances

Override `allowConcurrentExecution()` to `true` when several instances of the job may legitimately overlap (e.g.
per-tenant work):

```java
import guru.nicks.commons.job.Job;

import org.springframework.stereotype.Component;

@Component
public class TenantSyncJob implements Job {

    @Override
    public void run() {
        // ... sync logic
    }

    @Override
    public String getName() {
        return "tenant-sync";
    }

    @Override
    public boolean allowConcurrentExecution() {
        return true;
    }
}
```

### Passing arguments to a job

A job carries no arguments — capture them in the instance (or build a dedicated small class) and hand the instance to
the executor:

```java
import guru.nicks.commons.job.Job;

import lombok.RequiredArgsConstructor;

@RequiredArgsConstructor
public class UserReportJob implements Job {

    private final String userId;

    @Override
    public void run() {
        // ... build the report for userId
    }

    @Override
    public String getName() {
        return "user-report";
    }
}
```

## Notes

- **Default concurrency is off:** unless you override `allowConcurrentExecution()` to `true`, executing a job while
  another instance of it is still running throws `JobExecutionException` (see
  [JobExecutorService](service/JobExecutorService.md)).
- **Name matters:** `getName()` appears in log lines (the executor puts it into the `LogContext.JOB_NAME` log context
  entry) and drives the concurrency check — give jobs stable, unique names.

## See Also

- [JobExecutorService](service/JobExecutorService.md) — executes jobs with statistics and error reporting
- [AbstractJobExecutorServiceImpl](impl/AbstractJobExecutorServiceImpl.md) — the standard executor base class
- [JobExecutionException](exception/JobExecutionException.md) — failure / duplicate-run signal
- [Module README](../../../../../README.md)
- Cucumber tests: [JobExecutorService.feature](../../../../../src/test/resources/cucumber/JobExecutorService.feature)
