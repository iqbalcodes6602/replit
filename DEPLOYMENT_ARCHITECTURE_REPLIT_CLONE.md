# Deployment Architecture

This document describes how this project provisions per-user, isolated "repls" on Kubernetes, fronted by NGINX Ingress, with code seeded and persisted in S3. It includes key code excerpts to serve as a blueprint for implementing the same architecture in another repository.

## Overview

- Each repl is a dedicated Kubernetes Deployment, Service, and Ingress rule keyed by a unique `replId` (mapped to the resource names and subdomains)
- `init-service` prepares a new project by copying a language base template from S3 into a user-specific S3 prefix `code/{replId}`
- `orchestrator-simple` templates K8s manifests (replacing `service_name` → `replId`) and creates resources via the Kubernetes API
- `runner` is a container hosting the IDE backend: a WebSocket server (Socket.IO) for file management and terminal (node-pty). It operates on `/workspace`, which is populated by an initContainer copying code from S3. File edits are mirrored back to S3
- NGINX Ingress routes `https://{replId}.peetcode.com` to the runner WebSocket (port 3001) and `https://{replId}.autogpt-cloud.com` to the user app port (3000)

## Components

- init-service
  - API: `POST /project { replId, language }`
  - Action: copy `base/{language}` → `code/{replId}` in S3
- orchestrator-simple
  - API: `POST /start { userId?, replId }`
  - Action: read `service.yaml`, replace placeholders, create K8s Deployment/Service/Ingress
- runner
  - Socket.IO server on port 3001 (WebSocket IDE, terminal)
  - Reads/writes `/workspace`, persists changes to `S3://.../code/{replId}`
- Kubernetes
  - NGINX Ingress Controller (type LoadBalancer) fronts traffic and routes by subdomain
  - Default namespace unless otherwise specified
- S3-compatible object storage
  - Stores base templates (`base/{language}/`) and user code (`code/{replId}/`)

## Request Lifecycle

1. Client calls init-service `/project` with `{ replId, language }`; code is copied into `code/{replId}` in S3
2. Client calls orchestrator `/start` with `{ replId }`; resources are created in K8s using templated YAML
3. Pod starts; initContainer copies `s3://.../code/{replId}/` to `/workspace` on a shared `emptyDir` volume
4. Frontend connects to `wss://{replId}.peetcode.com` (Socket.IO). Runner derives `replId` from the Host header, serves files/terminal from `/workspace`
5. Edits are saved locally and mirrored to `S3://.../code/{replId}`

---

## Kubernetes

### NGINX Ingress Controller (cluster-level)

Service (LoadBalancer):

```yaml
# k8s/ingress-controller.yaml (fragment)
apiVersion: v1
kind: Service
metadata:
  name: ingress-nginx-controller
  namespace: ingress-nginx
spec:
  type: LoadBalancer
  ports:
    - name: http
      port: 80
      targetPort: http
    - name: https
      port: 443
      targetPort: https
  selector:
    app.kubernetes.io/name: ingress-nginx
    app.kubernetes.io/instance: ingress-nginx
    app.kubernetes.io/component: controller
```

IngressClass:

```yaml
# k8s/ingress-controller.yaml (fragment)
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: nginx
spec:
  controller: k8s.io/ingress-nginx
```

### Per-repl Resources (templated)

`orchestrator-simple/service.yaml` uses `service_name` as a placeholder for `replId`.

```yaml
# orchestrator-simple/service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: service_name
  labels:
    app: service_name
spec:
  replicas: 1
  selector:
    matchLabels:
      app: service_name
  template:
    metadata:
      labels:
        app: service_name
    spec:
      volumes:
        - name: workspace-volume
          emptyDir: {}
      initContainers:
        - name: copy-s3-resources
          image: amazon/aws-cli
          command: ["/bin/sh", "-c"]
          args:
            - >
              aws s3 cp s3://repl/code/service_name/ /workspace/ --recursive &&
              echo "Resources copied from S3";
          env:
            - name: AWS_ACCESS_KEY_ID
              value: "your_aws_key_id"
            - name: AWS_SECRET_ACCESS_KEY
              value: "your_aws_secret"
          volumeMounts:
            - name: workspace-volume
              mountPath: /workspace
      containers:
        - name: runner
          image: 100xdevs/runner:latest
          ports:
            - containerPort: 3001
            - containerPort: 3000
          volumeMounts:
            - name: workspace-volume
              mountPath: /workspace
          resources:
            requests:
              cpu: "1"
              memory: "1Gi"
            limits:
              cpu: "1"
              memory: "1Gi"
---
apiVersion: v1
kind: Service
metadata:
  name: service_name
spec:
  selector:
    app: service_name
  ports:
    - protocol: TCP
      name: ws
      port: 3001
      targetPort: 3001
    - protocol: TCP
      name: user
      port: 3000
      targetPort: 3000
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: service_name
spec:
  ingressClassName: nginx
  rules:
  - host: service_name.peetcode.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service_name
            port:
              number: 3001
  - host: service_name.autogpt-cloud.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service_name
            port:
              number: 3000
```

---

## Orchestrator Service

- Loads kubeconfig and instantiates API clients
- Reads and templates the multi-doc YAML, replacing `service_name` with `replId`
- Creates Deployment, Service, Ingress in the configured namespace

```ts
// orchestrator-simple/src/index.ts
import express from "express";
import fs from "fs";
import yaml from "yaml";
import path from "path";
import cors from "cors";
import { KubeConfig, AppsV1Api, CoreV1Api, NetworkingV1Api } from "@kubernetes/client-node";

const app = express();
app.use(express.json());
app.use(cors());

const kubeconfig = new KubeConfig();
kubeconfig.loadFromDefault();
const coreV1Api = kubeconfig.makeApiClient(CoreV1Api);
const appsV1Api = kubeconfig.makeApiClient(AppsV1Api);
const networkingV1Api = kubeconfig.makeApiClient(NetworkingV1Api);

// Updated utility function to handle multi-document YAML files
const readAndParseKubeYaml = (filePath: string, replId: string): Array<any> => {
    const fileContent = fs.readFileSync(filePath, 'utf8');
    const docs = yaml.parseAllDocuments(fileContent).map((doc) => {
        let docString = doc.toString();
        const regex = new RegExp(`service_name`, 'g');
        docString = docString.replace(regex, replId);
        console.log(docString);
        return yaml.parse(docString);
    });
    return docs;
};

app.post("/start", async (req, res) => {
    const { userId, replId } = req.body; // Assume a unique identifier for each user
    const namespace = "default"; // Assuming a default namespace, adjust as needed

    try {
        const kubeManifests = readAndParseKubeYaml(path.join(__dirname, "../service.yaml"), replId);
        for (const manifest of kubeManifests) {
            switch (manifest.kind) {
                case "Deployment":
                    await appsV1Api.createNamespacedDeployment(namespace, manifest);
                    break;
                case "Service":
                    await coreV1Api.createNamespacedService(namespace, manifest);
                    break;
                case "Ingress":
                    await networkingV1Api.createNamespacedIngress(namespace, manifest);
                    break;
                default:
                    console.log(`Unsupported kind: ${manifest.kind}`);
            }
        }
        res.status(200).send({ message: "Resources created successfully" });
    } catch (error) {
        console.error("Failed to create resources", error);
        res.status(500).send({ message: "Failed to create resources" });
    }
});

const port = process.env.PORT || 3002;
app.listen(port, () => {
    console.log(`Listening on port: ${port}`);
});
```

---

## Runner Service

- Hosts Socket.IO on port 3001
- Derives `replId` from the Host header
- Serves `/workspace` file tree and content
- Saves file edits to local `/workspace` and mirrors to S3 `code/{replId}`
- Provides terminal via node-pty rooted at `/workspace`

```ts
// runner/src/index.ts
import dotenv from "dotenv"
dotenv.config()
import express from "express";
import { createServer } from "http";
import { initWs } from "./ws";
import cors from "cors";

const app = express();
app.use(cors());
const httpServer = createServer(app);

initWs(httpServer);

const port = process.env.PORT || 3001;
httpServer.listen(port, () => {
  console.log(`listening on *:${port}`);
});
```

```ts
// runner/src/ws.ts (key parts)
import { Server, Socket } from "socket.io";
import { Server as HttpServer } from "http";
import { saveToS3 } from "./aws";
import { fetchDir, fetchFileContent, saveFile } from "./fs";
import { TerminalManager } from "./pty";

const terminalManager = new TerminalManager();

export function initWs(httpServer: HttpServer) {
    const io = new Server(httpServer, {
        cors: {
            origin: "*",
            methods: ["GET", "POST"],
        },
    });
      
    io.on("connection", async (socket) => {
        const host = socket.handshake.headers.host;
        const replId = host?.split('.')[0];
    
        if (!replId) {
            socket.disconnect();
            terminalManager.clear(socket.id);
            return;
        }

        socket.emit("loaded", {
            rootContent: await fetchDir("/workspace", "")
        });

        initHandlers(socket, replId);
    });
}

function initHandlers(socket: Socket, replId: string) {
    socket.on("fetchDir", async (dir: string, callback) => {
        const dirPath = `/workspace/${dir}`;
        const contents = await fetchDir(dirPath, dir);
        callback(contents);
    });

    socket.on("fetchContent", async ({ path: filePath }: { path: string }, callback) => {
        const fullPath = `/workspace/${filePath}`;
        const data = await fetchFileContent(fullPath);
        callback(data);
    });

    socket.on("updateContent", async ({ path: filePath, content }: { path: string, content: string }) => {
        const fullPath =  `/workspace/${filePath}`;
        await saveFile(fullPath, content);
        await saveToS3(`code/${replId}`, filePath, content);
    });

    socket.on("requestTerminal", async () => {
        terminalManager.createPty(socket.id, replId, (data, id) => {
            socket.emit('terminal', {
                data: Buffer.from(data,"utf-8")
            });
        });
    });

    socket.on("terminalData", async ({ data }: { data: string, terminalId: number }) => {
        terminalManager.write(socket.id, data);
    });
}
```

```ts
// runner/src/pty.ts (create PTY)
import { fork, IPty } from 'node-pty';

const SHELL = "bash";

export class TerminalManager {
    private sessions: { [id: string]: {terminal: IPty, replId: string;} } = {};

    createPty(id: string, replId: string, onData: (data: string, id: number) => void) {
        let term = fork(SHELL, [], {
            cols: 100,
            name: 'xterm',
            cwd: `/workspace`
        });
    
        term.on('data', (data: string) => onData(data, term.pid));
        this.sessions[id] = {
            terminal: term,
            replId
        };
        term.on('exit', () => {
            delete this.sessions[term.pid];
        });
        return term;
    }

    write(terminalId: string, data: string) {
        this.sessions[terminalId]?.terminal.write(data);
    }

    clear(terminalId: string) {
        this.sessions[terminalId].terminal.kill();
        delete this.sessions[terminalId];
    }
}
```

```ts
// runner/src/fs.ts (file operations)
import fs from "fs";

interface File {
    type: "file" | "dir";
    name: string;
}

export const fetchDir = (dir: string, baseDir: string): Promise<File[]>  => {
    return new Promise((resolve, reject) => {
        fs.readdir(dir, { withFileTypes: true }, (err, files) => {
            if (err) {
                reject(err);
            } else {
                resolve(files.map(file => ({ type: file.isDirectory() ? "dir" : "file", name: file.name, path: `${baseDir}/${file.name}`  })));
            }
        });       
    });
}

export const fetchFileContent = (file: string): Promise<string> => {
    return new Promise((resolve, reject) => {
        fs.readFile(file, "utf8", (err, data) => {
            if (err) {
                reject(err);
            } else {
                resolve(data);
            }
        });
    })
}

export const saveFile = async (file: string, content: string): Promise<void> => {
    return new Promise((resolve, reject) => {
        fs.writeFile(file, content, "utf8", (err) => {
            if (err) {
                return reject(err);
            }
            resolve();
        });
    });
}
```

```dockerfile
# runner/Dockerfile
FROM node:20

WORKDIR /code

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# Expose 3000 for user apps; runner listens on 3001 (K8s Service exposes both)
EXPOSE 3000

CMD [ "node", "dist/index.js" ]
```

---

## S3 Integration

- init-service duplicates language templates to user code prefixes
- runner mirrors file updates to S3 under `code/{replId}`

```ts
// init-service/src/aws.ts (copy folder)
import { S3 } from "aws-sdk"

const s3 = new S3({
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
    endpoint: process.env.S3_ENDPOINT
})

export async function copyS3Folder(sourcePrefix: string, destinationPrefix: string, continuationToken?: string): Promise<void> {
    try {
        const listParams = {
            Bucket: process.env.S3_BUCKET ?? "",
            Prefix: sourcePrefix,
            ContinuationToken: continuationToken
        };

        const listedObjects = await s3.listObjectsV2(listParams).promise();
        if (!listedObjects.Contents || listedObjects.Contents.length === 0) return;
        
        await Promise.all(listedObjects.Contents.map(async (object) => {
            if (!object.Key) return;
            let destinationKey = object.Key.replace(sourcePrefix, destinationPrefix);
            let copyParams = {
                Bucket: process.env.S3_BUCKET ?? "",
                CopySource: `${process.env.S3_BUCKET}/${object.Key}`,
                Key: destinationKey
            };
            await s3.copyObject(copyParams).promise();
        }));

        if (listedObjects.IsTruncated) {
            listParams.ContinuationToken = listedObjects.NextContinuationToken;
            await copyS3Folder(sourcePrefix, destinationPrefix, continuationToken);
        }
    } catch (error) {
        console.error('Error copying folder:', error);
    }
}
```

```ts
// runner/src/aws.ts (save file)
import { S3 } from "aws-sdk"

const s3 = new S3({
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
    endpoint: process.env.S3_ENDPOINT
})

export const saveToS3 = async (key: string, filePath: string, content: string): Promise<void> => {
    const params = {
        Bucket: process.env.S3_BUCKET ?? "",
        Key: `${key}${filePath}`,
        Body: content
    }
    await s3.putObject(params).promise()
}
```

---

## init-service API

```ts
// init-service/src/index.ts
import express from "express";
import dotenv from "dotenv"
import cors from "cors";
dotenv.config()
import { copyS3Folder } from "./aws";

const app = express();
app.use(express.json());
app.use(cors())

app.post("/project", async (req, res) => {
    const { replId, language } = req.body;

    if (!replId) {
        res.status(400).send("Bad request");
        return;
    }

    await copyS3Folder(`base/${language}`, `code/${replId}`);
    res.send("Project created");
});

const port = process.env.PORT || 3001;
app.listen(port, () => {
    console.log(`listening on *:${port}`);
});
```

---

## Domains, DNS, and Routing

- Create wildcard DNS records for `*.peetcode.com` and `*.autogpt-cloud.com` pointing to the LoadBalancer IP of `ingress-nginx-controller`
- Ingress routes:
  - `{replId}.peetcode.com` → Service port 3001 (runner Socket.IO)
  - `{replId}.autogpt-cloud.com` → Service port 3000 (user app)
- Runner parses `replId` from Host header: the first subdomain label must be the replId

## Environment Variables

Set for init-service, runner, and the initContainer (via a Kubernetes Secret):

- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- S3_ENDPOINT (optional for MinIO)
- S3_BUCKET (e.g., `repl`)
- PORT (runner defaults 3001)
- KUBECONFIG (for orchestrator if running outside cluster)

Security: inject via Kubernetes Secrets, not inline plaintext in YAML.

## Build and Deployment Steps

1. Deploy NGINX Ingress Controller: apply `k8s/ingress-controller.yaml`
2. DNS: point wildcard domains to the controller’s LoadBalancer IP
3. S3: create bucket (e.g., `repl`) and upload base templates under `base/{language}/`
4. Images: build and push the runner image; update `service.yaml` image if using a private registry
5. Secrets: create a K8s Secret with S3 credentials; reference it in the Deployment env
6. Services: run orchestrator-simple and init-service (in-cluster with RBAC or externally with kubeconfig)
7. Provision: call init-service `/project`, then orchestrator `/start`
8. Access: connect to `https://{replId}.peetcode.com` and `https://{replId}.autogpt-cloud.com`

## Observability & Ops

- Enable and collect NGINX access logs
- Add metrics/logging for orchestrator and runner; tag with `replId`
- Health checks: consider adding readiness/liveness endpoints to runner

## Sequence Diagram

```mermaid
sequenceDiagram
  participant Client
  participant Init as init-service
  participant S3 as S3
  participant Orc as orchestrator
  participant K8s as Kubernetes
  participant Pod as runner Pod
  participant Nginx as Ingress NGINX

  Client->>Init: POST /project {replId, language}
  Init->>S3: copy base/{language} -> code/{replId}
  Init-->>Client: 200 Project created

  Client->>Orc: POST /start {replId}
  Orc->>K8s: Create Deployment/Service/Ingress (templated)
  K8s-->>Orc: 201 Created
  Orc-->>Client: 200 Created

  Client->>Nginx: WebSocket connect Host: {replId}.peetcode.com
  Nginx->>Pod: Forward to runner Socket.IO (svc:3001)
  Pod->>S3: on update, putObject code/{replId}/...
  Pod->>Client: file tree, terminal stream
```

## Example API Calls

- Create project:

```http
POST https://init-service.your-domain/project
Content-Type: application/json

{"replId":"repl123","language":"node"}
```

- Start repl:

```http
POST https://orchestrator.your-domain/start
Content-Type: application/json

{"replId":"repl123"}
```

## Notable Considerations

- Expose both 3001 (IDE/WS) and 3000 (user app) at the Service/Ingress level
- Replace plaintext AWS credentials in YAML with Kubernetes Secrets
- Ensure subdomain structure preserves `{replId}` as the first label for Host parsing
- Add `ephemeral-storage` requests/limits if workspaces can be large
- Implement teardown endpoint to delete per-repl resources by label selector `app={replId}`
- Restrict CORS origins in runner; add auth on WebSocket handshake for multi-tenant security
- Prefer IRSA/kube2iam or workload identities for S3 over static keys when on AWS
- Configure Ingress WebSocket timeouts and (optionally) rate limits
- Consider PersistentVolumes if you need Pod-local state across restarts; otherwise use S3 as source of truth
- Add idempotency in orchestrator (create-or-update) and better error handling for production

---

This document contains the essential design and code snippets to reproduce the deployment model in another repository. Adjust image names, domains, S3 bucket/endpoints, and secrets to match your environment.

