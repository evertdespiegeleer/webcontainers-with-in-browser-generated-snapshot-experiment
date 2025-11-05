# WebContainers with in-browser generated snapshot Experiment

> Continuation of [this experiment](https://github.com/evertdespiegeleer/webcontainers-with-snapshot-experiment), but with the snapshot being generated in a webcontainer. This way, the system generating the snapshot is perfectly representative of the system running the snapshot.

I recently discovered [WebContainers](https://webcontainers.io/) by [StackBlitz](https://stackblitz.com/) and was fascinated by the technology that allows running Node.js environments directly in the browser. This project explores the use of WebContainers with snapshots to speed up the initialization process.

## Generating the Snapshot
Host the files in this repository using a static file server.
```sh
npx statikk --port 8000 --coi
```

Point your browser to `http://localhost:8000/generator.html`. Checkout the console logs. A webcontainer will be spin up, a Vite+React project will be created and dependencies will be installed.
After that, the webcontainer file system will be exported to a snapshot file (`snapshot.bin`) that will be downloaded by your browser.

## Drop the snapshot in this repository
Copy `snapshot.bin` to the root of this repository. The runner expects it to be there.

## See the snapshot being used
Make sure the file server is (still) running.

Point your browser to `http://localhost:8000/runner.html`. Checkout the console logs. A webcontainer will be spin up from the snapshot file, and the Vite+React project will be started. Once started, you should see the familiar Vite+React page rendered in an iframe.

All this should happen quite fast thanks to the snapshot.
