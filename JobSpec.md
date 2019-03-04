JobSpec is used by both [[Cron Jobs|CronJob]] and [[Jobs|Job]] to define job behavior.

## JobSpec

[Kubernetes Documentation](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.13/#jobspec-v1-batch)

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