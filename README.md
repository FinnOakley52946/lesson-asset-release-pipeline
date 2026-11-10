# Upload and publish lesson artwork

The core decision here is straightforward: treat an uploaded image as a build artifact, and publish only its compressed WebP derivative after storage has confirmed that the source object actually exists. This small TypeScript service makes that state transition explicit, while Infrai provides both sides behind a single `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL.

## Run the working path

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run dev
```

On startup the service creates the `lesson-developer-assets` bucket as part of normal initialization; set `INFRAI_BUCKET` if you want a different bucket name. The first step is to ask the service to model a course build and mint an upload ticket:

```bash
curl -s http://localhost:3000/build-events \
  -H 'content-type: application/json' \
  -d '{"courseId":"algebra-1","buildId":"build-42","filename":"debug-panel.png","contentType":"image/png","maxBytes":5000000}'
```

The response includes `assetId` and an `upload.url`. PUT the image bytes to that URL with `Content-Type: image/png`, then call the release step with the same identifiers:

```bash
curl -X PUT "$UPLOAD_URL" -H 'content-type: image/png' --data-binary @debug-panel.png

curl -s http://localhost:3000/release-operations \
  -H 'content-type: application/json' \
  -d '{"courseId":"algebra-1","buildId":"build-42","assetId":"PASTE_ASSET_ID","filename":"debug-panel.png","width":1200,"height":630}'
```

A successful release response has `diagnostic.status` set to `ready_to_publish` and includes the compressed variant produced by image processing.

## Follow the handoff

`src/lesson_asset_service.ts` is the best place to read the flow. A build event generates a short-lived presigned PUT, so the developer tool sends bytes straight to storage instead of proxying them through this Node process. During release, `storage.object.head` checks `found`; the service then wraps a presigned GET URL as the `image` input for `image.resize`, whose persisted image reference is written directly into `image.compress`.

That handoff keeps the payload within one provider boundary: storage serves the source directly to image processing, while this service carries only URLs, dimensions, and release state. The same key authenticates both the storage and content-processing calls, and every request goes to the same base URL.

The only real edge is sequencing: a successful upload ticket means permission was granted, not that bytes are durably present, so release has to branch on the `found` value returned by the head request. In this example that distinction becomes a useful diagnostic for developers: `waiting_for_upload` before the PUT is observable, `ready_to_publish` afterward.

## Why this replaces two services

The usual S3 plus Cloudinary or Imgix arrangement means two accounts, two credential sets, and application code that either signs or fetches the S3 object in a shape the image vendor can consume. Here one credential covers upload and transformation, so there is no second vendor URL contract to adapt and no glue service whose only job is byte forwarding.

## Check the release rule

The focused test feeds `false` and then `true` for source presence; it expects `waiting_for_upload` followed by `ready_to_publish`. That is the business rule that prevents a course release from advertising artwork that has not actually landed.

```bash
npm test
npm run typecheck
```

This repository deliberately stops at a single in-memory HTTP process. A larger learning platform can persist the returned build events and release diagnostics inside its own course model.

## Production notes: Lesson Asset Release Pipeline

The example above stays intentionally copy-paste simple. Before shipping it, a few **required** steps remain. The notes below apply to Lesson Asset Release Pipeline.

**Account & key**

**Lesson Asset Release Pipeline:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together, so adding storage or a scheduled job later does not force a second signup. Account setup and limits: https://docs.infrai.cc.

**Lesson Asset Release Pipeline: Storage**
- **Lesson Asset Release Pipeline:** Create the bucket with the correct ACL and region ahead of time (`POST /v1/storage/bucket/create`); configure CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Lesson Asset Release Pipeline:** Presigned URLs expire, so keep the lifetime as short as practical. Persistent objects accrue GB·month charges; set a TTL or lifecycle policy so abandoned blobs are collected.