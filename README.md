# OntoMind：从 GitCode 直接部署到 Linux（/data/wqy）

> 仓库：`https://gitcode.com/ascend-agent/ontomind`
>
> 目标目录：`/data/wqy`
>
> 默认系统：Ubuntu 22.04/24.04 x86_64；ARM64 见第 13 节。
>
> 原则：**先检查，再执行；已存在则不重复安装、不直接覆盖。**
>
> **Linux 初学者请先阅读配套文档 [LINUX-COMMANDS.md](LINUX-COMMANDS.md)**：其中按本文章节顺序，逐段解释每条命令的作用、参数、预期输出和注意事项。

## 目录规划

```text
/data/wqy/
├── ontomind/                 # GitCode 源码
├── ontomind-deploy/          # x86 标准部署包
├── ontomind-deploy-arm64/    # ARM64 部署包，仅 ARM 使用
└── env-backups/              # 后续升级时的 .env 备份
```

## 部署顺序

```text
检查系统和资源
→ 检查并创建 /data/wqy
→ 检查并安装缺失的基础软件
→ 检查并安装 Docker/Compose
→ 检查源码目录后克隆
→ 检查并准备 .env、rmlmapper.jar
→ 检查镜像后构建
→ 检查部署输出目录后导出
→ 检查生产配置
→ 检查是否已有 OntoMind 容器或数据卷
→ 全新安装与验收
```

---

## 1. 安装前检查：系统、架构和资源

先执行，以下命令只读取信息，不会修改服务器：

```bash
uname -m
cat /etc/os-release
nproc
free -h
df -h /
ip route
```

建议配置：

| 用途 | 配置 |
|---|---|
| 小数据量验证 | 4 核 / 16GB / 100GB SSD |
| 生产起步 | **8 核 / 64GB / 1TB SSD，优先 NVMe** |

构建过程建议再预留 40～60GB 空闲空间，用于 Docker 镜像、构建缓存和部署包。

架构判断：

- `x86_64`：按本文主流程执行。
- `aarch64`：前面准备步骤相同，构建和导出改用第 13 节命令。

检查端口：

```bash
ss -lntup | grep -E ':(17386|17387|8002|8003|34352|27379|63871|8181|8101|5389|23876|3825|3826)\b' || true
```

如果 `17386` 已被占用，先记录占用程序，不要直接启动 OntoMind；后续需要修改 `NGINX_HTTP_PORT` 和访问地址。

检查包管理器：

```bash
if command -v apt-get >/dev/null 2>&1; then
  echo '检测到 apt-get，可按本文 Ubuntu 流程继续'
else
  echo '未检测到 apt-get：本文命令不适用于当前系统，请先确认发行版'
fi
```

---

## 2. 检查并创建 /data/wqy

### 2.1 先检查 /data

```bash
if [ -e /data ] && [ ! -d /data ]; then
  echo '异常：/data 已存在但不是目录，请先人工处理，不要覆盖'
elif [ -d /data ]; then
  echo '/data 已存在，无需创建'
else
  echo '/data 不存在，准备创建'
  sudo mkdir -p /data
fi

df -h /data
```

### 2.2 再检查并创建 wqy

```bash
if [ -e /data/wqy ] && [ ! -d /data/wqy ]; then
  echo '异常：/data/wqy 已存在但不是目录，请先人工处理'
elif [ -d /data/wqy ]; then
  echo '/data/wqy 已存在，不重复创建；请检查其中是否有其他文件'
  ls -la /data/wqy
else
  sudo mkdir -p /data/wqy
  echo '/data/wqy 创建完成'
fi

sudo chown "$USER":"$USER" /data/wqy

test -d /data/wqy && test -w /data/wqy \
  && echo '/data/wqy 存在且当前用户可写' \
  || echo '/data/wqy 不可用，请先检查权限'
```

> 如果 `/data/wqy` 已经存在且里面有文件，不要删除或覆盖。后续每个子目录还会继续做存在性检查。

---

## 3. 检查并安装缺失的基础软件

### 3.1 先检查软件包，已安装的跳过

```bash
packages=(
  ca-certificates curl gnupg git tar unzip openssl rsync
  python3 python3-pip ufw
)
missing_packages=()

for pkg in "${packages[@]}"; do
  if dpkg -s "$pkg" >/dev/null 2>&1; then
    echo "$pkg：已安装"
  else
    echo "$pkg：缺失"
    missing_packages+=("$pkg")
  fi
done

if [ "${#missing_packages[@]}" -gt 0 ]; then
  echo '只安装缺失的软件包'
  sudo apt update
  sudo apt install -y "${missing_packages[@]}"
else
  echo '基础软件包已全部安装，跳过安装'
fi
```

### 3.2 安装后验证命令

```bash
for cmd in git curl tar unzip openssl rsync python3 pip3 ufw; do
  if command -v "$cmd" >/dev/null 2>&1; then
    echo "$cmd：可用"
  else
    echo "$cmd：不可用，请检查对应软件包"
  fi
done
```

---

## 4. 检查并安装 Docker Engine 和 Compose V2

### 4.1 先检查是否已安装

```bash
if command -v docker >/dev/null 2>&1; then
  echo 'Docker 命令已存在'
  docker version || true
else
  echo 'Docker 命令不存在，需要安装'
fi

if command -v docker >/dev/null 2>&1 && docker compose version >/dev/null 2>&1; then
  echo 'Docker Compose V2 已存在'
  docker compose version
else
  echo 'Docker Compose V2 不存在，需要安装或修复'
fi
```

如果两者都正常，可跳过 4.2，直接进入 4.3。

### 4.2 缺失时安装 Docker 和 Compose

先检查并配置 Docker 官方源：

```bash
if [ ! -f /etc/apt/keyrings/docker.gpg ]; then
  echo 'Docker GPG key 不存在，准备添加'
  sudo install -m 0755 -d /etc/apt/keyrings
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  sudo chmod a+r /etc/apt/keyrings/docker.gpg
else
  echo 'Docker GPG key 已存在，跳过'
fi

if [ ! -f /etc/apt/sources.list.d/docker.list ]; then
  echo 'Docker apt 源不存在，准备添加'
  echo \
    "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
    $(. /etc/os-release && echo ${UBUNTU_CODENAME:-$VERSION_CODENAME}) stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
else
  echo 'Docker apt 源已存在，跳过'
fi
```

安装或补齐 Docker 组件：

```bash
sudo apt update
sudo apt install -y \
  docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

### 4.3 启动并验证 Docker

```bash
sudo systemctl enable --now docker

if docker info >/dev/null 2>&1; then
  echo '当前用户已有 Docker 权限，无需修改用户组'
else
  echo '当前用户无 Docker 权限，将加入 docker 用户组'
  sudo usermod -aG docker "$USER"
  echo '请退出 SSH 并重新登录后再继续'
fi
```

重新登录后执行：

```bash
docker version
docker compose version
docker info --format '{{.Architecture}}'
docker run --rm hello-world
```

要求 Docker Engine 推荐 24.0+，并使用 `docker compose`，不是旧版 `docker-compose`。

---

## 5. 检查源码目录后克隆仓库

先验证仓库可访问：

```bash
git ls-remote --symref https://gitcode.com/ascend-agent/ontomind.git HEAD
```

检查目标目录，避免覆盖已有目录：

```bash
if [ -d /data/wqy/ontomind/.git ]; then
  echo '源码仓库已存在，不重复 clone'
  cd /data/wqy/ontomind
  git remote get-url origin
  git log -1 --oneline
  git status --short
elif [ -e /data/wqy/ontomind ]; then
  echo '/data/wqy/ontomind 已存在但不是 Git 仓库，请人工检查，不要覆盖'
else
  echo '源码目录不存在，开始克隆'
  git clone --depth 1 --branch main \
    https://gitcode.com/ascend-agent/ontomind.git \
    /data/wqy/ontomind
fi

cd /data/wqy/ontomind
```

初始化 `.env` 前先检查，已存在则不覆盖：

```bash
cd /data/wqy/ontomind

if [ -f docker/.env ]; then
  echo 'docker/.env 已存在，保留现文件，不用模板覆盖'
else
  cp docker/.env.example docker/.env
  echo '已从 .env.example 创建 docker/.env'
fi

chmod 600 docker/.env
```

检查仓库中的关键文件：

```bash
test -f docker/docker-compose.yml && echo 'Compose 文件正常'
test -s ontomind-agent/lib/oxirs/oxirs && echo 'x86 OxiRS 二进制正常'
ls -lh ontomind-agent/lib/hermes_agent-*.whl
```

---

## 6. 检查并准备 rmlmapper.jar

当前 Git 仓库只有 `ontomind-server/rmlmapper/.gitkeep`，没有实际的 JAR。先检查文件是否已存在且有效：

```bash
cd /data/wqy/ontomind
JAR="ontomind-server/rmlmapper/rmlmapper.jar"

if [ -s "$JAR" ] && unzip -tq "$JAR" >/dev/null 2>&1; then
  echo 'rmlmapper.jar 已存在且校验通过，跳过下载'
else
  if [ -e "$JAR" ]; then
    echo '发现无效 rmlmapper.jar，先保留为 .invalid 备份'
    mv "$JAR" "${JAR}.invalid-$(date +%Y%m%d-%H%M%S)"
  fi

  rm -f "${JAR}.download"
  curl -L --fail \
    --retry 5 --retry-all-errors --retry-delay 10 \
    -o "${JAR}.download" \
    https://github.com/RMLio/rmlmapper-java/releases/download/v8.1.0/rmlmapper-8.1.0-r380-all.jar

  unzip -tq "${JAR}.download"
  mv "${JAR}.download" "$JAR"
  echo 'RMLMapper 下载并校验成功'
fi
```

如果 GitHub 下载失败，可在其他可访问 GitHub 的机器下载后放到：

```text
/data/wqy/ontomind/ontomind-server/rmlmapper/rmlmapper.jar
```

可选：PyPI 网络不稳定时，先检查 wheels 是否已存在，再决定是否暂存：

```bash
cd /data/wqy/ontomind

if compgen -G 'ontomind-server/rdfizer-wheels/*.whl' >/dev/null; then
  echo 'rdfizer wheels 已存在，跳过暂存'
else
  PIP=pip3 bash ontomind-server/stage-rdfizer-wheels.sh
fi
```

这一步不是必须，Dockerfile 也有联网安装和回退逻辑。

---

## 7. 检查镜像后构建

### 7.1 先检查所需镜像是否已经存在

```bash
cd /data/wqy/ontomind
images=(
  ontomind/server:latest
  ontomind/agent:latest
  ontomind/dots:latest
  ontomind/web:latest
  ontomind/oxirs:latest
  ontomind/notebook:latest
  ontomind/mcp:latest
  ontomind/ray:latest
  ontomind/jupyterhub:latest
)
missing_images=()

for image in "${images[@]}"; do
  if docker image inspect "$image" >/dev/null 2>&1; then
    echo "$image：已存在"
  else
    echo "$image：缺失"
    missing_images+=("$image")
  fi
done
```

### 7.2 缺失时构建

```bash
if [ "${#missing_images[@]}" -eq 0 ]; then
  echo '全部业务镜像已存在，首次部署可跳过构建'
else
  echo '存在缺失镜像，开始预拉取并构建'
  bash docker/pull-base-images.sh
  bash docker/build.sh
fi
```

> 上述“跳过构建”只适用于首次部署判重。只要源码有更新，就必须重新执行 `bash docker/build.sh`，不能因为镜像同名就沿用旧镜像。

网络出现 `EOF` 或 `timeout` 时可重跑：

```bash
bash docker/pull-base-images.sh
bash docker/build.sh
```

---

## 8. 检查输出目录后导出部署包

> 导出脚本可能清理输出目录中的旧部署包。首次部署如果输出目录非空，先人工检查，不要直接执行。

```bash
OUTPUT_DIR=/data/wqy/ontomind-deploy

if [ -d "$OUTPUT_DIR" ] && [ -n "$(ls -A "$OUTPUT_DIR" 2>/dev/null)" ]; then
  echo "$OUTPUT_DIR 已存在且非空，请先检查内容，不要直接导出"
  ls -la "$OUTPUT_DIR"
else
  if [ ! -d "$OUTPUT_DIR" ]; then
    mkdir -p "$OUTPUT_DIR"
    echo "$OUTPUT_DIR 创建完成"
  fi

  cd /data/wqy/ontomind
  bash docker/deploy-export.sh "$OUTPUT_DIR"
fi
```

导出成功后设置并验证部署目录：

```bash
PKG_DIR="$(ls -td /data/wqy/ontomind-deploy/ontomind-deploy-*/ 2>/dev/null | head -n 1)"

if [ -n "$PKG_DIR" ] && [ -f "$PKG_DIR/deploy.sh" ] && [ -s "$PKG_DIR/images.tar" ]; then
  cd "$PKG_DIR"
  echo "部署包正常：$PKG_DIR"
else
  echo '未找到完整部署包，请检查导出日志'
fi
```

---

## 9. 检查并配置生产密钥

> 本节用于全新安装。升级或复用旧数据时，不得重新生成 `ENCRYPTION_KEY`。

先进入部署包：

```bash
cd "$PKG_DIR"
test -f docker/.env && echo '部署包 docker/.env 存在' || echo '部署包缺少 docker/.env'
```

把 IP 改成真实服务器 IP：

```bash
SERVER_IP="192.168.1.100"
```

### 9.1 已配置则跳过，未配置才生成

```bash
if grep -q '^ONTOMIND_PRODUCTION_CONFIGURED=1$' docker/.env; then
  echo '检测到生产配置完成标记，不重复生成密钥'
else
  set_env() {
    local key="$1"
    local value="$2"
    if grep -q "^${key}=" docker/.env; then
      sed -i "s|^${key}=.*|${key}=${value}|" docker/.env
    else
      printf '%s=%s\n' "$key" "$value" >> docker/.env
    fi
  }

  set_env DB_PASSWORD "$(openssl rand -hex 24)"
  set_env REDIS_PASSWORD "$(openssl rand -hex 24)"
  set_env MINIO_ROOT_PASSWORD "$(openssl rand -hex 24)"
  set_env POLARIS_ROOT_SECRET "$(openssl rand -hex 24)"
  set_env MCP_API_KEY "$(openssl rand -hex 32)"
  set_env JUPYTERHUB_BACKEND_TOKEN "$(openssl rand -hex 32)"
  set_env JWT_SECRET "$(openssl rand -base64 64 | tr -d '\n')"
  set_env ENCRYPTION_KEY "$(openssl rand -base64 32 | tr -d '\n')"
  set_env JUPYTERHUB_CRYPT_KEY "$(openssl rand -base64 32 | tr -d '\n')"
  set_env SERVER_PORT "17387"
  set_env CORS_ALLOWED_ORIGINS "http://${SERVER_IP}:17386"
  set_env ONTOMIND_PRODUCTION_CONFIGURED "1"

  chmod 600 docker/.env
  echo '生产配置已写入 docker/.env'
fi
```

检查关键配置是否非空，但不打印密钥：

```bash
for key in \
  DB_PASSWORD REDIS_PASSWORD MINIO_ROOT_PASSWORD POLARIS_ROOT_SECRET \
  JWT_SECRET ENCRYPTION_KEY JUPYTERHUB_CRYPT_KEY; do
  grep -qE "^${key}=.{8,}" docker/.env \
    && echo "$key：已配置" \
    || echo "$key：缺失，请检查"
done
```

安全备份最终的 `docker/.env`，不要提交 Git 或发送到聊天群。

### 9.2 密钥规则

- 数据库、Redis、MinIO、Polaris 凭据应在首次安装前配置。
- `ENCRYPTION_KEY` 用于加密数据源密码和模型 API Key，**设置后必须永久沿用并离线备份**。
- 后续升级或复用数据卷时必须恢复旧 `.env`，不能重新生成 `ENCRYPTION_KEY`。
- 修改 `JWT_SECRET` 后，已登录用户需要重新登录。

---

## 10. 安装前最后检查：子网和已有部署

### 10.1 检查 Docker 子网

默认子网是 `172.30.0.0/16`，网关是 `172.30.0.1`：

```bash
ip route
docker network ls | grep -E 'ontomind|172.30' || true
```

如果与公司内网或 VPN 冲突，在首次安装前编辑：

```bash
cd "$PKG_DIR"
vi docker/docker-compose.yml
```

将末尾网段改为实际不冲突的网段，例如：

```yaml
networks:
  ontomind-net:
    driver: bridge
    ipam:
      config:
        - subnet: 10.90.0.0/16
          gateway: 10.90.0.1
```

### 10.2 检查是否已有 OntoMind 容器或数据卷

```bash
docker ps -a --filter 'name=ontomind' \
  --format 'table {{.Names}}\t{{.Status}}'
docker volume ls | grep -E 'ontomind|polaris|notebooks|jupyterhub|minio' || true
```

全新安装前做保护判断：

```bash
existing_containers="$(docker ps -a --format '{{.Names}}' | grep '^ontomind-' || true)"
existing_pg_volume="$(docker volume ls -q | grep -E 'ontomind_postgres$' || true)"

if [ -n "$existing_containers" ] || [ -n "$existing_pg_volume" ]; then
  echo '检测到已有 OntoMind 容器或 PostgreSQL 数据卷，停止全新安装'
  echo '不要重新生成密钥，也不要删除旧卷；请先确认是升级、复用还是迁移'
else
  echo '未发现已有 OntoMind 部署，可以执行全新安装'
fi
```

只有看到“可以执行全新安装”才继续下一步。

---

## 11. 执行安装并验收

### 11.1 安装

```bash
cd "$PKG_DIR"
sudo bash deploy.sh install
```

安装脚本会完成镜像校验、PostgreSQL/Polaris 初始化、Flyway 预检、JupyterHub 密钥处理和健康检查。

首次启动可能需要数分钟，不要强制中断。

查看状态和日志：

```bash
sudo bash deploy.sh status

docker logs ontomind-server --tail 200
docker logs ontomind-nginx --tail 100
docker logs ontomind-polaris --tail 100
docker logs ontomind-agent --tail 100
```

持续跟踪后端日志：

```bash
sudo bash deploy.sh logs ontomind-server
# Ctrl+C 只退出日志，不停止服务
```

### 11.2 容器和健康接口

```bash
cd "$PKG_DIR"
sudo bash deploy.sh status

docker ps --filter "name=ontomind" \
  --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'

curl -fsS http://127.0.0.1:17386/health
curl -fsS http://127.0.0.1:17386/ontomind/actuator/health
```

第一条应返回 `OK`，第二条应返回包含 `UP` 的内容。

验证默认登录接口：

```bash
curl -sS -o /dev/null -w '%{http_code}\n' \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"admin123"}' \
  http://127.0.0.1:17386/ontomind/api/v1/auth/login
```

预期返回 `200`。

### 11.3 浏览器

```text
http://服务器IP:17386/ontomind
```

默认账号：

```text
admin / admin123
```

首次登录后立即修改密码，然后在 **模型管理** 中配置模型供应商、Base URL、API Key 和模型，并执行连接测试。

---

## 12. 防火墙和日常运维

先检查 UFW 状态：

```bash
sudo ufw status
```

建议只对用户开放 `17386`，其他 PostgreSQL、Redis、OxiRS、Polaris、MCP、Ray、MinIO 等端口仅允许内网或运维跳板机访问。

配置规则，先把 22 改成真实 SSH 端口：

```bash
sudo ufw allow 22/tcp
sudo ufw allow 17386/tcp
sudo ufw status
# 确认 SSH 规则正确后再启用
sudo ufw enable
```

云服务器还需配置安全组。未配置 TLS 证书前，不要把 `8443` 当成已经可用的 HTTPS 入口。

日常命令均在部署包根目录执行：

| 命令 | 作用 |
|---|---|
| `sudo bash deploy.sh status` | 查看状态 |
| `sudo bash deploy.sh start` | 启动 |
| `sudo bash deploy.sh stop` | 停止并保留数据 |
| `sudo bash deploy.sh restart` | 重启 |
| `sudo bash deploy.sh logs` | 查看全部日志 |
| `sudo bash deploy.sh logs ontomind-server` | 跟踪后端日志 |
| `sudo bash deploy.sh update` | 用当前目录的新镜像包升级 |
| `sudo bash deploy.sh uninstall --keep-data` | 卸载容器但保留数据卷 |

不要将以下命令作为普通清理命令：

```bash
docker compose down -v
sudo bash deploy.sh uninstall
docker volume rm ontomind_postgres
```

它们可能删除业务数据。

---

## 13. ARM64 服务器的替换步骤

如果 `uname -m` 返回 `aarch64`，前面的目录、软件、仓库、RMLMapper 和配置检查不变，只替换构建和导出。

先检查 ARM64 镜像是否存在；缺失时构建：

```bash
cd /data/wqy/ontomind

if docker image inspect ontomind/server:latest-arm64 >/dev/null 2>&1; then
  echo 'ARM64 server 镜像已存在；首次部署可检查其他镜像后决定是否跳过'
else
  echo 'ARM64 server 镜像缺失，开始构建'
  bash docker/arm64/build.sh
fi
```

检查输出目录后导出：

```bash
OUTPUT_DIR=/data/wqy/ontomind-deploy-arm64

if [ -d "$OUTPUT_DIR" ] && [ -n "$(ls -A "$OUTPUT_DIR" 2>/dev/null)" ]; then
  echo "$OUTPUT_DIR 已存在且非空，请先检查，不要直接导出"
  ls -la "$OUTPUT_DIR"
else
  mkdir -p "$OUTPUT_DIR"
  cd /data/wqy/ontomind
  bash docker/arm64/deploy-export.sh "$OUTPUT_DIR"
fi
```

设置部署目录：

```bash
PKG_DIR="$(ls -td /data/wqy/ontomind-deploy-arm64/ontomind-deploy-arm64-*/ 2>/dev/null | head -n 1)"
cd "$PKG_DIR"
```

随后回到第 9 节配置生产密钥，完成第 10 节检查，再执行：

```bash
sudo bash deploy.sh install
```

架构检查：

```bash
docker inspect ontomind/oxirs:latest-arm64 --format '{{.Architecture}}'
docker exec ontomind-oxirs uname -m
```

预期分别为 `arm64` 和 `aarch64`。

---

## 14. 后续升级：先备份，再拉取和构建

先确认当前部署目录，再备份生产配置：

```bash
cd "$PKG_DIR"
test -f docker/.env && echo '当前生产 .env 存在'

if [ ! -d /data/wqy/env-backups ]; then
  mkdir -p /data/wqy/env-backups
  echo '/data/wqy/env-backups 创建完成'
else
  echo '/data/wqy/env-backups 已存在，无需创建'
fi

ENV_BACKUP="/data/wqy/env-backups/ontomind-$(date +%Y%m%d-%H%M%S).env"
cp docker/.env "$ENV_BACKUP"
chmod 600 "$ENV_BACKUP"
echo "配置已备份到 $ENV_BACKUP"
```

更新源码：

```bash
cd /data/wqy/ontomind

if [ -d .git ]; then
  git pull --ff-only
else
  echo '/data/wqy/ontomind 不是有效 Git 仓库，停止更新'
fi
```

x86 重新构建和导出：

```bash
cd /data/wqy/ontomind
bash docker/pull-base-images.sh
bash docker/build.sh
bash docker/deploy-export.sh /data/wqy/ontomind-deploy
```

ARM64 改用：

```bash
bash docker/arm64/build.sh
bash docker/arm64/deploy-export.sh /data/wqy/ontomind-deploy-arm64
```

恢复旧生产配置后再更新。x86 示例：

```bash
PKG_DIR="$(ls -td /data/wqy/ontomind-deploy/ontomind-deploy-*/ | head -n 1)"
cp "$ENV_BACKUP" "$PKG_DIR/docker/.env"
cd "$PKG_DIR"
sudo bash deploy.sh update
```

> 新导出包会清空 `ENCRYPTION_KEY` 和 `JUPYTERHUB_CRYPT_KEY`，所以必须先恢复备份的生产 `.env`，不能重新生成密钥。

---

## 15. 常见问题

| 问题 | 处理方法 |
|---|---|
| `/data/wqy` 已存在 | 查看内容，不删除；继续按各子目录检查结果执行 |
| 源码目录已存在但不是 Git 仓库 | 不要覆盖，先人工确认目录用途 |
| RMLMapper 下载失败 | 重跑下载，或从其他机器下载后放入指定路径 |
| 拉取镜像 `EOF` / `timeout` | 重跑 `pull-base-images.sh` 和 `build.sh` |
| 镜像已经存在 | 首次部署可判重；源码更新后必须重新构建 |
| 输出目录非空 | 导出脚本可能清理旧包，先备份配置并确认后再执行 |
| 检测到已有容器或数据卷 | 停止全新安装，不要重新生成密钥，先确定升级/复用方案 |
| `exec format error` | x86 与 ARM 镜像混用，按实际架构重新构建 |
| `password authentication failed` | `.env` 与已初始化数据库密码不一致，不要直接删卷 |
| Nginx 502 | 查看 Nginx、server、agent、dots 日志和健康状态 |
| 磁盘满 | 执行 `df -h`、`docker system df`，不要删除数据卷清理 |

收集关键日志：

```bash
cd "$PKG_DIR"
sudo bash deploy.sh status

for svc in \
  ontomind-nginx ontomind-server ontomind-agent ontomind-dots \
  ontomind-postgres ontomind-redis ontomind-oxirs ontomind-polaris \
  ontomind-mcp ontomind-notebook ontomind-jupyterhub ontomind-minio; do
  echo "===== $svc ====="
  docker logs "$svc" --tail 100 2>&1
done
```

---

## 16. 完成检查清单

- [ ] `/data` 和 `/data/wqy` 已检查，目录可写且空间足够；
- [ ] 基础软件先检查，只安装缺失项；
- [ ] Docker 和 Compose V2 已验证；
- [ ] 源码目录已检查，没有覆盖非 Git 目录；
- [ ] `.env` 已存在性检查，没有被模板重复覆盖；
- [ ] RMLMapper 已存在性/ZIP 完整性检查；
- [ ] 所需镜像构建成功；
- [ ] 部署输出目录已检查，没有误清旧包；
- [ ] 生产密码和密钥已配置；
- [ ] `ENCRYPTION_KEY` 已安全备份；
- [ ] 安装前已检查旧容器和旧数据卷；
- [ ] `deploy.sh install` 执行成功；
- [ ] 健康接口和浏览器登录正常；
- [ ] 默认 `admin123` 已修改；
- [ ] 模型管理连接测试通过；
- [ ] 防火墙只开放必要端口。
