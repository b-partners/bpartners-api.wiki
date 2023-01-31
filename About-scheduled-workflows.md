# About scheduled workflows

There are two new workflows in API: Sched-Del-compute et Shed-Depl-compute.

## Sched-Del-compute
This is a scheduled workflow, triggered every working day (monday until friday) at 11:59 p.m. This workflow aims at killing the compute stack for dev en preprod environments. You can also trigger it manually if needed by going to action, then Sched-Del-compute and run workflow.

## Sched-Depl-compute
This is another scheduled workflow, triggered every working day at 6:00 a.m. This workflows aims at deploying the compute stack to AWS Cloudformation for dev and preprod environments. As the Sched-Del-compute, you can also trigger it manually.