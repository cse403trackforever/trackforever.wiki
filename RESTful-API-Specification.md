# trackforever-api

This API specification is WIP.

## Fetch all projects
* URL: trackforever/projects
* Method: POST
* Parameters
```Kotlin
{
    userId: String
}
```
***TODO - research authentification***

* Success response
```Kotlin
{
    userId: String,
    projects: [
        {
            id: String,
            ownerName: String,
            name: String,
            description: String,
            source: String
        }
    ]
}
```

## Fetch project details and issue summaries
This should return the whole project and nearly a full issue except for the comments.
* URL: trackforever/projects/{projectId}
* Method: GET
* Success response
```Kotlin
{
    id: String,
    ownerName: String,
    name: String,
    description: String,
    source: String,
    issues: [
        id: String,
        status: String,
        summary: String,
        labels: List<String>,
        numComments: Integer,
        submitterName: String,
        assignees: List<String>,
        timeCreated: Long,
        timeUpdated: Long,
        timeClosed: Long,
    ]
}
```

## Fetch issue details
* URL: trackforever/issues
* Method: POST
* Parameters
```Kotlin
{
    projectId: String,
    issueId: String
}
```
* Success response
```Kotlin
{
    id: String,
    projectId: String,
    status: String,
    summary: String,
    labels: List<String>,
    comments: [
        {
            commenterName: String,
            content: String
        }
    ]
    submitterName: String,
    assignees: List<String>,
    timeCreated: Long,
    timeUpdated: Long,
    timeClosed: Long
}
```

## Importing issues
* URL: trackforever/import/{sourceType}
* Method: POST
* Data parameters example:
```Kotlin
{
    project: String
}
```
Data parameters will be different for each source type. The example above is for Google Code.
* Success response. This will be used to navigate to the project's page.
```Kotlin
{
    projectId: String
}
```

* Error response may also be unique for each source type.

## Remove a project
* URL: trackforever/projects/{projectId}
* Method: DELETE
