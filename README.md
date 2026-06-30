# AWS S3 Bucket Lab

<p align="center">

![AWS S3 Flow](images/ChatGPT%20Image%20Jun%2030,%202026,%2003_05_29%20AM.png)

</p>

---

# Amazon S3 (Simple Storage Service)

This project demonstrates a complete hands-on lab for **Amazon S3** on AWS.

The lab explains how to create an S3 Bucket, understand Bucket Types, Regions, Bucket Namespace, Object Ownership, Uploading Objects, Object Permissions, and Static Website Hosting.

---

# Project Objectives

This lab covers:

- Create an Amazon S3 Bucket
- Understand AWS Regions
- General Purpose Bucket
- Directory Bucket
- Bucket Namespace
- Global Namespace
- Bucket Naming
- Object Ownership
- ACL
- Block Public Access
- Upload Objects
- Copy ARN
- Copy URL
- Copy S3 URI
- Access Denied
- Static Website Hosting

---

# Architecture Flow

```
AWS Console
      │
      ▼
 Search Amazon S3
      │
      ▼
 Create Bucket
      │
      ▼
 General Configuration
      │
      ├──────── AWS Region
      │
      ├──────── Bucket Type
      │            │
      │            ├── General Purpose
      │            │
      │            └── Directory Bucket
      │
      ├──────── Bucket Namespace
      │
      ├──────── Bucket Name
      │
      ├──────── Object Ownership
      │
      ├──────── ACL
      │
      ├──────── Block Public Access
      │
      ▼
 Create Bucket
      │
      ▼
 Upload Objects
      │
      ▼
 S3 Bucket
      │
      ├── Copy ARN
      ├── Copy URL
      ├── Copy URI
      ├── Open Object
      └── Static Website Hosting
```

---

# Amazon S3

Amazon S3 stands for

> **Simple Storage Service**

Amazon S3 is an Object Storage Service provided by AWS.

It allows users to store any type of file securely in the cloud.

Examples include

- Images
- Videos
- Documents
- PDFs
- ZIP files
- Backups
- Logs

Everything stored inside Amazon S3 is called an **Object**.

---

# Step 1 — Search for Amazon S3

Open the AWS Management Console.

Search for

```
S3
```

Open

```
Amazon S3
```

Screenshot

![Search S3](images/Screenshot%202026-06-30%20024700.png)

---

# Step 2 — Create Bucket

Click

```
Create Bucket
```

A Bucket is a logical container that stores Objects.

You cannot upload files directly into Amazon S3 without creating a Bucket first.

---

# General Configuration

The first section is

```
General Configuration
```

This section contains

- AWS Region
- Bucket Type
- Bucket Namespace
- Bucket Name

---

# AWS Region

Every Bucket belongs to one AWS Region.

Example

```
US East (N. Virginia)

us-east-1
```

or

```
US East (Ohio)

us-east-2
```

Changing the AWS Region changes the location where the Bucket will be created.

Screenshot

![Region](images/Screenshot%202026-06-30%20024726.png)

---

# Why Region Matters

The selected Region determines where your Bucket physically exists.

Example

```
Ohio

↓

Bucket stored inside Ohio Region
```

Another example

```
N. Virginia

↓

Bucket stored inside N. Virginia Region
```

Regions are isolated from each other.

Buckets remain inside the Region where they were created.

---

# Bucket Types

AWS provides two Bucket Types.

- General Purpose Bucket
- Directory Bucket

---

# General Purpose Bucket

This is the default option.

Recommended for almost every workload.

Advantages

- High Durability
- High Availability
- Supports all Storage Classes
- Stores Objects across multiple Availability Zones

Screenshot

![General Purpose](images/Screenshot%202026-06-30%20024819.png)

Example

```
Region

├── AZ-A
├── AZ-B
└── AZ-C

Object Copies

AZ-A ✔
AZ-B ✔
AZ-C ✔
```

Because Objects are distributed across multiple AZs, they remain safe even if one Availability Zone fails.

---

# Directory Bucket

Directory Bucket is designed for workloads requiring ultra-low latency.

Unlike General Purpose Bucket,

it stores Objects inside

```
Single Availability Zone
```

Screenshot

![Directory Bucket](images/Screenshot%202026-06-30%20024808.png)

Advantages

- Faster
- Lower latency

Limitations

- Lower durability compared to General Purpose
- Uses S3 Express One Zone

Therefore,

General Purpose Bucket is recommended for most use cases.

---   
# Bucket Namespace

After selecting the Bucket Type, AWS asks you to choose the Bucket Namespace.

There are two options:

- Global Namespace
- Account Regional Namespace

---

# Global Namespace

The default option is:

```
Global Namespace
```

This means that every Bucket Name must be **globally unique** across all AWS accounts.

For example:

```
my-images
```

If another AWS user already owns this Bucket Name, you cannot create it.

This is similar to Internet Domain Names.

Example:

```
google.com
```

Only one person or organization can own the same domain name.

The same concept applies to S3 Bucket Names.

---

# Why is Global Namespace Important?

Bucket Names are used in URLs.

Example:

```
https://sakr-962639302575.s3.us-east-1.amazonaws.com
```

Since Bucket Names appear in public URLs, AWS requires them to be unique worldwide.

---

# Recommended Bucket Naming

A common best practice is to append your AWS Account ID.

Example

```
sakr-962639302575
```

Advantages

- Unique
- Easy to identify
- Prevents naming conflicts

---

# Account Regional Namespace

AWS also provides

```
Account Regional Namespace
```

This option creates Bucket Names that are unique only inside your AWS Account.

Another AWS Account can still create the same Bucket Name.

This option is useful for private environments.

---

# Bucket Name Screenshot

![Bucket List](images/Screenshot%202026-06-30%20025049.png)

---

# Object Ownership

The next section is

```
Object Ownership
```

AWS recommends

```
ACL Disabled
```

This is the default and recommended configuration.

---

# What is Object Ownership?

Suppose User A owns the Bucket.

Another user uploads a file into that Bucket.

Who owns the uploaded file?

With

```
ACL Disabled
```

The Bucket Owner automatically owns every uploaded Object.

This simplifies permission management.

---

# Access Control List (ACL)

ACL stands for

```
Access Control List
```

ACL is the old permission system used by Amazon S3.

AWS now recommends using

- IAM Policies
- Bucket Policies

instead of ACL.

Therefore

```
ACL Disabled
```

is considered the best practice.

---

# Why Disable ACL?

Advantages

- Easier permission management
- Better security
- Follows AWS Best Practices
- Bucket Owner always controls uploaded Objects

---

# Block Public Access

One of the most important sections during Bucket creation is

```
Block Public Access
```

This setting protects your Bucket from accidental public exposure.

AWS enables it by default.

---

# Default Behavior

```
✔ Block Public Access
```

Meaning

Only authenticated users with permissions can access the Bucket.

The general public cannot.

---

# Why is this Important?

Imagine you upload

- Customer data
- Company documents
- Backups
- Private images

Without Block Public Access,

anyone on the Internet could potentially access your files if permissions were misconfigured.

AWS protects you by blocking public access by default.

---

# Private Bucket

When Block Public Access is enabled,

your Bucket behaves like this

```
Internet Users
        │
        ▼

Access Denied

        ▲

Bucket Owner
        │

Allowed
```

Only the Bucket Owner (or users with IAM permissions) can access the Objects.

---

# Can Public Access Be Enabled Later?

Yes.

You can disable Block Public Access later if you need to

- Host a Static Website
- Share public files
- Publish downloadable content

However,

AWS recommends keeping it enabled unless public access is absolutely required.

---

# Create Bucket

After completing all the previous settings,

click

```
Create Bucket
```

AWS creates the Bucket successfully.

You will then see

- Bucket Name
- AWS Region
- Creation Date

Screenshot

![Bucket Created](images/Screenshot%202026-06-30%20025049.png)

---

# Available Bucket Actions

Once the Bucket is created, AWS provides several management options.

These include

- Copy ARN
- Empty Bucket
- Delete Bucket

---

# Copy ARN

Every AWS Resource has a unique ARN.

Example

```
arn:aws:s3:::sakr-962639302575
```

ARN stands for

```
Amazon Resource Name
```

ARNs are commonly used in

- IAM Policies
- Bucket Policies
- AWS CLI
- Terraform
- CloudFormation

---

# Empty Bucket

The Empty Bucket action removes all Objects stored inside the Bucket.

The Bucket itself remains.

Example

```
Bucket

↓

Delete all Objects

↓

Bucket still exists
```

---

# Delete Bucket

Delete Bucket permanently removes the Bucket.

Important:

AWS will not allow Bucket deletion while Objects still exist inside it.

You must first

```
Empty Bucket

↓

Delete Bucket
```

---

# Pricing

Creating an S3 Bucket is completely FREE.

AWS charges only for

- Storage
- Requests
- Data Transfer
- Additional Features

If the Bucket is empty,

there is essentially no storage cost.
# Upload Objects

After creating the Bucket,

open it by clicking on its name.

Inside the Bucket you will find several options such as

- Upload
- Create Folder
- Delete
- Copy S3 URI
- Copy URL
- Open

---

# Upload Files

Click

```
Upload
```

AWS gives two options

```
Upload Files

or

Upload Folder
```

Choose the file you want to upload from your local computer.

Screenshot

![Upload](images/Screenshot%202026-06-30%20025219.png)

---

# Destination

Before uploading,

AWS displays the destination path.

Example

```
s3://sakr-962639302575
```

This means the file will be stored inside that Bucket.

---

# Additional Upload Settings

Before clicking Upload,

AWS allows you to configure

- Permissions
- Properties
- Storage Class
- Encryption

For this lab,

the default settings were used.

Finally click

```
Upload
```

After a few seconds,

AWS displays

```
Upload Successful
```

---

# Objects Inside Amazon S3

Everything stored inside Amazon S3 is called

```
Object
```

Objects can be

- Images
- Videos
- PDFs
- ZIP files
- Documents
- Any binary file

Amazon S3 does **not** store traditional files and folders like Windows.

Everything is stored as an Object.

---

# Understanding Folders

Although AWS allows you to create folders,

they are not real folders.

When you click

```
Create Folder
```

AWS actually creates a Prefix.

Example

```
Images/

photo1.png

photo2.png
```

Internally,

Amazon S3 stores

```
Images/photo1.png

Images/photo2.png
```

There is no physical folder.

Folders are simply part of the Object Key.

---

# Object Example

```
Bucket

↓

Images

↓

cat.png
```

Actual Object Key

```
Images/cat.png
```

---

# Available Object Actions

After uploading,

select the Object.

AWS provides actions including

- Open
- Download
- Delete
- Copy URL
- Copy S3 URI

---

# S3 URI

Example

```
s3://sakr-962639302575/photo.png
```

The S3 URI is understood only by AWS services.

Examples

- AWS CLI
- SDK
- Lambda
- EC2
- Terraform

If you paste the URI into Google Chrome,

nothing will open.

This is expected.

---

# Why Doesn't S3 URI Work?

Because

```
s3://
```

is **not** an Internet protocol.

Browsers understand

- HTTP
- HTTPS

but not

```
s3://
```

---

# Object URL

AWS also provides an Object URL.

Example

```
https://sakr-962639302575.s3.us-east-1.amazonaws.com/photo.png
```

This is a normal HTTPS link.

Browsers can open it.

---

# Access Denied

If you paste the Object URL into your browser,

AWS returns

```
Access Denied
```

Screenshot

![Access Denied](images/Screenshot%202026-06-30%20025358.png)

---

# Why Does Access Denied Appear?

Because

Objects are

```
Private by Default
```

Only the Bucket Owner has permission to read them.

Public users do not.

---

# Why Does "Open" Work Inside AWS Console?

Inside AWS Console,

you are already authenticated.

AWS knows

- Your AWS Account
- Your IAM User
- Your IAM Role
- Your Session Token

When you click

```
Open
```

AWS automatically sends your authentication credentials.

The Object opens successfully.

---

# Browser Access

The browser behaves differently.

Flow

```
Browser

↓

Anonymous Request

↓

No AWS Credentials

↓

Amazon S3

↓

Access Denied
```

The browser sends no IAM credentials,

therefore S3 rejects the request.

---

# AWS Console Flow

```
AWS Console

↓

Authenticated User

↓

IAM Credentials

↓

Amazon S3

↓

Object Opens Successfully
```

This is why

the same Object

opens inside AWS Console,

but returns

```
Access Denied
```

when using the public URL.

---

# Object Permissions

By default,

every uploaded Object is

```
Private
```

Only

- Bucket Owner
- IAM Users with permission
- IAM Roles with permission

can access it.

If public access is required,

permissions must be changed manually.

AWS never makes uploaded Objects public automatically.

This behavior protects your data against accidental exposure.
---

# Static Website Hosting

Amazon S3 can also host a **Static Website**.

To enable this feature:

1. Open your S3 Bucket.
2. Go to the **Properties** tab.
3. Scroll down to **Static Website Hosting**.
4. Click **Edit**.
5. Enable **Static Website Hosting**.

Once enabled, AWS generates a Website Endpoint that can be accessed from a browser.

---

# Static Website Architecture

```
            Internet
                │
                ▼
          Website Endpoint
                │
                ▼
          Amazon S3 Bucket
                │
      ┌─────────┴─────────┐
      │                   │
      ▼                   ▼
 index.html           Assets Folder
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
      style.css       script.js        images/
```

---

# Supported Files

Amazon S3 Static Website Hosting supports only static content such as:

- HTML
- CSS
- JavaScript
- Images
- Fonts
- Videos

Example

```
index.html
style.css
script.js
logo.png
background.jpg
```

---

# Unsupported Technologies

Amazon S3 **cannot execute server-side code**.

Examples:

- PHP
- ASP.NET
- Node.js
- Python (Flask / Django)
- Java Spring Boot
- .NET APIs

If your application requires server-side processing, you need services like:

- Amazon EC2
- AWS Elastic Beanstalk
- Amazon ECS
- Amazon EKS
- AWS Lambda

---

# Public Access Requirement

A Static Website must be publicly accessible.

This means:

- Disable **Block Public Access** (if appropriate).
- Add a **Bucket Policy** that allows public read access.
- Ensure `index.html` is readable.

Otherwise, users will receive:

```
Access Denied
```

---

# Summary Flow

```
AWS Console
      │
      ▼
Search Amazon S3
      │
      ▼
Create Bucket
      │
      ▼
Choose Region
      │
      ▼
General Purpose Bucket
      │
      ▼
Global Namespace
      │
      ▼
Bucket Name
      │
      ▼
ACL Disabled
      │
      ▼
Block Public Access Enabled
      │
      ▼
Create Bucket
      │
      ▼
Upload Objects
      │
      ▼
Objects Stored in S3
      │
      ├──────── Copy ARN
      ├──────── Copy S3 URI
      ├──────── Copy URL
      ├──────── Open Object
      └──────── Static Website Hosting
```

---

# Lab Screenshots

## Create Bucket

![Create Bucket](images/Screenshot%202026-06-30%20024700.png)

---

## AWS Region

![Region](images/Screenshot%202026-06-30%20024726.png)

---

## Directory Bucket

![Directory Bucket](images/Screenshot%202026-06-30%20024808.png)

---

## General Purpose Bucket

![General Purpose Bucket](images/Screenshot%202026-06-30%20024819.png)

---

## Bucket Created

![Bucket Created](images/Screenshot%202026-06-30%20025049.png)

---

## Upload Object

![Upload](images/Screenshot%202026-06-30%20025219.png)

---

## S3 URI

![S3 URI](images/Screenshot%202026-06-30%20025334.png)

---

## Access Denied

![Access Denied](images/Screenshot%202026-06-30%20025358.png)

---

## Open Object

![Open Object](images/Screenshot%202026-06-30%20025511.png)

---

## AWS S3 Flow

![AWS S3 Flow](images/ChatGPT%20Image%20Jun%2030,%202026,%2003_05_29%20AM.png)

---

# Key Takeaways

- Amazon S3 is an Object Storage service.
- Buckets are created inside a specific AWS Region.
- General Purpose Buckets provide high durability by storing data across multiple Availability Zones.
- Directory Buckets are designed for low-latency workloads and use a single Availability Zone.
- Bucket names must be globally unique when using Global Namespace.
- ACL is disabled by default and AWS recommends using IAM Policies and Bucket Policies.
- Block Public Access protects Buckets from accidental public exposure.
- Creating a Bucket is free; charges apply only for storage and usage.
- Everything inside S3 is stored as an Object.
- Folders are logical prefixes, not real directories.
- S3 URI is used by AWS services and tools.
- Object URLs use HTTPS but require proper permissions.
- Objects are private by default.
- Static Website Hosting supports only static content such as HTML, CSS, and JavaScript.

---

# Technologies Used

- Amazon Web Services (AWS)
- Amazon S3
- AWS Management Console

---

# Author

**Moustafa Sakr**

Cloud & DevOps Engineer

AWS Hands-on Labs

---

# License

This project is intended for educational and learning purposes.