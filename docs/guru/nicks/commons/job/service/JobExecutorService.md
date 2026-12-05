# JobExecutorService

`guru.nicks.commons.job.service.JobExecutorService` — module `job-executor`.

Job executor interface with statistics, concurrency limits, and error reporting. Implement it (usually by extending
[AbstractJobExecutorServiceImpl](../impl/AbstractJobExecutorServiceImpl.md)) and call `execute(Job)` from your scheduler
(e.g. `@Scheduled`) instead of invoking job code directly, so runs are logged, timed, deduplicated, and never leak
thread-local context into unrelated tasks.

## Overview

- `execute(Job)` — runs the job: validates it, checks concurrency constraints, records start time, sets up job
  authentication, then runs it.
- `setJobAuthentication()` — hook called before execution; default does nothing. Override to put an `Authentication`
  into the Spring Security context for the duration of the job.
- `reactToJobFailure(Job, Exception)` — failure hook; default throws `JobExecutionException` wrapping the cause.
- After every run (success or failure) all `guru.nicks.commons.log.domain.LogContext` entries are cleared and
  `SecurityContextHolder.clearContext()` is called, because scheduler threads are reused by unrelated tasks.

## Quick Start

```java
import guru.nicks.commons.job.impl.AbstractJobExecutorServiceImpl;
import guru.nicks.commons.job.service.JobExecutorService;

import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
public class JobRunner {

    private final JobExecutorService jobExecutorService;
    private final DailyCleanupJob dailyCleanupJob;

    public JobRunner(JobExecutorService jobExecutorService, DailyCleanupJob dailyCleanupJob) {
        this.jobExecutorService = jobExecutorService;
        this.dailyCleanupJob = dailyCleanupJob;
    }

    @Scheduled(cron = "0 0 3 * * *")
    public void runDailyCleanup() {
        jobExecutorService.execute(dailyCleanupJob);
        // logs: Job 'daily-cleanup' started / Job 'daily-cleanup' completed (12.3s elapsed)
    }
}
```

(`JobRunner` assumes a `JobExecutorService` bean — see
[AbstractJobExecutorServiceImpl](../impl/AbstractJobExecutorServiceImpl.md) for the minimal subclass — and a
`DailyCleanupJob` bean implementing `Job`.)

## Examples

### Setting up job authentication

Override `setJobAuthentication()` when the job code calls security-aware services; the context is cleared again after
the job finishes:

```java
import guru.nicks.commons.job.Job;
import guru.nicks.commons.job.impl.AbstractJobExecutorServiceImpl;

import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.authority.AuthorityUtils;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;

@Component
public class SystemUserJobExecutorService extends AbstractJobExecutorServiceImpl {

    @Override
    public void setJobAuthentication() {
        var authorities = AuthorityUtils.createAuthorityList("ROLE_JOB");
        var authentication = new UsernamePasswordAuthenticationToken("job-runner", "N/A", authorities);
        SecurityContextHolder.getContext().setAuthentication(authentication);
    }
}
```

### Custom failure handling

Override `reactToJobFailure(Job, Exception)` to alert or record failures instead of (or in addition to) the default
rethrow:

```java
import guru.nicks.commons.job.Job;
import guru.nicks.commons.job.impl.AbstractJobExecutorServiceImpl;

import org.springframework.stereotype.Component;

@Component
public class AlertingJobExecutorService extends AbstractJobExecutorServiceImpl {

    @Override
    public void reactToJobFailure(Job job, Exception e) {
        // e.g. notify an alerting system, then rethrow to preserve the original behavior
        alertingClient.send("Job failed: " + job.getName(), e);
        super.reactToJobFailure(job, e);
    }

    // injected elsewhere in the class
    private final AlertingClient alertingClient;
}
```

## Notes

- **Duplicate-run protection:** if `Job.allowConcurrentExecution()` is `false` (the default) and another instance of
  the job is still running, `execute(Job)` throws `JobExecutionException` whose message includes the earlier start
  time and how long it has been running.
- **Failure propagation:** when the job itself throws, the exception is routed through
  `reactToJobFailure(Job, Exception)` — by default rethrown as `JobExecutionException` with the original exception as
  cause.
- **Context cleanup is guaranteed:** `LogContext.clearAll()` and `SecurityContextHolder.clearContext()` run in a
  `finally` block, so neither the job name, nor the username, nor job authentication leaks into the next task on the
  same scheduler thread.
- **Argument validation:** a `null` job or a blank `Job.getName()` is rejected with `IllegalArgumentException`.

## See Also

- [Job](../Job.md) — the unit of work interface
- [AbstractJobExecutorServiceImpl](../impl/AbstractJobExecutorServiceImpl.md) — standard base implementation
- [JobExecutionException](../exception/JobExecutionException.md) — what `execute(Job)` throws on failure
- [Module README](../../../../../../README.md)
- Cucumber tests: [JobExecutorService.feature](../../../../../../src/test/resources/cucumber/JobExecutorService.feature)
