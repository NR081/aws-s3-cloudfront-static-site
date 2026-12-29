# Static Website on AWS (S3 + CloudFront)

**Status:** In progress

## What it is
A small static website stored in a private Amazon S3 bucket and delivered over HTTPS by Amazon CloudFront.

## Planned design
Visitor -> CloudFront (HTTPS) -> private S3 bucket (Origin Access Control)

Later: custom domain with Route 53 and AWS Certificate Manager.

## Files
- `index.html` - home page
- `error.html` - "page not found" page
- `style.css` - design

## Why these choices
- Private bucket: visitors cannot open the files directly from S3.
- CloudFront: adds HTTPS and serves files from locations near the visitor.

## Steps I followed
# AWS Static Website Hosting Using Amazon S3 and CloudFront

## 1. Project Overview

The objective of this project was to build and deploy a static website using AWS services while following secure hosting practices.

Instead of making the S3 bucket publicly accessible, I used Amazon CloudFront with Origin Access Control (OAC) to deliver website content securely.

I also configured HTTPS and connected a custom subdomain.

**Live Website:** https://s3-project.techscriptlab.com/

## 2. AWS Services and Technologies Used

- **Amazon S3:** Stores static website files (HTML, CSS, JavaScript, and images).
- **Amazon CloudFront:** Delivers website content through a global content delivery network.
- **Origin Access Control (OAC):** Allows CloudFront to access the private S3 bucket securely.
- **AWS Certificate Manager (ACM):** Provides the SSL/TLS certificate for HTTPS.
- **Cloudflare DNS:** Manages the custom subdomain and DNS records.
- **Custom Domain:** `s3-project.techscriptlab.com`

## 3. Implementation Steps

### Step 1: Create an S3 Bucket

Created an S3 bucket to store the static website files.

**Configuration:**

- Selected account-specific bucket naming.
- Disabled bucket versioning.
- Enabled default encryption using SSE-S3.
- Kept S3 Block Public Access enabled.
- Left Object Lock disabled.
- Uploaded the static website files.

The bucket was kept private rather than enabling public access.

### Step 2: Create a CloudFront Distribution

Created a CloudFront distribution and connected it to the S3 bucket.

**Configuration:**

- Selected the S3 bucket as the origin.
- Configured Origin Access Control (OAC).
- Set `index.html` as the default root object.
- Selected Redirect HTTP to HTTPS as the viewer protocol policy.
- Left custom error responses unconfigured.
- Kept AWS WAF disabled to avoid additional costs.

### Step 3: Configure Origin Access Control (OAC)

Created an Origin Access Control for the S3 origin.

OAC was configured to sign requests so that CloudFront could securely retrieve objects from the private S3 bucket.

The S3 bucket policy was configured to grant the CloudFront distribution permission to access the objects.

This allowed the website to remain publicly accessible through CloudFront without making the S3 bucket public.

### Step 4: Request an SSL/TLS Certificate

Used AWS Certificate Manager to request a public SSL/TLS certificate.

**Configuration:**

- Domain: `s3-project.techscriptlab.com`
- Validation method: DNS validation
- Key algorithm: RSA 2048
- Export: Disabled
- AWS Region: US East (N. Virginia), `us-east-1`

The certificate was requested in `us-east-1` because CloudFront requires ACM certificates in this region.

After successful DNS validation, the certificate status changed to **Issued**.

### Step 5: Configure CloudFront with the Custom Domain

Updated the CloudFront distribution:

- Added `s3-project.techscriptlab.com` as an alternate domain name.
- Attached the issued ACM certificate.
- Saved the configuration and waited for deployment.

### Step 6: Configure DNS in Cloudflare

Since Cloudflare was managing the domain's authoritative DNS, I added the required DNS records there.

Created a CNAME record:

| Setting | Value |
|---|---|
| Type | CNAME |
| Name | `s3-project` |
| Target | `d3hpm5z6623uwz.cloudfront.net` |
| Proxy Status | DNS only |
| TTL | Auto |

I also added the ACM DNS validation CNAME record in Cloudflare and kept it DNS only.

### Step 7: Test the Website

After CloudFront deployment and DNS propagation, I accessed the website through:

**https://s3-project.techscriptlab.com/**

Verified that the website loaded successfully over HTTPS.

## 4. Challenges Faced and How I Resolved Them

### Challenge 1: ACM Certificate Validation Failed

**Problem:**

The ACM certificate initially remained in Pending validation.

The DNS validation record had been added to Route 53, but Cloudflare was managing the domain's authoritative DNS.

**Solution:**

I identified that the validation record needed to be added to Cloudflare instead.

I copied the exact CNAME name and value provided by ACM into Cloudflare and selected DNS only.

After DNS validation, the certificate status changed to Issued.

### Challenge 2: Incorrect DNS Record Name

**Problem:**

The first Cloudflare CNAME record was created with an incorrect name.

**Solution:**

Corrected the record name to `s3-project`, ensuring that the complete hostname was `s3-project.techscriptlab.com`.

### Challenge 3: Website Showing DNS_PROBE_FINISHED_NXDOMAIN

**Problem:**

The custom subdomain initially failed to open in the browser, even though the CloudFront distribution was configured.

**Troubleshooting:**

Used Windows Command Prompt to check DNS resolution:

```bash
nslookup -type=CNAME s3-project.techscriptlab.com 1.1.1.1
```

The public DNS resolver returned the expected CloudFront hostname.

I also checked the domain using:

```bash
nslookup s3-project.techscriptlab.com 1.1.1.1
```

**Solution:**

Flushed the Windows DNS cache using:

```bash
ipconfig /flushdns
```

Then opened Chrome's internal DNS page:

```text
chrome://net-internals/#dns
```

Clicked **Clear host cache**.

After clearing the cached DNS information, the custom domain opened successfully.

### Challenge 4: CloudFront Still Displayed DNS Not Pointing

**Problem:**

Even after the website started working through the custom domain, CloudFront continued to display a DNS not pointing status.

**Resolution:**

Verified that the custom domain resolved to the correct CloudFront distribution and that the website was accessible.

The status indicator may take additional time to recognize DNS changes. I avoided changing working DNS records unnecessarily.

## 5. Security Configuration

The project follows these security practices:

- Kept the S3 bucket private.
- Enabled S3 Block Public Access.
- Used Origin Access Control (OAC).
- Restricted S3 access through the CloudFront distribution's bucket policy.
- Configured HTTPS using an ACM certificate.
- Redirected HTTP requests to HTTPS.
- Used DNS-only records for the CloudFront custom domain and ACM validation.

## 6. Final Outcome

Successfully deployed a static website using Amazon S3 and Amazon CloudFront.

The website is accessible through a custom subdomain over HTTPS, while the S3 bucket remains private.

This project provided hands-on experience with AWS object storage, content delivery, DNS configuration, SSL/TLS certificates, and secure access between AWS services.

## 7. Key Learnings

Through this project, I gained practical experience in:

- Hosting static websites using Amazon S3.
- Configuring CloudFront distributions and origins.
- Implementing Origin Access Control.
- Managing SSL/TLS certificates through ACM.
- Connecting custom domains to CloudFront.
- Troubleshooting DNS propagation and browser DNS caching.
- Understanding the relationship between DNS providers, CloudFront, and ACM.

## 8. Project Architecture

```text
                    Website Visitors
                           |
                           |
                        HTTPS
                           |
                           v
                 CloudFront Distribution
                           |
                           |
                  Origin Access Control
                         (OAC)
                           |
                           v
                    Private S3 Bucket
                           |
                           v
                  Static Website Files
                (HTML, CSS, JavaScript)
```

**DNS and certificate management:**

- Cloudflare manages the custom domain's DNS records.
- AWS Certificate Manager provides the SSL/TLS certificate.
- CloudFront uses the certificate to serve the website over HTTPS.

## 9. Project Screenshots

Screenshots demonstrating the implementation and configuration will be added here.

- S3 bucket configuration
- S3 bucket permissions and policy
- CloudFront distribution
- CloudFront origin and OAC configuration
- ACM certificate status
- Cloudflare DNS configuration
- Live website

---

**Project:** AWS Static Website Hosting Using Amazon S3 and CloudFront  
**Domain:** https://s3-project.techscriptlab.com/  
**Status:** Deployed
## 10. Project Cost

This project uses AWS services with usage-based pricing.

| AWS Service | Pricing Model |
|---|---|
| Amazon S3 | Storage, requests, and data transfer |
| Amazon CloudFront | Data transfer and HTTP/HTTPS requests |
| AWS Certificate Manager | Public SSL/TLS certificate used with CloudFront at no additional certificate charge |
| Cloudflare DNS | DNS management |

**Cost Optimization:**

- Kept AWS WAF disabled to avoid additional costs.
- Used SSE-S3 encryption instead of AWS KMS.
- Used a private S3 bucket with CloudFront OAC.
- Monitored resource usage to avoid unnecessary expenses.

**Note:** Actual costs depend on storage, website traffic, requests, and data transfer. Refer to AWS Cost Explorer for the actual project expenses.






