# Deployment

## Containerization

- All our deployments are containerized using Docker and images are used to deploy revisions, allowing for easy traffic management and A/B testing.

## Scalability

- Cloud SQL and Cloud Run instances on GCP are configured to handle multitudes of requests when required and be highly fail-safe.

## Continous Deployment

- The project is deployed automatically from our codebase on GitHub to GCP Cloud Build. 

# Security

All data is stored on the cloud and sensitive data like passwords are additionally hashed and salted with PBKDF2-SHA256. 