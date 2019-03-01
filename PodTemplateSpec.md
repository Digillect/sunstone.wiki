*PodTemplateSpec* is a template for the Pods, that will be created by different kinds of controllers, such as [[Deployments|Deployment]], [[CronJobs|CronJob]], [[DaemonSets|DaemonSet]] and others. It has two properties to configure metadata and behavior of the Pod.

## metadata

Used to manipulate labels, annotations and other metadata of the future Pod. See [[Kubernetes Object Metadata] for details.
 
## spec

Used to set up containers, volumes and other aspects of the Pod. See [[Pod Specification]] for details.
