# Hosting (console step-by-step)

Step-by-step instructions for hosting the static `index.html` app on AWS using S3 + CloudFront + ACM + Route53.

## Console step-by-step (recommended, secure approach)

1. Create an S3 bucket
   - Pick a bucket name.
   - Region: pick your preferred region.
   - Keep "Block all public access" enabled.

2. Upload files
   - Upload `index.html`.

3. Create a CloudFront distribution
   - Origin: choose the S3 bucket as the origin.
   - Restrict bucket access: enable Origin Access Control (OAC). The console will guide you through creating an OAC and applying the proper bucket policy. This keeps the S3 bucket private.
   - Alternate Domain Names (CNAMEs): add the domain you will use.
   - SSL Certificate: cloudFront will automatically request a certificate from ACM.
   - Default root object: `index.html` (no leading slash).
   - Create distribution and wait for "Deployed" status.
   - Cloudfront can set DNS records for you.

