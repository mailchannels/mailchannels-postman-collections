# MailChannels Postman Collections

Ready-to-import Postman collections for exploring and testing MailChannels APIs.

Use these collections to explore the MailChannels Email API and Inbound API from Postman. Browse
both in the [MailChannels Postman workspace][workspace].

## Collections

### MailChannels Email API

Send email synchronously or asynchronously. Check sending-domain configuration, manage DKIM keys,
tracking domains, sub-accounts and suppressions, and inspect metrics, usage and webhooks.

[Collection JSON][email-collection]

[![Run in Postman for the Email API][postman-button]][run-email-api]

### MailChannels Inbound API

List subscriptions and manage inbound filtering domains, downstream mail servers, login links,
recipients, and safe and block lists.

[Collection JSON][inbound-collection]

[![Run in Postman for the Inbound API][postman-button]][run-inbound-api]

## Set up Postman

1. Select **Run in Postman** to fork a collection into your workspace, or use **Import** in Postman
   to import its collection JSON file.
2. If the **MailChannels** environment did not come with the fork, import the [environment
   template][environment]. Select **MailChannels** in the environment selector.
3. Set the key for your collection as a [local environment value][postman-variables].

   | Collection               | Environment variable |
   | ------------------------ | -------------------- |
   | MailChannels Email API   | `api_key`            |
   | MailChannels Inbound API | `api_key_inbound`    |

Both collections use `base_url`, which defaults to `https://api.mailchannels.net`. They use the
`X-API-Key` header to authenticate requests. Keep API keys and `dkim_private_key` in your local
Postman values and leave them blank in any shared or committed environment file.

## Documentation

- [MailChannels Email API reference][email-reference]
- [Email API quickstart for API keys and sending-domain setup][email-quickstart]
- [Import collections and environments in Postman][import]

[workspace]: https://www.postman.com/mailchannels
[email-collection]: collections/MailChannels%20Email%20API.postman_collection.json
[inbound-collection]: collections/MailChannels%20Inbound%20API.postman_collection.json
[environment]: environments/MailChannels.postman_environment.json
[email-reference]: https://docs.mailchannels.com/email-api/api-reference-introduction
[email-quickstart]: https://docs.mailchannels.com/email-api/curl/quickstart
[import]: https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data
[postman-variables]: https://learning.postman.com/docs/use/send-requests/variables/variables/
[postman-button]: https://run.pstmn.io/button.svg
[run-email-api]:
  https://god.gw.postman.com/run-collection/59124068-0de3b74f-b2d6-4a2f-b671-cd283f98aed8?action=collection%2Ffork&source=rip_markdown&collection-url=entityId%3D59124068-0de3b74f-b2d6-4a2f-b671-cd283f98aed8%26entityType%3Dcollection%26workspaceId%3D6dfa69af-8c8c-43c5-8451-d4b33e2d908e#?env%5BMailChannels%5D=W3sia2V5IjoiYmFzZV91cmwiLCJ2YWx1ZSI6Imh0dHBzOi8vYXBpLm1haWxjaGFubmVscy5uZXQiLCJ0eXBlIjoiZGVmYXVsdCIsImVuYWJsZWQiOnRydWV9LHsia2V5IjoiYXBpX2tleSIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImFwaV9rZXlfaW5ib3VuZCIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImRvbWFpbiIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImRraW1fZG9tYWluIiwidmFsdWUiOiIiLCJ0eXBlIjoiZGVmYXVsdCIsImVuYWJsZWQiOnRydWV9LHsia2V5IjoiZGtpbV9wcml2YXRlX2tleSIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImRraW1fc2VsZWN0b3IiLCJ2YWx1ZSI6Im1haWxjaGFubmVscyIsInR5cGUiOiJkZWZhdWx0IiwiZW5hYmxlZCI6dHJ1ZX0seyJrZXkiOiJzZW5kZXJfaWQiLCJ2YWx1ZSI6IiIsInR5cGUiOiJkZWZhdWx0IiwiZW5hYmxlZCI6dHJ1ZX0seyJrZXkiOiJlbWFpbF90byIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImVtYWlsX2Zyb20iLCJ2YWx1ZSI6IiIsInR5cGUiOiJkZWZhdWx0IiwiZW5hYmxlZCI6dHJ1ZX0seyJrZXkiOiJlbWFpbF9hZG1pbiIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6IndlYmhvb2tfdXJsIiwidmFsdWUiOiIiLCJ0eXBlIjoiZGVmYXVsdCIsImVuYWJsZWQiOnRydWV9LHsia2V5Ijoic3Vic2NyaXB0aW9uX2hhbmRsZSIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImVudmVsb3BlX2Zyb21fZG9tYWluIiwidmFsdWUiOiIiLCJ0eXBlIjoiZGVmYXVsdCIsImVuYWJsZWQiOnRydWV9XQ==
[run-inbound-api]:
  https://god.gw.postman.com/run-collection/59124068-97733913-38b1-4a84-889c-fdb6197469f3?action=collection%2Ffork&source=rip_markdown&collection-url=entityId%3D59124068-97733913-38b1-4a84-889c-fdb6197469f3%26entityType%3Dcollection%26workspaceId%3D6dfa69af-8c8c-43c5-8451-d4b33e2d908e#?env%5BMailChannels%5D=W3sia2V5IjoiYmFzZV91cmwiLCJ2YWx1ZSI6Imh0dHBzOi8vYXBpLm1haWxjaGFubmVscy5uZXQiLCJ0eXBlIjoiZGVmYXVsdCIsImVuYWJsZWQiOnRydWV9LHsia2V5IjoiYXBpX2tleSIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImFwaV9rZXlfaW5ib3VuZCIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImRvbWFpbiIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImRraW1fZG9tYWluIiwidmFsdWUiOiIiLCJ0eXBlIjoiZGVmYXVsdCIsImVuYWJsZWQiOnRydWV9LHsia2V5IjoiZGtpbV9wcml2YXRlX2tleSIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImRraW1fc2VsZWN0b3IiLCJ2YWx1ZSI6Im1haWxjaGFubmVscyIsInR5cGUiOiJkZWZhdWx0IiwiZW5hYmxlZCI6dHJ1ZX0seyJrZXkiOiJzZW5kZXJfaWQiLCJ2YWx1ZSI6IiIsInR5cGUiOiJkZWZhdWx0IiwiZW5hYmxlZCI6dHJ1ZX0seyJrZXkiOiJlbWFpbF90byIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImVtYWlsX2Zyb20iLCJ2YWx1ZSI6IiIsInR5cGUiOiJkZWZhdWx0IiwiZW5hYmxlZCI6dHJ1ZX0seyJrZXkiOiJlbWFpbF9hZG1pbiIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6IndlYmhvb2tfdXJsIiwidmFsdWUiOiIiLCJ0eXBlIjoiZGVmYXVsdCIsImVuYWJsZWQiOnRydWV9LHsia2V5Ijoic3Vic2NyaXB0aW9uX2hhbmRsZSIsInZhbHVlIjoiIiwidHlwZSI6ImRlZmF1bHQiLCJlbmFibGVkIjp0cnVlfSx7ImtleSI6ImVudmVsb3BlX2Zyb21fZG9tYWluIiwidmFsdWUiOiIiLCJ0eXBlIjoiZGVmYXVsdCIsImVuYWJsZWQiOnRydWV9XQ==
