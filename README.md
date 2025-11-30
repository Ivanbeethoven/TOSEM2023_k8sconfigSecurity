# SLI-KUBE (Replication Package)

这是论文 “Security Misconfigurations in Open Source Kubernetes Manifests: An Empirical Study” 的复现包（SLI-KUBE）。本仓库包含用于静态分析 Kubernetes manifest（YAML）以检测安全错误配置的代码和数据集。

目录结构概览
- `CONTENT.md`：包内容说明与 Docker 镜像链接。
- `CODE/`：包含所有源代码与说明。
  - `TOOL/`：SLI-KUBE 的核心实现（`main.py`, `scanner.py`, `parser.py`, `graphtaint.py`, `constants.py` 等）以及测试与示例 YAML（`TEST_ARTIFACTS/`）。
  - `LOGIREG/`：用于 R 的 logistic regression 与绘图脚本（用于论文结果复现）。
- `DATASET/`：CSV / Excel 数据集（仓库 URL 列表、度量、最终计数等）。

主要用途
- 对包含 Kubernetes manifests 的目录递归扫描，检测常见安全反模式（如硬编码 secret、insecure HTTP、缺失 securityContext、hostNetwork/hostPID/hostIPC、挂载 docker.sock、CAP 系统能力等），并把结果导出为 CSV 供后续统计分析。

依赖
- Python 3.10（推荐）
- Python 包：`pandas`, `pyyaml`, `numpy`

建议安装步骤（Windows, cmd.exe）
```bat
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install pandas pyyaml numpy
```

快速运行（修改 `main.py` 中的变量）
1. 打开 `CODE\TOOL\main.py`，设置要扫描的目录 `ORG_DIR`，以及输出 CSV 路径 `OUTPUT_FILE_CSV`。例如：
```python
ORG_DIR = r'C:\path\to\k8s-repos'
OUTPUT_FILE_CSV = r'C:\path\to\output\SLI_KUBE_OUTPUT.csv'
```
2. 在 `CODE\TOOL` 目录下运行：
```bat
cd /d C:\Users\HXY\Downloads\FIGSHARE-SLIKUBE\REPLICATION\CODE\TOOL
.venv\Scripts\activate
python main.py
```

输出说明
- 程序会把分析结果写入 `OUTPUT_FILE_CSV`（使用 `latin-1` 编码，列标题来自 `CODE\TOOL\constants.py` 中的 `CSV_HEADER`）。主要字段含义：
- `DIR`: 被扫描的根目录（你传入的 `ORG_DIR`）
- `YAML_FULL_PATH`: YAML 文件完整路径
- `WITHIN_MANIFEST_SECRET`: 在 manifest 内部发现的硬编码 secrets（用户名/密码/token）
- `VALID_TAINT_SECRET`: 通过 taint 跟踪判定的 secret
- `SEC_CONT_OVER_PRIVIL`: securityContext 中的 `privileged`
- `INSECURE_HTTP`: 非安全的 HTTP URL
- `NO_SECU_CONTEXT`: 缺失 `securityContext`
- `NO_DEFAULT_NSPACE`: 使用 `default` 命名空间
- `NO_RESO`: 缺少资源限制（limits/cpu/memory）
- `NO_ROLLING_UPDATE`: 缺少 rollingUpdate 策略
- `NO_NETWORK_POLICY`: 缺少 NetworkPolicy
- `TRUE_HOST_PID` / `TRUE_HOST_IPC` / `TRUE_HOST_NET`: hostPID/hostIPC/hostNetwork 被设置为 true
- `DOCKERSOCK_PATH`: 是否挂载 `/var/run/docker.sock`
- `CAP_SYS_ADMIN` / `CAP_SYS_MODULE`: 检测到对应 capability
- `HOST_ALIAS`: 使用 hostAliases
- `ALLOW_PRIVI`: `allowPrivilegeEscalation` 被启用
- `SECCOMP_UNCONFINED`: seccompProfile 类型为 `Unconfined`
- `K8S_STATUS`: 是否判定为合法 Kubernetes YAML
- `HELM_STATUS`: 是否判定为 Helm values（或 chart）文件

运行测试
- 仓库在 `CODE\TOOL` 下提供若干 `unittest` 测试：`TEST_PARSING.py`, `TEST_SCANNING.py`, `TEST_GRAPH.py`, `TEST_INTEGRATION.py` 等。
- 在 `CODE\TOOL` 目录运行全部测试：
```bat
cd /d C:\Users\HXY\Downloads\FIGSHARE-SLIKUBE\REPLICATION\CODE\TOOL
.venv\Scripts\activate
python -m unittest discover -v
```

注意事项与故障排查
- `main.py` 目前依赖在脚本中手动设置 `ORG_DIR` 与 `OUTPUT_FILE_CSV`，如果你希望更灵活，建议把它改为命令行参数或环境变量。
- 测试文件 `TEST_CONSTANTS.py` 中包含一些绝对路径（例如 `/Users/arahman/...`），在 Windows 上可能需要修改这些路径以指向本地测试文件或使用相对路径。
- CSV 使用 `latin-1` 编码写出：如果需要 UTF-8，请在 `main.py` 中写 CSV 时更改编码参数（注意兼容性）。

改进建议（非必须）
- 添加 `requirements.txt` 或 `pyproject.toml` 以便一键安装依赖。
- 将 `main.py` 改为接收命令行参数（`--dir`、`--output`）并提供更详细的日志或 JSON 输出选项。
- 修复/参数化测试中硬编码的绝对路径以便 CI 测试通过。

联系与引用
- 原论文与 Docker 镜像信息见 `CONTENT.md`（包含 DockerHub 镜像链接）。

---
如果你想，我可以：
- 将 `main.py` 改为命令行工具（接受 `--dir`、`--output`），并推送修改；或
- 在仓库根创建 `requirements.txt` 并运行测试，收集失败/通过结果；或
- 将 `README.md` 翻译为中文/英文双语版本。

**风险字段详解**

下面列出 CSV（`CODE/TOOL/constants.py` 中 `CSV_HEADER`）中每个字段的详细含义、代码层面的检测方式及建议的后续操作：

- `DIR`：扫描时传入的根目录路径（`ORG_DIR`）。用于定位扫描上下文。
  - 建议：无风险含义，仅作定位与分组使用。

- `YAML_FULL_PATH`：被分析的 YAML 文件完整路径。
  - 建议：用于打开对应文件查看详细内容。

- `WITHIN_MANIFEST_SECRET`：在同一 manifest 中直接检测到的硬编码 secret（用户名/密码/token）数量。
  - 检测方式：`scanner.scanForSecrets` 通过 `parser` 遍历键值并根据关键字集合（如 `SECRET_USER_LIST`、`SECRET_PASSWORD_LIST`）与排除规则判断。返回 username/password/token 三类的匹配计数。
  - 含义：文件中存在明显的硬编码敏感信息，通常属于高风险（应立即核实并移除或改为引用 Kubernetes Secret）。
  - 建议：手动审查匹配值，确认是否为真实凭据；若为凭据，应替换为 `Secret` 并从代码/仓库移除；同时轮换受影响凭据。

- `VALID_TAINT_SECRET`：通过 taint/模板匹配检测到的“传播/模板引用”匹配数。
  - 检测方式：`graphtaint.mineSecretGraph` / `getMatchingTemplates` 在 Helm `values` 与模板目录中查找引用路径，返回模板文件与键的匹配对，`scanner` 将其计数写入此字段。
  - 含义：该文件中出现的值被模板或其它文件引用，可能会传播到部署对象（增加泄漏或被不当使用的风险）。这提供了溯源线索，但 CSV 只写数量。
  - 建议：查看详细溯源（详见下文“导出详细信息”或使用 `graphtaint` 的输出）以确定传播路径并修复根源文件或模板引用。

- `SEC_CONT_OVER_PRIVIL`：`securityContext.privileged` 或等效配置被启用的计数。
  - 检测方式：扫描 `privileged` 关键字与上下文（容器 / securityContext / spec）；若在容器级别为 `True` 则计数。
  - 含义：容器以特权模式运行，带来宿主机资源被滥用或逃逸的高风险。
  - 建议：避免使用 `privileged: true`；若确实需要，评估最小权限并使用其他守护机制（如 Pod Security Policies / PodSecurity / runtime constraints）。

- `INSECURE_HTTP`：检测到不安全的 `http://` URL 的计数。
  - 检测方式：在字符串值中搜索 `http://`（`constants.HTTP_KW`），并结合键上下文判断是否为服务/外部请求地址。
  - 含义：明文 HTTP 可能导致凭据或敏感数据在传输中被拦截。
  - 建议：将 URL 改为 HTTPS 或在通信层/环境中启用加密与验证；核查是否为外部服务地址并按需加固。

- `NO_SECU_CONTEXT`：缺少 `securityContext` 的容器计数（未设置安全上下文）。
  - 检测方式：如果 YAML 中存在 `containers` 但未找到 `securityContext`，则计为缺失。
  - 含义：缺少 securityContext 会导致容器采用默认不安全设置（例如运行为 root）。
  - 建议：为容器设置安全上下文（`runAsNonRoot`、`runAsUser`、`capabilities`、`readOnlyRootFilesystem` 等安全限制）。

- `NO_DEFAULT_NSPACE`：资源使用 `default` 命名空间的计数。
  - 检测方式：寻找 `namespace` 字段，如果唯一值为 `default` 则计数。
  - 含义：使用 `default` 命名空间可能导致与其他应用资源混淆、权限控制更宽松或 RBAC 隔离不明确。
  - 建议：为应用指定专用命名空间，并在 Namespace 级别设置最小权限。

- `NO_RESO`：缺少资源限制（limits/cpu/memory）的计数。
  - 检测方式：在 Pod/containers 上查找 `limits`, `cpu`, `memory` 关键字，如缺失则计数。
  - 含义：容器可能无限制地占用节点资源，导致拒绝服务或资源争用。
  - 建议：为每个容器设置合理的 `requests` 与 `limits`。

- `NO_ROLLING_UPDATE`：Deployment 未配置 rolling update 策略的计数。
  - 检测方式：检查 `strategy` / `rollingUpdate` / `spec` 等关键字；缺失则计数。
  - 含义：缺少稳定的发布策略可能导致部署时的中断或不可预期的实例切换。
  - 建议：为 Deployment 配置 `strategy: RollingUpdate` 并设置 `maxUnavailable` / `maxSurge`。

- `NO_NETWORK_POLICY`：缺少 NetworkPolicy 的计数或匹配数。
  - 检测方式：在命名空间内查找是否存在 `NetworkPolicy` 相关值；若未配置，计为缺失。
  - 含义：Pod 之间或 Pod 与外界之间的网络访问未被限制，增加侧向移动风险。
  - 建议：为关键应用添加 NetworkPolicy，限制入站/出站流量到最小必要范围。

- `TRUE_HOST_PID`, `TRUE_HOST_IPC`, `TRUE_HOST_NET`：分别表示 `hostPID`、`hostIPC`、`hostNetwork` 被设置为 `true` 的计数。
  - 检测方式：扫描 `spec` 下对应字段，若布尔值为 `true` 则计入。
  - 含义：允许 Pod 与宿主机共享 PID/IPC/网络命名空间，显著增加容器逃逸或干扰宿主机的风险。
  - 建议：尽量避免启用这些选项；如必须使用，严格审计并限制该 Pod 的权限与访问。

- `DOCKERSOCK_PATH`：检测到挂载 `/var/run/docker.sock` 的计数。
  - 检测方式：在 `volumes`/`hostPath`/`mountPath` 等位置搜索路径字符串 `/var/run/docker.sock`（`constants.DOCKERSOCK_PATH_KW`）。
  - 含义：挂载 docker socket 允许容器直接控制宿主机上的容器运行时，属于高危配置。
  - 建议：避免挂载 docker.sock；使用受控的特权代理或仅在受信任环境中短期开启，并限权。

- `CAP_SYS_ADMIN`, `CAP_SYS_MODULE`：检测到相应 Linux capability 的计数（基于 `capabilities.add` 等配置）。
  - 检测方式：在容器能力（`capabilities`）中查找 `CAP_SYS_ADMIN` / `CAP_SYS_MODULE` 等字符串。
  - 含义：这些 capability 赋予容器较高的操作能力，可能导致宿主级别的危害。
  - 建议：移除不必要的 capability，采用最小必要权限原则。

- `HOST_ALIAS`：使用 `hostAliases` 的计数并可包含具体值。
  - 检测方式：检查 `hostAliases` 键并计数其项。
  - 含义：`hostAliases` 会覆盖 Pod 内的 DNS 解析，若被滥用可能导致流量劫持或混淆。
  - 建议：审查 hostAliases 条目来源，避免在多租户环境中滥用。

- `ALLOW_PRIVI`：`allowPrivilegeEscalation` 被设置为 true 的计数。
  - 检测方式：在容器安全上下文中检查 `allowPrivilegeEscalation` 的布尔值。
  - 含义：指示进程可以提升其权限（例如 setuid），可能配合其他漏洞被利用。
  - 建议：默认设置为 false，并在需要时经过严格审计。

- `SECCOMP_UNCONFINED`：seccompProfile 类型为 `Unconfined` 的计数。
  - 检测方式：在 `seccompProfile.type` 中检查 `Unconfined` 值。
  - 含义：关闭 seccomp 过滤降低了系统调用级别的防护。
  - 建议：使用默认或自定义 seccomp 配置以限制不必要的系统调用。

- `K8S_STATUS`：布尔，指示该文件是否被判定为合法 Kubernetes YAML（由 `parser.checkIfValidK8SYaml` 判断）。
  - 含义：若为 False，文件可能不是 K8s manifest（例如 Ansible、CI 配置等），工具可能跳过部分检测。

- `HELM_STATUS`：布尔，指示该文件是否判定为 Helm values/相关文件（由 `parser.checkIfValidHelm` 判断）。
  - 含义：Helm values 文件的检测方式不同，工具会尝试在 `templates/` 中寻找引用并做模板级匹配以获取溯源线索。

导出溯源/详细信息建议
- 当前 CSV 仅给出计数。如果需要完整的溯源链（例如：`values.yaml` 中 X → `template.tpl` 中引用 → 最终影响 `deployment.yaml`），建议导出详细 JSON（每个 YAML 的 `within_secret_`、`templ_secret_`、`valid_taint_secr`、`valid_taint_privi` 等结构），我可以帮助添加 `--details-json` 参数并生成 `details.jsonl` 以便审计。

---
如果你希望，我现在可以：
- 1) 在 `main.py` 中添加 `--details-json` 并重新运行以生成详细 JSON 输出；或
- 2) 只为某个示例文件（例如 `special.secret1.yaml`）打印完整溯源结果供你审阅。

