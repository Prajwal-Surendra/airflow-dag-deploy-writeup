# Cutting Airflow DAG deployments from 30 minutes to 2

How we stopped running a full Helm upgrade every time someone changed a DAG.

## The setup

I was one of two DevOps engineers on an internal GenAI platform running on AWS EKS, with 30+ microservices across Dev, QA, Pre-Prod and Prod.

We ran Airflow ourselves on EKS. We had looked at AWS Managed Airflow (MWAA) and decided self-managed was more cost-efficient at our scale.

Airflow ran a lot of tasks in parallel, so it had its own dedicated node group. We also raised the parallelism settings in the Helm chart so it could make better use of those nodes.

## The problem

DAGs were deployed with the Airflow Helm chart, from an Azure DevOps pipeline. So changing one Python file meant running the full Helm upgrade, which took about 30 minutes.

Nothing broke during those upgrades. They were just far too slow for the size of the change.

## The fix

DAG files and the Airflow platform are different things. DAGs are code that changes often. The Airflow version, config and resources change rarely. We were deploying both the same way, so I split them.

1. **Changed the folder structure.** DAGs moved into their own `dags` folder, separate from the Helm chart.
2. **Deployed only that folder.** For DAG changes, the pipeline no longer ran the Helm upgrade.
3. **Automated the copy.** A Bash script in the pipeline found the running Airflow pod and copied the folder into it with `kubectl cp`.

**Why copying into one pod was enough:** the DAGs folder was a shared EFS volume, mounted through a PVC. The pod was only the way in. The files landed on EFS, so they survived pod restarts, and every Airflow pod with that mount saw the same DAGs.

Here is the idea in a few lines. This is a simplified example written for this post, not the original script:

```bash
#!/usr/bin/env bash
set -euo pipefail

# NAMESPACE, POD_LABEL and DAGS_PATH are set in the pipeline
# DAGS_PATH is the EFS-backed DAGs folder inside the pod
POD=$(kubectl get pods -n "$NAMESPACE" -l "$POD_LABEL" \
  --field-selector=status.phase=Running \
  -o jsonpath='{.items[0].metadata.name}')

kubectl cp ./dags/. "$NAMESPACE/$POD:$DAGS_PATH"
```

Changes to Airflow itself still went through Helm.

## The result

| | Before | After |
|---|---|---|
| DAG deployment time | about 30 minutes | about 2 minutes |
| What gets deployed | Full Helm upgrade | Only the `dags` folder |

## Related change: stopping logs from filling the storage

Airflow pods kept crashing because their logs filled up the storage. This affected all the Airflow pods, not only the ones running DAGs. Most of those logs were old and nobody needed them day to day.

The approach was agreed with management, and I pitched in some of the ideas. I then built it:

1. **Weekly archival.** A Bash script uploaded old logs to S3 once a week.
2. **Cheaper storage over time.** S3 lifecycle policies moved older logs to Glacier automatically, to keep the cost down.
3. **Early warning.** CloudWatch alarms on the PVC shared by these pods told us when storage was filling up, before it became an outage.

## Related change: PostgreSQL to AWS RDS

Airflow uses PostgreSQL as its database. At first it ran inside the cluster, on a PVC backed by EBS. We had an outage when that storage filled up, and afterwards we added CloudWatch alarms for it.

We later moved the database out of the Kubernetes cluster and onto AWS RDS. My lead and I were both involved in the decision, and I wrote the data migration scripts.

On the Kubernetes side, we changed the Helm chart templates to use RDS instead of the in-cluster database. After that, the database no longer depended on a pod and its volume.

## What I'd do differently

`kubectl cp` was the option we could use at the time, not the one I'd pick with a free choice. EFS kept the files safe, but the pipeline still needed a healthy running pod just to write to it.

We considered two alternatives:

- **Git-sync:** several teams were involved, and we couldn't get the Git access approved.
- **S3:** this wasn't approved at the time either.

Today I'd push for S3. The pipeline would upload DAGs to a bucket and Airflow would sync from there. The bucket becomes the source of truth, and the pipeline never has to touch a pod.

## What I took from it

Before making a slow pipeline faster, check whether it needs to do all that work in the first place.
