Jobs are declared with `job` resource factory:

```ruby
R.job 'setup-environment' do
  # Default restart policy is :OnFailure, see below
  pod_template_spec.restart_policy :Never

  container do
    # Setup main container    
  end
end
```

### Default restart policy

By default, Pod's `restart_policy` is `Always`, but this value is invalid for Jobs and leads to the error when creating the Job. To simplify development, in Sunstone default value for restart policy is `OnFailure`, so if you don't want the Job to be restarted in case of failure don't' forget to set the value to `Never`.

## Job

| Sunstone property | Kubernetes property | Type |
| --- | --- | --- |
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