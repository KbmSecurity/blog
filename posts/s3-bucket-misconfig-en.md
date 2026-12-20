---
title: "Misconfigured S3 Buckets — Auditing and Hardening AWS Storage"
date: 2026-12-20
description: "How to identify Amazon S3 buckets with public or overly permissive access during an authorized assessment and, above all, how to fix the exposure with policies, Block Public Access and IAM best practices."
category: cloud
os: [all]
difficulty: medium
mitre_tactic: TA0009
mitre_technique: T1530
tags: [aws, s3, cloud, misconfiguration, iam, hardening, blue-team]
status: published
lang: en
lang_original: pt
titleEn: "Misconfigured S3 Buckets — Auditing and Hardening AWS Storage"
descriptionEn: "How to find publicly exposed or over-permissive Amazon S3 buckets during an authorized assessment, and how the defense team eliminates the exposure."
readingTime: 11
---

<div class="callout callout-danger">
  <div class="callout-title">☠ AUTHORIZED USE ONLY</div>
  <div class="callout-body">
    The techniques below must only be run against accounts and buckets owned by your own organization, or with formal written authorization. Enumerating or accessing third-party storage without permission is a crime. All names, IDs and data in this article are fictional (EXEMPLO suffix) and the examples use lab accounts.
  </div>
</div>

## What is an S3 misconfiguration?

**Amazon S3** is AWS's most widely used object storage service, and also one of the leading causes of cloud data leaks. The problem is almost never a flaw in S3 itself: it is configuration. Buckets created with public ACLs, permissive policies (`"Principal": "*"`) or with *Block Public Access* turned off end up exposing data that should be private.

In MITRE ATT&CK terms, access to this data maps to `T1530 — Data from Cloud Storage`, under the Collection tactic (`TA0009`). The goal of this article is to show how an authorized assessor identifies the exposure and, above all, how the defense team eliminates it.

## Lab Setup

Build an isolated environment in your own lab account. Never point the tooling at resources that are not yours.

- A test (sandbox) AWS account, outside production.
- AWS CLI v2 configured with a lab profile.
- Two example buckets: one deliberately misconfigured and one hardened, for comparison.

```bash
# Isolated lab profile
aws configure --profile lab-exemplo

# Create the test buckets
aws s3api create-bucket --bucket empresa-exemplo-publico --profile lab-exemplo
aws s3api create-bucket --bucket empresa-exemplo-seguro  --profile lab-exemplo
```

## Step 1 — Check Block Public Access

*Block Public Access* (BPA) is the first line of defense. When all four flags are enabled, it neutralizes public ACLs and policies even if someone sets them by mistake.

```bash
# Query the BPA state of a bucket
aws s3api get-public-access-block \
  --bucket empresa-exemplo-publico \
  --profile lab-exemplo
```

If the response comes back with `NoSuchPublicAccessBlockConfiguration` or with flags set to `false`, the bucket is potentially exposed. A hardened bucket returns all four fields as `true`:

```json
{
  "PublicAccessBlockConfiguration": {
    "BlockPublicAcls": true,
    "IgnorePublicAcls": true,
    "BlockPublicPolicy": true,
    "RestrictPublicBuckets": true
  }
}
```

## Step 2 — Inspect ACLs and policies

Exposure usually lives in the bucket ACL or the bucket policy. During an audit, examine both.

```bash
# ACL — look for "AllUsers" or "AuthenticatedUsers" groups
aws s3api get-bucket-acl \
  --bucket empresa-exemplo-publico \
  --profile lab-exemplo

# Policy — look for "Principal": "*" without conditions
aws s3api get-bucket-policy \
  --bucket empresa-exemplo-publico \
  --profile lab-exemplo \
  --query Policy --output text | python3 -m json.tool
```

A dangerous policy looks like this (a teaching example of **how NOT to do it**):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::empresa-exemplo-publico/*"
  }]
}
```

The `"Principal": "*"` combined with `s3:GetObject` and no `Condition` block means anonymous read of any object in the bucket.

## Step 3 — Authorized surface enumeration

In an assessment of your own organization, it helps to map which buckets respond publicly so you can prioritize the fix. Public tools help with that inventory.

```bash
# List every bucket in the account and check each one's BPA
for b in $(aws s3api list-buckets --query 'Buckets[].Name' \
  --output text --profile lab-exemplo); do
  echo "== $b =="
  aws s3api get-public-access-block --bucket "$b" \
    --profile lab-exemplo 2>/dev/null \
    || echo "  [!] NO Block Public Access configured"
done
```

For external exposure checks of your own buckets, the community uses utilities such as `s3scanner` or `scout suite`, always pointed only at authorized assets:

```bash
# Posture audit of your own account (your resources only)
scout suite aws --profile lab-exemplo
```

## Step 4 — Confirm impact safely

To document the finding without touching sensitive data, upload a (fictional) *canary* object into the lab bucket and confirm anonymous read.

```bash
# Canary object, clearly fictional content
echo "CANARIO-EXEMPLO-NAO-SENSIVEL" > canario.txt
aws s3 cp canario.txt s3://empresa-exemplo-publico/ --profile lab-exemplo

# Anonymous read (no credentials) — proves the exposure
curl -s https://empresa-exemplo-publico.s3.amazonaws.com/canario.txt
# Expected output on the exposed bucket: CANARIO-EXEMPLO-NAO-SENSIVEL
```

Record enough evidence (request, response, timestamp) for another analyst to reproduce it — and nothing more.

<div class="callout callout-info">
  <div class="callout-title">ℹ INFO</div>
  <div class="callout-body">
    Never bulk-download a bucket's contents to "prove" the flaw. A single fictional canary object already demonstrates the exposure without exposing real client or KBM data.
  </div>
</div>

## Detection & Mitigation

Blue team view — how to identify and close the exposure.

| Indicator / Signal | Source | Fix |
|---|---|---|
| Bucket without Block Public Access | AWS Config rule `s3-bucket-level-public-access-prohibited` | Enable BPA on all 4 flags |
| Policy with `Principal: *` | IAM Access Analyzer | Remove anonymous access, use named principals |
| ACL with `AllUsers` | AWS Config `s3-bucket-public-read-prohibited` | Disable ACLs (Object Ownership = Bucket owner enforced) |
| Anonymous access at volume | CloudTrail + S3 server access logs | Investigate source, rotate data if leaked |
| Unencrypted objects | AWS Config `s3-default-encryption-kms` | Enforce SSE-KMS via policy |

Essential fixes, in priority order:

```bash
# 1) Turn on Block Public Access (account-wide is even better)
aws s3api put-public-access-block \
  --bucket empresa-exemplo-publico \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true \
  --profile lab-exemplo

# 2) Disable ACLs (modern policy-only model)
aws s3api put-bucket-ownership-controls \
  --bucket empresa-exemplo-publico \
  --ownership-controls 'Rules=[{ObjectOwnership=BucketOwnerEnforced}]' \
  --profile lab-exemplo

# 3) Remove the public policy
aws s3api delete-bucket-policy \
  --bucket empresa-exemplo-publico --profile lab-exemplo
```

Additional best practices: enable **account-wide Block Public Access** (not just per bucket), turn on the **IAM Access Analyzer**, require **default encryption (SSE-KMS)**, enable **versioning + MFA Delete** on critical data, and centralize **CloudTrail + S3 access logs** for continuous auditing.

## Summary

| Phase | Goal |
|---|---|
| Inventory | List buckets and Block Public Access state |
| Inspection | Review ACLs and bucket policies |
| Validation | Confirm exposure with a fictional canary object |
| Impact | Measure what would be anonymously accessible |
| Mitigation | BPA, ownership enforced, named policies, encryption |
| Retest | Confirm that anonymous reads fail |

The vast majority of S3 leaks come from configuration, not sophisticated exploitation. Treating cloud posture as auditable code — with AWS Config, Access Analyzer and continuous review — eliminates the entire class of problem before it becomes an incident.

<div class="callout callout-danger">
  <div class="callout-title">☠ Legal Notice</div>
  <div class="callout-body">
    This material is educational and defensive. Enumerating, accessing or copying data from buckets you do not own, without formal authorization, is illegal in most jurisdictions. Use only in your own environments or in security engagements with a defined contract and scope.
  </div>
</div>
