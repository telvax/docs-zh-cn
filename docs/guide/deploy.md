> 译自 [telvax/telvax@94d3c4f](https://github.com/telvax/telvax/commit/94d3c4f66bf8fcc1f3f4bbd556827c6e55a4dc02)（`docs/guide/deploy.md`）。

# 部署服务

`telvax build --serve` 生成一个包含程序和服务器的二进制文件，`--dockerfile` 为它写出镜像。本页把这个镜像带到服务通常运行的地方：Docker 与 Compose、AWS Lambda、Google Cloud Run 和 Kubernetes。各平台的命令属于它们自己；Telvax 提供的东西在各处都一样。

## 服务为平台提供什么

| 平台要求 | Telvax 服务具备 |
|---|---|
| 来自环境的端口 | 监听 `0.0.0.0`，设置了 `PORT` 时用它（`--port` 优先）。 |
| 健康检查 | `GET /healthz` 回答 `200`，收到停止信号后回答 `503`。`/service --healthcheck` 会请求它并以 0 或 1 退出，供没有 `curl` 的容器使用。 |
| 干净地停止 | 收到 `SIGTERM` 时停止接受连接，等待进行中的请求和后台任务（`TELVAX_SHUTDOWN_WAIT` 秒，默认 30），然后退出。 |
| 来自环境的配置 | `serve:` 块中的 `env("NAME", "default")`、用于服务选项的 `TELVAX_*` 变量，以及程序中的 `std.env`。 |
| 平台可读的日志 | `TELVAX_LOG_FORMAT=json`：标准错误上每个请求一行 JSON，带有请求 id 和 trace id。 |
| 指标与 trace | `TELVAX_METRICS=1` 在 `/metrics` 提供 Prometheus 指标；`OTEL_EXPORTER_OTLP_ENDPOINT` 通过 OTLP 发送 span。 |
| 小镜像 | distroless 镜像，以 `nonroot` 用户（65532）运行，而不是 root。 |

`telvax build --serve app.tvx -o app --dockerfile` 写出的镜像：

```dockerfile
# syntax=docker/dockerfile:1
ARG TELVAX_IMAGE=ghcr.io/telvax/telvax:latest
FROM ${TELVAX_IMAGE} AS builder
WORKDIR /app
COPY . .
RUN mkdir -p /out && telvax build --serve app.tvx -o /out/service

# The tests, for CI: `docker build --target test .`. A plain `docker build` skips this stage.
FROM builder AS test
RUN telvax test .

FROM gcr.io/distroless/base-nossl-debian12:nonroot
# Without OpenSSL, which the binary does not use (the libssl3 of cc-debian12 keeps CVEs that scanners flag); only
# libgcc_s comes from the build.
COPY --from=builder /lib/*-linux-gnu/libgcc_s.so.1 /usr/lib/
# The version of the build (`--build-arg APP_VERSION=1.4.2`), for the program to read with `std.env`.
ARG APP_VERSION=0.0.0-dev
ENV APP_VERSION=${APP_VERSION}
COPY --from=builder /out/service /service
ENV PORT=8080
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=4s --start-period=10s CMD ["/service", "--healthcheck"]
# `nonroot` as a number, so Kubernetes can check `runAsNonRoot` (it refuses a user given by name).
USER 65532:65532
ENTRYPOINT ["/service"]
```

在 CI 中，`docker build --target test .` 在构建镜像中运行程序的测试（`telvax test .`，即每个 `*_test.tvx` 和
`test_*.tvx`）；普通的 `docker build` 会跳过这一阶段。`--build-arg APP_VERSION=<版本>` 把构建版本放入
服务的环境，使服务自己的健康接口可以回答它（`std.env.get("APP_VERSION")`）；`/healthz` 本身只回答服务器的状态。

请固定构建镜像的版本（`--build-arg TELVAX_IMAGE=ghcr.io/telvax/telvax:<版本>`），以免重新构建时编译器发生变化。
下面的步骤都从这个镜像开始。

## Docker 与 Compose

```sh
docker build -t my-service .
docker run --rm -p 8080:8080 -e TELVAX_LOG_FORMAT=json my-service
```

`/healthz` 有响应后，`docker ps` 会把服务显示为 `healthy`；`docker stop` 会发送 `SIGTERM`：进行中的请求会先结束，
然后进程才退出。Docker 在 10 秒后会强杀容器，所以请把 `TELVAX_SHUTDOWN_WAIT` 设为小于该值，或者增大
`docker stop --time`。

使用 Compose 时，镜像的健康检查可让另一个服务等待此服务：

```yaml
services:
  api:
    build: .
    ports: ["8080:8080"]
    environment:
      TELVAX_LOG_FORMAT: json
      TELVAX_SHUTDOWN_WAIT: "8"
      DATABASE_URL: postgres://app:app@db:5432/app
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:17
    environment: { POSTGRES_USER: app, POSTGRES_PASSWORD: app, POSTGRES_DB: app }
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "app"]
      interval: 5s
```

## AWS Lambda

Lambda 运行容器镜像，但它通过自己的 API 调用函数，而不是通过 HTTP。
[AWS Lambda Web Adapter](https://github.com/awslabs/aws-lambda-web-adapter) 是 AWS 发布的扩展，
它把这些调用转换成发往镜像中服务器的 HTTP 请求，因此同一个服务可以原样在那里运行。把适配器加入镜像，
并告诉它服务监听的位置以及如何判断就绪：

```dockerfile
FROM gcr.io/distroless/base-nossl-debian12:nonroot
# Without OpenSSL, which the binary does not use (the libssl3 of cc-debian12 keeps CVEs that scanners flag); only
# libgcc_s comes from the build.
COPY --from=builder /lib/*-linux-gnu/libgcc_s.so.1 /usr/lib/
COPY --from=public.ecr.aws/awsguru/aws-lambda-adapter:0.8.4 /lambda-adapter /opt/extensions/lambda-adapter
COPY --from=builder /out/service /service
ENV PORT=8080 AWS_LWA_PORT=8080 AWS_LWA_READINESS_CHECK_PATH=/healthz
ENTRYPOINT ["/service"]
```

（其中的 `builder` 阶段就是上面那个；请把适配器固定到一个当前版本。）把镜像推送到 ECR，并据此创建函数：

```sh
aws ecr create-repository --repository-name my-service
docker build -t <account>.dkr.ecr.<region>.amazonaws.com/my-service:1 .
docker push <account>.dkr.ecr.<region>.amazonaws.com/my-service:1
aws lambda create-function --function-name my-service --package-type Image \
  --code ImageUri=<account>.dkr.ecr.<region>.amazonaws.com/my-service:1 --role <execution role ARN>
```

随后 Function URL、API Gateway 或 Application Load Balancer 会按原样把请求发往各个 endpoint。
非 HTTP 事件（EventBridge 定时、SQS 消息）由适配器以 JSON 形式 POST 到 `/events`，因此由定时任务启动的作业
就是一个 endpoint：

```telvax
type Run:
    year: Int

@endpoint(POST, "/events")
fn scheduled(run: Run) -> Result[Text, Text]:
    Ok(f"loaded {run.year}")
```

定时任务的输入是 `{"year": 2023}`。Lambda 在两次调用之间会冻结进程，所以内存中的状态只与实例同寿命，
且每次冷启动都会运行 `on_start`。日志通过 `TELVAX_LOG_FORMAT=json` 进入 CloudWatch。

## Google Cloud Run

Cloud Run 会从目录构建镜像，并自行设置 `PORT`：

```sh
gcloud run deploy my-service --source . --region <region> \
  --set-env-vars TELVAX_LOG_FORMAT=json,TELVAX_SHUTDOWN_WAIT=8
```

它会在停止实例前发送 `SIGTERM`，10 秒后强杀，所以请让 `TELVAX_SHUTDOWN_WAIT` 小于 10。Cloud Run 把标准错误上的
JSON 行当作结构化日志读取。要检查启动情况，把它的启动探针指向 `/healthz`（在服务 YAML 中，
`startupProbe: httpGet: path: /healthz`）。来自 Secret Manager 的秘密以变量形式传入
（`--set-secrets DATABASE_URL=db-url:latest`），由 `serve:` 块中的 `env("DATABASE_URL")` 或程序中的 `std.env` 读取。

## Kubernetes

探针和停止时间是 Kubernetes 滚动更新而不丢失请求所需要的：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-service
spec:
  replicas: 2
  selector:
    matchLabels: { app: my-service }
  template:
    metadata:
      labels: { app: my-service }
    spec:
      terminationGracePeriodSeconds: 40
      securityContext: { runAsNonRoot: true }
      containers:
        - name: api
          image: registry.example.com/my-service:1
          ports: [{ containerPort: 8080 }]
          env:
            - { name: TELVAX_LOG_FORMAT, value: json }
            - { name: TELVAX_METRICS, value: "1" }
            - { name: TELVAX_SHUTDOWN_WAIT, value: "30" }
            - name: DATABASE_URL
              valueFrom: { secretKeyRef: { name: my-service, key: database-url } }
          readinessProbe:
            httpGet: { path: /healthz, port: 8080 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /healthz, port: 8080 }
            periodSeconds: 10
            failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector: { app: my-service }
  ports: [{ port: 80, targetPort: 8080 }]
```

停止 pod 时，`/healthz` 回答 `503`，于是就绪探针在完成剩余工作期间把它从服务中摘除。
`terminationGracePeriodSeconds` 必须大于 `TELVAX_SHUTDOWN_WAIT`，否则 pod 会在完成之前被杀掉。
设置 `TELVAX_METRICS=1` 后，抓取 pod 的 Prometheus 会在同一端口读取 `/metrics`。
`--rate-limit` 的计数是按进程保存的，所以有两个副本时客户端实际上可以得到两倍的限制；
若要求精确，请把限制放在 ingress 上。

## 作业，而不是服务

运行后即退出的程序（批量导入、报表）改用 `telvax build --bundle app.tvx -o app --dockerfile` 构建：
镜像以传给 `docker run` 的参数运行 `main`，当 `main` 返回 `Err` 时以状态 1 退出。
这正是 Kubernetes `CronJob`、Cloud Run 作业（`gcloud run jobs deploy`）或 ECS 定时任务所运行的内容。
在 Lambda 上，作业就是上面的 `/events` endpoint。
