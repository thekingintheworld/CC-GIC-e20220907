# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** SOEUN SEREYVATH
- **Student ID:** e20220907
- **Learner Lab user name:** voclabs/user5623393=SOEUN_SEREYVATH
- **Bucket name:** my-bucket-594768874422
- **Date completed:** 2026-12-21

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

The top half shows the bucket root after all uploads, and the bottom half shows the inside of the `png/` folder.

I uploaded five files, one at a time, in this order:

| Function ran (UTC, from the logs) | File | Moved to | Folder created? |
|---|---|---|---|
| 03:25:28 | `photo1.png` | `png/photo1.png` | yes, `png/` |
| 03:27:02 | `notes.txt` | `txt/notes.txt` | yes, `txt/` |
| 03:27:18 | `data.csv` | `csv/data.csv` | yes, `csv/` |
| 03:27:35 | `picture.jpg` | `jpg/picture.jpg` | yes, `jpg/` |
| 03:27:49 | `photo2.png` | `png/photo2.png` | no, `png/` already existed |

The function created four folders: **`csv/`, `jpg/`, `png/` and `txt/`**. No file was left in the bucket root, and `png/` holds two files.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

All five runs went into the same log stream (`2026/12/21/[$LATEST]c3d7f7e8…`), because Lambda reused the same warm execution environment. Each run prints one line per folder, so the counts grow with each upload. The last run (03:27:50) printed:

```text
We have 1 csv file(s).
We have 1 jpg file(s).
We have 2 png file(s).
We have 1 txt file(s).
```

Each run took about 0.4–0.5 s (for example `Billed Duration: 426 ms`) and used about 93 MB of the 128 MB memory.

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

**1. Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.**

1. **Amazon S3**: the console sends a `PutObject` request, and S3 stores the object in the root of `my-bucket-594768874422` (for example `photo1.png`).
2. **Amazon S3**: the bucket has an event notification for `s3:ObjectCreated:Put`, so S3 creates an event (a JSON document with the bucket name and the object key) and sends it to Lambda. This is an *asynchronous* invocation: S3 doesn't wait for the function to finish.
3. **AWS Lambda**: Lambda checks the function's resource-based policy, which the trigger added so that `s3.amazonaws.com` may invoke the function. Lambda then starts an execution environment, or reuses a warm one, and runs `lambda_handler(event, context)`.
4. **AWS IAM (STS)**: the function runs with the temporary credentials of its execution role, **`LabRole`**. The `boto3` client uses them to sign its requests.
5. **Amazon S3 (again)**: the code reads the bucket and key from `event['Records'][0]`, takes the extension (`png`), calls `copy_object` to make `png/photo1.png`, and calls `delete_object` to remove the original. S3 has no "move" operation, so moving is a copy plus a delete. The code then calls `list_objects_v2` to count the files in each folder.
6. **Amazon CloudWatch Logs**: Lambda captures everything the function writes to standard output (`print`) and sends it to the log group `/aws/lambda/educative-lambda-function`, in a log stream for that execution environment. Lambda also writes `START`, `END` and `REPORT` lines around each run. The `We have … file(s).` lines appear a few seconds after the upload.

**2. Why was the trigger limited to PUT events? What would happen with All object create events?**

The function writes into the same bucket that triggers it. My upload is a **PUT** event (`s3:ObjectCreated:Put`), but the function's `copy_object` creates a new object with a **Copy** event (`s3:ObjectCreated:Copy`). With PUT only, the function's own copy doesn't trigger it again, so each upload runs the function exactly once. That's what the logs show: 5 uploads, 5 `START` lines.

With **All object create events**, the copy to `png/photo1.png` would also trigger the function. The second run would compute the same key `png/photo1.png` and try to copy the object onto itself without any change, which S3 refuses. The function would fail, and Lambda would retry it (asynchronous invocations are retried twice), giving errors and extra cost. If the code wrote a *new* key each time (for example `png/png/photo1.png`), each copy would trigger another run, creating an **endless recursive loop** that keeps invoking Lambda and writing objects until someone stops it. That's why the console made me tick the *Recursive invocation* acknowledgment.

**3. The function uses LabRole. Which two permissions does this role need for the function to work?**

1. **Amazon S3 access to the bucket**: read the uploaded object (`s3:GetObject`), write the copy (`s3:PutObject`), delete the original (`s3:DeleteObject`) and list the bucket (`s3:ListBucket`).
2. **Write access to CloudWatch Logs**: `logs:CreateLogGroup`, `logs:CreateLogStream` and `logs:PutLogEvents`. Without this, the function could still run, but the `print` output would never appear in CloudWatch.

The permission for **S3 to invoke** the function isn't part of `LabRole`. It's in the function's resource-based policy, which Lambda added when I created the trigger.

**4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?**

**AWS runs it.** Lambda is serverless: AWS owns and manages the servers, the operating system, the Python 3.12 runtime, patching and scaling. Lambda starts an execution environment when an event arrives, may reuse it for the next events (like my five uploads), and removes it when it isn't needed. I only gave the code, the memory size (128 MB) and the role.

I pay only when the code runs, not for idle time:

- **Requests**: a small fee for each invocation (5 in this lab).
- **Duration**: compute time in GB-seconds, the billed milliseconds × the memory size. Here each run was billed about 0.4–0.5 s at 128 MB.

In this lab that's practically zero, and well inside the Lambda free tier. The other services charge separately for what they store or handle: S3 for the objects and requests, CloudWatch for the stored log data. An EC2 instance would cost money every hour it runs, even with no work to do.

## Problems and how I solved them (optional)

- **The Lambda console looked different from the instructions.** Functions are now under **Event Functions**, and the button is **Create Event Function**. Architecture and execution role are toggles under **Additional settings**, and **ARM64 architecture was switched on** by default. I turned ARM64 off to get **x86_64**, and turned **Custom execution role** on to choose **`LabRole`**.
- **CloudWatch showed only one log stream**, and its *Last event time* was the time of the first upload. I thought the later uploads had not been logged. When I opened the stream, all five runs were there: Lambda had reused the same warm environment, so it kept writing to the same stream, and the *Last event time* column is updated with a delay.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
