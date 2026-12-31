
# Atlas bills for the hours that the cluster was active.  
Atlas charges paused clusters for storage, measured in GB-hrs.  
Paused clusters incure a reduced instance fee per node-hour that does not include storage
Atlas does not charge for any other services or data transfer while a cluster is paused. 
##### To pause a running Atlas cluster using the Atlas CLI, run the followin command: 
> atlas cluster pause <clusterName> [options]

##### Free Clusters 
Atlas automatically stops collecting monitoring information for a Free cluster after a few days of inactivity.
There is no activity for 30 days, then Atlas automatically pauses the cluster completely.

##### To pause the specified Atlas deployments using the Atlas CLI:
> atlas deployments pause <deploymentName> [options]

#### To resume a Cloud deployment that you previously paused:
> atlas clusters start <clusterName> [options]

##### To resume a Local Deployment with the Atlas CLI
> alas deployments start <deploymentName> [options]

##### To terminate a Cloud Deployment 
> atlas clusters delete <clusterName> [options]
> 
