# Configuring retry in the CLI
```bash
aws configure set metadata_service_num_attempts 5
aws configure set metadata_service_num_attempts 5 --profile profile-name
```
More [here](https://docs.aws.amazon.com/cli/latest/reference/configure/).

# ASGs with only 1 AZ but have more than one instance
``` bash
aws autoscaling describe-auto-scaling-groups --query 'AutoScalingGroups[?AvailabilityZones.length(@) < `3` && Instances.length(@) > `1`].{ASG:AutoScalingGroupName,DesiredCapacity:DesiredCapacity,CurrentNumInstances:Instances.length(@),NumberOfAZs:AvailabilityZones.length(@),AZs:AvailabilityZones}' > asgs-with-two-or-more-instances-but-only-one-az.json 
```

# ASGs with zero instances
``` bash
aws autoscaling describe-auto-scaling-groups \
--query 'AutoScalingGroups[?Instances.length(@) == `0`].[AutoScalingGroupName]' \
--output text
```

# ASGs by date created
``` bash
aws autoscaling describe-auto-scaling-groups \
--query 'AutoScalingGroups[*].[CreatedTime,AutoScalingGroupName,Instances.length(@)]' \
--output text | sort
```
