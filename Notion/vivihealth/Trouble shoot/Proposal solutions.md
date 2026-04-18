# Why?

Microsoft Azure will stop its facial recognition service in 2 weeks. Vivi needs to replace Azure's facial recognition service as soon as possible.

# Replacement Service

CyberLink FaceMe: [https://www.cyberlink.com/faceme](https://www.cyberlink.com/faceme)

# Current Approach

```Mermaid
sequenceDiagram

	 participant Mobile
   participant AccountService
   participant BinaryFileService
   participant cloud_storage
   participant telemetry
   participant Azure

   Mobile->>AccountService: send image and metadata for facial recognition
   AccountService->>AccountService: get patient profile image
   AccountService->>BinaryFileService: Save new BAC image and verify match
   BinaryFileService->>cloud_storage: save new BAC image.
   BinaryFileService->>Azure: compare image with cloud_storage image ID
   BinaryFileService->>AccountService: Result of image verification
   BinaryFileService->>telemetry: update BAC result for future reference.
   AccountService->>Mobile: result of image post.

```

# Replacement Plan

## Option 1: Using CyberLink SDK from Mobile Side

Instead of sending images to the backend, use the CyberLink SDK to compare images and send the BAC result to the backend storage for future reference.

### Pros:

1. Guaranteed to work because this is how the CyberLink SDK is suggested.
2. Less backend resources required because the image comparison is done on the mobile side.

### Cons:

1. Workflow change. The frontend no longer sends BAC to the backend first. It only sends the result to the backend once facial comparison is finished. We need to clarify what happens if verification fails due to network issues with CyberLink. Should the frontend retry? Should the frontend send log information to the backend for failed CyberLink requests?
2. Both front-end and back-end need to be changed. The backend needs to add a new endpoint to save BAC results and an API for logging failed facial comparisons.

## Option 2: Call CyberLink API to Compare Faces from Backend

Follow the current workflow. Instead of calling Azure, call the CyberLink API to compare faces.

### Pros:

1. No significant workflow change.
2. No frontend change.

### Cons:

1. No guarantee this approach will work because I don't have any documentation that indicates CyberLink provides an endpoint to compare two images. The SDK is not an endpoint.
2. Not sure if CyberLink can access GCP cloud storage to grab images.