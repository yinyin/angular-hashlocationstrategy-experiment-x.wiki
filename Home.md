The experiment project consists 2 components:

* Apples - routing path: `fruit/some-apples`
* Bicycle - routing path: `transport/bicycle`

Both component display a picture from `asset/` folder.

Routing is implemented with the following combinations:

| Branch                         | Location strategy  | w/ `APP_BASE_HREF` | Description    |
|--------------------------------|--------------------|--------------------|----------------|
| master (path-wo-app-base-href) | Path               | No     | PathLocationStrategy (w/o `APP_BASE_HREF`)  |
| path-w-app-base-href           | Path               | Yes    | PathLocationStrategy (w/ `APP_BASE_HREF`)   |
| hash-wo-app-base-href          | Hash               | No     | HashLocationStrategy (w/o `APP_BASE_HREF`)  |
| hash-w-app-base-href           | Hash               | Yes    | HashLocationStrategy (w/ `APP_BASE_HREF`)   |
| proposehash-wo-app-base-href   | Hash (modified)    | No     | Purposed HashLocationStrategy (w/o `APP_BASE_HREF`)  |
| proposehash-w-app-base-href    | Hash (modified)    | Yes    | Purposed HashLocationStrategy (w/ `APP_BASE_HREF`)   |

A simple HTTP server is implemented for simulating the deployment environment of web framework. The listening port can be specify by `--port` option. Assuming the server is started at http://127.0.0.1:8000/:

* The host page (`index.html`) will be serving at http://127.0.0.1:8000/my/app/.
* Other static files (`main.*.js`, `polyfills.*.js`, `asset/*`, ... etc.) will be serving at http://127.0.0.1:8000/static-content/my-app-s/data/ui-file/.

The `base-href` path will be rewrite to `/static-content/my-app-s/data/ui-file/` by default. The rewritten behavior can be disable by `--no-rewrite` option.

With path location strategy, the expected URL to `Apples` component is http://127.0.0.1:8000/my/app/fruit/some-apples.

With hash location strategy, the expected URL to `Apples` component is http://127.0.0.1:8000/my/app#/fruit/some-apples.

# Result

## Build method 1

The application is build with `ng build --prod` and `base-href` is rewritten to `/static-content/my-app-s/data/ui-file/` by the back-end.

| Branch                         | Location strategy  | w/ `APP_BASE_HREF` (set to `/my/app`)  | Routed URL for component   | Asset loaded ? | Revisit through Routed URL    |
|--------------------------------|--------------------|----------------------------------------|----------------------------|----------------|--------------------------------|
| master                         | Path               | No     | http://127.0.0.1:8001/static-content/my-app-s/data/ui-file/fruit/some-apples | Success | Failed (note-1) |
| path-w-app-base-href           | Path               | Yes    | http://127.0.0.1:8002/my/app/fruit/some-apples | Success | Failed (note-2) |
| hash-wo-app-base-href          | Hash               | No     | http://127.0.0.1:8003/static-content/my-app-s/data/ui-file/#/fruit/some-apples | Success | Failed (note-3) |
| hash-w-app-base-href           | Hash               | Yes    | http://127.0.0.1:8004/static-content/my-app-s/data/ui-file/#/my/app/fruit/some-apples   | Success | Failed (note-3) |
| proposehash-wo-app-base-href   | Hash (modified)    | No     | http://127.0.0.1:8005/static-content/my-app-s/data/ui-file/#/fruit/some-apples          | Success | Failed (note-3) |
| proposehash-w-app-base-href    | Hash (modified)    | Yes    | http://127.0.0.1:8000/my/app#/fruit/some-apples | Success | Success |

* **note-1**: reject by static content handler - file not found (`${static_folder}/fruit/some-apples`)
* **note-2**: reject by server-side URL routing - no route for `/my/app/fruit/some-apples`.
* **note-3**: reject by static content handler - file not found (`${static_folder}/`)

Build with deploy related options of Angular CLI: `ng build --prod --base-href=/my/app/ --deploy-url=/static-content/my-app-s/data/ui-file/`

| Branch                         | Location strategy  | w/ `APP_BASE_HREF` (set to `/my/app`)  | Routed URL for component   | Asset loaded ? | Revisit through Routed URL    |
|--------------------------------|--------------------|----------------------------------------|----------------------------|----------------|--------------------------------|
| master                         | Path               | No     | http://127.0.0.1:8001/static-content/my-app-s/data/ui-file/fruit/some-apples | Success | Failed (note-1) |
| path-w-app-base-href           | Path               | Yes    | http://127.0.0.1:8002/my/app/fruit/some-apples | Success | Failed (note-2) |
| hash-wo-app-base-href          | Hash               | No     | http://127.0.0.1:8003/static-content/my-app-s/data/ui-file/#/fruit/some-apples | Success | Failed (note-3) |
| hash-w-app-base-href           | Hash               | Yes    | http://127.0.0.1:8004/static-content/my-app-s/data/ui-file/#/my/app/fruit/some-apples   | Success | Failed (note-3) |
| proposehash-wo-app-base-href   | Hash (modified)    | No     | http://127.0.0.1:8005/static-content/my-app-s/data/ui-file/#/fruit/some-apples          | Success | Failed (note-3) |
| proposehash-w-app-base-href    | Hash (modified)    | Yes    | http://127.0.0.1:8000/my/app#/fruit/some-apples | Success | Success |
