# Resume Frontend

Static HTML/CSS resume, live in AWS at **https://isaac.costantino.es**. Following [Cloud Resume Challenge](https://cloudresumechallenge.dev/docs/the-challenge/aws/) project.

## Architecture

**Frontend**
Browser → CloudFront (HTTPS) → S3 (private bucket)
**Backend**
Browser → API Gateway → Lambda → DynamoDB

The API lives in [backend repository](https://github.com/costantin0isaac/resume-backend).

## Stack

- **Content:** plain HTML and CSS, with a few lines of JavaScript for the visitor counter
- **Hosting:** Amazon S3, served only through CloudFront (Origin Access Control)
- **HTTPS:** AWS Certificate Manager certificate on a custom domain
- **DNS:** Cloudflare
- **CI/CD:** GitHub Actions

Related: [Backend repo](https://github.com/costantin0isaac/resume-backend): Lambda, API Gateway and DynamoDB, managed with Terraform