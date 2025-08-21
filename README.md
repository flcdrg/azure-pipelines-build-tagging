# Tagging Azure Pipelines builds

Example using the `AddBuildTag` logging command in Azure Pipelines

[AddBuildTag](https://learn.microsoft.com/en-us/azure/devops/pipelines/scripts/logging-commands?view=azure-devops&tabs=bash&WT.mc_id=DOP-MVP-5001655#addbuildtag-add-a-tag-to-the-build) is an Azure DevOps logging command. It allows you to add build run tags from a task.

You can use this in a script task. eg.

```yaml
  - script: |
      echo "##vso[build.addbuildtag]build tag $(Build.BuildNumber) - ${{ parameters.Environment }}"
    displayName: "Script: Add Build Tag"
```

Build tags are visible at the heading area when viewing a pipeline run page. eg.

![Screenshot of an Azure Pipelines run, with a tag highlighted with a red rectangle](screenshot-pipeline-run.png)

It is the programmatic equivalent of selecting the More Actions "..." menu when viewing a specific pipeline run, and then selecting **Edit tags**.

![Screenshot of the Edit Tags dialog](screenshot-edit-run-tags.png)

Don't confuse build tags with Git tags. They're completely different things!
