# Privacy Policy — yt-studio-factory

**Effective Date:** December 15, 2026  
**Developer / Contact:** `huybuidau.studio@gmail.com`

## 1. Overview

`yt-studio-factory` ("the Application") is an internal, owner-operated desktop command-line tool created solely to manage YouTube channels directly owned and operated by the developer. The Application is not a public web service and does not accept registrations from third-party users.

The Application uses **YouTube API Services**. By using the Application, the operator agrees to be bound by the [YouTube Terms of Service](https://www.youtube.com/t/terms) and acknowledges that Google's data practices are governed by the [Google Privacy Policy](https://policies.google.com/privacy).

## 2. Google & YouTube Data Accessed

The Application requests only the minimum OAuth 2.0 scopes required for its single-owner workflows:

- `https://www.googleapis.com/auth/youtube.readonly` — Read metadata for the owner's channels, uploads, and public reference videos.
- `https://www.googleapis.com/auth/yt-analytics.readonly` — Read own-channel YouTube Analytics performance metrics (views, watch time, average view duration, retention).
- `https://www.googleapis.com/auth/youtube.upload` — Upload original videos and thumbnails as private/scheduled drafts to the owner's channels.
- `https://www.googleapis.com/auth/youtube.force-ssl` — Attach English caption tracks and manage playlists on the owner's channels.

## 3. How Data Is Used & Stored

- All YouTube API data and OAuth 2.0 tokens are stored exclusively on the developer's private local workstation and the developer's private backup archive.
- Data is used solely to automate video publishing, subtitle management, playlist organization, and own-channel performance reporting.
- The Application's use and transfer of information received from Google APIs adheres strictly to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 4. Data Sharing & Disclosure

- The Application collects **zero** personal information from external end users or third-party viewers.
- No OAuth tokens, channel data, or YouTube API data are sold, rented, disclosed, or transferred to any third parties, advertisers, or external services.

## 5. Data Retention & Access Revocation

- OAuth 2.0 credentials remain stored locally only while the owner actively runs the Application and can be deleted from disk at any time.
- YouTube API access can be revoked immediately at any time via the [Google Security Settings — Third-party access](https://myaccount.google.com/permissions) page.

## 6. Contact

For any privacy questions or data inquiries regarding `yt-studio-factory`, contact:  
**Email:** `huybuidau.studio@gmail.com`
