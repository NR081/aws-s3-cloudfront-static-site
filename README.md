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
_To be added._

## Problem I faced and how I fixed it
_To be added._

## Cost
_To be added after checking the AWS bill._
