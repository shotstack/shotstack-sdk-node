# Shotstack Node SDK

Node SDK for [Shotstack](https://shotstack.io), the cloud video editing API. It is generated from the
[Shotstack OpenAPI definition](https://github.com/shotstack/oas-api-definition), and its version matches the
definition's.

The package is ESM with TypeScript types and needs Node 18 or later. CommonJS projects can `require()` it on Node
20.19, or 22.12 and later.

## Installation

```bash
npm install shotstack-sdk
```

## Render a video

Set the base URL and your API key once, then post an edit. Use `stage` for the sandbox and `v1` for production.

```js
import { client, postRender, getRender } from 'shotstack-sdk';

client.setConfig({
  baseUrl: 'https://api.shotstack.io/edit/stage',
  headers: { 'x-api-key': process.env.SHOTSTACK_KEY },
});

const { data, error } = await postRender({
  body: {
    timeline: {
      tracks: [
        {
          clips: [
            {
              asset: {
                type: 'video',
                src: 'https://s3-ap-southeast-2.amazonaws.com/shotstack-assets/footage/skater.hd.mp4',
                trim: 3,
              },
              start: 0,
              length: 8,
            },
          ],
        },
      ],
    },
    output: { format: 'mp4', resolution: 'sd' },
  },
});
if (error) throw new Error(JSON.stringify(error));
```

## Check the render status

Rendering takes a few seconds. Poll until the status is `done`, then read the URL.

```js
const id = data.response.id;
let render;
do {
  await new Promise((resolve) => setTimeout(resolve, 5000));
  ({ data: render } = await getRender({ path: { id } }));
} while (!['done', 'failed'].includes(render.response.status));

console.log(render.response.url);
```

Each endpoint in the [API reference](https://shotstack.io/docs/api/) has a function of the same name, such as
`postTemplate`, `getTemplates`, `postTemplateRender` and `probe`. The request and response types are exported too:
`import type { Edit } from 'shotstack-sdk'`.

Calls return `{ data, error, response }`. Pass `throwOnError: true` to a call to throw on an error response instead.

The ingest and serve endpoints live under their own base URLs. Pass `baseUrl` to the call:

```js
import { getSources } from 'shotstack-sdk';

const { data: sources } = await getSources({ baseUrl: 'https://api.shotstack.io/ingest/stage' });
```

## Upgrading from 0.2.x

1.x replaces the classes with one function per endpoint, and models with plain objects typed by the API definition.

| 0.2.x | 1.x |
| --- | --- |
| `ApiClient.instance.basePath = …` and `authentications['DeveloperKey'].apiKey = …` | `client.setConfig({ baseUrl, headers: { 'x-api-key': … } })` |
| `new Shotstack.EditApi().postRender(edit)` | `postRender({ body: edit })` |
| `api.getRender(id, { data: false })` | `getRender({ path: { id }, query: { data: false } })` |
| `new Shotstack.Clip().setAsset(asset).setStart(0)` | `{ asset, start: 0 }` |

The base URL now includes the API name: `https://api.shotstack.io/edit/stage`.
