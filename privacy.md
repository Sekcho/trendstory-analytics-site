---
---

# Privacy Policy — TrendStory Analytics

> DRAFT FOR REVIEW — Do not publish until the operator confirms the details marked below.

TrendStory Analytics is a personal tool for the owner of the YouTube channel กระแสเล่าเป็นเรื่อง. With the owner's authorization, it reads channel information and analytics reports using the YouTube Data API and YouTube Analytics API to help the owner understand channel performance.

## Data accessed and use

The tool requests read-only YouTube and YouTube Analytics access. It uses this access to retrieve channel data and analytics reports. It does not request permission to edit the channel or post comments.

## Storage

According to the setup documentation, the OAuth token is stored locally with owner-only file permissions, and the save option writes metrics to a CSV in the project folder. [Confirm any other storage, backups, security measures and retention periods before publication.]

The operator reports no copies of saved reports in cloud storage, backup disks, or other devices. Claude session records may contain output as described below.

Proposed retention: The operator intends to keep saved reports for up to 30 calendar days. [Before publication, establish and verify how reports and any copies are deleted or refreshed on time; do not describe this as automatic until implemented.]

The 30-day target concerns locally saved reports, not Claude session data. Claude Code may store local transcripts and Anthropic may retain session data for longer, depending on account type and data settings. Anthropic's documentation describes a five-year retention period for consumer accounts that allow model improvement. The account used for this workflow and the handling of existing sessions should be verified before publication.

A weekly reminder is set to review reports aged 23 days or more. Deletion or refresh is manual and requires the operator's approval; the reminder alone does not ensure the 30-day target or remove copies.

## Sharing and deletion

The script makes direct requests to Google APIs. The documented workflow uses Claude Code to run the pull command, which prints metrics. If Claude processes that output, it may be sent to the model provider (such as Anthropic) as part of the session.

The operator reports no other intentional sharing of reports beyond the Claude workflow. [Confirm any backup or other copies before publication.]

Proposed deletion process for review: Contact the operator below to request deletion. With approval, the operator would remove affected local reports, the OAuth token if requested, and copies under their control within seven days of the request, and use the available Claude controls for relevant session copies. Provider retention is subject to its own terms. [Verify the steps, copies and timing before publication.]

Access can be revoked through [Google account permissions](https://myaccount.google.com/permissions). Revoking access does not itself delete local files.

## Contact

Seksak Choplod — [seksak.cho@gmail.com](mailto:seksak.cho@gmail.com)

Google's handling of information is described in the [Google Privacy Policy](https://policies.google.com/privacy).
