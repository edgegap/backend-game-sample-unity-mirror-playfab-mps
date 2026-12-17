# PlayFab Multiplayer Unity Mirror Game Server Sample

## Run it on Edgegap (this fork)

This fork runs the same Unity Mirror server on [Edgegap](https://edgegap.com) instead of PlayFab Multiplayer Servers (MPS). No SDK is needed on the server, and nothing is pre-provisioned: each server starts on request, near its players, and stops itself when they leave. There is no matchmaker yet: you start a server with [EdgegapAllocatorSample](../EdgegapAllocatorSample/README.md) (or the API) and connect clients to the address it prints.

| On MPS (GSDK) | On Edgegap |
| --- | --- |
| `AgentListener.cs`: `Start`, port from `GetGameServerConnectionInfo`, `ReadyForPlayers`, listen on `OnServerActive` | `EdgegapServer.cs`: listen on the fixed port 7777 at startup |
| `UpdateConnectedPlayers` | Not needed. The server logs its player count. |
| `OnShutDownCallback` | Edgegap sends SIGTERM; players get the same `ShutdownMessage` when Unity quits |
| `OnMaintenanceCallback` | No equivalent: Edgegap doesn't recycle VMs under a running match |
| Build, VM size, servers per VM, standby servers | Application version: image, 0.5 vCPU / 1 GB per server, port `gameport` TCP 7777 |
| RequestMultiplayerServer | `POST /v2/deployments` ([EdgegapAllocatorSample](../EdgegapAllocatorSample/README.md)) |
| Server runs until MPS shuts it down | The server stops its own deployment 120 s after start if nobody joins, or 30 s after the last player leaves (`ARBITRIUM_DELETE_URL`). Call `SelfStop()` when a match ends. |

Both projects are on Unity 2021.3.45f2. The server is built and containerized with the [Edgegap Unity plugin](https://github.com/edgegap/buildtool-unity-plugin) (`com.edgegap.unity-servers-plugin`, pinned to `#3.2.2` in `UnityServer/Packages/manifest.json`), so the project has no Dockerfile of its own.

### 1. Build and upload the server

Install Unity 2021.3.45f2 with **Linux Build Support** and **Linux Dedicated Server Build Support**, and Docker Desktop. Open `UnityServer`, then **Tools → Edgegap Server Hosting**:

1. **Sign in with Edgegap**, then **Build server**.
2. **Containerize with Docker**: image name `mps-unity-mirror`, image tag empty (the plugin uses the current UTC time).
3. Optional local check: run parameters `-p 7777:7777/tcp`, then **Deploy local container**.
4. **Upload to Edgegap**: skip the plugin's upload form and use the setup script in the next section, which does the same through the Edgegap API.

### Set up with the API

One script does the Edgegap side through the [Edgegap API](https://docs.edgegap.com/), no dashboard needed: it creates your registry, logs in with short-lived credentials, pushes the image the plugin built (step 2), deletes the credentials, then creates the application and a version with one port named `gameport` (`7777`, `TCP`), 0.5 vCPU / 1 GB and a 60-minute maximum. The version name is a UTC timestamp such as `20261217-1530`.

```powershell
$env:EDGEGAP_API_TOKEN = "token <your API token>"     # dashboard: User Settings > Tokens
./scripts/edgegap-setup.ps1 -Image <the image the plugin built> -App mps-unity-mirror
```

On macOS or Linux (needs `curl` and `jq`): `./scripts/edgegap-setup.sh --image <image> --app mps-unity-mirror`. The script is idempotent and only reads the token from the environment; it writes nothing to tracked files. It lives in `scripts/` at the repository root.

<details><summary>The same calls with curl</summary>

```bash
A="authorization: $EDGEGAP_API_TOKEN"
# 1. registry (idempotent) and short-lived credentials
curl -s -X POST https://api.edgegap.com/v3/container-registry -H "$A"
curl -s -X POST https://api.edgegap.com/v3/container-registry/short-lived-credentials -H "$A" -H 'content-type: application/json' -d '{"label":"mps"}'
# -> docker login registry.edgegap.com --username <username> --password-stdin   (password = "secret")
docker tag <image> registry.edgegap.com/<project>/mps-unity-mirror:20261217-1530
docker push registry.edgegap.com/<project>/mps-unity-mirror:20261217-1530
curl -s -X DELETE https://api.edgegap.com/v3/container-registry/short-lived-credentials/<id> -H "$A"
# 2. application and version
curl -s -X POST https://api.edgegap.com/v1/app -H "$A" -H 'content-type: application/json' -d '{"name":"mps-unity-mirror","is_active":true,"image":"<base64 icon>"}'
curl -s -X POST https://api.edgegap.com/v1/app/mps-unity-mirror/version -H "$A" -H 'content-type: application/json' -d '{"name":"20261217-1530","is_active":true,"docker_repository":"registry.edgegap.com","docker_image":"<project>/mps-unity-mirror","docker_tag":"20261217-1530","req_cpu":512,"req_memory":1024,"req_video":0,"max_duration":60,"restart_policy":"never","ports":[{"port":7777,"protocol":"TCP","to_check":true,"tls_upgrade":false,"name":"gameport"}]}'
```

</details>

Prefer clicking? The [Edgegap dashboard](https://app.edgegap.com) offers the same steps.

From the command line (CI, scripted tests):

```bash
"<Unity>" -batchmode -projectPath UnityMirror/UnityServer -executeMethod EdgegapPluginBuild.BuildServer -logFile build-server.log
```

### 2. Start a server

```bash
cd EdgegapAllocatorSample
export EDGEGAP_API_TOKEN="token xxxxxxxx" EDGEGAP_APP=mps-unity-mirror EDGEGAP_VERSION=<version name>
dotnet run -- deploy <your public IP>
```

It prints `-server <host>:<port>` once the server is ready, usually within seconds.

### 3. Connect clients

Build `UnityClient` for Windows (it has no server build, so Unity's command line works as is), then pass the address:

```bash
"<Unity>" -batchmode -quit -projectPath UnityMirror/UnityClient -buildTarget Win64 -buildWindows64Player Builds/Client/win64/Client.exe
UnityMirror/UnityClient/Builds/Client/win64/Client.exe -server <host>:<port>
```

Without `-server`, the client uses the address and port set on its `NetworkManager` in the Inspector. Quit the clients: the server stops its deployment 30 s later.

### Tested

On 2026-11-27, from a fresh clone with Unity 2021.3.45f2 and plugin 3.2.2: the server built with `EdgegapPluginBuild.BuildServer`, the image ran on Edgegap, and `EdgegapAllocatorSample deploy` started it in Toronto within seconds. Two Windows clients (built from `UnityClient`) connected over TCP (`2 player(s) connected`), and after they quit the server stopped its own deployment. On 2026-10-29 the same flow also ran in Docker locally: `docker stop` sent the connected client a shutdown before the server exited.

The plugin's Dockerfile (3.2.2 and later) starts the server with `exec` and does not print the environment, so the deployment logs do not show the self-stop token. Images built with plugin 3.2.1 did; rebuild them with the pinned version.

### Changes from the MPS version

- `AgentListener.cs` → `EdgegapServer.cs` (same `.meta`, so the scene needs no edit), and `Assets/PlayFabSdk` removed.
- `UnityNetworkServer.StartListen` starts the server through Mirror's `NetworkManager.StartServer()`, with Mirror's headless auto-start off. Calling `NetworkServer.Listen` directly skipped the manager's connect handlers, so clients were dropped as unauthenticated once nothing delayed the start.
- Client: `-server host:port`, transport port 7777 to match the server, and the build scene fixed (`Client.unity`; the build settings pointed at a missing `ClientScene.unity`).
- `Packages/` is committed for both projects (upstream ignores it), so the plugin version is pinned.
- Removed upstream's MPS `UnityMirror/Dockerfile` (the plugin builds the image), and the unused PlayFab ID message between client and server.

---

## The original PlayFab Multiplayer Servers version

Microsoft's instructions for running this sample on PlayFab Multiplayer Servers (GSDK, LocalMultiplayerAgent, Windows containers, the MPS Linux Dockerfile) describe code this fork removed. They're in [PlayFab/MpsSamples](https://github.com/PlayFab/MpsSamples/blob/040e752/UnityMirror/README.md), at the commit this fork started from.
