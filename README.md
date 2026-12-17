# TradeFlow – AWS Static Website Infrastructure Deployment

**Project Type:** AWS Cloud Infrastructure  
**Status:** Successfully Deployed  
**AWS Services:** Amazon S3 | Amazon CloudFront | AWS WAF  
**Security:** Private S3 Bucket | Origin Access Control (OAC)  
**Live Website:** [https://d2e4nw1xgphuaq.cloudfront.net/](https://d2e4nw1xgphuaq.cloudfront.net/)

---

## 1. Overview

This project demonstrates my practical understanding of how different AWS services communicate and integrate to deliver secure and scalable cloud infrastructure.

The objective was to deploy a static website using Amazon S3 as the storage origin and Amazon CloudFront as the content delivery network (CDN). I also integrated AWS Web Application Firewall (WAF) to introduce an additional layer of application protection against malicious web traffic and common web-based threats.

Throughout this project, I gained practical experience with AWS storage, content distribution, access management, security configurations, and infrastructure troubleshooting.

## 2. Table of Contents

- [Overview](#1-overview)
- [Table of Contents](#2-table-of-contents)
- [Architectural Diagram](#3-architectural-diagram)
- [Deployment Steps](#4-deployment-steps)
- [Challenges and Lessons Learned](#5-challenges-and-lessons-learned)
- [Cost Management](#6-cost-management)
- [Future Improvements](#7-future-improvements)
- [Clean Up](#8-clean-up)

## 3. Architectural Diagram

The infrastructure consists of Amazon S3 as the storage layer, CloudFront as the content distribution layer, and AWS WAF as an additional security layer.

### Architecture Components

| AWS Service | Responsibility |
|---|---|
| Amazon S3 | Stores static website files and assets |
| Amazon CloudFront | Distributes website content through edge locations |
| AWS WAF | Filters malicious web requests using configured rules |
| Origin Access Control (OAC) | Secures communication between CloudFront and the private S3 origin |
| S3 Bucket Policy | Authorizes the designated CloudFront distribution to retrieve objects |

### Request Flow

1. A visitor sends an HTTP/HTTPS request to the CloudFront distribution.
2. AWS WAF evaluates incoming requests against the configured web ACL rules.
3. CloudFront checks its cache for the requested content.
4. If the content is cached, CloudFront delivers it directly.
5. If the content is not cached, CloudFront sends a signed request to the S3 origin through OAC.
6. The S3 bucket policy authorizes the designated distribution.
7. S3 returns the requested object to CloudFront.
8. CloudFront delivers the content to the visitor over HTTPS.

### Architecture Diagram

![TradeFlow AWS Architectural Diagram](<Architectural Diagram.png>)

## 4. Deployment Steps

### Step 1: Preparing the Static Website

I first prepared the static website files required for deployment, including HTML, CSS, JavaScript, and other associated assets.

### Step 2: Creating the Amazon S3 Bucket

I created an Amazon S3 bucket to serve as the storage origin for the website.

During configuration:

- Enabled Block All Public Access.
- Maintained private bucket permissions.
- Prepared the bucket to store the website files.

![Created S3 Bucket](image.png)

### Step 3: Uploading Website Files

I uploaded the prepared static website files and associated assets to the S3 bucket while maintaining the required directory structure.

![Uploaded static website files](image-1.png)

### Step 4: Creating the CloudFront Distribution and Configuring AWS WAF

I created an Amazon CloudFront distribution and configured the S3 bucket as its origin.

During the configuration:

- Enabled private S3 bucket access through Origin Access Control (OAC).
- Configured CloudFront to access the S3 objects securely.
- Allowed AWS to automatically update the S3 bucket policy to grant the distribution the required access.
- Integrated AWS WAF with the CloudFront distribution to filter malicious web requests and provide an additional security layer.

![Created CloufFront Distribution](image-2.png)

### Step 5: Initial Deployment Testing

After deploying the distribution, I attempted to access the website through its CloudFront URL.

However, the website did not load as expected.

I investigated the issue and discovered that I needed to specify the website's entry-point file (`index.html`) in the URL to access the homepage.

This helped me understand how CloudFront handles requests to the distribution's root path and how default root objects work.

![Initial deployment testing](image-3.png)

### Step 6: Configuring the Default Root Object

To eliminate the need to manually specify `index.html` whenever accessing the website, I updated the Default Root Object configuration in CloudFront.

I specified the appropriate index file, allowing CloudFront to serve the homepage whenever visitors accessed the distribution's root URL.

Following this configuration, the website became accessible directly through the CloudFront domain.

![Configured Default Root Object](image-4.png)

### Live Deployment

[Visit TradeFlow](https://d2e4nw1xgphuaq.cloudfront.net/)

![Live Deployment](image-5.png)

## 5. Challenges and Lessons Learned

### Challenge: Website Not Loading Through the CloudFront Root URL

During the initial deployment test, accessing the CloudFront distribution URL did not return the expected homepage.

**Investigation and Resolution**

I researched the issue and discovered that CloudFront needed a configured Default Root Object to identify which file to serve when a visitor accessed the distribution's root URL.

I updated the distribution settings to specify the website's `index.html` file.

This resolved the issue and allowed visitors to access the website without manually specifying the filename.

### Key Lessons Learned

Through this experience, I gained a better understanding of:

- How Amazon S3 and CloudFront communicate.
- How to configure private S3 origins.
- How Origin Access Control works.
- How S3 bucket policies authorize CloudFront access.
- How CloudFront handles default root objects.
- How AWS WAF adds a layer of web application protection.
- How to troubleshoot content delivery and configuration issues.

## 6. Cost Management

I considered AWS resource consumption throughout the project.

Potential cost components included:

- Amazon S3 storage and API requests.
- CloudFront data transfer and HTTP/HTTPS requests.
- AWS WAF web ACL and request charges.

I also monitored the resources associated with the project and ensured they were removed after completing the deployment exercise to avoid unnecessary ongoing charges.

Actual expenditure depends on resource usage and the applicable AWS pricing model.

## 7. Future Improvements

Although the infrastructure was deployed successfully through the AWS Management Console, I intend to improve the implementation through the following enhancements:

- **Infrastructure as Code:** Re-deploy the entire infrastructure using Terraform.
- **Deployment Automation:** Implement automated website deployments using GitHub Actions.
- **Custom Domain:** Configure a custom domain using Amazon Route 53.
- **Security Enhancement:** Improve WAF rule configuration and monitoring.
- **Observability:** Integrate CloudWatch monitoring and logging.

## 8. Clean Up

After successfully completing and testing the project, I proceeded to clean up the AWS resources to prevent unnecessary ongoing charges.

The cleanup process involved:

1. Disabled the CloudFront distribution.
2. Cancelled the free plan associated with the deployment.
3. Deleted the CloudFront distribution after disabling it.
4. Deleted all objects stored in the S3 bucket.
5. Deleted the S3 bucket.

This ensured that the infrastructure resources created specifically for this project were removed after the exercise.

---

## Conclusion

This project provided practical experience in deploying and integrating multiple AWS services to deliver static website content securely.

By combining Amazon S3, CloudFront, Origin Access Control, and AWS WAF, I gained a better understanding of cloud storage, content delivery, service integration, and basic cloud security practices.

It also reinforced the importance of troubleshooting, understanding service configurations, and validating infrastructure after deployment.

**Built and deployed as part of my AWS Cloud Engineering learning journey.**