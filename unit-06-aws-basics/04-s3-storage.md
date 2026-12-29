# 4. S3 Storage

**S3** stores files of any size and keeps several copies of each, so data loss is extremely unlikely. It is used for photos, backups, logs and website files.

| Word | Meaning |
| --- | --- |
| **Bucket** | A container for files, with a name that is unique worldwide |
| **Object** | One file |
| **Key** | The full name of the object, such as `photos/2026/cat.jpg` |

S3 has no real folders. `photos/2026/` is just the beginning of the name, and the Console shows it like a folder.

| | EBS (server disk) | S3 |
| --- | --- | --- |
| Belongs to | One server | The account |
| Used through | The file system | Commands and an API |
| Changing a file | Any part of it | The whole object is replaced |
| Good for | Operating system, databases | Files, backups, static websites |

> **💰 Cost:** small amounts cost very little. Storage, requests and data sent to the internet are all counted.

## Create a bucket

The names must be unique in the whole world, so the account number is a useful part of the name:

```bash
mkdir -p ~/aws-demo && cd ~/aws-demo
account="$(aws sts get-caller-identity --query Account --output text)"
bucket="notes-backup-$account"

aws s3 mb "s3://$bucket"
aws s3 ls
```

## Work with files

```bash
echo "first note" > note.txt

aws s3 cp note.txt "s3://$bucket/docs/note.txt"      # upload
aws s3 ls "s3://$bucket/docs/"                       # list
aws s3 cp "s3://$bucket/docs/note.txt" copy.txt      # download
aws s3 cp "s3://$bucket/docs/note.txt" -             # show on the screen
aws s3 rm "s3://$bucket/docs/note.txt"               # delete
```

Copy a whole folder. Only new and changed files are sent:

```bash
mkdir -p photos && touch photos/a.jpg photos/b.jpg
aws s3 sync photos "s3://$bucket/photos" --dryrun
aws s3 sync photos "s3://$bucket/photos"
```

> **⚠️ `aws s3 sync --delete` also removes files** in the target that are missing in the source. Always try it with `--dryrun` first.

## Buckets are private

New buckets block all public access. Try it without signing in:

```bash
aws s3 cp note.txt "s3://$bucket/note.txt"
region="$(aws configure get region)"
curl -s -o /dev/null -w "%{http_code}\n" "https://$bucket.s3.$region.amazonaws.com/note.txt"
```

```text
403
```

Check the setting:

```bash
aws s3api get-public-access-block --bucket "$bucket"
```

All four values should be `true`. Many big data leaks happened because a bucket was made public by mistake. **Keep this protection on.**

### Share one file for a short time

A **presigned URL** gives access to one file and then stops working:

```bash
url="$(aws s3 presign "s3://$bucket/note.txt" --expires-in 60)"
curl "$url"
sleep 65
curl -s "$url" | grep -o "<Message>.*</Message>"
```

```text
first note
<Message>Request has expired</Message>
```

This is how apps offer private downloads, such as invoices. A link never lives longer than the access that created it.

### Files for a public website

For a public site, the usual way is **CloudFront**, the AWS content delivery network, in front of a private bucket. Visitors reach CloudFront with HTTPS, and only CloudFront can read the bucket.

## Versioning: undo for files

With versioning, S3 keeps the old versions of a file:

```bash
aws s3api put-bucket-versioning --bucket "$bucket" \
  --versioning-configuration Status=Enabled

echo "version 1" > plan.txt && aws s3 cp plan.txt "s3://$bucket/plan.txt"
echo "version 2 - mistake" > plan.txt && aws s3 cp plan.txt "s3://$bucket/plan.txt"

aws s3api list-object-versions --bucket "$bucket" --prefix plan.txt \
  --query 'Versions[].[VersionId,IsLatest,LastModified]' --output table
```

Get the older version back:

```bash
old="$(aws s3api list-object-versions --bucket "$bucket" --prefix plan.txt \
  --query 'Versions[?IsLatest==`false`].VersionId | [0]' --output text)"

aws s3api get-object --bucket "$bucket" --key plan.txt --version-id "$old" old-plan.txt
cat old-plan.txt
```

```text
version 1
```

Deleting a file also works differently now. S3 only adds a **delete marker**, and the old versions stay. This protects against mistakes, but every version uses paid storage.

## Lifecycle rules: automatic cleaning

Old backups should disappear by themselves. `lifecycle.json`:

```json
{
  "Rules": [
    {
      "ID": "delete-old-backups",
      "Status": "Enabled",
      "Filter": { "Prefix": "backups/" },
      "Expiration": { "Days": 30 },
      "NoncurrentVersionExpiration": { "NoncurrentDays": 7 },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
```

```bash
aws s3api put-bucket-lifecycle-configuration --bucket "$bucket" \
  --lifecycle-configuration file://lifecycle.json
aws s3api get-bucket-lifecycle-configuration --bucket "$bucket"
```

Files in `backups/` are removed after 30 days, and their old versions 7 days later. Rules can also move old files to cheaper storage classes.

## Example: use S3 from the server without a key

This needs the server with the role `notes-server` from the [EC2 note](03-ec2-servers-and-security-groups.md).

```bash
ssh notes-server "echo 'backup from the server' > /tmp/test.txt \
  && aws s3 cp /tmp/test.txt s3://$bucket/backups/test.txt"

aws s3 cp "s3://$bucket/backups/test.txt" -
```

There is no key on the server. Now test the limits of the role:

```bash
ssh notes-server "aws s3 rm s3://$bucket/backups/test.txt"
ssh notes-server "aws s3 ls"
```

Both fail with `AccessDenied`, as planned: the role may not delete files and may not see other buckets.

## Common errors

| Error | Reason | Fix |
| --- | --- | --- |
| `BucketAlreadyExists` | Someone in the world already uses this name | Choose another name |
| `BucketNotEmpty` | Only empty buckets can be deleted | Empty it first, including old versions |
| `AccessDenied` for a file | The policy misses `/*` after the bucket name | Compare the ARN with the [IAM note](02-iam-users-and-roles.md) |
| `AccessDenied` for a file that does not exist | Without `s3:ListBucket`, S3 does not say that a file is missing | Check the spelling of the key |
| `NoSuchKey` | Wrong key; capital letters matter | `aws s3 ls --recursive` |

## Practice

1. Upload `report.txt`, create a link that works for five minutes, and open it in a private browser window.
2. With versioning on, delete `plan.txt` using `aws s3 rm` and bring it back.
3. Which service fits: the data files of a running PostgreSQL, or its nightly dumps? EBS or S3?
4. How can the total size of a bucket be shown in the terminal?

<details>
<summary>Answers</summary>

1. `aws s3 presign "s3://$bucket/report.txt" --expires-in 300`
2. Find the delete marker and remove it:

```bash
aws s3 rm "s3://$bucket/plan.txt"
marker="$(aws s3api list-object-versions --bucket "$bucket" --prefix plan.txt \
  --query 'DeleteMarkers[?IsLatest].VersionId | [0]' --output text)"
aws s3api delete-object --bucket "$bucket" --key plan.txt --version-id "$marker"
aws s3 cp "s3://$bucket/plan.txt" -
```

3. EBS for the running database, and S3 for the dumps.
4. `aws s3 ls "s3://$bucket" --recursive --human-readable --summarize`

</details>

## Clean up

Keep the bucket if the [project](06-practice-project.md) comes next. Deleting it later needs one extra step, because old versions count as content. The easiest way is the Console: select the bucket, choose **Empty**, then **Delete**.

## Summary

- A bucket holds objects, and its name is unique worldwide.
- Keep public access blocked, and share single files with presigned URLs.
- Versioning helps to undo mistakes; lifecycle rules remove old files.
- Servers use S3 through a role, never with a saved key.

**Next:** [Billing and budget alerts](05-billing-and-budget-alerts.md)
