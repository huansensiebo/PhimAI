# PhimAI — Privacy Policy

_Last updated: December 30, 2026_

PhimAI is a desktop application for Windows. It runs entirely on the user's own computer. It helps the user
translate, dub, subtitle and edit their own videos, and publish them to the user's own social media accounts
(YouTube, Facebook Pages, TikTok) through the platforms' official APIs.

## What data PhimAI uses

When you connect a TikTok account, PhimAI receives from TikTok, through Login Kit and the Content Posting API:

- your TikTok account's basic profile (open ID, display name, avatar) — scope `user.info.basic`;
- an access token and a refresh token that allow PhimAI to publish videos you choose — scope `video.publish`;
- creator settings that TikTok returns before posting (allowed privacy levels, maximum video duration,
  whether comments / Duet / Stitch are disabled).

PhimAI does **not** read your followers, messages, analytics, other videos or any other TikTok data.

## How the data is stored

- All data stays on your computer, in PhimAI's data folder. PhimAI has **no server** and does not send your
  data to the developer or to any third party.
- The tokens and your app's Client Secret are encrypted with Windows Data Protection (DPAPI), so they can only
  be read by your Windows user account on that computer.
- Videos are uploaded directly from your computer to TikTok's servers.

## How the data is used

Only to show which TikTok account is connected and to publish the videos you have queued and approved in
PhimAI, at the time you scheduled, with the title and privacy level you selected.

## Sharing

PhimAI does not sell, share or transfer your data to anyone. Data is sent only to TikTok, to perform the
actions you request.

## Deleting your data

- In PhimAI, open the **Đăng bài** (Publishing) tab and remove the TikTok account: the stored tokens are deleted.
- You can also revoke PhimAI's access at any time in the TikTok app: Settings and privacy → Security and
  permissions → Apps and services permissions.
- Uninstalling PhimAI and deleting its data folder removes everything it stored.

## Children

PhimAI is not intended for users under 18.

## Changes

Updates to this policy will be published on this page.

## Contact

Questions: open an issue at https://github.com/huansensiebo/PhimAI/issues
