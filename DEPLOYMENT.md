# Portfolio Deployment Setup

## Prerequisites
1. AWS Account with S3 bucket created
2. GitHub repository for your portfolio

## AWS Setup

### 1. Create S3 Bucket
```bash
aws s3 mb s3://your-portfolio-bucket-name
```

### 2. Enable Static Website Hosting
```bash
aws s3 website s3://your-portfolio-bucket-name --index-document index.html
```

### 3. Set Bucket Policy (Make it public)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-portfolio-bucket-name/*"
    }
  ]
}
```

### 4. Create IAM User for GitHub Actions
- Create IAM user with programmatic access
- Attach policy: `AmazonS3FullAccess` (or create custom policy with s3:PutObject, s3:DeleteObject, s3:ListBucket)
- Save Access Key ID and Secret Access Key

## GitHub Setup

### Add Secrets to GitHub Repository
Go to: Repository → Settings → Secrets and variables → Actions → New repository secret

Add these secrets:
- `AWS_ACCESS_KEY_ID`: Your IAM user access key
- `AWS_SECRET_ACCESS_KEY`: Your IAM user secret key
- `S3_BUCKET_NAME`: Your S3 bucket name (e.g., your-portfolio-bucket-name)

## Deploy
Push to main branch and GitHub Actions will automatically deploy to S3.

## Access Your Website
Your portfolio will be available at:
`http://your-portfolio-bucket-name.s3-website-us-east-1.amazonaws.com`
