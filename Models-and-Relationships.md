Bedrocket API
===============

## Models

### 1. Artifact
- There are many different kinds of artifacts distinguished by their `type_name`, 
e.g. video_artifact, video_article_artifact, tag_artifact, author_artifact
- 

### 2. Artifact Relationship
- Signals the relationship between two artifacts
  + Different kinds of relationships are distinguished by `name` (which could be 'category', 'group' or 'author', etc)
  + `artifact_id`: id of the parent artifact
  + `related_artifact_id`: id of the child artifact

- Example: 
- Video article artifact & Video artifact
  + `name: 'component'`
  + `artifact_id: [video article artifact id]`
  + `related_artifact_id: [video article artifact id]`

- Video article artifact & tag/group/playlist/author artifact
  + `name: ['category' or 'group' or 'author']`
  + `artifact_id`: [id of the other artifact]
  + `related_artifact_id`: [id of the video article artifact]

### 3. Artifact Locator
