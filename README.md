# Azure DevOps inventory report

The manual pipeline runs `gh ado2gh inventory-report` for the Azure DevOps
organization set in `ADO_ORG`. It publishes the generated CSV files together
as the `inventory-report` pipeline artifact.

## Pipeline setup

Use the `user-migration-group` variable group and authorize this pipeline to
access it. Set `ADO_ORG` to the Azure DevOps organization name. Set `ADO_PAT`
and `GH_PAT` as secret variables. The report uses `ADO_PAT` to read Azure DevOps,
and GitHub CLI uses `GH_PAT` to install the ADO2GH extension.

## Download the CSVs

Open a completed run in Azure Pipelines and select `inventory-report` from the
run's **Summary** tab.

For a later stage in the same run, add a dependency on `Inventory` and download
the artifact in the consuming job.

```yaml
- stage: ConsumeInventory
  dependsOn: Inventory
  jobs:
    - job: ReadReport
      steps:
        - download: current
          artifact: inventory-report
```

The CSV files will be in `$(Pipeline.Workspace)/inventory-report`.
