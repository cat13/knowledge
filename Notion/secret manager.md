  
don't have to restart pod to refresh environment variable.  

**what problem we are trying to resolve.**

If you find yourself dissatisfied with k8s secrets for any reason, it may be beneficial to consider adding a new tool to your developer toolbox. This tool, named Secret Manager, could be just the solution you need. But what exactly is GCP Secret Manager? As the name suggests, this tool is specifically designed to manage sensitive data. It provides a secure storage system, ensuring that confidential information is kept hidden from those who lack the necessary permissions to view it. This protects your secrets from unauthorized access, enhancing the overall security of your operations.

  

### What Secret Manager Offers

A Web UI supports "what you see is what you get," meaning there are no strange base64 or sops coded strings.

The SDK supports a variety of languages such as Ruby, Python, Java, etc., to manage the secrets.

Expiration time and auto-rotation.

The feature of versioning and history in Secret Manager is invaluable, especially for bug analysis. It allows for tracking changes and revisions, which is crucial in identifying the cause of any issues that may arise.

An access audit is a log that shows who accessed the secret and at what time.

It's more secure than k8s secret because the secret is only saved in one place, while k8s secrets are stored in both GitLab CI/CD variables and k8s pods. Moreover, DevOps can grant me access to the k8s cluster without worrying about the secret being leaked.

During deployment, the secret manager automatically deploys secrets to all regions and clusters.

  

Why you might want to use it, here are the scenario I might consider using secret manager over k8s secret.

Dynamic deployment involves adding a new secret and making it available to the application without having to restart the pod or the application. The application needs to either reload the secret regularly or use a built-in SDK callback. The second option requires GCP Pub/Sub, but as far as I know, it doesn't require much code.

  

Complex values, like JSON, allow me to group tightly coupled data together, even though only a small portion of the data is sensitive. Using single strings in Kubernetes is straightforward, but implementing JSON can be challenging. The method that works for me involves encoding the JSON to base64 and decoding it in Java. While this is feasible, it's also cumbersome. Simplifying the value can help reduce the number of environment variables. The length of the environment might be another limiting factor.

  

Versioning is necessary as it allows quick rollback to the last working version in case of a production issue due to a faulty secret upload. By simply deleting the latest (faulty) version, the previous version automatically becomes the latest. Maintaining this history allows for easy reversion to a previous version of your secret if a newly uploaded one causes problems, thereby reducing downtime and resolving issues more efficiently.

  

Cons:

- It may require additional work on DevOps, such as IAM management.
- Developers need to understand the structure and API of the SDK, and add code to call the application.
- It might not work in some cases, such as when a secret needs to be loaded at the very beginning of an application's lifecycle and the network is not properly set up yet.
- Reliability and availability, since this involves a service call, the reliability and availability of the security manager might be slightly less than the environment variable approach.