# How are jobs run in a domain microservice?
Currently only a single instance of any job can run and all jobs are managed by [ScopedSingleInstanceJobManager](../blob/main/src/Common/MlbTheShowForecaster.Common.Application/Jobs/ScopedSingleInstanceJobManager.cs), so there are no external dependencies like [Hangfire](https://www.hangfire.io/).

## ScopedSingleInstanceJobManager
During dependency injection, all jobs are registered with the job manager. There are currently no time constraints on the application, so jobs run on an unscheduled interval.

The job manager keeps track of all registered jobs and monitors their status. If a consumer triggers a job that is already in progress, it will return the result of the existing job when it is done. This is accomplished by associating each job with a `TaskCompletionSource`, so that we can monitor the job's associated background `Task`.

## Hosted service
The job manager is kept active throughout the application lifecycle by injecting it into a [hosted service](../blob/main/src/Common/Execution/MlbTheShowForecaster.Common.Execution.Host/Services/ScheduledBackgroundService.cs).