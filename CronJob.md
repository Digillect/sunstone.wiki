Normally, the CronJob declaration looks like that:

```ruby
R.cron_job 'logs-cleaner' do
  # Run midnight UTC every single day
  schedule '0 0 * * *'

  # Default restart policy is :OnFailure, see below
  pod_template_spec.restart_policy :Never

  container do
    # Setup main container    
  end
end
```

### Default restart policy

By default, Pod's `restart_policy` is `Always`, but this value is invalid for CronJobs and leads to the error when creating the CronJob. To simplify development, in Sunstone default value for restart policy is `OnFailure`, so if you don't want the CronJob to be restarted in case of failure don't' forget to set the value to `Never`.

## CronJob

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| spec | spec | [CronJobSpec](#CronJobSpec) |

### schedule

A shortcut to `spec.schedule`, used to specify a run schedule in the Cron format.

## CronJobSpec

<a name="CronJobSpec"></a>

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| concurrency_policy | concurrencyPolicy | String |
| failed_jobs_history_limit | failedJobsHistoryLimit | Integer |
| job_template | jobTemplate | [JobTemplateSpec](#JobTemplateSpec) |
| schedule | schedule | String |
| successful_jobs_history_limit | successfulJobsHistoryLimit | Integer |
| suspend | suspend | Boolean |

## JobTemplateSpec
<a name="JobTemplateSpec"></a>

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| metadata | metadata | [[Kubernetes Object Metadata]] |
| spec | spec | [JobSpec](#JobSpec) |

## JobSpec
<a name="JobSpec"></a>

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
| active_deadline_seconds | activeDeadlineSeconds | Integer |
| backoff_limit | backoffLimit | Integer |
| completions | completions | Integer |
| manual_selector | manualSelector | Boolean |
| parallelism | parallelism | Integer |
| selector | selector | [[LabelSelector]] |
| template | template | [[PodTemplateSpec]] |
| ttl_seconds_after_finished | ttlSecondsAfterFinished | Integer |