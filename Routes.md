| endpoint        |type| use           | data in body | needed in t2m |
| ------------- |---|----------|-----|---|
|/projecttemplate| post | Used to send a data object containing project, group and layer data. | ILayerTemplate (MapLayerFactory.ts)| yes |
|/requestproject| post | Requests a project. Should return the requested project when it exists or create a new project if the requested project does not exist.| Project | yes |
|/updategrouptitle| post | Used to change a group title | {oldTitle: string, newTitle: string, projectId: string}| yes |
|/clearproject|post | Used to remove all groups and layers from a project | {projectId: string}| yes |
|/api/projects | get | Used to get a list of projects for the logged in user | tbd | yes|
|/api/projects/{projectId}| get | Used to get a project | - | yes|
|/api/projects/{projectId}| put | Used to update a project | - | yes|
|/api/layers/{layerId} | get | Used to get a layer | - | yes |
|/api/layers/{layerId} | put | Used to update a layer | - | yes |
|/api/projects/{projectId} /group/{groupId}/layer/{layerId}| delete | Used to delete a layer | - | yes| 