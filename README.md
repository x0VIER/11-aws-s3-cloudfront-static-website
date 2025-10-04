# Lab 11: Static Website Hosting on AWS S3 & CloudFront

## Overview

This lab demonstrates how to host a static website efficiently and securely on Amazon S3, and then accelerate its delivery globally using Amazon CloudFront. Participants will learn to configure S3 buckets for web hosting, set up CloudFront distributions, and manage DNS records for a custom domain, showcasing fundamental AWS web infrastructure skills.

## Technologies Used

*   AWS S3 (Simple Storage Service)
*   AWS CloudFront
*   AWS Route 53 (for custom domain, optional but recommended)
*   Static HTML/CSS/JS website files
*   Git & GitHub

## Learning Objectives

Upon completion of this lab, you will be able to:

*   Configure an S3 bucket for static website hosting.
*   Manage S3 bucket policies for public access.
*   Create and configure an Amazon CloudFront distribution to serve content from S3.
*   Understand the benefits of a Content Delivery Network (CDN).
*   (Optional) Configure a custom domain name using Route 53 and associate it with CloudFront.
*   Implement basic security best practices for static websites.

## Lab Structure

```
.gitignore
README.md
website/
├── index.html
├── style.css
└── script.js
```

## Setup Instructions

1.  **AWS Account:** Ensure you have an active AWS account with appropriate permissions to create S3 buckets, CloudFront distributions, and (optionally) Route 53 hosted zones.
2.  **AWS CLI (Optional):** Install and configure the AWS Command Line Interface for programmatic interaction, though the AWS Management Console can be used for all steps.
3.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/11-aws-s3-cloudfront-static-website.git
    cd 11-aws-s3-cloudfront-static-website
    ```
4.  **Prepare Website Files:** Place your static website files (e.g., `index.html`, `style.css`, `script.js`) into the `website/` directory.

## Lab Tasks

### Task 1: Configure S3 for Static Website Hosting

*   Create two S3 buckets: one for your website content (e.g., `my-static-website-example.com`) and another for logging (e.g., `my-static-website-logs-example.com`).
*   Upload your `website/` files to the content bucket.
*   Enable static website hosting on the content bucket, specifying `index.html` as the index document.
*   Configure a bucket policy to allow public read access to your website content.
*   Test direct access to your S3 website endpoint.

### Task 2: Create and Configure a CloudFront Distribution

*   Create a new CloudFront web distribution.
*   Set your S3 content bucket as the origin.
*   Configure an Origin Access Control (OAC) to restrict direct S3 bucket access, ensuring all traffic goes through CloudFront.
*   Configure caching behaviors, viewer protocols (e.g., redirect HTTP to HTTPS), and default root object.
*   Wait for the CloudFront distribution to deploy (this can take 10-15 minutes).
*   Once deployed, test access to your website using the CloudFront domain name.

### Task 3: (Optional) Custom Domain with Route 53

*   If you own a domain name, create a Hosted Zone in Route 53 for your domain.
*   Create an A record (Alias record) that points your domain (e.g., `www.yourdomain.com`) to your CloudFront distribution.
*   Request and attach an SSL/TLS certificate from AWS Certificate Manager (ACM) to your CloudFront distribution for HTTPS.
*   Verify your website is accessible via your custom domain with HTTPS.

## Expected Outcome

By the end of this lab, you will have a static website hosted on S3 and served globally via CloudFront, demonstrating proficiency in AWS web hosting and CDN services. Your `README.md` should include screenshots or output confirming successful deployment and access, along with the S3 and CloudFront endpoints.

## Contribution

Feel free to fork this repository, implement your solutions, and submit pull requests. Constructive feedback and improvements are always welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

