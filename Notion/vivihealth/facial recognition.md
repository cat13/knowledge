We have concluded that making changes to the mobile side is unacceptable because it would change the entire workflow, and we don't have the resources to support such a level of change. Therefore, the following candidates will focus on back-end changes.

## Cyberlink

### Pros

The authorization is easy because it's running from the same environment as other services.

### Cons:

The resources required in the early stage are higher because it needs to set up a database, deploy servers, and test on our own infrastructure.

## Kairos

Kairos is a SaaS provider.

### Pros

1. SaaS, so we don't need to set up servers.
2. Provider API compares 2 images and gives confidence of similarity.
3. Good API documentation.

### Cons:

Does not support direct Google Cloud Storage access. We need to find a way to generate a URL for an image stored in GCP.

## BioID

BioID is a SaaS provider.

### Pros:

1. SaaS.
2. Pre-stored profile image, so only BAC image upload. Less network traffic.

### Cons:

1. Stores profile image at BioID, privacy concern?
2. API documentation is really bad.
3. No direct 1:1 image compare API. We need to pre-upload profile image.

  

## Amazon Rekognition

### Pros:

1. saas
2. good reputation
3. support 1:1 face compare api

### Cons:

1. the authorization might be most difficult one.
2. need an AWS account
3. The API does not support gcp cloud storage so either post image to S3 or post both image in binary every call.