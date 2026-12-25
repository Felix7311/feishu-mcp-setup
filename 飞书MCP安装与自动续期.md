# 飞书 MCP 安装、升级与自动续期手册

**v1.2 · Windows 10/11 本机 · 个人版和企业版可单选 · 兼容原版 v1.0 与 v1.1**

企业版现在有 **60 个工具、36 项用户权限**，可处理原生内嵌多维表格、正文整理、普通表格、原件上传与回读、画板、知识库归档和访问权限核对。个人版维持 19 个工具、6 项权限。原始 Markdown 内嵌 26 个带校验的安装文件。请转发文件原件，保留附录，不要只复制预览。

## 已经安装过的同事

**不用卸载。** 把原始文件交给能使用本地终端和 stdio MCP 的 Agent，附上这句话即可。

> 请把我本机已有的企业飞书 MCP 升级到 v1.2。按第 1、2 节确认 Windows 本机和真实安装路径，先做只读计划。仅更新可识别的官方发行文件，保留个人版、原应用、加密凭证、宿主条目和续期任务。核对新增权限和审批状态，等我确认企业身份授权后再重连并只读验收。已有 v1.2 时不要重装。不要改动飞书业务内容。

**管理员**可以对照[新增 14 项](https://github.com/Felix7311/feishu-mcp-setup/releases/download/v1.2/scopes-enterprise-delta.json)与[企业版完整 36 项](https://github.com/Felix7311/feishu-mcp-setup/releases/download/v1.2/scopes-enterprise.json)核准自建应用的用户身份权限。审批并发布后，同事仍须各自确认一次企业授权。程序升级不会自动获得应用审批或任何文档的访问权。

**首次安装**按下面提示选择身份。只接入企业号时明确指定 `enterprise`。**仅使用现有连接**可直接看第 5、6 节，先核对当前会话实际提供的工具。

## 首次安装时发给 Agent 的提示词

> 请先审阅附件，再帮我安装飞书 MCP。**第一步让我选要接入的账号**，默认选“个人飞书＋企业飞书”，也可以选“仅个人飞书”“仅企业飞书”或“取消”。如果我已经明确选好了，就按我的选择执行。没有回复不要当作同意。不要扫描我的登录账号，不接入豆包，不动未选账号和其他 MCP。
>
> 请负责安装依赖、核对权限、注册服务、配置后台续期和只读验收。双账号时先个人、后企业，两套分别使用独立的飞书自建应用、OAuth 授权、加密凭证、令牌和计划任务，每 3 天北京时间凌晨 3 点检查，错过后下次登录补跑。每轮先告诉我应选择哪个飞书身份。我在本机输入凭证，在飞书页面核对账号、组织和权限并确认。不要让我把密钥或授权链接发到聊天里。
>
> 某一套遇到审批或配置问题，保留另一套的进度，分别报告成功、待办和未选项。只读核对各自的工具、权限、账号能访问的测试文档和续期状态。不要写入、跨账号复制、分享或删除飞书内容。

## 第一步　选择本次接入范围

**新装时由 Agent 先展示以下选择。** 用户已选好则按指定项操作。旧版用户按第 2.1 节更新程序，不重复新建应用、注册账号或安装任务。仅附上文件不构成安装授权。

| 选择 | 要接入的账号 | 安装参数 | 本次处理 |
|---|---|---|---|
| **1　默认** | **个人飞书 + 企业飞书** | `--accounts both` | 两个 MCP 服务、两次独立授权、两项续期任务 |
| 2 | 仅个人飞书 | `--accounts personal` | 只配置 `feishu` |
| 3 | 仅企业飞书 | `--accounts enterprise` | 只配置 `feishu_enterprise` |
| 0 | 取消本次安装 | `--accounts cancel` | 到此停止，保留现状 |

**有三个账号时怎么选？** 例如登录列表里有“我的个人飞书”“公司飞书”和“豆包”，选 **1** 即可。第一轮在飞书授权页选个人身份，第二轮选公司所属的组织。**豆包不用配置**，不为它创建应用、不索取凭证、不授权、不设任务。只想接入公司账号就选 **3**，已安装的个人版会保持原样。

这里选择的是要接入的飞书身份类型。实际账号由本人在飞书授权页选定。当前支持个人、企业各一个。若同一类型有多个候选，让本人指定目标组织或自用昵称并在授权页核对，无需提供手机号、账号 ID 或密码。遇到分不清的身份就暂停该项，不能按登录顺序猜测。后续想补装时只选缺少的那一项。

### 两套连接如何区分

| 项目 | 个人飞书 | 企业飞书 |
|---|---|---|
| 服务名称 | `feishu` | `feishu_enterprise` |
| 安装标识 | `personal` | `enterprise` |
| 用户权限与工具 | 申请 6 项，预期 19 个工具 | 申请 36 项，预期 60 个工具 |
| 能力重点 | 云文档读写和新建、知识库节点信息、常规搜索 | 企业知识库与文档移植、画板、表格、附件、权限核对 |
| 应用与 OAuth | 个人身份专用应用，单独同意 | 企业身份专用应用，单独同意 |
| 本机回调 | `http://localhost:3000/callback` | `http://localhost:3001/callback` |
| 加密授权文件 | `state/personal/grant.sealed` | `state/enterprise/grant.sealed` |
| Windows 任务名前缀 | `FeishuAgentKit-personal-` | `FeishuAgentKit-enterprise-` |
| 续期记录 | `state/personal/renewal-status.json` | `state/enterprise/renewal-status.json` |

共用一份程序和依赖。两套应用的 App ID、App Secret、用户授权、访问令牌、刷新令牌、加密上下文、锁和调度记录分别管理。两者可同时运行。为避免串号，首次登录只顺序打开一个授权页。切换飞书客户端的登录状态不会自动更换 MCP 绑定的身份。两套服务里有同名工具，调用时按服务名和目标身份区分。

### 本人参与的三个环节

1. **选择账号并准备应用。** 在[飞书开发者后台](https://open.feishu.cn/app)选择正确组织。每个选中身份使用一个获准在本机使用的独立自建应用。双账号需两套应用凭证。个人身份也需要有权创建或使用相应应用。若没有权限，只记录该项待办，不借用另一个账号或同事的凭证。
2. **在本机输入并授权。** App ID 在本机输入，App Secret 隐藏输入。Agent 可以准备命令，登录程序打开授权页。本人核对组织、账号和权限，完成同意。企业审批由有权人员办理。
3. **提供各自的只读验收目标。** 每个选中的账号各准备一个自己能看的非敏感文档。最好使用只有该身份可访问的文档。未提供时将在线读取标为未验证，不扩大访问范围。

**工具、授权和具体文件权限分别验收。** 所需范围见第 3 节。飞书可能额外返回 `auth:user.id:read`。工具可见不能证明有权修改目标或查看同事的文件。

---

## 1　确认所选账号后核对环境

本包沿用[飞书官方 OpenAPI MCP](https://github.com/larksuite/lark-openapi-mcp) `@larksuiteoapi/lark-mcp@0.5.1`，通过用户身份授权提供本地 stdio 服务。无需额外安装飞书 CLI、浏览器脚本或其他 MCP。

**本机检查。** 先从宿主确认终端、配置、回调和计划任务都在本人 Windows 10/11 本地电脑。禁止从服务器、SSH、远程桌面、WSL、云端或容器安装和登录。解包器在任何写入前检查系统版本、工作站类型和当前活动控制台，登录与注册也执行检查。无法确认时只整理材料，不更改配置。源码中保留旧平台的底层兼容逻辑，当前发行版仅支持上述 Windows 路径。

| 检查项 | Agent 的执行标准 |
|---|---|
| 运行位置 | 默认在同事本人电脑、实际运行 Agent 的用户会话安装。客户端须能启动本地 stdio 服务。只有网页聊天、无终端、只接受公网 HTTP 的宿主无法直接安装本地服务。不要把本地端口暴露到公网。 |
| 操作系统 | Windows 10/11 客户端，本机固定磁盘上的用户专用目录。禁止在服务器、网络盘或链接目录中安装。 |
| 运行时 | Python 3.11 或更高版本、Node.js 24 LTS 的 24.2 或更高补丁版本、pnpm 11。复核环境使用 Python 3.12、Node 24.24、pnpm 11.25。Windows 计划任务需要可用的 PowerShell 7、ScheduledTasks 模块和同一个 Python 目录下的 `pythonw.exe`。 |
| 网络 | 需要连接受信任的 npm 软件源、`open.feishu.cn` 和 `accounts.feishu.cn`。沿用组织的 HTTPS 和代理策略。不要关闭证书校验、执行策略或安全软件。 |
| 旧配置 | 只检查与当前服务同名的配置和任务，确认 `CODEX_HOME`、用户目录及工作区是否有覆盖。已存在同名但路径不同的服务时，保留原服务，先说明冲突。不要替换整个配置文件。 |
| 软件范围 | 只安装本次指定的服务。不要全局修改 PATH、清理其他项目、读取其他应用密钥、自动发送消息，或把已登录的组织当成另一个组织。 |

先执行 `node --version`、`pnpm --version`、`python --version`。Windows 用 `Get-Command node,pnpm.cmd,python,pwsh` 确认路径。缺失时优先通过组织软件中心或 [Node.js](https://nodejs.org/en/download)、[Python](https://www.python.org/downloads/)、[PowerShell](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows) 和 [pnpm](https://pnpm.io/installation) 的正式渠道安装。需要管理员权限时说明具体原因。可在用户目录装指定工具，不能假定每台电脑有相同的盘符。

## 2　从这份 Markdown 提取安装包

**无需手抄附录或从聊天里重建源码。** 直接读取原文件字节。先检查附录中的网络目标、密钥处理、计划任务和配置修改。仅在确认文件来自可信发送者后执行。文件内 SHA-256 可发现传输截断或误改，不能替代发送者身份验证。

将以下第一个 Python 代码块原样保存到独立工作目录的 `unpack.py`。官方 Windows ZIP 已附同一脚本，可直接使用。不要将本手册、脚本或下载文件放入现有 `app` 目录。参数依次为本手册的原始路径、可选的实际程序目录，以及第 2.1 节规定的一种模式。默认只解包到空目录，不能直接覆盖旧版。

```python
# FeishuAgentKit | unpack.py | Python 3.11+
import argparse,hashlib,os,re,stat,subprocess,sys,tempfile
from pathlib import Path

def local_desktop():
    if sys.platform!='win32':return False
    indicators='SSH_CLIENT SSH_CONNECTION SSH_TTY WSL_INTEROP WSL_DISTRO_NAME REMOTE_CONTAINERS CODESPACES CONTAINER_SANDBOX_MOUNT_POINT'
    if any(os.getenv(n) for n in indicators.split()) or os.getenv('SESSIONNAME','').upper().startswith('RDP-'):
        return False
    import ctypes as C
    v=sys.getwindowsversion()
    if v.major!=10 or v.product_type!=1:return False
    k=C.WinDLL('kernel32',use_last_error=True)
    k.WTSGetActiveConsoleSessionId.restype=C.c_ulong
    session=C.c_ulong()
    return bool(k.ProcessIdToSessionId(os.getpid(),C.byref(session)) and 0<session.value<0xffffffff
        and session.value==k.WTSGetActiveConsoleSessionId() and not C.windll.user32.GetSystemMetrics(0x1000))


VERSION='1.2'
LEGACY_NAMES=['authkit.py', 'board-guard.cjs', 'board-rebuild.cjs', 'enterprise-image.cjs', 'enterprise-tools.cjs', 'manage.py', 'package.json', 'pnpm-lock.yaml', 'pnpm-workspace.yaml', 'profiles.json', 'renew-task.ps1', 'schedule.py', 'scopes-enterprise.json', 'scopes-personal.json', 'selftest.py', 'server.cjs', 'test-board-rebuild.cjs', 'vault.py']
LEGACY_HASHES={'0b3de8fab6a8e44e469c44b76c6b70bd952ba601a7311715956b484bb36b9d12': '1.0', '71d161cfca59c931a4dfd617fcda2e8aa86b58096c32e7f47b7748d51cfbfa4c': '1.1'}
MANIFEST='779820b825c7865a1eea2632a9deeca7369fefe01eba23a7a992d2b3d41ad1bd'

def require(ok,reason):
    if not ok:raise ValueError(reason)

def digest(raw):return hashlib.sha256(raw).hexdigest()

def extract(source):
    text=source.read_text('utf-8-sig')
    rows=re.findall(r'(?ms)^<!-- feishu-src ([a-z0-9.-]+) ([0-9a-f]{64}) -->\n~~~[a-z]+\n(.*?)^~~~\n<!-- /feishu-src -->$',text)
    manifest=''.join(f'{n} {h}\n' for n,h,_ in rows).encode()
    require(len(rows)==len({r[0] for r in rows})==26 and digest(manifest)==MANIFEST,'附件不完整或清单异常，请重新取得可信原件')
    for name,h,data in rows:
        require(Path(name).name==name and name not in ('.','..') and digest(data.encode())==h,'文件校验失败 '+name)
    return {n:t.encode() for n,_,t in rows}

def local_path(p):
    require(p.is_absolute() and p!=p.parent and '..' not in p.parts and not p.drive.startswith('\\\\'),'请使用本机非根目录的绝对路径')
    require(os.name!='nt' or (len(p.drive)==2 and ':' not in str(p)[2:]),'安装位置无效')
    for x in (p,*p.parents):
        if os.path.lexists(x):
            st=x.lstat()
            require(stat.S_ISDIR(st.st_mode) and not x.is_symlink() and not (getattr(st,'st_file_attributes',0)&0x400),'不支持链接、联接点或非目录')
    if os.name=='nt':
        import ctypes as C
        require(C.windll.kernel32.GetDriveTypeW(p.anchor)==3,'安装位置必须在本机固定磁盘')

def read_managed(file):
    if not os.path.lexists(file):return None
    st=file.lstat()
    require(stat.S_ISREG(st.st_mode) and not file.is_symlink() and st.st_nlink==1 and st.st_size<=2**20
            and not (getattr(st,'st_file_attributes',0)&0x400),'发现非标准文件，已停止 '+file.name)
    return file.read_bytes()

def inventory(directory,names,*,app=False):
    local_path(directory)
    if not directory.exists():return {}
    ignored={'node_modules','__pycache__','.venv'} if app else set()
    for x in directory.iterdir():
        if x.name in ignored:local_path(x)
        else:require(x.name in names,'目录含非发行文件。保留原状，请先核实自定义安装')
    return {n:data for n in names if (data:=read_managed(directory/n)) is not None}

def identify(files,new):
    if not files:return 'empty'
    if files==new:return VERSION
    if set(files)==set(LEGACY_NAMES):
        mark=digest(''.join(n+' '+digest(files[n])+'\n' for n in LEGACY_NAMES).encode())
        return LEGACY_HASHES.get(mark,'unknown')
    return 'unknown'

def backup_code(directory,old):
    if directory.exists():
        require(inventory(directory,old)==old,'已有回退副本不匹配，未覆盖')
        return
    stage=Path(tempfile.mkdtemp(prefix='.feishu-backup-',dir=directory.parent))
    for name,data in old.items():
        with (stage/name).open('xb') as f:
            f.write(data);f.flush();os.fsync(f.fileno())
    require(inventory(stage,old)==old,'回退副本校验失败')
    stage.rename(directory)
    require(inventory(directory,old)==old,'回退副本校验失败')

def replace_one(file,before,after):
    require(read_managed(file)==before,'文件在操作期间发生变化 '+file.name)
    if after is None:
        file.unlink()
        return
    fd,temp=tempfile.mkstemp(prefix='.feishu-file-',dir=file.parent.parent)
    try:
        with os.fdopen(fd,'wb') as f:
            f.write(after);f.flush();os.fsync(f.fileno())
        require(read_managed(file)==before,'文件在操作期间发生变化 '+file.name)
        if before is None:os.rename(temp,file)
        else:os.replace(temp,file)
    finally:Path(temp).unlink(missing_ok=True)

def verify_inventory(app):
    # The package lock has not changed since 1.0. Do not use credentials or scheduled tasks.
    probe="import manage;[manage.rpc(manage.config(p),True) for p in ('personal','enterprise')]"
    env=os.environ.copy()
    for k in ('APP_ID','APP_SECRET','USER_ACCESS_TOKEN','TENANT_ACCESS_TOKEN','NODE_OPTIONS','NODE_PATH'):env.pop(k,None)
    run=subprocess.run([sys.executable,'-E','-s','-B','-X','utf8','-c',probe],cwd=app,env=env,
                       capture_output=True,timeout=215)
    require(run.returncode==0,'离线 MCP 握手失败，请检查 Node、Python 和原安装目录的 pnpm 锁定依赖')

def switch(app,observed,wanted,names,test=False):
    # Only touch exact release files. Never traverse dependencies, state, credentials or host config.
    touched=[]
    try:
        order=sorted(names,key=lambda n:(n in ('server.cjs','manage.py'),n))
        for n in order:
            if observed.get(n)!=wanted.get(n):
                replace_one(app/n,observed.get(n),wanted.get(n));touched.append(n)
        require(inventory(app,names,app=True)==wanted,'安装后校验失败')
        if test:verify_inventory(app)
    except BaseException:
        for n in reversed(touched):replace_one(app/n,wanted.get(n),observed.get(n))
        require(inventory(app,names,app=True)==observed,'恢复失败，请保留回退副本并检查占用')
        print('未应用变更，已复核原程序。')
        raise

def main():
    require(sys.version_info>=(3,11),'需要 Python 3.11 或更高版本')
    parser=argparse.ArgumentParser(allow_abbrev=False)
    parser.add_argument('manual',type=Path)
    parser.add_argument('directory',type=Path,nargs='?')
    mode=parser.add_mutually_exclusive_group()
    for action in ['plan','upgrade','rollback']:mode.add_argument('--'+action,action='store_true')
    args=parser.parse_args()
    require(local_desktop(),'仅允许在本人 Windows 10/11 本机活动桌面操作')
    new=extract(args.manual)
    app=(args.directory or Path(os.environ['LOCALAPPDATA'])/'FeishuAgentKit'/'app').expanduser()
    local_path(app)
    back=app.with_name(app.name+'.backup-before-v'+VERSION)
    names=set(new)|set(LEGACY_NAMES)
    current=inventory(app,names,app=True);version=identify(current,new)
    print(f'{len(new)} files verified; installed={version}; package={VERSION}')
    if args.plan:
        require(version!='unknown','版本未知或存在自定义改动，未写入')
        print('plan='+('install' if version=='empty' else 'current' if version==VERSION else 'upgrade'))
        print(app);return
    if args.rollback:
        previous=inventory(back,names)
        prior=identify(previous,new)
        require(prior in LEGACY_HASHES.values() and current,'没有经验证的旧版副本')
        require(all(current.get(n) in (new.get(n),previous.get(n)) for n in names),'现场存在非发行改动，拒绝回退')
        switch(app,current,previous,names)
        print('rolled_back='+prior)
    elif version==VERSION:
        print('already_current')
    elif args.upgrade:
        require(version in LEGACY_HASHES.values(),'仅支持原版 v1.0 或 v1.1。请核实旧服务入口和本地修改')
        for n in ('package.json','pnpm-lock.yaml','pnpm-workspace.yaml'):
            require(current[n]==new[n],'依赖变化，停止原位升级')
        require((app/'node_modules'/'@larksuiteoapi'/'lark-mcp'/'package.json').is_file(),'请先用原锁文件修复旧版依赖')
        local_path(back);backup_code(back,current)
        print('backup='+str(back),flush=True)
        switch(app,current,new,names,True)
        print('upgraded='+version+'->'+VERSION+'; offline_registry=ok; enterprise_consent=check_status')
    else:
        require(not current and (not app.exists() or not any(app.iterdir())),'该目录非空。旧版先 --plan，再按需 --upgrade，未覆盖')
        app.mkdir(parents=True,mode=0o700,exist_ok=True)
        switch(app,{},new,names)
        print('extracted='+VERSION)
    print(app)

if __name__=='__main__':
    try:main()
    except ValueError as exc:raise SystemExit(str(exc))
    except (OSError,subprocess.SubprocessError) as exc:raise SystemExit(type(exc).__name__+' 请核对本机路径、文件占用及备份，再运行 --plan。')
```

### 2.1　先判断新装、升级还是复用

在刚才保存 `unpack.py` 的目录打开 PowerShell 7。仅检查本次服务入口，查到原服务时以其 `server.cjs` 所在目录为准。不同名的服务须确认归属。若宿主已有同名服务指向官方 npx、独立脚本、其他定制版或另一账号，避免新建冲突条目，见本节末尾。

```powershell
$Manual = (Resolve-Path -LiteralPath '.\feishu-mcp-setup-v1.2.md').Path
$Kit = Join-Path $env:LOCALAPPDATA 'FeishuAgentKit\app'
# 使用自定义安装目录时，在此将 $Kit 改为原服务入口所在的绝对路径。
python -I -X utf8 .\unpack.py $Manual $Kit --plan
```

逐条核对退出码和结果。失败时停止该步骤，先查原因。只有 `--plan` 通过、安装位置与宿主一致才继续。

| 结果 | 需要做的事 |
|---|---|
| `plan=current` | 已是 v1.2。核对授权与当前会话，勿重装。缺某个身份时可只补装该身份。 |
| `plan=upgrade` | 与原版 v1.0 或 v1.1 的 18 个文件逐一吻合。在宿主中暂停使用旧连接，保存工作，按下方升级。 |
| `plan=install` | 仅在确认无冲突且已获准新装后进入第 2.2 节。空目录不能证明没有其他安装。 |
| 非发行文件、目录异常或版本未知 | 保留现状。核对原服务路径与改动，不能跳过散列校验，不能覆盖本机定制版。 |

**升级原版**时在同一终端执行。原版与 v1.2 使用同一份依赖锁。若原安装缺依赖，在确认原版散列后按第 2.2 节的 pnpm 命令修复。

```powershell
python -I -X utf8 .\unpack.py $Manual $Kit --upgrade
```

1. 升级器将原版 18 个程序文件复制到同级的 `app.backup-before-v1.2` 并复核。如原目录叫其他名称，则使用原目录名加同样后缀。替换只涉及校验通过的发行文件。保留安装路径、依赖、`state`、本机注册信息和已有续期任务。个人版共用入口程序，个人权限、工具及账号配置不变。
2. 升级后自动启动两个离线 MCP 进程检查工具清单。校验失败会尝试还原并重新核对原程序。看到 `offline_registry=ok` 才进入下一步。`already_current` 表示重复运行未覆盖。旧连接不会热更新，须在宿主重新连接企业服务。
3. 进入 `$Kit`，执行 `python -E -s -X utf8 manage.py status enterprise`。`missing` 非空和 `scope_missing` 表示尚缺授权，先按第 3 节处理。管理员核准发布后，在本人可见的本机终端运行 `python -E -s -X utf8 manage.py login enterprise`，核实企业身份后同意。沿用原应用，勿加 `--new-app`。如个人版已安装而企业版从未安装，则按第 4 节只补 `enterprise`。
4. 完整验收按第 5 节执行。原 22 项权限齐备且凭证有效时，待审期间仍可使用原有授权和后台续期。新工具按实际授权判断。`verify enterprise` 须满足全部 36 项，不能把能启动当作已升级完成。授权范围以实际记录为准。

**需要回退**时先停用本次连接，在下载目录用同一份手册和脚本执行下行，随后重连并核对原版。程序只接受相同目录的已知旧版备份，以及可识别的发行文件。升级意外中断时，确认没有别的更新进程正在运行后也可用此命令恢复。

```powershell
python -I -X utf8 .\unpack.py $Manual $Kit --rollback
```

回退只还原程序。已经发布的应用权限、已授权范围、令牌和云端业务改动不会被撤销。不要用旧凭证文件覆盖新授权。自定义安装需先核实旧服务和任务的归属，留存原入口，在独立专用目录预检新版。只有在本人明确同意迁移后，才按原部署的停用方法处理对应旧服务与任务，再切换此身份。不得复制密文、强行替换同名服务或并行启用两项续期。

### 2.2　只在新装时解包

下例以双账号为例。仅使用企业版时把 `both` 换为 `enterprise`。取消则不要解包。

```powershell
python -I -X utf8 .\unpack.py $Manual $Kit
Set-Location -LiteralPath $Kit
pnpm.cmd install --frozen-lockfile --ignore-scripts
python -E -s -X utf8 .\manage.py setup --accounts both --check-only
python -E -s -X utf8 .\selftest.py
```

解包应显示 `26 files verified`。`--check-only` 使用模拟凭证做工具枚举、加密往返与调度方案预检，不注册服务或任务。企业版应为 60，个人版应为 19，所选项均应看到 `missing=[]` 和 `secure_storage=ok`。这里的 missing 是缺少的工具，授权差异由 `status` 单独报告。`selftest.py` 用本地回环和临时模拟账号。企业版还可在安装目录执行以下离线测试。

```powershell
$env:FEISHU_KIT_PY = (Get-Command python.exe).Source
node --test --test-reporter=spec .\test-board-rebuild.cjs .\test-migration.cjs
```

依赖使用固定锁文件和 `--ignore-scripts`，不要去掉此选项。本包自行管理系统加密，不依赖额外的安装脚本。

## 3　为选中的身份分别准备应用与用户权限

**双账号分别办两次。** 建议给独立应用取容易辨认的名字，如“我的个人飞书助手”和“我的工作飞书助手”。不要在同一应用导入两份清单。个人号只用个人清单和端口 3000，企业号只用企业清单和端口 3001。若只选一项，不创建另一应用。

1. 在[开发者后台](https://open.feishu.cn/app)创建或选择本人的企业自建应用。名称、说明、可用范围按组织要求填写。个人版也需要可创建或获准使用自建应用的飞书身份。正式接入只需要开放接口与 OAuth，日常直接操作不依赖飞书桌面窗口。
2. 在「安全设置」添加所选方案的重定向 URL。企业版为 `http://localhost:3001/callback`，个人版为 `http://localhost:3000/callback`。逐字复制，不加尾斜杠。两套都用时分属不同应用。确认回调端口空闲，登录过程只监听本机回环。
3. 在「权限管理」选择**用户身份权限**。企业版按 `scopes-enterprise.json`、个人版按 `scopes-personal.json`。支持批量导入时用本机文件里的 `scopes.user` 清单，若后台模板不同，按页面模板或下表逐项搜索。不要全选同名应用身份权限。`offline_access` 必须同时在应用和授权请求里具备。[飞书权限申请说明](https://open.feishu.cn/document/faq/trouble-shooting/how-to-fix-the-99991672-error?lang=zh-CN)
4. 按组织要求创建版本、发布，涉及管理员审批时由有权人员完成。申请说明按实际范围填写。个人号可写“经本人确认，检索、读取及编辑本人有权访问的文档，支持授权续期”。企业号可写“经使用者确认，在其已有权限范围内检索、阅读、编辑云文档，维护知识库、画板和多维表格，并定期续期”。先核实应用可用范围、审批和版本状态。不要擅自开放至全公司或外部。
5. 取得「凭证与基础信息」中的 App ID 和当前 App Secret，仅由本人在下一步的本机终端输入。不要写入 Markdown、配置、命令参数、环境变量、Git 或聊天记录。密钥曾被公开或发到聊天时，由应用所有者在后台轮换并在本机重新绑定。

### 3.1　全部请求范围

个人版只申请第 1–6 项。企业版申请第 1–36 项，前 22 项沿用 v1.1，后 14 项见 `scopes-enterprise-delta.json`。增量文件用于核对和补选。若后台导入会替换现有清单，应先比对完整清单并保留其他获准权限。不要额外申请整套 `bitable:app`、`drive:drive` 或 `wiki:wiki`。

| 序号 | 用户权限 Scope | 用途 | 对应操作或限制 |
|---:|---|---|---|
| 1 | `docx:document:readonly` | 读取新版云文档 | 文档正文、块结构 |
| 2 | `docx:document:write_only` | 编辑新版云文档 | 修改块、追加内容 |
| 3 | `docx:document:create` | 新建新版云文档 | 创建空白文档 |
| 4 | `offline_access` | 离线访问已授权的数据 | 获取用于换发访问令牌的刷新令牌 |
| 5 | `wiki:node:read` | 读取知识库节点信息 | 按知识库链接定位实际对象 |
| 6 | `search:docs:read` | 搜索云文档 | 企业版联合搜索、常规文档检索 |
| 7 | `wiki:node:retrieve` | 检索知识库节点 | 与节点读取配合，获取子节点列表 |
| 8 | `wiki:node:create` | 创建知识库节点 | 在有权的位置新建子节点 |
| 9 | `board:whiteboard:node:read` | 读取画板节点 | 读取思维导图、备份和回读 |
| 10 | `board:whiteboard:node:create` | 创建画板节点 | 追加节点、重建时创建节点 |
| 11 | `board:whiteboard:node:update` | 更新画板节点 | 本包对整板更新、恢复的额外检查 |
| 12 | `base:table:read` | 读取数据表 | 列出多维表格下的数据表 |
| 13 | `base:field:read` | 读取字段 | 字段与选项定义 |
| 14 | `base:view:read` | 读取视图 | 列出视图、获取视图配置 |
| 15 | `base:record:read` | 读取记录 | 读取多维表格中的记录 |
| 16 | `base:record:retrieve` | 检索记录 | 配合读取权限进行检索、批量读取 |
| 17 | `base:record:create` | 新增记录 | 向已有表写入新记录 |
| 18 | `base:record:update` | 更新记录 | 修改已存在的记录 |
| 19 | `docs:document.media:upload` | 上传云文档素材 | 图片、原件和分片上传，挂载后仍要回读 |
| 20 | `base:field:create` | 新增字段 | 增加多维表格的列 |
| 21 | `base:field:update` | 修改字段 | 完整更新字段定义 |
| 22 | `base:view:write_only` | 写入视图 | 飞书范围含新建、更新、删除视图，本包仅提供新建和修改 |
| 23 | `base:app:create` | 创建独立多维表格 | 独立应用，与首页内嵌表分开判断 |
| 24 | `base:table:create` | 创建数据表 | 在已授权的多维表格中建表 |
| 25 | `docs:document.media:download` | 下载云文档素材 | 图片、附件和多维表格附件回读比对 |
| 26 | `docx:document` | 创建及编辑新版文档 | 删除冗余子块的接口要求此项，涉及删除风险 |
| 27 | `wiki:node:move` | 移动知识空间节点 | 归档、调整父级，连同子树移动 |
| 28 | `wiki:node:update` | 更新知识空间节点 | 修正新版文档等支持的节点标题 |
| 29 | `docs:permission.member:auth` | 判断当前用户权限 | 核对本人的阅读、编辑等能力 |
| 30 | `docs:permission.member:retrieve` | 获取云文档协作者 | 只读核对已有协作范围，默认不要求通讯录权限 |
| 31 | `docs:permission.setting:read` | 获取云文档权限设置 | 核实阅读和下载的限制，不改分享 |
| 32 | `docs:document.comment:read` | 读取云文档评论 | 整理前盘点评论与回复，保留独有内容 |
| 33 | `wiki:node:copy` | 创建知识空间节点副本 | 在获准的受控位置保留可回读的节点副本 |
| 34 | `docx:document.block:convert` | 转换文档内容为块 | 转换 HTML、Markdown 的受支持结构 |
| 35 | `base:app:read` | 读取多维表格元数据 | 核对应用及版本 |
| 36 | `drive:file:download` | 下载云空间普通文件 | 适用于普通文件，云文档内素材走第 25 项 |

**额外返回项。** 飞书可能另行返回 `auth:user.id:read` 等已授范围。只比对本次申请的名称，不按总数推断成功。登录程序从 `profiles.json` 取请求范围，`scopes-enterprise.json` 与 `scopes-personal.json` 分别用于核准各应用。安装器不会替管理员开通、发布或修改用户访问策略。

## 4　按选择授权、注册和启用自动续期

### 4.1　只运行一条对应命令

在第 2 节的安装目录操作。先确认用户选择。如果只需查看计划，可以运行 `python -E -s -X utf8 manage.py setup --plan`，不传账号时会显示默认双账号计划，不读取授权、不写配置、不创建任务。

| 本人已选择 | Agent 运行的命令 |
|---|---|
| **1　个人号和企业号** | `python -E -s -X utf8 manage.py setup --accounts both` |
| 2　仅个人号 | `python -E -s -X utf8 manage.py setup --accounts personal` |
| 3　仅企业号 | `python -E -s -X utf8 manage.py setup --accounts enterprise` |
| 0　取消 | 不再执行安装步骤。已经解包时也可用 `python -E -s -X utf8 manage.py setup --accounts cancel` 退出 |

如果由本人在电脑上直接选择，运行下面这一条，**不要再运行上表中的安装命令**。

```text
python -E -s -X utf8 manage.py setup
```

交互菜单里按回车明确选择双账号，输入 `2` 或 `3` 单选，`0` 取消。输入错误会再次提示。没有可见终端、没有收到选择、终端断开都不能代替本人确认。即使手动传入 `--accounts`，也只接受 `both`、`personal`、`enterprise` 或 `cancel`。不支持将其他账号名或平台名当成第三个服务。

### 4.2　按身份顺序授权

1. Agent 在用户看得见、能输入的本机终端启动上面的命令。Windows 可以使用安装目录中的交互式 PowerShell 7。不能在代理日志里询问密钥。若没有交互终端，只完成预检，请本人在本机交互终端执行选定的这一条命令。
2. **个人号先办。** 仅在已选个人号时执行。看到“飞书个人号（`feishu`）”，输入个人号专用的 App ID 和隐藏的 App Secret。核对授权页面的应用名和个人身份，再由本人同意。
3. **企业号再办。** 仅在已选企业号时执行。看到“飞书企业号（`feishu_enterprise`）”，使用企业号专用的另一套凭证。在飞书页面切换到本次指定的公司或团队，检查实际组织和申请权限。只选企业号时直接进入此轮。
4. 浏览器沿用上轮账号时，先在飞书页面切换到正确身份再确认。页面无法切换时不要点同意，可在已登录正确身份的本机浏览器打开终端显示的本轮授权入口。**不要选择豆包账号**。本机程序根据明确选择区分服务，不能代替本人判断组织是否选对。
5. 某一账号还没有独立应用或在待审时，可以在该轮首次输入 App ID 的位置键入 `skip`。程序将该项标为跳过，继续其他已选项。不要在密钥框输入 `skip`。全部取消用 `0`，中途停止用 Ctrl+C，已完成的服务保留。

登录程序验证应用凭证，发起带 state 和 PKCE 的一次性请求。本地监听最长 15 分钟，飞书页面可能提前失效。过期时仅重试该账号。授权码、登录截图、一次性链接和二维码不得发给别人。[飞书 OAuth 用户授权说明](https://open.feishu.cn/document/sso/web-application-end-user-consent/webapp-incremental-authorization-access-guide)

### 4.3　自动注册和部分成功处理

- **Codex。** `setup` 会逐个预检选中的配置，授权后核对工具、注册对应服务、安装各自的计划任务并首次检查。已完成的角色复用本机已有授权，不重复创建应用。授权已失效时按下面的单账号修复步骤处理。
- **保护原配置。** 优先读取 `CODEX_HOME/config.toml`，没有自定义目录时使用 `~/.codex/config.toml`。写入前加密备份旧配置，只合并本包选定的服务条目。同名且内容一致时复用，冲突时保留原配置并继续其他已选账号。`command` 为 Node 绝对路径，`args` 包括入口脚本、角色和 Python 绝对路径。[Codex MCP 配置字段](https://developers.openai.com/codex/config-reference/)
- **其他 stdio 客户端。** 给本次选定的命令追加 `--client stdio`。程序生成每个所选账号各自的 TOML 与 JSON 片段，并设置独立调度。Agent 按宿主支持的格式分别合并，保留两个服务名。该模式不改 Codex 配置。出现 `client_import_required` 时还需要完成宿主导入。
- **查看结果。** `registered` 表示本机注册和任务设置已完成，`online_read=pending` 表示仍须执行第 5 节。`skipped` 表示本人跳过。`incomplete` 给出具体阶段。存在跳过或未完成项时退出码为 2，不能把另一套成功的服务当成失败，更不能删除后一起重装。
- **单账号修复。** 只补装企业号用 `setup --accounts enterprise`，只补装个人号用 `setup --accounts personal`。令牌失效时先用 `login personal` 或 `login enterprise` 针对该角色重新授权。需换绑应用时先核实本人要求，再给 `login` 追加 `--new-app`。任务失败时只用对应的 `schedule personal` 或 `schedule enterprise` 重试。此处短命令均接在 `python -E -s -X utf8 manage.py` 后面。
- **重载连接。** 全部已选账号处理完后，再让客户端重连或请本人保存工作后退出并重开 Codex。不要强制关闭用户进程。重新加载后分账号检查工具清单。

## 5　验收与日常操作

### 5.1　只对已选并已授权的账号执行

**个人版**，未选或未成功时跳过整块。

```text
python -E -s -X utf8 manage.py verify personal
python -E -s -X utf8 manage.py status personal
python -E -s -X utf8 manage.py task-status personal
```

**企业版**，未选或未成功时跳过整块。最后一条替换为本人指定的非敏感标题，没有测试目标时跳过该条。

```text
python -E -s -X utf8 manage.py verify enterprise
python -E -s -X utf8 manage.py status enterprise
python -E -s -X utf8 manage.py task-status enterprise
python -E -s -X utf8 manage.py search enterprise "替换成企业号已知可读的标题"
```

`verify` 新建独立进程核对完整工具清单。`search` 只给企业版使用，返回匹配数量，不打印文档内容。个人版用内置 `docx_v1_document_rawContent` 读取本人提供的文档。再用**当前对话内置连接**逐项核对，不以独立进程的清单替代。若宿主为 Codex，工具名前可能有 `mcp__feishu_enterprise__` 或 `mcp__feishu__` 前缀。

| 验收项 | 通过条件 |
|---|---|
| 注册与加载 | `profiles.json` 的 `expected` 与当前会话实际工具逐项一致。企业版应能调用 `migration_v1_capabilities`，核对版本 1.2 和缺少的范围。 |
| 用户身份 | 在支持的参数中显式传 `useUAT=true`。`status` 显示 `missing=[]` 且 `refreshable=true`。登录到另一家组织不能据此获得这里的资源。 |
| 个人版实际读取 | 仅用 `feishu` 读取本人指定的个人文档，核对标题。读取失败不能自动换企业号尝试。 |
| 企业版实际读取 | 先联合搜索已知文档，逐项核对标题和 URL。知识库先取节点信息，再用实际文档标识读取内容或文档块。不要根据模糊搜索的第一项直接写入。 |
| 可选只读预览 | 对测试画板只列节点。恢复工具只传目标和 `dry_run=true`，不传备份路径，仅查看数量。多维表格先列字段、视图、查询一小页记录。没给对应资源则填“未验证”。 |
| 自动续期 | `task-status` 确认任务已启用并核对下次时间。首次启动可能仍在运行，几十秒后再查 `status` 的 `background`。`valid` 表示检查后仍可使用，只有 `renewed` 才证明发生实际轮换。 |
| 真实写入 | 初装时标“未执行”。仅在用户明确同意并指定测试位置后，创建测试文档、追加标记、重新读取核对。不要改生产文档或擅自删除测试文件。 |

若用户同意实际验证令牌更新，只对同意的账号各执行一次。个人号用 `python -E -s -X utf8 manage.py refresh-test personal`，企业号用 `python -E -s -X utf8 manage.py refresh-test enterprise`。该操作会消耗当前刷新令牌并保存替代令牌，无需写入飞书业务数据。刚刚续期的 90 秒内可能返回 `valid`，不要循环强刷。再次核对 `status`，用同一账号重新读取目标。若本人未授权轮换，仅报告后台检查结果。

**分账号回执。** 只查已选账号。未选项直接写“未选，未操作”。不要汇总成一个总数，不回传密钥、令牌或隐私。若一个身份缺权限，不可自动切到另一个身份读取或写入。

| 身份 | 选择及绑定核对 | 当前会话工具 | 已授范围与缺项 | 只读结果 | 后台任务和下次北京时间 | 实际换发或仅检查 | 待办 |
|---|---|---|---|---|---|---|---|
| 个人 `feishu` | 待填 | 目标 19 | 待填 | 待填 | 待填 | 待填 | 待填 |
| 企业 `feishu_enterprise` | 待填 | 目标 60 | 待填 | 待填 | 待填 | 待填 | 待填 |

### 5.2　可以直接对 Agent 说

双账号下写入前先明确使用哪个身份。目标不清时先询问，不能默认将个人文件带入企业或把企业内容发到个人账号。

- “只用个人版飞书读取我指定的笔记，不调用企业版。”
- “用企业版飞书搜索我指定的项目标题，列出命中的文档链接，先不要编辑。”
- “只读查看这个知识库页面下面的子文档，汇总第一层目录。”
- “在我刚确认的测试文档末尾追加会议记录，保留现有内容，完成后回读核对。”
- “读取这个多维表格已有字段和视图，先给我新增字段的预览。”
- “预览修改这张思维导图的一个节点，告诉我准备改哪些内容，等我确认。”


## 6　全部工具和操作边界

工具名按安装包的 `tools/list` 编制。企业版有 41 个原生工具和 19 个本地扩展，个人版维持 19 个原生工具。表中“两版”只表示两边都能看到工具。权限序号见第 3 节，实际可用性还取决于具体文档、空间、表格和成员权限。

**读**表示读取或检索。**直接写**会修改业务数据，不支持本包的预览参数。**预览**工具默认 `dry_run=true`。仅在获准后设为 `false`，并按工具要求回传预览摘要和确认。**本地**仅写入本机加密快照，**转换**会发送源内容到飞书解析，不插入目标文档。

| 工具名 | 注册范围 | 用途 | 行为 | 关联权限序号与注意事项 |
|---|---|---|---|---|
| `search_v2_docWiki_search` | 企业 | 联合搜索云空间和知识库 | 读 | 6，优先用，最多 30 字，按需翻页 |
| `docx_builtin_search` | 两版 | 旧版文档检索 | 读 | 6，空列表时改用联合搜索或直接解析链接 |
| `docx_v1_document_rawContent` | 两版 | 读取文档纯文本 | 读 | 1 |
| `docx_v1_documentBlock_list` | 两版 | 读取文档块、定位画板 | 读 | 1，检查分页 |
| `docx_v1_document_create` | 两版 | 创建新版文档 | 直接写 | 3 |
| `docx_v1_documentBlockChildren_create` | 两版 | 添加子块、追加段落 | 直接写 | 2 |
| `docx_v1_documentBlock_patch` | 两版 | 修改文档块、绑定图片 | 直接写 | 2，素材另需 19 |
| `docx_builtin_import` | 两版 | 上传并导入文档 | 直接写 | 涉及素材与导入任务，不能由文档创建权限推定 |
| `wiki_v2_space_getNode` | 两版 | 识别知识库节点和实际对象 | 读 | 5 |
| `wiki_v2_spaceNode_list` | 企业 | 列出子节点 | 读 | 5、7，留意空间访问范围 |
| `wiki_v2_spaceNode_create` | 企业 | 在知识库下新增节点 | 直接写 | 8，要求对应位置有权限 |
| `wiki_v1_node_search` | 两版 | 旧版搜索知识库节点 | 读 | 旧接口授权另核，优先用联合搜索 |
| `board_v1_whiteboardNode_list` | 企业 | 读取画板全部节点 | 读 | 9 |
| `board_v1_whiteboardNode_create` | 企业 | 追加节点 | 预览 | 10，共用本机画板锁 |
| `board_v1_whiteboardNode_update` | 企业 | 整板更新 | 预览 | 9–11，保留全部 ID 和类型 |
| `board_v1_whiteboardNode_restore` | 企业 | 从同一画板的加密备份重建 | 预览 | 9–11，允许处理 ID 改变或节点丢失 |
| `drive_v1_media_uploadAll` | 企业 | 图片和原件上传，支持大文件分片 | 预览 | 19，关联到块或记录后再回读 |
| `drive_v1_permissionMember_create` | 两版 | 添加协作者或分享资源 | 直接写 | 清单未覆盖协作者管理，禁止用来测试 |
| `bitable_v1_app_create` | 两版 | 新建独立多维表格应用 | 直接写 | 23，仅企业版申请，不能替代内嵌表 |
| `bitable_v1_appTable_list` | 两版 | 列出数据表 | 读 | 12 |
| `bitable_v1_appTable_create` | 两版 | 向已有应用新增数据表 | 直接写 | 24，仅企业版申请 |
| `bitable_v1_appTableField_list` | 两版 | 列出字段与选项 | 读 | 13 |
| `bitable_v1_appTableField_create` | 企业 | 新增字段 | 预览 | 20 |
| `bitable_v1_appTableField_update` | 企业 | 完整更新字段 | 预览 | 13、21，保留现有选项和配置 |
| `bitable_v1_appTableView_list` | 企业 | 列出视图 | 读 | 14 |
| `bitable_v1_appTableView_get` | 企业 | 读取单个视图 | 读 | 14 |
| `bitable_v1_appTableView_create` | 企业 | 新增视图 | 预览 | 22 |
| `bitable_v1_appTableView_patch` | 企业 | 修改视图 | 预览 | 14、22 |
| `bitable_v1_appTableRecord_search` | 两版 | 条件查询记录 | 读 | 15、16 |
| `bitable_v1_appTableRecord_batchGet` | 企业 | 批量读取记录 | 读 | 15、16 |
| `bitable_v1_appTableRecord_create` | 两版 | 增加记录 | 直接写 | 17 |
| `bitable_v1_appTableRecord_update` | 两版 | 更新记录 | 直接写 | 18 |
| `im_v1_chat_list` | 两版 | 列出群聊 | 读 | 清单不含群聊权限 |
| `im_v1_chatMembers_get` | 两版 | 获取群成员 | 读 | 清单不含群成员权限，也未配置发消息接口 |
| `docx_v1_document_get` | 企业 | 读文档元信息和版本号 | 读 | 1 |
| `docx_v1_documentBlock_get` | 企业 | 读取单个块和子块顺序 | 读 | 1 |
| `docx_v1_documentBlockChildren_get` | 企业 | 分页读取直接子块 | 读 | 1 |
| `docx_v1_documentBlock_batchUpdate` | 企业 | 批量更新文本、表格行和附件 | 直接写 | 2，同批块 ID 不得重复，最多 200 个 |
| `docx_v1_documentBlockDescendant_create` | 企业 | 插入嵌套块 | 直接写 | 2，核对层级和只读字段，最多 1000 块 |
| `docx_v1_document_convert` | 企业 | 把 Markdown 或 HTML 转为候选文档块 | 转换 | 34，发送内容到飞书，不直接改文档 |
| `wiki_v2_spaceNode_copy` | 企业 | 在已核准位置备份节点 | 直接写 | 33，核实副本内容和实际访问范围 |
| `wiki_v2_spaceNode_updateTitle` | 企业 | 更新支持的知识库节点标题 | 直接写 | 28，先核对旧标题和对象类型 |
| `bitable_v1_app_get` | 企业 | 读取多维表格元数据 | 读 | 35 |
| `bitable_v1_appTableRecord_batchCreate` | 企业 | 分批新增记录 | 直接写 | 17，先按稳定键查重 |
| `bitable_v1_appTableRecord_batchUpdate` | 企业 | 分批更新记录 | 直接写 | 18，保留无关字段 |
| `drive_v1_permissionMember_auth` | 企业 | 判断当前用户对目标的权限 | 读 | 29，不代表另一名同事的访问权 |
| `drive_v1_permissionMember_list` | 企业 | 核对已有协作者范围 | 读 | 30，最少返回字段，勿公开名单 |
| `drive_v2_permissionPublic_get` | 企业 | 读取文档的权限设置 | 读 | 31，非变更共享 |
| `drive_v1_fileComment_list` | 企业 | 分页读取文档评论 | 读 | 32，兼顾已解决、未解决评论 |
| `drive_v1_fileCommentReply_list` | 企业 | 分页读取评论回复 | 读 | 32 |
| `migration_v1_capabilities` | 企业 | 查询版本、已授权范围差异和移植能力 | 读 | 只核对本机企业授权，不发起业务请求 |
| `docx_v1_documentBlockChildren_batchDelete` | 企业 | 按版本和块标识移除冗余子块 | 预览 | 1、26，需可恢复备份、明确确认和回读 |
| `docx_v1_document_snapshot` | 企业 | 创建或分页查看本机加密正文快照 | 本地 | 1，按版本分页，包含块结构及引用 |
| `docx_v1_documentBitable_ensure` | 企业 | 复用或创建原生内嵌多维表格 | 预览 | 1、2、12，回读真实表标识 |
| `docx_v1_documentTable_create` | 企业 | 按二维数据创建并核对原生表格 | 预览 | 1、2，保留原代码块 |
| `docx_v1_documentFile_attach` | 企业 | 在正文新增或接续空文件块，上传、回绑和下载比对 | 预览 | 1、2、19、25，禁止覆盖已绑定原件 |
| `drive_v1_media_download` | 企业 | 下载素材并计算 SHA-256 | 读 | 25，按需保存到专用本机目录 |
| `drive_v1_file_download` | 企业 | 下载云空间普通文件并计算 SHA-256 | 读 | 36，不适用于在线文档 |
| `board_v1_whiteboard_downloadAsImage` | 企业 | 读取飞书生成的画板缩略图 | 读 | 9，可保存图像核对导图布局 |
| `wiki_v2_spaceNode_move` | 企业 | 移到获准的知识库归档父节点 | 预览 | 5、7、27，校验原位置、目标和下级 |

### 使用扩展时要保留的保护

- **知识库和搜索。** 先以 `source=all` 联合搜索，再对照标题和链接。`wiki` 链接的 token 用于取知识库节点，`obj_token` 与 `obj_type` 决定下一步调用。搜索无结果不能直接判定未授权。工具只会访问此用户有权查看的资源。
- **图片和表格。** 图片挂载仍只允许不超过 20 MiB 的本地 PNG、JPEG、GIF、WebP、BMP。文件附件走下文原件流程。完整更新字段前先回读并保留原选项，获准时还须 `confirm_full_update=true`。视图只提供创建和修改。
- **整板更新。** 读取全部节点，保存 ID 和类型。预览后绑定 `expected_hash`。实际更新还要 `confirm_overwrite=true`。同一系统用户的本机进程按画板互斥，提交前加密备份并解密核对，最后再次读板，提交一次并自动回读。追加只共用锁。其他电脑与浏览器不受本机锁约束，最后读板和提交之间仍有并发风险。
- **节点重建。** 仅支持本包同一账号、同一画板的有效加密快照。省略 `backup_path` 会列出候选。选路径后再次预览，查看当前节点、恢复节点及当前独有 ID 数量。它会替换整板，可能丢失备份之后的改动。只有本人确认后才允许传回同一路径、`expected_hash`、`confirm_restore=true` 和 `confirm_overwrite=true` 并关闭预览。工具会另存现场并核对父子关系、方向、连线和布局。节点 ID 可能重分配，外部旧引用不保证有效。
- **结果判断。** `verified` 表示已提交且回读吻合，`already_equivalent` 表示等价而跳过，`not_submitted` 表示未提交。`submission_unconfirmed`、`readback_mismatch`、`readback_failed` 都要人工核对，不要再次写入或自动回滚。没有正式加密快照时不能从历史恢复。备份只含节点和素材引用，不含外部图片原件、评论或历史版本。

### 6.1　只用企业 MCP 完成模块移植

此节适用于已明确授权的实际移植。安装验收只读，不能执行写入示例。所有飞书业务读写均通过 `feishu_enterprise`。不得从本机取出令牌自行调用 HTTP、操作桌面或更改共享范围。首次安装和补授权仍由本人确认，管理员按组织流程审批。

1. **核准范围。** 调用 `migration_v1_capabilities`，对照当前会话工具、所需范围和上一轮记录。知识库链接先用 `wiki_v2_space_getNode`，用 `obj_token` 读取真实文档，用节点标识处理目录。`drive_v1_permissionMember_auth` 的 `path.token` 要和 `params.type` 相符，`action` 可分别查 view、edit、copy。该结果只属于当前身份。用现有协作者列表、权限设置和已获准的阅读者证据核对实际可见性，不自动分享。
2. **保留现状。** 分页读所有分支、正文块、评论与回复、画板、字段、记录和视图。`docx_v1_document_snapshot` 仅传 `path.document_id` 时，在本机按文档版本保存加密快照并返回 `backup_id`。再次指定同一篇文档和 `backup_id`，按 `offset` 与 `count` 分页读取原始块。快照上限 64 MiB，只含块和引用。另存真实附件，核对画板、应用数据和评论。必要时在获准的归档位置用 `wiki_v2_spaceNode_copy` 做副本，并回读检查是否可恢复。任何复制都须核对目标权限。
3. **先复用首页表。** 扫描全文所有父块的 `bitable` 与 `reference_base`。`docx_v1_documentBitable_ensure` 只检查指定父块的直接子块。传 `path={document_id,block_id}` 和目标 `index`，已有原生表时直接复用，多张时传 `existing_block_id` 选择。只在全页没有可复用目标且位置明确时获准新建。预览后带 `expected_hash` 提交，工具创建 18 号块并拆分 `bitable.token` 核实 `app_token` 与 `table_id`。若返回 `base_not_readable_yet`，稍后重读同一块。独立应用和新表分别使用第 23、24 项权限，不能用外链、普通表或独立应用代替内嵌表。
4. **按稳定键补差。** 先核对已有记录、字段类型和视图筛选条件，用一条真实记录验证附件、正文链接与分类。其余记录分批创建或更新。按视图查询实际记录并翻页，核对顺序和遗漏。已有有效内容不重复创建，批量写结果不明时先回读。受管控的画板工具仍按本节前文使用。
5. **转原生正文和普通表格。** 保留可执行代码。`docx_v1_document_convert` 仅将获准的 HTML 或 Markdown 送飞书解析，按 `first_level_block_ids` 和 `blocks` 整理层级、去掉只读属性再用 `docx_v1_documentBlockDescendant_create`。普通表可直接用 `docx_v1_documentTable_create`，接受矩形的 `data.rows`，单元格为字符串或含 `text`、`link` 的对象。每张表构造 1 个表格块、每格 1 个单元格和 1 个文字块，单次最多 499 格，并受飞书自身行列限制。长表沿用一张表，按需加行，回读单元格内文本块后用 `docx_v1_documentBlock_batchUpdate` 分批更新。同批不超过 200 个不同块。工具回读逐格核对，仍需核查源表内容。原代码块保留至确认可以清理。
6. **挂载原件。** 推荐 `docx_v1_documentFile_attach`。`mode=insert` 时传父块、插入位置和文件绝对路径。先预览核对摘要，正式提交使用同一组参数并加 `dry_run=false` 和 `expected_hash`。工具创建文件块，取返回的 33 号视图块中的 23 号文件块，按 `docx_file` 上传、`replace_file` 绑定、读回块，再下载核对 SHA-256。已有空块改用 `mode=bind_empty` 并用实际文件块作 `block_id`，不传 `index`。中断先核对 `progress`、真实块和素材标识。已上传且可读的同一素材可附 `uploaded_file_token` 接续，不得随意覆盖已有绑定。继续处理其他位置前先核实插入顺序。
7. **素材与多维表格附件。** `drive_v1_media_uploadAll` 对非图片附件使用 `docx_file` 或 `bitable_file`，先核对预览再传 `expected_hash`。文档使用内层文件块为 `parent_node`，用实际 `document_id` 作 `extra.drive_route_token`。多维表格使用 `app_token` 作 `parent_node`。`uploaded_not_bound` 只完成上传，须用 `data.file_token` 回绑正文或记录附件字段，再回读实际对象。启用高级权限的表格在 `drive_v1_media_download` 的 `bitable` 中传 `table_id`、`field_id` 与 `record_id`。图片仍可用原图片流程。超过 20 MiB 的文件按服务端方案顺序分片，若只完成了部分分片，先检查完成状态，不要把中间结果当作文件标识。
8. **核查阅读证据。** `drive_v1_media_download` 核对文档内的素材，`drive_v1_file_download` 核对云空间普通文件，`board_v1_whiteboard_downloadAsImage` 获取飞书画板缩略图。传 `expected_sha256` 时逐字节计算摘要后比较。默认不落盘，`save_local=true` 保存至本人 `state/enterprise/Downloads` 下的随机 `.download` 文件。仅核验可信内容，不执行下载物。`include_image=true` 可直接回传不超过 4 MiB 的 PNG、JPEG、GIF 或 WebP。回读、画板缩略图和下载成功都不能代替客户端实显、动画播放或另一位同事的访问证据。若验收要求这些证据且当前 MCP 无法提供，保留待验，不能用本地模拟图冒充。
9. **清理和归档。** 全部独有内容、素材、协作修改、评论与链接有去处，且有可恢复备份并获准后，再按版本处理旧块。`docx_v1_documentBlockChildren_batchDelete` 用父块和左闭右开区间预览。逐个核实 `block_ids` 后，以原参数加 `expected_hash`、`expected_block_ids`、`backup_verified=true`、`confirm_delete=true` 和 `dry_run=false` 提交。工具自动另存快照，二次复核目标与版本，删除后回读。删除普通表的行列另走表格编辑。禁止用整页删除来排版。
10. **旧页或旧表**可通过 `wiki_v2_spaceNode_move` 移到获准的知识库归档父页。传 `path.space_id`、`path.node_token`、`data.target_space_id` 和 `data.target_parent_token`。先看完整子树和权限继承，只有确实核实预览列出的确认项后才提交。含子树或跨空间时分别需 `confirm_subtree`、`confirm_cross_space`。接口不提供移到个人文档库或硬删除。移动后核对新旧父级、子树、读者与所有入口。若无合适且已获准的归档区，保留原件并记录受阻原因。

**失败后接续。** `preview` 不等于已完成。出现版本变化、分页不完整、`submission_unconfirmed` 或 `readback_mismatch` 时保留进度，按真实结果修复差异。不要重复提交结果不明的写操作。限流时降低频率，单篇文档合计不超过每秒 3 次编辑。完成后做全量只读复验，再重算差异，确认没有待新增、改写、移动或绑定的对象。

**适用文件。** 文件附件支持 HTML、PDF、Office 文档、CSV、常见压缩包、音视频、图片及部分数据和三维文件。完整扩展名见 `migration-media.cjs` 的 `formats`。仅使用用户指定的本机普通文件。目录、网络路径、隐藏目录、链接和不支持格式会被拦截。多文件 HTML 可把完整相对目录打包成 ZIP 并另配预览，原件下载不保证飞书能在线运行。

**接口依据**可查阅[创建文档块](https://open.feishu.cn/document/server-docs/docs/docs/docx-v1/document-block/create)、[删除子块](https://open.feishu.cn/document/server-docs/docs/docs/docx-v1/document-block/batch_delete)、[原生表格与文件块示例](https://open.feishu.cn/document/ukTMukTMukTM/uUDN04SN0QjL1QDN/document-docx/docx-v1/faq)、[创建多维表格](https://open.feishu.cn/document/server-docs/docs/bitable-v1/app/create)、[创建数据表](https://open.feishu.cn/document/server-docs/docs/bitable-v1/app-table/create)、[上传与下载素材](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/drive-v1/media/introduction)、[移动知识空间节点](https://open.feishu.cn/document/server-docs/docs/wiki-v2/space-node/move)和[判断当前用户权限](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/drive-v1/permission-member/auth)。

## 7　自动续期如何工作

**日常请求与后台保活分开执行。** 发起需要用户令牌的接口调用时，先在本机检查令牌。剩余有效期超过 15 分钟时复用，否则在同一账号的进程锁内刷新。每套服务从自己的调度起点计算，每 3 天北京时间 03:00 独立检查。两项任务可以同一时刻运行，关掉 Codex 不影响已注册的计划任务。这个间隔并不表示访问令牌能使用 3 天。

| 场景 | 预期行为 |
|---|---|
| Windows | 以当前登录用户的普通权限运行，使用 `pythonw.exe`。计划任务名为 `FeishuAgentKit-账号类型-当前用户SID`。按 +08:00 的日历触发，每 3 天一次，登录后延迟 30 秒补查。启用错过后补跑、联网执行和失败重试，不唤醒关机电脑。 |
| 关机或未登录 | **下次开机并登录相同系统账号、网络可用后**补跑。关机期间无法执行，也没有为未登录用户保存 Windows 密码。跨过多个周期只处理最近一个周期，同周期成功后会跳过。 |
| 续期失败 | 读取 `status` 和 `task-status`。恢复网络后仅针对异常身份执行 `python -E -s -X utf8 manage.py renew personal` 或 `python -E -s -X utf8 manage.py renew enterprise`。任务不会弹出新的同意页。权限被撤销、密钥变更或刷新令牌失效时需要本人处理。 |

[飞书刷新令牌说明](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/authentication-management/access-token/refresh-user-access-token-v3)要求在换发成功后使用新返回的刷新令牌。每次续期在对应账号的锁内只提交一次，将新凭证原子保存并回读，随后检查权限。有效期取实际响应，飞书仍可能要求周期性重新授权。授权被撤销、长期关机超过刷新令牌有效期、租户策略改变或达到平台重授权期限时，后台任务不能代替本人同意。不要同时为同一套凭据另设 Codex 自动化。

**存储与维护。** Windows 使用当前用户的 [DPAPI](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata)。`%LOCALAPPDATA%\FeishuAgentKit` 下的 `state/enterprise` 或 `state/personal` 分开保存 `grant.sealed`、`renewal-status.json`、调度起点及加密的旧配置备份。企业版正式画板备份在 `Boards/backups` 下，按画板 ID 的摘要分目录，不自动删除。`state/app-bindings` 用应用标识的摘要记录它归属的角色，避免同一应用绑定到两边。此索引不含 App Secret 或令牌。个人和企业的授权文件分别用各自的加密上下文保护。不要互换文件。禁止分享整个安装目录、备份、密钥库文件或令牌，分发只用正式发布文件。不要在共享盘安装，确保仅本人系统账号有权修改代码和状态。文件加密不能防止同一系统用户权限下的恶意程序读取。

后台任务依据 [Windows 错过后运行](https://learn.microsoft.com/en-us/windows/win32/taskschd/tasksettings-startwhenavailable)和[时间边界](https://learn.microsoft.com/en-us/windows/win32/taskschd/trigger-startboundary)实现。维护时保留原程序、Python 与 Node 的路径。更换路径前核实对应服务和任务。

## 8　遇到问题时

| 现象 | 排查顺序 |
|---|---|
| `account_choice_required` | 尚未选择或无法交互。用本机终端让本人选，或在本人已明确选择后传相应 `--accounts`。不得自动替用户回答。 |
| `use_separate_apps` | 这个应用已属于另一角色。改用本账号的独立应用，不复用另一边的密钥，不删除绑定记录。 |
| 出现豆包、错误组织或不确定的默认身份 | 不要同意。切换到用户指定的飞书身份。若已经授权错账号，暂停该连接，由本人核对并撤销错误授权，再单独绑定该角色。 |
| 一项成功，另一项待审 | 保留成功的服务和任务。待审批后只重跑未完成角色，不把未选项列为失败。 |
| 只收到片段，解包报截断 | 请对方以文件发送原始 .md，按字节读取并运行解包器。禁止忽略摘要错误或根据残片拼造脚本。 |
| 找不到脚本，或 Windows 拒绝执行 | 检查实际 Node、Python、pnpm 和 PowerShell 7 路径。PowerShell 内调用 `pnpm.cmd`。由管理员按组织制度审阅或签署脚本，不修改全局执行策略。 |
| `10014` / `invalid_app_credentials` | 核对是否同一应用的当前凭证，隐藏输入是否完整。更换凭证用 `manage.py login personal --new-app` 或 `manage.py login enterprise --new-app`，旧记录只在新授权验证通过后替换。 |
| `20027` 或“当前应用权限不足” | 核对报错列出的每一项是否在用户身份权限中开通，当前版本是否已发布，管理员是否已批，账号是否在范围内。仅刷新页面或增加租户身份权限通常不能补齐用户授权。 |
| `callback_unavailable` / 页面过期 | 检查回调、端口、同一台电脑的浏览器和本机监听进程。仅关闭本人此前启动且确认已失效的授权进程，重新运行 `login`。不要杀死未知进程。 |
| `20026` / `20037` / `authorization_required` | 刷新令牌失效或过期。重新运行 `login`，再运行 `status` 与 `renew`。不要复用旧码。 |
| `scope_upgrade_required`、`scope_missing`、`99991672` 或 `99991679` | 用 `status enterprise` 和 `migration_v1_capabilities` 核对新增范围。区分应用权限、版本发布、本人授权与目标访问权。记录失败工具、操作、脱敏业务码和请求追踪号。待审时保留原凭证。 |
| 文档搜不到、列表为空 | 核对账号和组织，确认本人能打开，再改用联合搜索、短关键词或链接直读，检查分页。旧搜索可能缺失知识库结果。 |
| 工具数偏少 | 先对照 `profiles.json` 和 `verify`，再看宿主工具过滤、会话缓存、项目配置覆盖及[工具数量限制](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/mcp_integration/use_cases)。仅重新运行官方 npx 不会产生团队扩展。 |
| `vault_unavailable`、计划任务失败 | 使用原系统账号，确认系统密钥库已解锁、文件权限、网络、脚本路径和任务权限。不要改用 SYSTEM、把密钥写入任务命令行，或把密文从别人的电脑复制过来。 |
| `config_name_conflict` | 运行 `show-config` 比对入口。保留既有配置，确认后再选新名称或迁移。不要自动替换别人的密钥和任务。 |

**单独停用或卸载。** 仅选择另一套进行安装不会停用已装服务。获得本人明确授权后，仅对指定身份先运行 `python -E -s -X utf8 manage.py unschedule personal`，再运行 `python -E -s -X utf8 manage.py unregister personal`。若要停用企业版，仅把这两条命令中的 `personal` 换成 `enterprise`。这些命令只处理本包匹配的任务和 Codex 条目。其他客户端由 Agent 核对后仅移除对应配置。需要撤销飞书访问时，另由本人在飞书撤销对应授权。卸载不自动清空备份或其他账号，不要删除整个配置目录。若仅需重新登录，不用卸载。

## 9　交付前验证范围

本版在 Windows 隔离目录验证单文件解包、锁定依赖、实际 stdio 握手与清单、DPAPI 加密与回读、模拟回调和令牌轮换、旧授权兼容、配置合并、v1.0 与 v1.1 升级和回退。画板与移植测试使用 MCP 客户端和模拟飞书响应，覆盖拒绝、断线、错值、并发变化、附件、分片和节点归档。未向企业知识库写入测试数据。各同事的真实授权、审批、访问、写入和调度仍需在本人环境核实。

---

## 附录　可提取的安装源码

以下内容供本地程序按文件边界提取。`profiles.json` 是工具与授权基线，`scopes-*.json` 是后台核对清单。`pnpm-lock.yaml` 固定依赖，`manage.py` 为操作入口。请保留注释、换行和文件边界。

<details>
<summary>展开 26 个文件的完整内容</summary>

### profiles.json

<!-- feishu-src profiles.json 3f84deb3385ba7f2c8aa9c533b87079af8e4e4a11e5600d0a3a8c581f8b51ac5 -->
~~~json
{
  "enterprise": {
    "name": "feishu_enterprise",
    "scopes": [
      "docx:document:readonly",
      "docx:document:write_only",
      "docx:document:create",
      "offline_access",
      "wiki:node:read",
      "search:docs:read",
      "wiki:node:retrieve",
      "wiki:node:create",
      "board:whiteboard:node:read",
      "board:whiteboard:node:create",
      "board:whiteboard:node:update",
      "base:table:read",
      "base:field:read",
      "base:view:read",
      "base:record:read",
      "base:record:retrieve",
      "base:record:create",
      "base:record:update",
      "docs:document.media:upload",
      "base:field:create",
      "base:field:update",
      "base:view:write_only",
      "base:app:create",
      "base:table:create",
      "docs:document.media:download",
      "docx:document",
      "wiki:node:move",
      "wiki:node:update",
      "docs:permission.member:auth",
      "docs:permission.member:retrieve",
      "docs:permission.setting:read",
      "docs:document.comment:read",
      "wiki:node:copy",
      "docx:document.block:convert",
      "base:app:read",
      "drive:file:download"
    ],
    "port": 3001,
    "enable": [
      "preset.default",
      "docx.v1.documentBlock.list",
      "docx.v1.documentBlock.patch",
      "docx.v1.documentBlockChildren.create",
      "docx.v1.document.create",
      "wiki.v2.spaceNode.list",
      "wiki.v2.spaceNode.create",
      "board.v1.whiteboardNode.list",
      "bitable.v1.appTableView.list",
      "bitable.v1.appTableView.get",
      "bitable.v1.appTableRecord.batchGet",
      "docx.v1.document.get",
      "docx.v1.documentBlock.get",
      "docx.v1.documentBlockChildren.get",
      "docx.v1.documentBlock.batchUpdate",
      "docx.v1.documentBlockDescendant.create",
      "docx.v1.document.convert",
      "wiki.v2.spaceNode.copy",
      "wiki.v2.spaceNode.updateTitle",
      "bitable.v1.app.get",
      "bitable.v1.appTableRecord.batchCreate",
      "bitable.v1.appTableRecord.batchUpdate",
      "drive.v1.permissionMember.auth",
      "drive.v1.permissionMember.list",
      "drive.v2.permissionPublic.get",
      "drive.v1.fileComment.list",
      "drive.v1.fileCommentReply.list"
    ],
    "expected": [
      "bitable_v1_appTableField_create",
      "bitable_v1_appTableField_list",
      "bitable_v1_appTableField_update",
      "bitable_v1_appTableRecord_batchCreate",
      "bitable_v1_appTableRecord_batchGet",
      "bitable_v1_appTableRecord_batchUpdate",
      "bitable_v1_appTableRecord_create",
      "bitable_v1_appTableRecord_search",
      "bitable_v1_appTableRecord_update",
      "bitable_v1_appTableView_create",
      "bitable_v1_appTableView_get",
      "bitable_v1_appTableView_list",
      "bitable_v1_appTableView_patch",
      "bitable_v1_appTable_create",
      "bitable_v1_appTable_list",
      "bitable_v1_app_create",
      "bitable_v1_app_get",
      "board_v1_whiteboardNode_create",
      "board_v1_whiteboardNode_list",
      "board_v1_whiteboardNode_restore",
      "board_v1_whiteboardNode_update",
      "board_v1_whiteboard_downloadAsImage",
      "docx_builtin_import",
      "docx_builtin_search",
      "docx_v1_documentBitable_ensure",
      "docx_v1_documentBlockChildren_batchDelete",
      "docx_v1_documentBlockChildren_create",
      "docx_v1_documentBlockChildren_get",
      "docx_v1_documentBlockDescendant_create",
      "docx_v1_documentBlock_batchUpdate",
      "docx_v1_documentBlock_get",
      "docx_v1_documentBlock_list",
      "docx_v1_documentBlock_patch",
      "docx_v1_documentFile_attach",
      "docx_v1_documentTable_create",
      "docx_v1_document_convert",
      "docx_v1_document_create",
      "docx_v1_document_get",
      "docx_v1_document_rawContent",
      "docx_v1_document_snapshot",
      "drive_v1_fileCommentReply_list",
      "drive_v1_fileComment_list",
      "drive_v1_file_download",
      "drive_v1_media_download",
      "drive_v1_media_uploadAll",
      "drive_v1_permissionMember_auth",
      "drive_v1_permissionMember_create",
      "drive_v1_permissionMember_list",
      "drive_v2_permissionPublic_get",
      "im_v1_chatMembers_get",
      "im_v1_chat_list",
      "migration_v1_capabilities",
      "search_v2_docWiki_search",
      "wiki_v1_node_search",
      "wiki_v2_spaceNode_copy",
      "wiki_v2_spaceNode_create",
      "wiki_v2_spaceNode_list",
      "wiki_v2_spaceNode_move",
      "wiki_v2_spaceNode_updateTitle",
      "wiki_v2_space_getNode"
    ],
    "baseline_scopes": [
      "docx:document:readonly",
      "docx:document:write_only",
      "docx:document:create",
      "offline_access",
      "wiki:node:read",
      "search:docs:read",
      "wiki:node:retrieve",
      "wiki:node:create",
      "board:whiteboard:node:read",
      "board:whiteboard:node:create",
      "board:whiteboard:node:update",
      "base:table:read",
      "base:field:read",
      "base:view:read",
      "base:record:read",
      "base:record:retrieve",
      "base:record:create",
      "base:record:update",
      "docs:document.media:upload",
      "base:field:create",
      "base:field:update",
      "base:view:write_only"
    ],
    "version": "1.2"
  },
  "personal": {
    "name": "feishu",
    "scopes": [
      "docx:document:readonly",
      "docx:document:write_only",
      "docx:document:create",
      "offline_access",
      "wiki:node:read",
      "search:docs:read"
    ],
    "port": 3000,
    "enable": [
      "preset.default",
      "docx.v1.documentBlock.list",
      "docx.v1.documentBlock.patch",
      "docx.v1.documentBlockChildren.create",
      "docx.v1.document.create"
    ],
    "expected": [
      "bitable_v1_appTableField_list",
      "bitable_v1_appTableRecord_create",
      "bitable_v1_appTableRecord_search",
      "bitable_v1_appTableRecord_update",
      "bitable_v1_appTable_create",
      "bitable_v1_appTable_list",
      "bitable_v1_app_create",
      "docx_builtin_import",
      "docx_builtin_search",
      "docx_v1_documentBlockChildren_create",
      "docx_v1_documentBlock_list",
      "docx_v1_documentBlock_patch",
      "docx_v1_document_create",
      "docx_v1_document_rawContent",
      "drive_v1_permissionMember_create",
      "im_v1_chatMembers_get",
      "im_v1_chat_list",
      "wiki_v1_node_search",
      "wiki_v2_space_getNode"
    ]
  }
}
~~~
<!-- /feishu-src -->

### scopes-enterprise.json

<!-- feishu-src scopes-enterprise.json 7963267af9721f1ae283313acf76b20a239e93d3e76e01d0322ce1c12a61d928 -->
~~~json
{
  "scopes": {
    "user": [
      "docx:document:readonly",
      "docx:document:write_only",
      "docx:document:create",
      "offline_access",
      "wiki:node:read",
      "search:docs:read",
      "wiki:node:retrieve",
      "wiki:node:create",
      "board:whiteboard:node:read",
      "board:whiteboard:node:create",
      "board:whiteboard:node:update",
      "base:table:read",
      "base:field:read",
      "base:view:read",
      "base:record:read",
      "base:record:retrieve",
      "base:record:create",
      "base:record:update",
      "docs:document.media:upload",
      "base:field:create",
      "base:field:update",
      "base:view:write_only",
      "base:app:create",
      "base:table:create",
      "docs:document.media:download",
      "docx:document",
      "wiki:node:move",
      "wiki:node:update",
      "docs:permission.member:auth",
      "docs:permission.member:retrieve",
      "docs:permission.setting:read",
      "docs:document.comment:read",
      "wiki:node:copy",
      "docx:document.block:convert",
      "base:app:read",
      "drive:file:download"
    ]
  }
}
~~~
<!-- /feishu-src -->

### scopes-enterprise-delta.json

<!-- feishu-src scopes-enterprise-delta.json b48eaa6f1f6c7ef715c9db1599858e2f06e999be2c94b08afac19c67f300660f -->
~~~json
{
  "scopes": {
    "user": [
      "base:app:create",
      "base:table:create",
      "docs:document.media:download",
      "docx:document",
      "wiki:node:move",
      "wiki:node:update",
      "docs:permission.member:auth",
      "docs:permission.member:retrieve",
      "docs:permission.setting:read",
      "docs:document.comment:read",
      "wiki:node:copy",
      "docx:document.block:convert",
      "base:app:read",
      "drive:file:download"
    ]
  }
}
~~~
<!-- /feishu-src -->

### scopes-personal.json

<!-- feishu-src scopes-personal.json 507166ec82fd08a9684f2281ab956fd9a6d61d911f8f7788aed78f8da0eca968 -->
~~~json
{
  "scopes": {
    "user": [
      "docx:document:readonly",
      "docx:document:write_only",
      "docx:document:create",
      "offline_access",
      "wiki:node:read",
      "search:docs:read"
    ]
  }
}
~~~
<!-- /feishu-src -->

### package.json

<!-- feishu-src package.json 35ef62fa2792969d39aea1acb0177e70fc75103fff38b7e96cf7063a398b7c30 -->
~~~json
{
  "name": "codex-feishu-openapi-mcp",
  "private": true,
  "dependencies": {
    "@larksuiteoapi/lark-mcp": "0.5.1"
  }
}
~~~
<!-- /feishu-src -->

### pnpm-workspace.yaml

<!-- feishu-src pnpm-workspace.yaml 71870567fba907dd5137b394ca0889137578236b96dae7a3cb6fa1e403513d1c -->
~~~yaml
allowBuilds:
  keytar: false
  protobufjs: false
~~~
<!-- /feishu-src -->

### manage.py

<!-- feishu-src manage.py 8ccf6a202321394f5f14093ed2bdf51356337c91d3af0e6930410680b50d41f2 -->
~~~python
"""Run with Python 3.11+. Status and checks never print OAuth secrets."""
import os,sys,json,pathlib,shutil,subprocess as sp,time,tomllib,datetime as dt,secrets
from authkit import HERE,PROFILES,load,login,active,Stop,demand,validate,folder,describe,atomic,mutex,stamp
from schedule import task,tick
from vault import base,protect
from desktop import local_desktop
Path=pathlib.Path
def emit(value):
    if sys.stdout is not None:print(json.dumps(value,ensure_ascii=False,indent=2),flush=True)

def config(p):
    node=shutil.which('node')
    demand(node,'node_not_found')
    return dict(command=str(Path(node).absolute()),args=[str(HERE/'server.cjs'),p,sys.executable],cwd=str(HERE),enabled=True)

def rpc(server,inventory=False,query=None):
    # Inventory does not use real access credentials. Live verification is strictly read-only.
    params=[('initialize',dict(protocolVersion='2025-03-26',clientInfo={'name':'local-verify','version':'1'},capabilities={})),
            ('notifications/initialized',{}),('tools/list',{})]
    if query is not None:
        demand(server['args'][1]=='enterprise' and not inventory and 0<len(query)<=30,'query_not_supported')
        params.append(('tools/call',dict(name='search_v2_docWiki_search',
            arguments={'useUAT':True,'data':dict(source='all',only_title=True,query=query,page_size=3)})))
    rows=[]
    for i,(method,data) in enumerate(params):
        packet=dict(jsonrpc='2.0',method=method,params=data)
        if i!=1:packet['id']=i+1
        rows.append(json.dumps(packet))
    cmd=[server['command'],*server['args']]+(['--inventory'] if inventory else [])
    env=os.environ.copy()
    for k in ['APP_ID','APP_SECRET','USER_ACCESS_TOKEN','NODE_OPTIONS','NODE_PATH']:env.pop(k,None)
    proc=sp.run(cmd,cwd=HERE,env=env,input=('\n'.join(rows)+'\n').encode(),capture_output=True,timeout=100)
    demand(proc.returncode==0,'mcp_start_failed')
    messages={v.get('id'):v.get('result') for v in map(json.loads,proc.stdout.splitlines())}
    demand(messages.get(1) and messages.get(3) and not messages[3].get('nextCursor'),'mcp_protocol_error')
    tools=messages[3]['tools'];names=[x['name'] for x in tools]
    p=server['args'][1]
    reference=PROFILES[p]['expected']
    diff=sorted(set(names)^set(reference))
    demand(not diff and len(names)==len(reference),'tool_mismatch '+','.join(diff))
    if p=='enterprise':
        restore=next(x for x in tools if x['name']=='board_v1_whiteboardNode_restore')
        demand(restore['inputSchema']['properties']['dry_run'].get('default') is True,'restore_preview_disabled')
        for key in ['docx_v1_documentBlockChildren_batchDelete','wiki_v2_spaceNode_move',
                    'docx_v1_documentBitable_ensure','docx_v1_documentTable_create','docx_v1_documentFile_attach','drive_v1_media_uploadAll']:
            spec=next(x for x in tools if x['name']==key)
            demand(spec['inputSchema']['properties']['dry_run'].get('default') is True,'preview_disabled '+key)
    report=dict(profile=p,kit='1.2',mode='offline' if inventory else 'live_registry',tools=len(names),missing=diff)
    if query is not None:
        reply=messages.get(4)
        demand(reply and not reply.get('isError'),'search_failed')
        result=json.loads(reply['content'][0]['text'])
        report['search_result_count']=len(result['items'])
    return report

def config_path():
    return Path(os.environ.get('CODEX_HOME') or Path.home()/'.codex')/'config.toml'
def register(p,manual=False):
    profile=PROFILES[p];name=profile['name'];obj=config(p)
    line=lambda s:json.dumps(s,ensure_ascii=False)
    text='[mcp_servers.'+name+']\n'+'\n'.join(k+' = '+line(v) for k,v in obj.items())+'\n'
    if manual:
        print(text)
        emit({'mcpServers':{name:{k:v for k,v in obj.items() if k in ['command','args','cwd']}}})
        return
    path=config_path()
    demand(path.is_absolute() and not path.is_symlink() and not path.parent.is_symlink(),'check_config_path')
    exists=path.exists()
    old=path.read_bytes() if exists else b''
    data=tomllib.loads(old.decode('utf-8-sig'))
    servers=data.setdefault('mcp_servers',{})
    if name in servers:
        demand(servers[name]==obj,'config_name_conflict')
        emit(dict(config='already_registered',name=name));return
    servers[name]=obj
    updated=old+(b'\n' if old else b'')+text.encode()
    demand(tomllib.loads(updated.decode('utf-8-sig'))==data,'config_merge_error')
    if exists:
        # Keep a same-user backup in a private directory. It can contain unrelated secrets.
        backup=folder(p)/('codex-before-'+str(time.time_ns())+'.toml.sealed')
        from vault import seal
        seal(backup,old,'config/'+p,True)
    demand(exists==path.exists() and (not exists or path.read_bytes()==old),'config_changed')
    atomic(path,updated,not exists)
    demand(tomllib.loads(path.read_text('utf-8-sig'))==data,'config_recheck_failed')
    emit(dict(config='registered',name=name))
def unregister(p):
    path=config_path()
    if not path.exists():return
    raw=path.read_bytes();data=tomllib.loads(raw.decode('utf-8-sig'))
    name=PROFILES[p]['name'];servers=data.get('mcp_servers',{})
    if name not in servers:return
    obj=servers[name]
    demand(obj.get('args')==config(p)['args'] and obj.get('cwd')==str(HERE),'unowned_config')
    head='[mcp_servers.'+name+']'
    import re
    text=raw.decode('utf-8-sig')
    match=re.search(r'(?m)^'+re.escape(head)+r'[ \t]*\r?\n(?:[ \t]*(?:command|args|cwd|enabled)[ \t]*=[^\r\n]*\r?\n){4}',text)
    demand(match and set(obj)=={'command','args','cwd','enabled'},'custom_config_remove_manually')
    edit=text[:match.start()]+text[match.end():]
    del servers[name]
    expected=tomllib.loads(edit)
    if not servers and 'mcp_servers' not in expected:data.pop('mcp_servers')
    demand(expected==data and path.read_bytes()==raw,'config_changed')
    from vault import seal
    seal(folder(p)/('before-unregister-'+str(time.time_ns())+'.toml.sealed'),raw,'config/'+p,True)
    atomic(path,(b'\xef\xbb\xbf' if raw.startswith(b'\xef\xbb\xbf') else b'')+edit.encode())
    emit(dict(config='unregistered',name=name))

# Only Feishu roles are valid. No discovery of browser accounts or unrelated credentials.
CHOICES={'both':('personal','enterprise'),'personal':('personal',),'enterprise':('enterprise',),'cancel':()}
LABEL={'personal':'飞书个人号','enterprise':'飞书企业号'}
def choose(value,plan=False):
    if value is not None:
        demand(value in CHOICES,'unknown_account_choice')
        return CHOICES[value]
    if plan:return CHOICES['both']
    demand(sys.stdin is not None and sys.stdin.isatty(),'account_choice_required')
    print('\n请选择这次要接入的飞书身份。豆包不接入，未选账号保持原样。')
    print('  1. 个人号和企业号（默认）\n  2. 只装个人号\n  3. 只装企业号\n  0. 取消，不做更改')
    while True:
        try:choice=input('输入 1 / 2 / 3 / 0，按回车选择两个飞书账号 > ').strip()
        except EOFError:raise Stop('account_choice_required')
        options={'':'both','1':'both','2':'personal','3':'enterprise','0':'cancel'}
        if choice in options:return CHOICES[options[choice]]
        print('只接受上面的四种选择，未开始安装。')

def collision_check(p):
    path=config_path()
    demand(path.is_absolute() and not path.is_symlink() and not path.parent.is_symlink(),'check_config_path')
    if path.exists():
        rows=tomllib.loads(path.read_text('utf-8-sig')).get('mcp_servers',{})
        name=PROFILES[p]['name']
        demand(name not in rows or rows[name]==config(p),'config_name_conflict')

def setup(args):
    import argparse
    from authkit import app_binding,missing
    parser=argparse.ArgumentParser(prog='manage.py setup',allow_abbrev=False)
    parser.add_argument('--accounts',choices=tuple(CHOICES))
    parser.add_argument('--client',choices=('codex','stdio'),default='codex')
    mode=parser.add_mutually_exclusive_group()
    mode.add_argument('--plan',action='store_true')
    mode.add_argument('--check-only',action='store_true')
    opts=parser.parse_args(args)
    selected=choose(opts.accounts,opts.plan)
    if not selected:
        emit(dict(status='cancelled',selected=[]));return 0
    plan=[dict(profile=p,service=PROFILES[p]['name'],tools=len(PROFILES[p]['expected']),
         requested_scopes=len(PROFILES[p]['scopes']),callback='http://localhost:'+str(PROFILES[p]['port'])+'/callback',
         storage='state/'+p,task_profile=p) for p in selected]
    emit(dict(status='plan',client=opts.client,selected=plan))
    if opts.plan:return 0
    if not opts.check_only:demand(local_desktop(),'local_windows_desktop_required')
    outcomes={}
    for p in selected:
        stage='check'
        try:
            print('\n【'+LABEL[p]+'】'+PROFILES[p]['name'],flush=True)
            main('check',p,[])
            if opts.check_only:
                outcomes[p]=dict(status='offline_ok');continue
            if opts.client=='codex':
                stage='config_precheck';collision_check(p)
            stage='authorization'
            existing=base()/'state'/p/'grant.sealed'
            if existing.exists():
                r=load(p)
                app_binding(p,r['app_id'],True)
                if missing(p,r):
                    emit(dict(status='admin_and_user_consent_required',missing=missing(p,r),
                              next='核准并发布新增用户权限，然后 login '+p+'，核对后重新运行同一命令'))
                    raise Stop('scope_upgrade_required')
                print('复用本机此角色已有授权。如需换绑，请使用该角色的 login --new-app。',flush=True)
            else:main('login',p,[])
            stage='verify_tools'
            main('verify',p,[])
            stage='register'
            register(p,manual=opts.client=='stdio')
            stage='schedule'
            task(p,'install')
            outcomes[p]=dict(status='registered' if opts.client=='codex' else 'client_import_required',
                service=PROFILES[p]['name'],schedule='installed',online_read='pending')
        except Stop as e:
            outcomes[p]=dict(status='skipped' if str(e)=='skipped_by_user' else 'incomplete',stage=stage,error=str(e))
        except Exception as e:
            outcomes[p]=dict(status='incomplete',stage=stage,error=type(e).__name__)
        if outcomes[p]['status'] in ('incomplete','skipped'):emit({p:outcomes[p]})
    emit(dict(results=outcomes))
    return 2 if any(t['status'] in ('incomplete','skipped') for t in outcomes.values()) else 0

def main(action,p,args):
    demand(p in PROFILES,'bad_profile')
    if action in ('login','register','enable','schedule','unschedule','unregister'):
        demand(local_desktop(),'local_windows_desktop_required')
    if action=='pipe':
        demand(not sys.stdin.isatty() and not sys.stdout.isatty(),'internal_only')
        what=sys.stdin.read(12)
        if what=='user':
            r,_=active(p);emit(dict(ok=True,token=r['access'],scopes=r['scopes']))
        elif what in ('init','grant'):
            r=load(p);validate(p,r,compatible=True)
            if what=='init':emit(dict(ok=True,appId=r['app_id'],appSecret=r['app_secret'],folder=str(folder(p))))
            else:emit(dict(ok=True,scopes=r['scopes']))
        else:raise Stop('internal_only')
        return
    if action=='check':
        obj=config(p)
        node=sp.check_output([obj['command'],'-p','process.versions.node'],text=True).strip()
        demand(tuple(map(int,node.split('.')[:2]))>=(24,2),'use_node_24_lts')
        assert sys.version_info>=(3,11)
        sample=secrets.token_bytes(24)
        demand(protect(protect(sample,'probe'),'probe',True)==sample,'keychain_unavailable')
        report=rpc(obj,True);report['node']=node;report['secure_storage']='ok'
        emit(report);task(p,'plan')
    elif action=='login':
        with mutex(p,'login'):emit(login(p,'--new-app' in args))
    elif action=='status':
        r=load(p)
        report=describe(p,r,'valid' if r['expires']>time.time() else 'needs_refresh')
        history=folder(p)/'renewal-status.json'
        if history.exists():report['background']=json.loads(history.read_bytes())
        emit(report)
        validate(p,r)
    elif action in ('renew','refresh-test'):
        r,status=active(p,action=='refresh-test')
        emit(describe(p,r,status))
    elif action=='tick':return tick(p)
    elif action=='show-config':register(p,True)
    elif action in ('register','enable','verify','schedule','search'):
        grant,_=active(p)
        if action in ('verify','register','enable'):validate(p,grant)
        if action=='search':demand(len(args)==1,'provide_search_title')
        emit(rpc(config(p),False,args[0] if action=='search' else None))
        if action in ('register','enable'):register(p)
        if action in ('schedule','enable'):task(p,'install')
    elif action=='task-status':task(p,'status')
    elif action=='unschedule':task(p,'remove')
    elif action=='unregister':unregister(p)
    else:raise Stop('unknown_action')

if __name__=='__main__':
    if os.name!='nt':os.umask(0o077)
    try:
        if sys.argv[1:2]==['setup']:sys.exit(setup(sys.argv[2:]))
        demand(len(sys.argv)>=3,'manage.py setup | ACTION personal|enterprise')
        sys.exit(main(sys.argv[1],sys.argv[2],sys.argv[3:]) or 0)
    except Stop as exc:
        if sys.argv[1:2]!=['pipe']:emit(dict(error=str(exc)))
        sys.exit(2)
    except Exception as exc:
        if sys.argv[1:2]!=['pipe']:emit(dict(error=type(exc).__name__,hint='检查依赖、网络、系统密钥库、脚本策略与配置冲突，切勿粘贴凭据。'))
        sys.exit(1)
~~~
<!-- /feishu-src -->

### authkit.py

<!-- feishu-src authkit.py dfee6ac63117cddb5fd9eb17bc238089da5574fa661948a6dbbd3308f26000d8 -->
~~~python
"""Interactive only for enrollment. Scheduled and MCP callers never open a browser."""
import os,sys,base64,hashlib,secrets,json,urllib.parse as U,urllib.request as Q,urllib.error as E,time
from pathlib import Path
from contextlib import contextmanager
import datetime as dt
from vault import base,atomic,seal,protect
HERE=Path(__file__).resolve().parent
PROFILES=json.loads((HERE/'profiles.json').read_text('utf-8'))
BJ=dt.timezone(dt.timedelta(hours=8))
DOMAIN='https://open.feishu.cn'
AUTH='https://accounts.feishu.cn/open-apis/authen/v1/authorize'
TOKEN=DOMAIN+'/open-apis/authen/v2/oauth/token'

class Stop(Exception):pass
def demand(ok,reason):
    if not ok:raise Stop(reason)
def folder(p):
    demand(p in PROFILES,'unknown_profile')
    d=base()/'state'/p
    d.mkdir(mode=0o700,exist_ok=True,parents=True)
    demand(not d.is_symlink() and not d.parent.is_symlink(),'unsafe_directory')
    return d
def stamp(t):
    return dt.datetime.fromtimestamp(t,BJ).replace(microsecond=0).isoformat() if t else None

@contextmanager
def mutex(p,name='renew'):
    # Hold throughout the read / one-use refresh / atomic replace cycle in any process.
    with (folder(p)/(name+'.lock')).open('a+b') as f:
        if os.name=='nt':
            import msvcrt
            if f.tell()==0:f.write(b'.');f.flush()
            f.seek(0)
            def acquire():msvcrt.locking(f.fileno(),msvcrt.LK_NBLCK,1)
        else:
            import fcntl
            def acquire():fcntl.flock(f,fcntl.LOCK_EX|fcntl.LOCK_NB)
        until=time.monotonic()+35
        while True:
            try:acquire();break
            except OSError:
                demand(time.monotonic()<until,'profile_busy')
                time.sleep(.25)
        yield

def save(p,r):
    seal(folder(p)/'grant.sealed',json.dumps(r,ensure_ascii=False).encode(),'oauth/'+p)
def load(p):
    f=folder(p)/'grant.sealed'
    demand(f.is_file() and not f.is_symlink(),'authorization_required')
    try:r=json.loads(protect(f.read_bytes(),'oauth/'+p,True))
    except Exception:raise Stop('vault_unavailable')
    demand(r['profile']==p and r.get('app_id') and r.get('app_secret'),'profile_mismatch')
    return r

class Exact(Q.HTTPRedirectHandler):
    def redirect_request(self,*args):raise Stop('unexpected_redirect')
def post(url,fields):
    demand(url in (TOKEN,DOMAIN+'/open-apis/auth/v3/app_access_token/internal'),'invalid_endpoint')
    req=Q.Request(url,data=json.dumps(fields).encode(),headers={'Content-Type':'application/json; charset=utf-8'})
    try:
        try:
            with Q.build_opener(Exact()).open(req,timeout=22) as resp:raw=resp.read(500000)
        except E.HTTPError as exc:raw=exc.read(500000)
        result=json.loads(raw)
        code=int(result.get('code',0))
    except Stop:raise
    except Exception:raise Stop('network_or_response_error')
    if code in (20026,20037):raise Stop('authorization_required_'+str(code))
    if code:raise Stop('feishu_'+str(code))
    return result

def make_record(p,app,secret,t):
    now=int(time.time())
    demand(t.get('access_token') and int(t.get('expires_in',0))>0,'invalid_token_response')
    granted=sorted(set(t.get('scope','').split()))
    return dict(profile=p,app_id=app,app_secret=secret,access=t['access_token'],refresh=t.get('refresh_token'),
                expires=now+int(t['expires_in']),refresh_expires=now+int(t['refresh_token_expires_in']) if t.get('refresh_token_expires_in') else None,
                scopes=granted)
def missing(p,r):
    return sorted(set(PROFILES[p]['scopes'])-set(r['scopes']))
def validate(p,r,*,compatible=False):
    # Continue refreshing existing grants while new enterprise scopes await approval.
    required=PROFILES[p].get('baseline_scopes',PROFILES[p]['scopes']) if compatible else PROFILES[p]['scopes']
    lost=sorted(set(required)-set(r['scopes']))
    demand(not lost,'scope_missing '+','.join(lost))
    demand(r.get('refresh'),'offline_authorization_required')
def describe(p,r,status):
    return dict(profile=p,kit='1.2',status=status,granted=r['scopes'],missing=missing(p,r),refreshable=bool(r.get('refresh')),
        access_valid_until=stamp(r['expires']),refresh_valid_until=stamp(r.get('refresh_expires')))

def app_binding(p,app,claim=False):
    """A single app may belong to only one role. Never decrypt a different role's grant."""
    demand(p in PROFILES and app,'invalid_app_id')
    digest=hashlib.sha256(('feishu-kit-app-v1/'+app).encode()).hexdigest()
    marker=base()/'state'/'app-bindings'/digest
    demand(not marker.is_symlink() and not marker.parent.is_symlink(),'unsafe_binding')
    if claim and not marker.exists():
        try:atomic(marker,p.encode('ascii'),True)
        except FileExistsError:pass
    if marker.exists():demand(marker.read_bytes()==p.encode('ascii'),'use_separate_apps')
def active(p,force=False):
    with mutex(p):
        r=load(p);validate(p,r,compatible=True)
        now=time.time()
        if r.get('refresh_expires') and r['refresh_expires']<=now:raise Stop('authorization_required')
        # Two concurrent force checks must not rotate the same token twice.
        if (not force and r['expires']>now+900) or (force and now-r.get('rotated',0)<90 and r['expires']>now+120):
            return r,'valid'
        reply=post(TOKEN,dict(grant_type='refresh_token',client_id=r['app_id'],client_secret=r['app_secret'],refresh_token=r['refresh']))
        new=make_record(p,r['app_id'],r['app_secret'],reply)
        new['rotated']=int(time.time())
        # A successful rotation consumes the previous refresh token. Persist the replacement before checking its grants.
        save(p,new)
        actual=load(p)
        demand(new==actual,'storage_mismatch')
        validate(p,actual,compatible=True)
        demand(actual['expires']>time.time(),'authorization_required')
        return actual,'renewed'

def login(p,change=False):
    import getpass,http.server,webbrowser,re
    prof=PROFILES[p];port=prof['port'];host='localhost:'+str(port)
    callback='http://'+host+'/callback'
    role={'personal':'飞书个人号','enterprise':'飞书企业号'}[p]
    print(f'当前授权对象为{role}（{prof["name"]}），回调 {callback}。只在飞书选择目标身份，跳过豆包和其他账号。',flush=True)
    previous=folder(p)/'grant.sealed'
    if previous.exists() and not change:
        old=load(p);app=old['app_id'];secret=old['app_secret']
    else:
        demand(sys.stdin.isatty(),'run_login_in_interactive_terminal')
        app=input(f'{role} 独立应用 App ID（输入 skip 跳过此账号）> ').strip()
        demand(app.lower()!='skip','skipped_by_user')
        demand(re.fullmatch(r'cli_[a-zA-Z0-9]+',app),'invalid_app_id')
        app_binding(p,app)
        secret=getpass.getpass(f'{role} App Secret（隐藏输入）> ').strip()
        demand(len(secret)>1,'invalid_secret')
    app_binding(p,app)
    probe=post(DOMAIN+'/open-apis/auth/v3/app_access_token/internal',{'app_id':app,'app_secret':secret})
    demand(bool(probe.get('app_access_token')),'invalid_app_credentials')
    state=secrets.token_urlsafe(32);verifier=secrets.token_urlsafe(48)
    challenge=base64.urlsafe_b64encode(hashlib.sha256(verifier.encode()).digest()).decode().rstrip('=')
    url=AUTH+'?'+U.urlencode(dict(client_id=app,redirect_uri=callback,response_type='code',state=state,
        code_challenge=challenge,code_challenge_method='S256',scope=' '.join(prof['scopes']),prompt='consent'))
    first='/start/'+secrets.token_urlsafe(32)
    done={}
    class Handler(http.server.BaseHTTPRequestHandler):
        def log_message(self,*args):pass
        def respond(self,status,message):
            self.send_response(status)
            self.send_header('Cache-Control','no-store')
            self.send_header('Referrer-Policy','no-referrer')
            self.send_header('Content-Type','text/plain; charset=utf-8')
            if status==302:self.send_header('Location',url)
            self.end_headers()
            self.wfile.write(message.encode())
        def do_GET(self):
            if self.headers.get('Host')!=host:return self.respond(403,'')
            u=U.urlsplit(self.path)
            if u.netloc or u.scheme:return self.respond(400,'')
            if self.path==first:return self.respond(302,'')
            q=U.parse_qs(u.query)
            if u.path!='/callback' or q.get('state')!=[state]:return self.respond(404,'')
            try:
                demand(len(q.get('code',[]))==1,'authorization_not_completed')
                with mutex(p):
                    t=post(TOKEN,dict(grant_type='authorization_code',client_id=app,client_secret=secret,
                                 code=q['code'][0],redirect_uri=callback,code_verifier=verifier))
                    r=make_record(p,app,secret,t)
                    validate(p,r)
                    app_binding(p,app,True)
                    save(p,r);demand(load(p)==r,'storage_mismatch')
                    done['ok']=True
            except Stop as exc:done['error']=str(exc)
            except Exception:done['error']='authorization_failed'
            if done.get('ok'):self.respond(200,role+'授权及续期凭证已单独保存。请回到终端继续，核对下一步的账号类型。')
            else:self.respond(400,'授权未完成。请查看本机终端中的错误类型。')
    class Loop(http.server.HTTPServer):
        allow_reuse_address=False
        def get_request(self):
            sock,addr=super().get_request();sock.settimeout(5);return sock,addr
        def handle_error(self,*args):pass
    try:server=Loop(('127.0.0.1',port),Handler)
    except OSError:raise Stop('callback_unavailable')
    with server:
        server.timeout=1
        link='http://'+host+first
        print('请在本机浏览器确认权限。仅本次有效，请勿转发。',link,flush=True)
        try:webbrowser.open(link)
        except Exception:pass
        until=time.monotonic()+900
        while not done and time.monotonic()<until:server.handle_request()
    demand(done.get('ok'),done.get('error','authorization_timeout'))
    return describe(p,load(p),'authorized')
~~~
<!-- /feishu-src -->

### vault.py

<!-- feishu-src vault.py 748668a27b7eec629df8914f4c5239eec69e23409d4828a892cdcade8993fa22 -->
~~~python
"""Local sealed storage. No network access. No human-facing plaintext exports."""
import sys,os,tempfile,json,hashlib,secrets,base64
from pathlib import Path

def base():
    if os.name=='nt':
        return Path(os.environ['LOCALAPPDATA'])/'FeishuAgentKit'
    if sys.platform=='darwin':
        return Path.home()/'Library'/'Application Support'/'FeishuAgentKit'
    return Path.home()/'.local'/'share'/'feishu-agent-kit'

def protect(raw,purpose,opening=False):
    tag=('FeishuAgentKit/v1/'+purpose).encode()
    if os.name=='nt':
        import ctypes as C
        from ctypes import wintypes as W
        class Blob(C.Structure):
            _fields_=[('size',W.DWORD),('data',C.c_void_p)]
        data,entropy=C.create_string_buffer(raw),C.create_string_buffer(tag)
        src=Blob(len(raw),C.addressof(data))
        extra=Blob(len(tag),C.addressof(entropy))
        out=Blob()
        api=C.WinDLL('crypt32',use_last_error=True)
        method=api.CryptUnprotectData if opening else api.CryptProtectData
        method.argtypes=[C.POINTER(Blob),C.c_void_p,C.POINTER(Blob),C.c_void_p,C.c_void_p,W.DWORD,C.POINTER(Blob)]
        method.restype=W.BOOL
        if not method(C.byref(src),None,C.byref(extra),None,None,1,C.byref(out)):
            raise ValueError('Windows protected storage unavailable')
        free=C.WinDLL('kernel32').LocalFree
        free.argtypes=[C.c_void_p]
        free.restype=C.c_void_p
        try:return C.string_at(out.data,out.size)
        finally:free(out.data)
    from cryptography.fernet import Fernet
    if sys.platform=='darwin':
        from keyring.backends.macOS import Keyring
    elif sys.platform.startswith('linux'):
        from keyring.backends.SecretService import Keyring
    else:raise RuntimeError('unsupported OS')
    backend=Keyring()
    user=tag.decode()
    key=backend.get_password('FeishuAgentKit',user)
    if not key and not opening:
        candidate=Fernet.generate_key().decode()
        backend.set_password('FeishuAgentKit',user,candidate)
        key=backend.get_password('FeishuAgentKit',user)
        if key!=candidate:raise ValueError('secure key storage failed')
    if not key:raise ValueError('secure key unavailable')
    box=Fernet(key.encode())
    return box.decrypt(raw) if opening else box.encrypt(raw)

def atomic(file,raw,create=False):
    file.parent.mkdir(parents=True,exist_ok=True,mode=0o700)
    if file.is_symlink() or file.parent.is_symlink():raise ValueError('unsafe path')
    fd,src=tempfile.mkstemp(dir=file.parent,prefix='.pending-')
    try:
        with os.fdopen(fd,'wb') as f:
            f.write(raw)
            f.flush()
            os.fsync(f.fileno())
        if create:os.link(src,file)
        else:os.replace(src,file)
    finally:
        Path(src).unlink(missing_ok=True)

def seal(file,plain,purpose,create=False):
    cipher=protect(plain,purpose)
    if protect(cipher,purpose,True)!=plain:raise ValueError('verification failed')
    atomic(file,cipher,create)
    if protect(file.read_bytes(),purpose,True)!=plain:raise ValueError('verification failed')

def board(action,file):
    if not file.is_absolute() or not file.name.endswith('.json.sealed') or file.is_symlink():
        raise ValueError()
    if action=='board-save':
        data=sys.stdin.buffer.read(64*1024*1024)
    elif action=='board-read' and not sys.stdout.isatty():
        data=protect(file.read_bytes(),'board',True)
    else:raise ValueError()
    obj=json.loads(data)
    if (obj.get('format')!='feishu-board-v1' or not obj.get('whiteboard_id') or not isinstance(obj.get('nodes'),list)
        or len(obj['nodes'])!=obj.get('node_count') or (not obj['nodes'] and obj.get('empty_board')!=True)):
        raise ValueError()
    if action=='board-save':
        seal(file,data,'board',True)
        print(json.dumps(dict(format=obj['format'],node_count=obj['node_count'],sha256=hashlib.sha256(data).hexdigest())))
    else:sys.stdout.buffer.write(data)

def document(action,file):
    import re
    if (not file.is_absolute() or file.parent.name!='DocBackups' or file.is_symlink()
        or file.parent.is_symlink() or not re.fullmatch('[a-f0-9]{64}-[a-f0-9-]{36}[.]json[.]sealed',file.name)):
        raise ValueError()
    purpose='enterprise/docx/'+file.name[:64]
    if action=='document-save':
        data=sys.stdin.buffer.read(64*1024*1024+1)
    elif action=='document-read' and not sys.stdout.isatty():
        data=protect(file.read_bytes(),purpose,True)
    else:raise ValueError()
    if len(data)>64*1024*1024:raise ValueError()
    obj=json.loads(data)
    if (obj.get('format')!='feishu-docx-v1' or not isinstance(obj['blocks'],list) or not obj['blocks']
        or hashlib.sha256(obj['document_id'].encode()).hexdigest()!=file.name[:64]):raise ValueError()
    if action=='document-save':
        seal(file,data,purpose,True)
        print(hashlib.sha256(data).hexdigest())
    else:sys.stdout.buffer.write(data)

if __name__=='__main__':
    try:
        handler=document if sys.argv[1].startswith('document-') else board
        target=Path(sys.argv[2])
        # Windows can open a long absolute local backup path without changing machine policy.
        if os.name=='nt' and target.is_absolute() and len(target.drive)==2 and len(str(target))>=240:
            if '..' in target.parts:raise ValueError()
            target=Path('\\\\?\\'+str(target))
        handler(sys.argv[1],target)
    except Exception:sys.exit(1)
~~~
<!-- /feishu-src -->

### schedule.py

<!-- feishu-src schedule.py 4b1a5fc4afea31cf656620c6c0304e8d6982729d1ef7b9ab7cfbebf8028bf71f -->
~~~python
"""One login context per OS user. UTC+08 wall-clock calendar, including catch-up."""
import os,sys,json,time,datetime as dt,shutil,subprocess as sp,plistlib
from pathlib import Path
from authkit import HERE,BJ,folder,active,mutex,atomic,Stop,demand,stamp

def anchor(p):
    f=folder(p)/'first.json'
    return dt.datetime.fromisoformat(json.loads(f.read_text('utf-8'))['first']) if f.exists() else None

def period(first,now):
    return first+dt.timedelta(days=3*((now-first).days//3)) if now>=first else None

def tick(p):
    with mutex(p,'timer'):
        first=anchor(p)
        demand(first,'timer_not_installed')
        due=period(first,dt.datetime.now(BJ))
        if not due:return 0
        record=folder(p)/'renewal-status.json'
        try:old=json.loads(record.read_bytes())
        except (ValueError,OSError):old={}
        if old.get('due')==due.isoformat() and old.get('status') in ('valid','renewed'):return 0
        code=1
        try:
            _,status=active(p)
            code=0
        except Stop as e:
            status=str(e)
            if 'authorization' in status or 'scope_missing' in status:code=2
        except Exception:status='system_error'
        atomic(record,json.dumps(dict(due=due.isoformat(),checked=stamp(time.time()),status=status,exitCode=code)).encode())
        return code

def unit_file(path,data,action):
    if action=='plan':return
    if path.exists():
        demand(not path.is_symlink() and path.read_bytes()==data,'existing_schedule_conflict')
    elif action=='install':atomic(path,data,True)
    elif action=='status':raise Stop('schedule_not_found')

def task(p,action):
    first=anchor(p)
    if not first:
        demand(action in ('install','plan'),'timer_not_installed')
        first=dt.datetime.now(BJ).replace(hour=3,minute=0,second=0,microsecond=0)
        if first>dt.datetime.now(BJ):first-=dt.timedelta(days=1)
        if action=='install':atomic(folder(p)/'first.json',json.dumps(dict(first=first.isoformat())).encode(),True)
    if os.name=='nt':
        ps=shutil.which('pwsh.exe') or shutil.which('powershell.exe')
        demand(ps,'powershell_not_found')
        sp.run([ps,'-NoLogo','-NoProfile','-NonInteractive','-File',str(HERE/'renew-task.ps1'),
            '-Action',action,'-Profile',p,'-Python',sys.executable,'-First',first.isoformat()],check=True)
        return
    args=[sys.executable,'-E','-s','-X','utf8',str(HERE/'manage.py'),'tick',p]
    name='local.feishuagentkit.'+p
    if sys.platform=='darwin':
        # Run at minute 00/15/30/45, with due checks in Asia/Shanghai.
        plist=Path.home()/'Library'/'LaunchAgents'/(name+'.plist')
        data=plistlib.dumps(dict(Label=name,ProgramArguments=args,RunAtLoad=True,
            StartCalendarInterval=[dict(Minute=m) for m in [0,15,30,45]],ProcessType='Background'))
        unit_file(plist,data,action)
        user='gui/'+str(os.getuid())
        check=['launchctl','print',user+'/'+name]
        loaded=sp.run(check,capture_output=True).returncode==0 if action!='plan' else False
        if action=='install' and not loaded:sp.run(['launchctl','bootstrap',user,str(plist)],check=True)
        if action=='remove':
            if loaded:sp.run(['launchctl','bootout',user+'/'+name],check=True)
            plist.unlink(missing_ok=True)
        if action in ('install','status'):sp.run(check,check=True,stdout=sp.DEVNULL)
    else:
        demand(sys.platform.startswith('linux') and shutil.which('systemctl'),'systemd_user_session_required')
        directory=Path.home()/'.config'/'systemd'/'user'
        demand(not any(any(c in arg for c in ['\r','\n','%','$']) for arg in args),'unsafe_path')
        cmd=' '.join(json.dumps(x,ensure_ascii=False) for x in args)
        service=directory/(name+'.service')
        timer=directory/(name+'.timer')
        unit_file(service,('[Unit]\nDescription=Feishu user token check\n[Service]\nType=oneshot\nUMask=0077\nExecStart='+cmd+'\n').encode(),action)
        unit_file(timer,b'[Unit]\nDescription=Feishu period check\n[Timer]\nOnStartupSec=30s\nOnCalendar=*-*-* 03:00:00 Asia/Shanghai\nPersistent=true\nAccuracySec=1s\n[Install]\nWantedBy=timers.target\n',action)
        def ctl(*a):sp.run(['systemctl','--user',*a],check=True)
        if action=='install':ctl('daemon-reload');ctl('enable','--now',timer.name)
        if action in ('install','status'):ctl('is-active',timer.name)
        if action=='remove':
            if timer.exists():ctl('disable','--now',timer.name)
            timer.unlink(missing_ok=True);service.unlink(missing_ok=True);ctl('daemon-reload')
    if action=='install':demand(tick(p)==0,'timer_check_failed')
    print(json.dumps(dict(profile=p,action=action,first=first.isoformat(),period_days=3)))
~~~
<!-- /feishu-src -->

### renew-task.ps1

<!-- feishu-src renew-task.ps1 9544666aceab30af0d6e19e3e8aed154cd8df3aca522d73c615988e8ea462e71 -->
~~~powershell
param(
    [ValidateSet('plan','install','status','remove')][string]$Action,
    [ValidateSet('personal','enterprise')][string]$Profile,
    [string]$Python,[string]$First
)
$ErrorActionPreference='Stop'
$me=[System.Security.Principal.WindowsIdentity]::GetCurrent()
$sid=$me.User.Value
$name="FeishuAgentKit-$Profile-$sid"
$script=Join-Path $PSScriptRoot 'manage.py'
$pyw=Join-Path (Split-Path -Parent $Python) 'pythonw.exe'
if (!(Test-Path -LiteralPath $pyw -PathType Leaf)) {throw 'pythonw.exe missing next to Python'}
$argument='-E -s -X utf8 "'+$script+'" tick '+$Profile
$exec=New-ScheduledTaskAction -Execute $pyw -Argument $argument -WorkingDirectory $PSScriptRoot
$day=New-ScheduledTaskTrigger -Daily -At 3am -DaysInterval 3
$day.StartBoundary=$First
$login=New-ScheduledTaskTrigger -AtLogOn -User $sid
$login.Delay='PT30S'
$person=New-ScheduledTaskPrincipal -UserId $sid -LogonType Interactive -RunLevel Limited
$cfg=New-ScheduledTaskSettingsSet -MultipleInstances IgnoreNew -StartWhenAvailable -RunOnlyIfNetworkAvailable -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -ExecutionTimeLimit (New-TimeSpan -Minutes 4) -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 10)
$plan=New-ScheduledTask -Action $exec -Trigger @($day,$login) -Settings $cfg -Principal $person -Description 'FeishuAgentKit/1 local user token maintenance'
if($Action -eq 'plan'){
    [pscustomobject]@{profile=$Profile;taskPrefix="FeishuAgentKit-$Profile-";first=$day.StartBoundary;days=$day.DaysInterval;catchUp=$cfg.StartWhenAvailable;loginDelay=$login.Delay;actions=$plan.Actions.Count} | ConvertTo-Json -Compress
    return
}
$current=Get-ScheduledTask -TaskPath '\' -TaskName $name -ErrorAction SilentlyContinue
if($current) {
    if($current.Principal.UserId -notin @($me.Name,$sid,$env:USERNAME) -or $current.Actions.Count -ne 1 -or
       $current.Actions[0].Execute -ne $pyw -or $current.Actions[0].Arguments -cne $argument -or
       $current.Actions[0].WorkingDirectory -ne $PSScriptRoot -or
       $current.Description -ne $plan.Description) {throw 'existing task conflict'}
}
if($Action -eq 'remove'){
    if($current){Unregister-ScheduledTask -TaskName $name -TaskPath '\' -Confirm:$false}
    return
}
if($Action -eq 'install' -and !$current){
    Register-ScheduledTask -TaskName $name -TaskPath '\' -InputObject $plan | Out-Null
    $current=Get-ScheduledTask -TaskPath '\' -TaskName $name
}
if(!$current){throw 'task not installed'}
$calendar=@($current.Triggers | Where-Object {$_.DaysInterval -eq 3})
if($calendar.Count -ne 1 -or $current.Triggers.Count -ne 2 -or !$current.Settings.StartWhenAvailable -or
   [DateTimeOffset]::Parse($calendar[0].StartBoundary) -ne [DateTimeOffset]::Parse($First) -or
   $current.State -eq 'Disabled'){throw 'check task settings'}
if($Action -eq 'install'){Start-ScheduledTask -TaskPath '\' -TaskName $name}
$info=Get-ScheduledTaskInfo -TaskName $name -TaskPath '\'
[pscustomobject]@{state=$current.State.ToString();days=$calendar[0].DaysInterval;first=$calendar[0].StartBoundary;next=$info.NextRunTime.ToString('o');lastResult=$info.LastTaskResult} | ConvertTo-Json -Compress
~~~
<!-- /feishu-src -->

### desktop.py

<!-- feishu-src desktop.py 92a64ba7f55c9191abd4197440cca7c2260fc2e4ed25b9b52359588976c35298 -->
~~~python
"""Local Windows workstation guard. Background tasks do not enroll or reconfigure users."""
import os,sys

def local_desktop():
    if sys.platform!='win32':return False
    indicators='SSH_CLIENT SSH_CONNECTION SSH_TTY WSL_INTEROP WSL_DISTRO_NAME REMOTE_CONTAINERS CODESPACES CONTAINER_SANDBOX_MOUNT_POINT'
    if any(os.getenv(n) for n in indicators.split()) or os.getenv('SESSIONNAME','').upper().startswith('RDP-'):
        return False
    import ctypes as C
    v=sys.getwindowsversion()
    if v.major!=10 or v.product_type!=1:return False
    k=C.WinDLL('kernel32',use_last_error=True)
    k.WTSGetActiveConsoleSessionId.restype=C.c_ulong
    session=C.c_ulong()
    return bool(k.ProcessIdToSessionId(os.getpid(),C.byref(session)) and 0<session.value<0xffffffff
        and session.value==k.WTSGetActiveConsoleSessionId() and not C.windll.user32.GetSystemMetrics(0x1000))
~~~
<!-- /feishu-src -->

### server.cjs

<!-- feishu-src server.cjs 4b69326899a08b4c47006ed20f8ffd27c700152deb0a7440741936821256c094 -->
~~~javascript
'use strict';
// Official stdio SDK, user identity only. This distribution handles OAuth in authkit.py.
const path=require('node:path'),fs=require('node:fs'),cp=require('node:child_process');
const profiles=require('./profiles.json');
const [profile,python,mode]=process.argv.slice(2);
const dry=mode==='--inventory';
if(!['personal','enterprise'].includes(profile)||!path.isAbsolute(python)||mode&&!dry)process.exit(2);
const cfg=profiles[profile];
process.env.FEISHU_KIT_PY=python;
for(const key of ['APP_ID','APP_SECRET','USER_ACCESS_TOKEN','TENANT_ACCESS_TOKEN'])delete process.env[key];
function pipe(request) {
  if(dry)throw Error('inventory_only');
  return new Promise((resolve,reject)=>{
    const child=cp.execFile(python,['-E','-s','-X','utf8',path.join(__dirname,'manage.py'),'pipe',profile],
      {windowsHide:true,cwd:__dirname,timeout:65000,maxBuffer:131072},(err,stdout)=>{
        if(err)return reject(Error('请在本机运行 status 或 login 检查飞书授权。'));
        try{const row=JSON.parse(stdout);if(!row.ok)throw Error();resolve(row)}
        catch{reject(Error('请在本机检查飞书授权和续期状态。'))}
      });
    child.stdin.on('error',()=>reject(Error('本机凭证服务连接失败。')));
    child.stdin.end(request);
  });
}
async function start(){
  const boot=dry?{appId:'offline-inventory',appSecret:'no-auth',folder:path.join(require('node:os').tmpdir(),'FeishuAgentKit-offline',profile)}:await pipe('init');
  const dist=fs.realpathSync(path.join(__dirname,'node_modules/@larksuiteoapi/lark-mcp/dist'));
  const fromCli=require('node:module').createRequire(path.join(dist,'cli.js'));
  if(require(path.join(dist,'../package.json')).version!=='0.5.1')throw Error();
  const {ENV_PATHS}=fromCli('./utils/constants.js');
  for(const key of ['cache','log','temp','config','data'])ENV_PATHS[key]=path.join(boot.folder,'sdk',key);
  const {AUTH_CONFIG}=fromCli('./auth/config.js');
  AUTH_CONFIG.STORAGE_DIR=ENV_PATHS.data;
  AUTH_CONFIG.SERVER_NAME='FeishuAgentKit-unused-'+profile;
  fromCli('./utils/logger.js').logger.setLevel(0);
  const {initOAPIMcpServer}=fromCli('./mcp-server/shared/init.js');
  const {StdioServerTransport}=fromCli('@modelcontextprotocol/sdk/server/stdio.js');
  const {commonHttpInstance,oapiHttpInstance}=fromCli('./utils/http-instance.js');
  for(const instance of [commonHttpInstance,oapiHttpInstance])if(instance?.defaults){
    instance.defaults.maxRedirects=0;instance.defaults.timeout=30000;
  }
  const token=()=>pipe('user');
  const {mcpServer}=initOAPIMcpServer({
    appId:boot.appId,appSecret:boot.appSecret,language:'zh',tools:cfg.enable,
    mode:'stdio',tokenMode:'user_access_token',toolNameCase:'snake',domain:'https://open.feishu.cn',
    oauth:false,userAccessToken:{getter:async()=>{const r=await token();if(!r.token)throw Error('授权无效');return r.token}}
  });
  if(profile==='enterprise'){
    const deps={
      fromCli,boardStateDir:path.join(boot.folder,'Boards'),fetchImpl:fetch,
      grant:async()=>(await pipe('grant')).scopes,token,stateDir:boot.folder
    };
    require('./enterprise-tools.cjs').registerEnterpriseTools(mcpServer,deps);
    require('./migration-tools.cjs').registerMigrationTools(mcpServer,deps);
  }
  await mcpServer.connect(new StdioServerTransport());
  process.stdin.once('end',()=>fromCli('./auth/store.js').authStore.fileWatcher?.close());
}
start().catch(()=>{process.stderr.write('Feishu MCP startup failed. Run check and status.\n');process.exit(1)});
~~~
<!-- /feishu-src -->

### enterprise-tools.cjs

<!-- feishu-src enterprise-tools.cjs 92c2537838109c820b78a38ef148f3e7872580926188f5628e271173da3ebcfe -->
~~~javascript
'use strict';

const { randomUUID } = require('node:crypto');
const { BoardError, withBoardLock, inspectBoard, guardedOverwrite,
  listBackups,loadBackup,validateSnapshot } = require('./board-guard.cjs');
const { prepareRebuild } = require('./board-rebuild.cjs');
const BOARD_READ = 'board:whiteboard:node:read';
const BOARD_CREATE = 'board:whiteboard:node:create';
const BOARD_UPDATE = 'board:whiteboard:node:update';
const SEARCH_SCOPE = 'search:docs:read';
const SEARCH_URL = '/open-apis/search/v2/doc_wiki/search';
const domain = 'https://open.feishu.cn';

class Notice extends Error {}
function check(condition, message) {
  if (!condition) throw new Notice(message);
}
function reply(payload, error = false) {
  return { ...(error ? { isError:true } : {}), content:[{ type:'text', text:JSON.stringify(payload) }] };
}
function missing(granted, required) {
  const names = new Set(Array.isArray(granted) ? granted : []);
  return required.filter(s => !names.has(s));
}

// 绝不重试写请求，不跟随跳转，不向客户端转发底层错误、访问令牌或请求头。
async function request(fetchImpl, token, url, method, body, timeout=60000) {
  const headers = { Authorization:'Bearer ' + token };
  const options = { method, headers, redirect:'error', signal:AbortSignal.timeout(timeout) };
  if (method === 'GET') headers['Cache-Control'] = 'no-cache';
  if (body instanceof FormData) options.body = body;
  else if (body !== undefined) {
    headers['Content-Type'] = 'application/json; charset=utf-8';
    options.body = JSON.stringify(body);
  }
  let response, result;
  try {
    response = await fetchImpl(domain + url, options);
    result = await response.json();
  } catch {
    if (url === SEARCH_URL) throw new Notice('飞书联合搜索请求失败，请稍后重试。');
    throw new Notice(method === 'GET' ? '画板读取失败，未执行覆盖。' : '请求结果未知，请先回读确认，避免重复写入。');
  }
  const code = Number.isSafeInteger(result?.code) ? result.code : null;
  if (url === SEARCH_URL) {
    check(response.ok && code === 0, '飞书联合搜索失败。HTTP ' + response.status +
      '，业务码 ' + (code ?? '未知') + '。请检查搜索条件、企业用户身份和 ' + SEARCH_SCOPE + ' 权限。');
    check(result.data && typeof result.data === 'object' && !Array.isArray(result.data),
      '飞书未返回有效的联合搜索数据。');
  }
  check(response.ok && code === 0, '飞书未确认成功。HTTP ' + response.status +
    '，业务码 ' + (code ?? '未知') + '。请核对目标、用户权限与参数，先回读再重试。');
  return result.data ?? {};
}

function searchResults(result, includeSummary) {
  // 空结果可能不包含 res_units。只提取定位文档所需的字段，不返回所有者和编辑者信息。
  const rows = result.res_units ?? (result.total === 0 ? [] : null);
  check(Array.isArray(rows) && rows.every(v => v && typeof v === 'object'),
    '飞书搜索结果格式异常。');
  const clean = v => typeof v === 'string' ? v.replace(/<\/?(?:hb?|em)>/gi,'') : '';
  const items = rows.map(row => {
    const meta = row.result_meta || {};
    const item = {
      title:clean(row.title_highlighted || row.title || meta.title),
      entity_type:row.entity_type, doc_type:meta.doc_types, token:meta.token, url:meta.url
    };
    if (includeSummary) item.summary = clean(row.summary_highlighted || row.summary);
    return item;
  });
  return { total:result.total ?? items.length, has_more:result.has_more === true,
    ...(result.has_more && result.page_token ? {page_token:result.page_token} : {}), items };
}

function registerEnterpriseTools(server, { fromCli, grant, token, fetchImpl, boardStateDir }) {
  const { z } = fromCli('zod');
  const { AllToolsZh } = fromCli('./mcp-tool/tools/index.js');
  const identifier = z.string().regex(/^[A-Za-z0-9_-]{1,128}$/);
  const writeOptions = {
    dry_run:z.boolean().default(true).describe('默认预览。只有明确获准实际操作后才传 false。'),
    useUAT:z.literal(true).optional().describe('仅支持企业用户身份')
  };

  // Search v2 通过 POST 传递查询条件，仅访问固定的只读搜索端点。
  server.registerTool('search_v2_docWiki_search', {
    description:'按企业用户身份联合搜索飞书云空间和知识库。查找云文档或不确定所在位置时优先使用。支持仅搜标题、限定来源和分页。返回标题、来源、类型、资源标识和链接。',
    inputSchema:z.strictObject({
      data:z.strictObject({
        query:z.string().trim().min(1).refine(v => Array.from(v).length <= 30, '搜索词最多 30 个字符。')
          .describe('关键词或文档标题，1 至 30 个字符'),
        source:z.enum(['all','doc','wiki']).default('all').describe('all 联合搜索，doc 仅云空间，wiki 仅知识库'),
        only_title:z.boolean().default(false).describe('仅匹配标题'),
        page_size:z.number().int().min(1).max(20).default(15),
        page_token:z.string().min(1).optional().describe('下一页标记，翻页时保留原搜索条件'),
        include_summary:z.boolean().default(false).describe('按需返回命中摘要')
      }),
      useUAT:z.literal(true).optional().describe('仅支持企业用户身份')
    }),
    annotations:{readOnlyHint:true, destructiveHint:false, idempotentHint:true, openWorldHint:true}
  }, async ({data}) => {
    try {
      check(!missing(await grant(),[SEARCH_SCOPE]).length, '企业用户缺少 ' + SEARCH_SCOPE + ' 授权。');
      const user = await token();
      check(user?.token, '未取得有效的企业用户令牌，请检查企业版授权。');
      check(!missing(user.scopes,[SEARCH_SCOPE]).length, '当前企业用户缺少 ' + SEARCH_SCOPE + ' 授权。');
      const body = {query:data.query, page_size:data.page_size};
      if (data.page_token) body.page_token = data.page_token;
      const filter = data.only_title ? {only_title:true} : {};
      if (data.source !== 'wiki') body.doc_filter = filter;
      if (data.source !== 'doc') body.wiki_filter = filter;
      const result = await request(fetchImpl,user.token,SEARCH_URL,'POST',body);
      return reply(searchResults(result,data.include_summary));
    } catch (e) {
      return reply({error:e instanceof Notice ? e.message : '联合搜索失败，请检查企业用户授权及搜索参数。'},true);
    }
  });

  function register(name, description, shape, required, destructive, prepare) {
    server.registerTool(name, {
      description:description + ' 默认 dry_run=true。仅使用企业用户授权。',
      inputSchema:z.strictObject({ ...shape, ...writeOptions }),
      annotations:{ readOnlyHint:false, destructiveHint:destructive, idempotentHint:false, openWorldHint:true }
    }, async args => {
      try {
        const preview = args.dry_run !== false;
        const absent = missing(await grant(), required);
        if (!preview) check(!absent.length, '企业用户缺少授权 ' + absent.join('、') + '，未发送请求。');
        const plan = await prepare(args, preview);
        const details = { dry_run:preview, required_scopes:required, missing_scopes:absent, ...plan.summary };
        if (preview && (!plan.inspect || absent.length)) return reply(details);
        const user = await token();
        check(user?.token, '未取得当前企业用户令牌，请重新授权。');
        const lost = missing(user.scopes, required);
        check(!lost.length, '当前企业用户缺少授权 ' + lost.join('、') + '，已停止。');
        const submit = () => request(fetchImpl,user.token,plan.url,plan.method,plan.body(),
          plan.inspect ? 12000 : 60000);
        if (plan.inspect) {
          const read = () => request(fetchImpl,user.token,plan.url.split('?')[0],'GET',undefined,8000);
          if (preview) return reply({...details,expected_hash:plan.inspect(await read()),
            protection:{local_lock:true,encrypted_backup:true,pre_submit_recheck:true,readback:true}});
          return await withBoardLock(boardStateDir,plan.board,async()=>{
            const outcome = await guardedOverwrite({
              root:boardStateDir,board:plan.board,nodes:args.data.nodes,expectedHash:args.expected_hash,
              clientToken:plan.summary.client_token,read,submit
            });
            return reply({dry_run:false,...plan.summary,...outcome},outcome.status!=='verified');
          });
        }
        if (preview) return reply(details);
        // 追加也遵守同一画板的锁，不能插入另一个进程的覆盖检查和提交之间。
        const data = plan.board ? await withBoardLock(boardStateDir,plan.board,submit) : await submit();
        return reply({dry_run:false,...plan.summary,data});
      } catch (e) {
        return reply({ error:e instanceof Notice || e instanceof BoardError ? e.message : '企业用户校验或请求准备失败。请检查授权、目标与参数。' }, true);
      }
    });
  }

  const node = z.object({
    id:z.string().min(1).optional(),
    type:z.enum(['image','text_shape','group','composite_shape','svg','connector','table','life_line',
      'activation','section','table_uml','table_er','sticky_note','mind_map','paint','combined_fragment']),
    x:z.number().optional(), y:z.number().optional(), width:z.number().optional(), height:z.number().optional(),
    parent_id:z.string().optional()
  }).passthrough().describe('飞书画板原生节点。按类型提供 text、mind_map、image 等属性。');
  const boardSchema = {
    path:z.strictObject({ whiteboard_id:identifier.describe('画板块的 token') }),
    data:z.strictObject({ nodes:z.array(node).min(1) }),
    params:z.strictObject({ client_token:z.string().regex(/^[a-zA-Z0-9_-]{10,128}$/).optional() }).optional()
  };
  const boardUrl = args => '/open-apis/board/v1/whiteboards/' + args.path.whiteboard_id + '/nodes';
  const unique = nodes => {
    const ids = nodes.map(n => n.id).filter(Boolean);
    check(ids.length === new Set(ids).size, '画板节点 ID 有重复。');
  };
  function boardPlan(args, overwrite) {
    const nodes = args.data.nodes;
    unique(nodes);
    const client_token = args.params?.client_token ?? randomUUID();
    return {
      board:args.path.whiteboard_id, method:'POST', url:boardUrl(args) + '?client_token=' + client_token,
      body:() => ({ nodes, overwrite }),
      summary:{ overwrite, node_count:nodes.length, client_token }
    };
  }

  register('board_v1_whiteboardNode_create', '追加画板节点，包括思维导图和图片，保留原内容。',
    boardSchema, [BOARD_CREATE], false, args => boardPlan(args,false));

  register('board_v1_whiteboardNode_update',
    '整板覆盖更新，可能重建节点。保留所有 ID 和类型。预览只读并返回 expected_hash。正式提交需 confirm_overwrite=true，使用本机互斥锁、加密备份、提交前复核和写后回读。仅 status=verified 表示已核对成功，其余状态请人工核对，禁止盲目重试。',
    { ...boardSchema, expected_hash:z.string().regex(/^[a-f0-9]{64}$/).optional(), confirm_overwrite:z.boolean().optional() },
    [BOARD_READ, BOARD_CREATE, BOARD_UPDATE], true, (args, preview) => {
      const nodes = args.data.nodes;
      check(nodes.every(n => n.id), '整板更新需要所有节点 ID。');
      check(preview || (args.confirm_overwrite === true && args.expected_hash), '请先预览并明确确认整板覆盖。');
      const plan = boardPlan(args,true);
      plan.inspect = current => inspectBoard(plan.board,nodes,current);
      return plan;
    });

  // 恢复只允许从本机加密备份生成请求。拒绝传入任意 nodes，普通更新的同 ID 校验保持不变。
  const restoreScopes=[BOARD_READ,BOARD_CREATE,BOARD_UPDATE];
  server.registerTool('board_v1_whiteboardNode_restore',{
    description:'从同一画板的本机加密备份重建整板，可处理节点删除和 ID 重分配。默认 dry_run=true。不传 backup_path 时只列出可选择的备份路径。选定路径后先预览，核对当前独有的节点和覆盖风险。正式恢复须用户明确同意，并传回同一路径、expected_hash、confirm_restore=true 和 confirm_overwrite=true。内容已一致时跳过。包含互斥锁、操作前备份、二次核对和按内容及关系回读，禁止自动重试。',
    inputSchema:z.strictObject({
      path:boardSchema.path,params:boardSchema.params,...writeOptions,
      backup_path:z.string().min(1).max(2048).optional().describe('本机该画板的加密备份绝对路径，预览不传则列出候选'),
      expected_hash:z.string().regex(/^[a-f0-9]{64}$/).optional(),
      confirm_restore:z.boolean().optional(),confirm_overwrite:z.boolean().optional()
    }),
    annotations:{readOnlyHint:false,destructiveHint:true,idempotentHint:false,openWorldHint:true}
  },async args=>{
    try {
      const preview=args.dry_run!==false;
      check(preview||(args.backup_path&&args.expected_hash&&args.confirm_restore===true&&args.confirm_overwrite===true),
        '须先选择备份并预览，用户明确同意重建和整板覆盖后才可提交。');
      check(!missing(await grant(),restoreScopes).length,'企业用户缺少画板读取、新建或更新授权。');
      const user=await token();
      check(user?.token&&!missing(user.scopes,restoreScopes).length,'当前企业用户授权无效或不完整。');
      const board=args.path.whiteboard_id;
      const read=()=>request(fetchImpl,user.token,boardUrl(args),'GET',undefined,8000);
      const protection={local_lock:true,encrypted_backup:true,pre_submit_recheck:true,readback:true,
        same_board_only:true,verify_remapped_ids:true};
      if(!args.backup_path) {
        const current=validateSnapshot(await read(),true);
        const files=listBackups(boardStateDir,board);
        return reply({dry_run:true,status:'select_backup',backup_count:files.length,backup_paths:files,
          current_node_count:current.length,protection});
      }
      const source=await loadBackup(boardStateDir,board,args.backup_path);
      const rebuild=prepareRebuild(board,source);
      const client_token=args.params?.client_token??randomUUID();
      if(preview) {
        const current=await read();
        return reply({dry_run:true,status:'preview',protection,client_token,
          ...rebuild.summary(current),expected_hash:rebuild.inspect(current)});
      }
      return await withBoardLock(boardStateDir,board,async()=>{
        const outcome=await guardedOverwrite({
          root:boardStateDir,board,nodes:rebuild.nodes,rebuild,expectedHash:args.expected_hash,clientToken:client_token,read,
          submit:()=>request(fetchImpl,user.token,boardUrl(args)+'?client_token='+client_token,'POST',
            {nodes:rebuild.nodes,overwrite:true},12000)
        });
        return reply({dry_run:false,client_token,source_sha256:source.sha256,source_captured_at:source.captured_at,
          restore_node_count:rebuild.nodes.length,...outcome},!['verified','already_equivalent'].includes(outcome.status));
      });
    } catch(e) {
      return reply({error:e instanceof Notice||e instanceof BoardError ? e.message :
        '无法完成恢复校验，请检查此画板的加密备份及本机环境。'},true);
    }
  });

  // 使用安装版本的飞书字段、视图定义。路径及方法仅取自指定的四个接口。
  for (const [action, scope, description] of [
    ['appTableField.create','base:field:create','新增多维表格字段。'],
    ['appTableField.update','base:field:update','完整更新多维表格字段。先读取并保留原选项和属性，实际更新须 confirm_full_update=true。'],
    ['appTableView.create','base:view:write_only','新建多维表格视图。'],
    ['appTableView.patch','base:view:write_only','配置视图名称、筛选、隐藏字段或层级。']
  ]) {
    const name = 'bitable.v1.' + action;
    const native = AllToolsZh.find(t => t.name === name);
    const update = action === 'appTableField.update';
    const patch = action === 'appTableView.patch';
    const createField = action === 'appTableField.create';
    const keys = { app_token:identifier, table_id:identifier };
    if (update) keys.field_id = identifier;
    if (patch) keys.view_id = identifier;
    const source = patch ? native.schema.data.unwrap() : native.schema.data;
    let data = source.strict();
    if (source.shape.property) {
      data = data.extend({ property:source.shape.property.unwrap().strict().optional() });
    }
    const inputs = { path:z.strictObject(keys), data };
    if (update) inputs.confirm_full_update = z.boolean().optional();
    if (createField) inputs.params = z.strictObject({ client_token:z.uuidv4().optional() }).optional();

    register(name.replaceAll('.','_'), description, inputs, [scope], update || patch, (args, preview) => {
      const body = args.data;
      if (patch) check(body.view_name?.trim() || Object.keys(body.property || {}).length, '请提供视图配置。');
      if (createField || update) {
        check(body.field_name?.trim() && Number.isSafeInteger(body.type) && body.type > 0 && body.type !== 19,
          '请提供字段名称与可写的字段类型。');
      }
      if (body.view_name !== undefined) check(body.view_name.trim(), '视图名不能为空。');
      check(!update || preview || args.confirm_full_update === true, '请先核对完整字段定义并确认更新。');
      let url = native.path.replace(/:([a-z_]+)/g, (_, key) => args.path[key]);
      const summary = { operation:action };
      if (createField) {
        summary.client_token = args.params?.client_token ?? randomUUID();
        url += '?client_token=' + summary.client_token;
      }
      return { method:native.httpMethod, url, body:() => body, summary };
    });
  }
}
module.exports = { registerEnterpriseTools };
~~~
<!-- /feishu-src -->

### enterprise-image.cjs

<!-- feishu-src enterprise-image.cjs 1663bcab279f1ec3a9563742ffa9c978f13b4e020d8ec538c576537a4818bd76 -->
~~~javascript
'use strict';

const fs = require('node:fs/promises');
const path = require('node:path');
const maxSize = 20 * 1024 * 1024;

// 禁止 URL、UNC、设备路径、替代数据流和指向其它目标的链接。
function localPath(p) {
  if (process.platform!=='win32') return path.isAbsolute(p)&&!p.startsWith('//')&&!/[\x00-\x1f]/.test(p)
    && !p.split('/').some(x=>x==='..')&&!/^\/(proc|sys|dev)(\/|$)/.test(p);
  return /^[a-z]:[\\/]/i.test(p) && !/[:\x00-\x1f]/.test(p.slice(2)) &&
    !p.split(/[\\/]+/).some(s => /^(?:con|prn|aux|nul|com\d|lpt\d)(?:\.|$)/i.test(s) || /[ .]$/.test(s));
}
function imageType(bytes) {
  if (bytes.subarray(0,8).toString('hex') === '89504e470d0a1a0a') return 'png';
  if (bytes.subarray(0,3).toString('hex') === 'ffd8ff') return 'jpeg';
  if (/^GIF8[79]a$/.test(bytes.toString('latin1',0,6))) return 'gif';
  if (bytes.toString('latin1',0,4) === 'RIFF' && bytes.toString('latin1',8,12) === 'WEBP') return 'webp';
  if (bytes.toString('latin1',0,2) === 'BM') return 'bmp';
  return null;
}
async function readImage(filename) {
  if (!localPath(filename)) throw Error();
  const target = await fs.realpath(filename);
  if (!localPath(target) || (process.platform==='win32'?path.normalize(filename).toLowerCase() !== target.toLowerCase():path.normalize(filename)!==target)) throw Error();
  const name = path.basename(target);
  const extension = path.extname(name).slice(1).toLowerCase().replace(/^jpg$/, 'jpeg');
  if (!['png','jpeg','gif','webp','bmp'].includes(extension) || name.length > 250) throw Error();
  const fd = await fs.open(target, 'r');
  try {
    const stat = await fd.stat();
    if (!stat.isFile() || stat.size < 12 || stat.size > maxSize) throw Error();
    const bytes = Buffer.alloc(stat.size);
    for (let offset = 0; offset < bytes.length;) {
      const { bytesRead } = await fd.read(bytes, offset, bytes.length-offset, offset);
      if (!bytesRead) throw Error();
      offset += bytesRead;
    }
    if (imageType(bytes) !== extension || (await fd.stat()).size !== bytes.length) throw Error();
    return { name, type:'image/' + extension, bytes };
  } finally {
    await fd.close();
  }
}

function multipart(data, image) {
  const form = new FormData();
  form.set('file_name', image.name);
  form.set('parent_type', data.parent_type);
  form.set('parent_node', data.parent_node);
  form.set('size', String(image.bytes.length));
  if (data.extra) form.set('extra', JSON.stringify(data.extra));
  form.set('file', new Blob([image.bytes], { type:image.type }), image.name);
  return form;
}
module.exports = { readImage, multipart, localPath, imageType };
~~~
<!-- /feishu-src -->

### migration-tools.cjs

<!-- feishu-src migration-tools.cjs eaedb9a8833b3f4d7d250ec2715639ece2a5f90daee8ad15dfcb564f65a8f814 -->
~~~javascript
'use strict';
const {registry}=require('./migration-api.cjs');
const {registerDocs}=require('./migration-docs.cjs');
const {registerStructure}=require('./migration-structure.cjs');
const {registerMedia}=require('./migration-media.cjs');
function registerMigrationTools(server,deps){
  const api=registry(server,deps);
  registerDocs(api);
  registerStructure(api);
  registerMedia(api);
}
module.exports={registerMigrationTools};
~~~
<!-- /feishu-src -->

### migration-api.cjs

<!-- feishu-src migration-api.cjs 88ab72cde33b1f2db241be852dcc924b9376b273d925cee039433c9211d5646a -->
~~~javascript
'use strict';
const {createHash,randomUUID}=require('node:crypto');
const {setTimeout:sleep}=require('node:timers/promises');
const {enterprise}=require('./profiles.json');
const origin='https://open.feishu.cn';
const ID=/^[A-Za-z0-9_-]{1,128}$/;
const HEX=/^[0-9a-f]{64}$/;
class Failure extends Error {
  constructor(status,details={}) {super(status);this.details=details;}
}
function requireThat(ok,reason,details) { if(!ok)throw new Failure(reason,details); }
function checkId(id) {requireThat(typeof id==='string'&&ID.test(id),'invalid_resource_identifier');return id;}
const sha=bytes=>createHash('sha256').update(bytes).digest('hex');
const fingerprint=value=>sha(JSON.stringify(value,(_k,v)=>v&&typeof v==='object'&&!Array.isArray(v)?
  Object.fromEntries(Object.keys(v).sort().map(k=>[k,v[k]])):v));
const same=(a,b)=>fingerprint(a)===fingerprint(b);
function absent(granted,scopes) {
  const approved=new Set(Array.isArray(granted)?granted:[]);
  return scopes.filter(s=>!approved.has(s));
}
const scopes={
  document:['docx:document:readonly','docx:document:write_only'],
  remove_blocks:['docx:document:readonly','docx:document'],
  convert:['docx:document.block:convert'],
  embedded_base:['docx:document:readonly','docx:document:write_only','base:table:read'],
  new_app:['base:app:create'], new_table:['base:table:create'],base_metadata:['base:app:read'],
  design:['base:field:read','base:field:create','base:field:update','base:view:read','base:view:write_only'],
  records:['base:record:read','base:record:retrieve','base:record:create','base:record:update'],
  attachments:['docs:document.media:upload','docs:document.media:download'],
  file_download:['drive:file:download'],board:['board:whiteboard:node:read','board:whiteboard:node:create','board:whiteboard:node:update'],
  wiki:['wiki:node:read','wiki:node:retrieve','wiki:node:create','wiki:node:update'],
  archive:['wiki:node:read','wiki:node:retrieve','wiki:node:move'], copy:['wiki:node:copy'],
  access:['docs:permission.member:auth','docs:permission.member:retrieve','docs:permission.setting:read'],
  comments:['docs:document.comment:read']
};
function report(granted){
  const missing=absent(granted,enterprise.scopes);
  return {version:enterprise.version,profile:enterprise.name,expected_tools:enterprise.expected.length,
    requested_scopes:enterprise.scopes.length,missing_scopes:missing,
    missing_by_operation:Object.fromEntries(Object.entries(scopes).map(([k,s])=>[k,absent(granted,s)])),
    next:missing.length?'核对企业应用已批准和已发布的用户权限，再由本人运行 login enterprise。':'用目标对象检查阅读、编辑、复制和下载权限。',
    limits:['仅核对本机已记录的用户授权，不能证明当前令牌、目标权限或宿主过滤情况。',
      '移动仅限知识空间内或跨知识空间。桌面和窄屏实显、同事实际阅读须独立验证。']};
}
function rpcResult(data,error=false){return {content:[{type:'text',text:JSON.stringify(data)}],...(error?{isError:true}:{})};}
function validatePlan(args,plan,requiredConfirm){
  const hash=fingerprint(plan);
  if(args.dry_run===false){
    requireThat(args.expected_hash===hash,'preview_required_or_target_changed');
    for(const field of requiredConfirm||[])requireThat(args[field]===true,'confirmation_required',{field});
  }
  return hash;
}
function responseFailure(res,code,write){
  const raw=res?.headers?.get('x-tt-logid')||res?.headers?.get('x-request-id');
  const details={http_status:res?.status,code:Number.isSafeInteger(code)?code:undefined,
    log_id:typeof raw==='string'&&ID.test(raw)?raw:undefined};
  const reason=code===99991679?'user_scope_missing':code===99991672?'app_scope_missing':
    res?.status===403?'permission_denied':(res?.status===429||code===99991400)?'rate_limited':
    write&&(!res||res.status>=500||!Number.isSafeInteger(code))?'submission_unconfirmed':'request_failed';
  throw new Failure(reason,details);
}
// One context per call. Never re-send a mutating request on transport or readback failure.
function context(deps,required){
  let access,deadline=0;
  const progress={};
  const now=()=>Date.now();
  const nextWrite={};
  async function request(route,method='GET',data,binary=false){
    requireThat(/^\/open-apis\/(docx|drive|bitable|wiki|board)\/v[12]\//.test(route)&&!route.includes('..'),'invalid_endpoint');
    const write=method!=='GET';
    const group=route.startsWith('/open-apis/docx/')?'doc':route.startsWith('/open-apis/drive/')?'media':null;
    if(write&&group){
      const left=(nextWrite[group]||0)-now();
      if(left>0)await sleep(left);
      nextWrite[group]=now()+(group==='doc'?350:220);
    }
    if(!access||now()>deadline){
      access=await deps.token();
      const missing=absent(access?.scopes,required);
      requireThat(access?.token&&!missing.length,'user_scope_missing',{missing_scopes:missing});
      deadline=now()+240000;
    }
    const opt={method,headers:{Authorization:'Bearer '+access.token},redirect:'error',signal:AbortSignal.timeout(binary?240000:90000)};
    if(data instanceof FormData)opt.body=data;
    else if(data!==undefined){opt.body=JSON.stringify(data);opt.headers['Content-Type']='application/json; charset=utf-8';}
    else opt.headers['Cache-Control']='no-cache';
    let res,parsed;
    if(write)progress.write_started=true;
    try {
      res=await deps.fetchImpl(origin+route,opt);
      if(binary&&res.status===200)return res;
      parsed=await res.json();
    }catch{responseFailure(res,undefined,write);}
    if(!res.ok||parsed?.code!==0)responseFailure(res,parsed?.code,write);
    return parsed.data??{};
  }
  async function pages(route,key='items',size=500){
    const items=[],seen=new Set();let cursor;
    do {
      const query=new URLSearchParams({page_size:String(size)});
      if(cursor)query.set('page_token',cursor);
      const result=await request(route+(route.includes('?')?'&':'?')+query);
      requireThat(Array.isArray(result[key]),'invalid_page');
      items.push(...result[key]);
      if(!result.has_more)return items;
      cursor=result.page_token;
      requireThat(typeof cursor==='string'&&cursor.length>0&&!seen.has(cursor),'invalid_pagination');
      seen.add(cursor);
    }while(cursor);
    throw new Failure('incomplete_pagination');
  }
  return {request,pages,progress,stateDir:deps.stateDir,uuid:randomUUID};
}
function registry(server,deps){
  const {z}=deps.fromCli('zod');
  const id=z.string().regex(ID),hash=z.string().regex(HEX);
  const useUAT=z.literal(true).optional().describe('仅使用企业用户身份');
  const guarded={dry_run:z.boolean().default(true),expected_hash:hash.optional().describe('预览返回的请求与现场摘要')};
  function tool(name,description,fields,required,handler,opts={}){
    const write=!!fields.dry_run;
    server.registerTool(name,{
      description:description+(write?' 默认仅预览。实际提交需明确获准，传 dry_run=false。':''),
      inputSchema:z.strictObject({...fields,useUAT}),
      annotations:{readOnlyHint:!write&&!opts.localWrite,destructiveHint:!!opts.destructive,idempotentHint:!write&&!opts.localWrite,openWorldHint:!opts.localOnly}
    },async args=>{
      const ctx=context(deps,required);
      try {
        const grant=await deps.grant();
        const missing=absent(grant,required);
        if(missing.length)throw new Failure('user_scope_missing',{missing_scopes:missing});
        const {imageContent,...value}=await handler(ctx,args,grant);
        const result=rpcResult({...value,...(write?{dry_run:args.dry_run!==false}:{})});
        if(imageContent)result.content.push(imageContent);
        return result;
      } catch(e) {
        const action=ctx.progress.write_started?'先回读当前对象，确认已有结果后接续。禁止盲重试。':'核对参数、用户授权和目标资源权限。';
        return rpcResult({error:e instanceof Failure?e.message:'operation_failed',
          ...(e instanceof Failure?e.details:{}),required_scopes:required,progress:ctx.progress,next:action},true);
      }
    });
  }
  tool('migration_v1_capabilities','只读检查企业 MCP 包版本、本人记录的用户授权与各移植步骤所缺范围。不能代替目标权限和真实显示检查。',{},[],async(_c,_a,grant)=>report(grant),{localOnly:true});
  return {z,id,hash,guarded,tool};
}
module.exports={Failure,requireThat,checkId,sha,fingerprint,same,validatePlan,registry,scopes,responseFailure,report};
~~~
<!-- /feishu-src -->

### migration-docs.cjs

<!-- feishu-src migration-docs.cjs e6dbfc56b1056d13e679e1f3fa1d11fe000dc565a61a2d6720a45ba0deb2556a -->
~~~javascript
'use strict';
const path=require('node:path');
const fs=require('node:fs/promises');
const {runBackup}=require('./board-guard.cjs');
const {Failure,requireThat:check,checkId,sha,validatePlan,same,scopes}=require('./migration-api.cjs');
const docRoot=id=>'/open-apis/docx/v1/documents/'+checkId(id);
const blockUrl=p=>docRoot(p.document_id)+'/blocks/'+checkId(p.block_id);
const byRev=rev=>'?document_revision_id='+rev;
const query=(rev,token)=>byRev(rev)+'&client_token='+token;
async function revision(ctx,id){
  const {document}=await ctx.request(docRoot(id));
  check(document?.document_id===id&&Number.isSafeInteger(document.revision_id)&&document.revision_id>0,'invalid_document_revision');
  return document.revision_id;
}
async function block(ctx,p,rev){
  const {block}=await ctx.request(blockUrl(p)+byRev(rev));
  check(block?.block_id===p.block_id&&Number.isInteger(block.block_type),'invalid_block');
  return block;
}
function childIds(b){
  const ids=b.children??[];
  check(Array.isArray(ids)&&new Set(ids).size===ids.length,'invalid_child_list');
  return ids.map(checkId);
}
async function tree(ctx,id,rev){
  const blocks=await ctx.pages(docRoot(id)+'/blocks'+byRev(rev));
  const byId=new Map(blocks.map(b=>[checkId(b.block_id),b]));
  check(byId.size===blocks.length&&byId.get(id)?.block_type===1,'invalid_document_tree');
  for(const b of blocks)for(const c of childIds(b))check(byId.has(c),'missing_child_block');
  check(await revision(ctx,id)===rev,'document_changed');
  return {blocks,byId};
}
async function archiveFile(ctx,id,uuid,create){
  const dir=path.join(ctx.stateDir,'DocBackups');
  if(create)await fs.mkdir(dir,{recursive:true,mode:0o700});
  const st=await fs.lstat(dir);
  check(st.isDirectory()&&!st.isSymbolicLink(),'unsafe_backup_directory');
  return path.join(dir,sha(id)+'-'+uuid+'.json.sealed');
}
async function snapshot(ctx,id,rev){
  const {blocks,byId}=await tree(ctx,id,rev);
  const backup_id=ctx.uuid();
  const file=await archiveFile(ctx,id,backup_id,true);
  const bytes=Buffer.from(JSON.stringify({format:'feishu-docx-v1',document_id:id,document_revision_id:rev,
    captured_at:new Date().toISOString(),blocks}));
  try{
    check(bytes.length<=64*1024*1024,'snapshot_too_large');
    const hash=sha(bytes);
    const saved=await runBackup(file,bytes,'document');
    check(saved.toString().trim()===hash,'snapshot_verification_failed');
    const verify=await runBackup(file,null,'document');
    try{check(sha(verify)===hash,'snapshot_verification_failed');}finally{verify.fill(0);}
    return {byId,receipt:{backup_id,document_id:id,document_revision_id:rev,blocks:blocks.length,sha256:hash}};
  }catch(e){if(e instanceof Failure)throw e;throw new Failure('snapshot_not_verified');}
  finally{bytes.fill(0);}
}
async function snapshotTool(ctx,{path:p,backup_id,offset,count}){
  const id=p.document_id;
  if(!backup_id)return (await snapshot(ctx,id,await revision(ctx,id))).receipt;
  const file=await archiveFile(ctx,id,backup_id,false);
  const stat=await fs.lstat(file);
  check(stat.isFile()&&!stat.isSymbolicLink()&&stat.nlink===1&&stat.size<=66*1024*1024,'invalid_snapshot');
  const bytes=await runBackup(file,null,'document');
  try{
    const obj=JSON.parse(bytes);
    check(obj.document_id===id&&obj.format==='feishu-docx-v1','wrong_document');
    return {backup_id,document_revision_id:obj.document_revision_id,sha256:sha(bytes),captured_at:obj.captured_at,
      total:obj.blocks.length,offset,has_more:offset+count<obj.blocks.length,items:obj.blocks.slice(offset,offset+count)};
  }finally{bytes.fill(0);}
}
async function remove(ctx,args){
  const {path:p,data:{start_index:start,end_index:end}}=args;
  const rev=await revision(ctx,p.document_id);
  const parent=await block(ctx,p,rev);
  const ids=childIds(parent);
  check(start<end&&end<=ids.length,'invalid_half_open_interval');
  check(![24,31].includes(parent.block_type)&&!([19,25,32].includes(parent.block_type)&&end-start===ids.length),'unsupported_parent_or_all_children');
  const targets=ids.slice(start,end);
  const plan={path:p,data:args.data,document_revision_id:rev,block_ids:targets};
  const expected_hash=validatePlan(args,plan,['confirm_delete','backup_verified']);
  if(args.dry_run!==false)return {...plan,status:'preview',expected_hash};
  check(same(args.expected_block_ids||[],targets),'block_id_mismatch');
  const {byId,receipt}=await snapshot(ctx,p.document_id,rev);
  ctx.progress.snapshot=receipt;
  check(byId.has(p.block_id)&&same(childIds(byId.get(p.block_id)),ids)&&targets.every(x=>byId.has(x)),'snapshot_target_mismatch');
  check(same(childIds(await block(ctx,p,rev)),ids)&&await revision(ctx,p.document_id)===rev,'document_changed');
  const key=ctx.progress.client_token=ctx.uuid();
  const out=await ctx.request(blockUrl(p)+'/children/batch_delete'+query(rev,key),'DELETE',args.data);
  const latest=await revision(ctx,p.document_id);
  const remaining=childIds(await block(ctx,p,latest));
  check(latest>rev&&out.document_revision_id===latest&&same(remaining,ids.slice(0,start).concat(ids.slice(end))),
    'readback_mismatch',{document_revision_id:latest});
  return {status:'verified',snapshot:receipt,document_revision_id:latest,removed_block_ids:targets,client_token:key};
}
async function children(ctx,p,rev){
  const parent=await block(ctx,p,rev);
  const ids=childIds(parent);
  if(!ids.length)return [];
  const children=await ctx.pages(blockUrl(p)+'/children'+byRev(rev));
  check(same(children.map(b=>b.block_id),ids),'child_list_changed');
  return children;
}
async function ensureBase(ctx,args){
  const p=args.path;
  const rev=await revision(ctx,p.document_id);
  const nodes=await children(ctx,p,rev);
  const bases=nodes.filter(b=>b.block_type===18&&b.bitable&&!b.reference_base);
  let base;
  if(args.existing_block_id){
    base=bases.find(b=>b.block_id===args.existing_block_id);
    check(base,'requested_base_not_found');
  }else{
    check(bases.length<2,'select_existing_block',{candidates:bases.map(b=>b.block_id)});
    base=bases[0];
  }
  const index=args.index??nodes.length;
  const created=!base;
  if(!base){
    check(index<=nodes.length,'invalid_insert_index');
    const plan={path:p,index,document_revision_id:rev,children:[{block_type:18,bitable:{view_type:1}}]};
    const expected_hash=validatePlan(args,plan);
    if(args.dry_run!==false)return {status:'preview',...plan,expected_hash};
    check(await revision(ctx,p.document_id)===rev,'document_changed');
    const key=ctx.progress.client_token=ctx.uuid();
    const result=await ctx.request(blockUrl(p)+'/children'+query(rev,key),'POST',{index,children:plan.children});
    const newId=ctx.progress.block_id=checkId(result.children?.[0]?.block_id);
    const after=await revision(ctx,p.document_id);
    check(after>rev&&childIds(await block(ctx,p,after))[index]===newId,'base_position_mismatch');
    base=await block(ctx,{document_id:p.document_id,block_id:newId},after);
  }
  ctx.progress.block_id=base.block_id;
  const parts=/^([a-zA-Z0-9]+)_(tbl[a-zA-Z0-9]+)$/.exec(base.bitable?.token||'');
  check(base.block_type===18&&!base.reference_base&&parts,'not_a_native_embedded_base');
  const [,app_token,table_id]=parts;
  const tables=await ctx.pages('/open-apis/bitable/v1/apps/'+app_token+'/tables','items',100);
  check(tables.some(t=>t.table_id===table_id),'base_not_readable_yet',{app_token,table_id});
  return {status:created?'verified':'reused',block_id:base.block_id,app_token,table_id,view_type:base.bitable.view_type};
}
function registerDocs({z,id,hash,tool,guarded}){
  const path=z.strictObject({document_id:id,block_id:id});
  const offset=z.number().int().min(0);
  tool('docx_v1_document_snapshot','按固定版本分页保存并校验本机加密正文快照。传 backup_id 分页取回本篇原始块。仅保存块和引用，不含素材、画板内容、评论或历史版本。',
    {path:z.strictObject({document_id:id}),backup_id:z.uuidv4().optional(),offset:offset.default(0),count:z.number().int().min(1).max(100).default(25)},
    [scopes.document[0]],snapshotTool,{localWrite:true});
  tool('docx_v1_documentBlockChildren_batchDelete','移除父块的连续子块，索引从 0 起、左闭右开。先核实独有内容、原件与可恢复备份，获准后传预览的 expected_hash、block_ids 作为 expected_block_ids 和两个确认。提交前另存加密快照并复核，按实际版本删除后回读。',
    {path,data:z.strictObject({start_index:offset,end_index:z.number().int().positive()}),...guarded,expected_block_ids:z.array(id).min(1).optional(),
      confirm_delete:z.boolean().optional(),backup_verified:z.boolean().optional()},scopes.remove_blocks,remove,{destructive:true});
  tool('docx_v1_documentBitable_ensure','在指定父块查找并复用原生内嵌多维表格。没有才按 index 创建 18 号块并核对数据表。多张时用 existing_block_id 选择。回读未就绪先重查，不能以独立表代替。',
    {path,index:offset.optional(),existing_block_id:id.optional(),...guarded},scopes.embedded_base,ensureBase);
}
module.exports={registerDocs,docRoot,blockUrl,byRev,query,revision,block,childIds,tree};
~~~
<!-- /feishu-src -->

### migration-structure.cjs

<!-- feishu-src migration-structure.cjs 37761f5f752e3e0e48195abbb7266417476de3d79708d54436851c0c5cec5162 -->
~~~javascript
'use strict';
const {requireThat:check,checkId,same,validatePlan,scopes}=require('./migration-api.cjs');
const {blockUrl,query,revision,block,childIds,tree}=require('./migration-docs.cjs');

function makeTable(rows,header){
  const width=rows[0].length;
  check(rows.every(row=>row.length===width),'ragged_table');
  check(1+2*width*rows.length<=1000,'use_smaller_table_or_append_rows');
  const root={block_type:31,block_id:'tblroot',table:{property:{row_size:rows.length,column_size:width,header_row:header}},children:[]};
  const descendants=[root];
  for(const [i,val] of rows.flat().entries()){
    const cell='c'+i,text='p'+i;
    const item=typeof val==='string'?{text:val}:val;
    const run={content:item.text};
    if(item.link){
      let parsed;try{parsed=new URL(item.link);}catch{}
      check(parsed&&['https:','http:'].includes(parsed.protocol)&&!parsed.username&&!parsed.password&&item.text.length,'invalid_cell_link');
      run.text_element_style={link:{url:encodeURIComponent(item.link)}};
    }
    root.children.push(cell);
    descendants.push({block_type:32,block_id:cell,table_cell:{},children:[text]},
      {block_type:2,block_id:text,text:{elements:[{text_run:run}]},children:[]});
  }
  return {children_id:[root.block_id],descendants};
}
function verifyTable(byId,tableId,rows){
  const t=byId.get(tableId);
  const cols=rows[0].length;
  check(t?.block_type===31&&t.table?.property?.row_size===rows.length&&t.table.property.column_size===cols,'table_shape_mismatch');
  const cells=t.table.cells??childIds(t);
  check(Array.isArray(cells)&&cells.length===cols*rows.length&&new Set(cells).size===cells.length,'table_cells_mismatch');
  const bad=[];
  for(const [i,item] of rows.flat().entries()){
    const target=typeof item==='string'?{text:item}:item;
    const cell=byId.get(cells[i]);
    const lines=cell?.block_type===32?childIds(cell).map(id=>byId.get(id)):[];
    const runs=lines[0]?.text?.elements??[];
    const text=runs.map(x=>x.text_run?.content??'').join('');
    const links=runs.every(x=>{
      const link=x.text_run?.text_element_style?.link?.url;
      return x.text_run&&(link===target.link||!!target.link&&link===encodeURIComponent(target.link));
    });
    if(lines.length!==1||lines[0]?.block_type!==2||text!==target.text||!links)bad.push([Math.floor(i/cols),i%cols]);
  }
  check(!bad.length,'table_readback_mismatch',{failed_cells:bad});
}
async function createTable(ctx,args){
  const {path:p,data:{rows,index,header_row}}=args;
  const body={index,...makeTable(rows,header_row)};
  const rev=await revision(ctx,p.document_id);
  const ids=childIds(await block(ctx,p,rev));
  check(index<=ids.length,'invalid_insert_index');
  const expected_hash=validatePlan(args,{path:p,body,rev,ids});
  const summary={rows:rows.length,columns:rows[0].length,cells:rows.length*rows[0].length,index};
  if(args.dry_run!==false)return {status:'preview',...summary,document_revision_id:rev,expected_hash};
  check(await revision(ctx,p.document_id)===rev,'document_changed');
  const key=ctx.progress.client_token=ctx.uuid();
  const result=await ctx.request(blockUrl(p)+'/descendant'+query(rev,key),'POST',body);
  const newId=ctx.progress.table_block_id=checkId(result.block_id_relations?.find(r=>r.temporary_block_id==='tblroot')?.block_id??result.children?.[0]?.block_id);
  const after=await revision(ctx,p.document_id);
  check(after>rev,'table_revision_unchanged');
  const {byId}=await tree(ctx,p.document_id,after);
  check(childIds(byId.get(p.block_id))[index]===newId,'table_position_mismatch');
  verifyTable(byId,newId,rows);
  return {status:'verified',...summary,block_id:newId,document_revision_id:after,source_removed:false};
}
const wikiRoot='/open-apis/wiki/v2/spaces/';
async function getNode(ctx,id){
  const {node:n}=await ctx.request(wikiRoot+'get_node?token='+checkId(id)+'&obj_type=wiki');
  check(n?.node_token===id&&n.obj_token&&n.space_id&&typeof n.has_child==='boolean','invalid_wiki_node');
  return n;
}
function nodeSummary(n){
  const {node_token,space_id,parent_node_token='',obj_token,obj_type,title,has_child,obj_edit_time}=n;
  return {node_token,space_id,parent_node_token,obj_token,obj_type,title,has_child,obj_edit_time};
}
async function subtree(ctx,from,dest){
  const queue=[from],seen=new Set();
  for(const n of queue){
    check(!seen.has(n.node_token)&&n.node_token!==dest&&n.space_id===from.space_id,'invalid_or_nested_destination');
    seen.add(n.node_token);
    if(n.has_child){
      const children=await ctx.pages(wikiRoot+checkId(n.space_id)+'/nodes?parent_node_token='+checkId(n.node_token),'items',50);
      check(children.length&&children.every(c=>c.parent_node_token===n.node_token&&typeof c.has_child==='boolean'),'incomplete_subtree');
      queue.push(...children);
    }
  }
  return queue.map(nodeSummary);
}
async function moveNode(ctx,args){
  const {path:p,data:d}=args;
  const from=await getNode(ctx,p.node_token);
  check(from.space_id===p.space_id,'source_space_changed');
  const target=await getNode(ctx,d.target_parent_token);
  check(d.target_space_id===target.space_id&&target.node_type!=='shortcut','invalid_destination');
  check(from.node_token!==target.node_token,'invalid_destination');
  if(from.parent_node_token===target.node_token)return {status:'already_there',node_token:from.node_token};
  const moved=await subtree(ctx,from,target.node_token);
  const confirmations=['confirm_move','backup_verified'];
  if(moved.length>1)confirmations.push('confirm_subtree');
  if(from.space_id!==target.space_id)confirmations.push('confirm_cross_space');
  const plan={source:nodeSummary(from),target:nodeSummary(target),moved};
  const expected_hash=validatePlan(args,plan,confirmations);
  if(args.dry_run!==false)return {status:'preview',expected_hash,...plan,confirmations};
  check(same(plan.source,nodeSummary(await getNode(ctx,p.node_token)))&&same(plan.target,nodeSummary(await getNode(ctx,target.node_token))),'wiki_node_changed');
  const dest=wikiRoot+p.space_id+'/nodes/'+p.node_token+'/move';
  const result=await ctx.request(dest,'POST',d);
  const nodeId=ctx.progress.node_token=checkId(result.node?.node_token??p.node_token);
  const final=await getNode(ctx,nodeId);
  check(final.space_id===target.space_id&&final.parent_node_token===target.node_token&&final.obj_token===from.obj_token,'move_readback_mismatch');
  const after=await subtree(ctx,final,'');
  const edges=rows=>rows.map((n,i)=>[n.obj_token,n.obj_type,i?rows.find(r=>r.node_token===n.parent_node_token)?.obj_token:'root']).sort();
  check(same(edges(after),edges(moved)),'move_subtree_mismatch');
  return {status:'verified',node:nodeSummary(final),previous_parent:from.parent_node_token??'',previous_space:from.space_id,moved_count:after.length};
}
function registerStructure({z,id,tool,guarded}){
  const text=z.string().max(10000);
  const cell=z.union([text,z.strictObject({text,link:z.string().min(1).max(4096).optional()})]);
  tool('docx_v1_documentTable_create','在指定父块的 index 位置插入原生表格。rows 为矩形二维数组，单元格可为文本或 {text,link}。每次最多 499 格。提交后逐格回读，保留源代码块。',
    {path:z.strictObject({document_id:id,block_id:id}),...guarded,data:z.strictObject({index:z.number().int().min(0),
      header_row:z.boolean().default(true),rows:z.array(z.array(cell).min(1).max(499)).min(1).max(499)})},scopes.document,createTable);
  tool('wiki_v2_spaceNode_move','将节点及子树移动到明确获准的知识库父节点，不是移出知识库。先核对来源、归档位置、子页与继承权限。正式执行需回传 expected_hash 及预览列出的全部确认。',
    {path:z.strictObject({space_id:id,node_token:id}),data:z.strictObject({target_space_id:id,target_parent_token:id}),...guarded,
      confirm_move:z.boolean().optional(),backup_verified:z.boolean().optional(),confirm_subtree:z.boolean().optional(),
      confirm_cross_space:z.boolean().optional()},scopes.archive,moveNode,{destructive:true});
}
module.exports={registerStructure};
~~~
<!-- /feishu-src -->

### migration-media.cjs

<!-- feishu-src migration-media.cjs 407826bb84e93c39dfe041d7aa13ed7aabf790468686e4b82d539ff045148aba -->
~~~javascript
'use strict';
const path=require('node:path');
const fs=require('node:fs/promises');
const {createHash}=require('node:crypto');
const {readImage,multipart,localPath,imageType}=require('./enterprise-image.cjs');
const {requireThat:check,checkId,sha,Failure,validatePlan,scopes}=require('./migration-api.cjs');
const {blockUrl,query,revision,block,childIds}=require('./migration-docs.cjs');
const media='/open-apis/drive/v1/medias/';
const MiB=1024*1024;
const direct=20*MiB;
const formats=new Set(('pdf html htm doc docx ppt pptx xls xlsx odt ods odp rtf csv tsv txt md zip 7z gz tar rar '+
  'mp4 mov webm m4v avi mp3 m4a ogg wav flac gif png jpg jpeg webp bmp svg tif tiff '+
  'qs rds rdata h5 h5ad parquet feather npy npz obj glb gltf stl xmind').split(' '));
const mime={pdf:'application/pdf',html:'text/html',htm:'text/html',zip:'application/zip',mp4:'video/mp4',mov:'video/quicktime',
  webm:'video/webm',mp3:'audio/mpeg',csv:'text/csv',tsv:'text/tab-separated-values',txt:'text/plain',md:'text/markdown',
  docx:'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
  pptx:'application/vnd.openxmlformats-officedocument.presentationml.presentation',
  xlsx:'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'};
async function readPart(fd,offset,size){
  const bytes=Buffer.alloc(size);
  for(let i=0;i<size;){
    const {bytesRead}=await fd.read(bytes,i,size-i,offset+i);
    check(bytesRead>0,'local_file_changed');i+=bytesRead;
  }
  return bytes;
}
function validHeader(name,buf){
  if(name==='pdf')return buf.includes(Buffer.from('%PDF-'));
  if(['zip','docx','pptx','xlsx','odt','ods','odp'].includes(name))return buf[0]===0x50&&buf[1]===0x4b;
  if(['htm','html'].includes(name))return /<(!doctype\s+html|html|head|body|meta|script|div|title|style|svg|main|article|section|p|table)\b/i.test(buf.toString());
  if(['png','jpeg','jpg','gif','webp','bmp'].includes(name))return imageType(buf)===(name==='jpg'?'jpeg':name);
  return true;
}
async function withSource(filename,isImage,fn){
  check(localPath(filename)&&!filename.split(/[\\/]/).some(s=>s.startsWith('.')||/^(?:FeishuAgentKit|node_modules)$/i.test(s)),'local_absolute_file_required');
  const ext=path.extname(filename).slice(1).toLowerCase();
  const name=path.basename(filename);
  check(formats.has(ext)&&name.length<=250&&!/(?:^|[_. -])(credentials?|secrets?|passwords?|tokens?|private[-_]key|grant)(?:[_. -]|$)/i.test(name),'file_not_approved');
  if(isImage){
    const image=await readImage(filename).catch(()=>{throw new Failure('invalid_image_or_exceeds_20_MiB');});
    return fn({...image,size:image.bytes.length,sha256:sha(image.bytes),image:true});
  }
  const real=await fs.realpath(filename);
  const canonical=p=>process.platform==='win32'?path.normalize(p).toLowerCase():path.normalize(p);
  const st=await fs.lstat(filename);
  check(localPath(real)&&canonical(real)===canonical(filename)&&st.isFile()&&!st.isSymbolicLink()&&st.nlink===1,'local_regular_file_required');
  const fd=await fs.open(real,'r');
  try{
    const stat=await fd.stat();
    check(stat.isFile()&&stat.ino===st.ino&&stat.size>0&&Number.isSafeInteger(stat.size),'invalid_local_file');
    const size=stat.size;
    const head=await readPart(fd,0,Math.min(8192,size));
    check(validHeader(ext,head),'file_header_mismatch');
    const hash=createHash('sha256');
    for(let offset=0;offset<size;offset+=4*MiB)hash.update(await readPart(fd,offset,Math.min(4*MiB,size-offset)));
    const picture=imageType(head);
    const type=mime[ext]||(picture?'image/'+picture:'application/octet-stream');
    return await fn({fd,name,size,type,sha256:hash.digest('hex'),image:!!picture});
  }finally{await fd.close();}
}
const summary=s=>({file_name:s.name,size:s.size,mime:s.type,sha256:s.sha256,transfer:s.size>direct?'chunked':'single'});
async function upload(ctx,data,source){
  const {name,size,type}=source;
  let result;
  if(size<=direct){
    const bytes=source.bytes||await readPart(source.fd,0,size);
    check(sha(bytes)===source.sha256&&(source.bytes||(await source.fd.stat()).size===size),'local_file_changed');
    result=await ctx.request(media+'upload_all','POST',multipart(data,{name,type,bytes}));
  }else{
    const body={file_name:name,parent_type:data.parent_type,parent_node:data.parent_node,size};
    if(data.extra)body.extra=JSON.stringify(data.extra);
    const {upload_id,block_size,block_num}=await ctx.request(media+'upload_prepare','POST',body);
    check(typeof upload_id==='string'&&upload_id&&Number.isSafeInteger(block_size)&&block_size>0&&block_size<=direct&&
      Number.isSafeInteger(block_num)&&block_num===Math.ceil(size/block_size),'invalid_upload_plan');
    const hash=createHash('sha256');
    for(let seq=0;seq<block_num;seq++){
      const bytes=await readPart(source.fd,seq*block_size,Math.min(block_size,size-seq*block_size));
      hash.update(bytes);
      const form=new FormData();
      form.set('upload_id',upload_id);form.set('seq',String(seq));form.set('size',String(bytes.length));
      form.set('file',new Blob([bytes],{type:'application/octet-stream'}),'part');
      await ctx.request(media+'upload_part','POST',form);
      ctx.progress.completed_parts=seq+1;
    }
    check((await source.fd.stat()).size===size&&hash.digest('hex')===source.sha256,'local_file_changed');
    result=await ctx.request(media+'upload_finish','POST',{upload_id,block_num});
  }
  ctx.progress.file_token=checkId(result.file_token);
  return result.file_token;
}
function mediaPath(token,bitable){
  const endpoint=media+checkId(token)+'/download';
  if(!bitable)return endpoint;
  const {table_id,field_id,record_id}=bitable;
  const extra={bitablePerm:{tableId:table_id,attachments:{[field_id]:{[record_id]:[token]}}}};
  return endpoint+'?'+new URLSearchParams({extra:JSON.stringify(extra)});
}
async function download(ctx,route,args){
  const response=await ctx.request(route,'GET',undefined,true);
  const contentType=(response.headers.get('content-type')||'').split(';')[0].trim().toLowerCase();
  check(response.body&&!response.headers.has('content-range'),'incomplete_download');
  const hash=createHash('sha256');
  const preview=[];
  let size=0,first=Buffer.alloc(0),file,location,verified=false;
  try{
    if(args.save_local){
      const dir=path.join(ctx.stateDir,'Downloads');
      await fs.mkdir(dir,{recursive:true,mode:0o700});
      const st=await fs.lstat(dir);
      check(st.isDirectory()&&!st.isSymbolicLink(),'unsafe_download_directory');
      location=path.join(dir,ctx.uuid()+'.download');
      file=await fs.open(location,'wx',0o600);
    }
    for await (const chunk of response.body){
      size+=chunk.length;hash.update(chunk);
      if(args.include_image&&size<=4*MiB)preview.push(Buffer.from(chunk));
      if(first.length<64)first=Buffer.concat([first,Buffer.from(chunk).subarray(0,64-first.length)]);
      if(file)await file.writeFile(chunk);
    }
    const length=response.headers.get('content-length');
    check(size>0&&(length===null||response.headers.has('content-encoding')||Number(length)===size),'incomplete_download');
    check(!(/json/i.test(contentType)&&!response.headers.has('content-disposition')&&/^\s*\{\s*"(?:code|msg|error)"/.test(first.toString())),'unexpected_download_response');
    const sha256=hash.digest('hex');
    check(!args.expected_sha256||sha256===args.expected_sha256,'download_hash_mismatch',{actual_sha256:sha256,size});
    if(file){await file.sync();check((await file.stat()).size===size,'download_size_mismatch');}
    const kind=imageType(first);
    const imageContent=args.include_image&&size<=4*MiB&&['png','jpeg','gif','webp'].includes(kind)?
      {type:'image',mimeType:'image/'+kind,data:Buffer.concat(preview).toString('base64')}:undefined;
    verified=true;
    return {status:args.expected_sha256?'verified':'downloaded',size,sha256,
      imageContent,image_included:args.include_image?!!imageContent:undefined,
      mime:/^[a-z0-9.+-]+\/[a-z0-9.+-]+$/.test(contentType)?contentType:undefined,saved_path:location};
  }finally{
    if(file){await file.close();if(!verified)await fs.unlink(location).catch(()=>{});}
  }
}
async function uploadTool(ctx,args){
  const d={...args.data};
  const isFile=d.parent_type==='docx_file'||d.parent_type==='bitable_file';
  if(d.parent_type==='docx_file')check(d.extra?.drive_route_token,'document_id_required_as_drive_route_token');
  if(d.parent_type.startsWith('bitable_')){
    check(!d.extra||d.extra.drive_route_token===d.parent_node,'wrong_base_route');
    d.extra={drive_route_token:d.parent_node};
  }
  return withSource(d.file_path,!isFile,async s=>{
    const view={...summary(s),parent_type:d.parent_type,parent_node:d.parent_node,extra:d.extra};
    const legacyImage=s.image&&d.parent_type!=='docx_file'&&s.size<=direct;
    const expected_hash=validatePlan(legacyImage&&!args.expected_hash?{dry_run:true}:args,view);
    if(args.dry_run!==false)return {status:'preview',...view,expected_hash};
    const file_token=await upload(ctx,d,s);
    return {status:'uploaded_not_bound',...view,data:{file_token}};
  });
}
async function attach(ctx,args){
  const p=args.path,id=p.document_id;
  const {mode,index,file_path,uploaded_file_token}=args.data;
  return withSource(file_path,false,async s=>{
    let rev=await revision(ctx,id);
    const target=await block(ctx,p,rev);
    const details=summary(s);
    if(mode==='insert'){
      check(!uploaded_file_token&&Number.isSafeInteger(index)&&index<=childIds(target).length,'insert_index_required');
      const occupied=childIds(target)[index];
      if(occupied){
        const b=await block(ctx,{document_id:id,block_id:occupied},rev);
        check(![23,33].includes(b.block_type),'inspect_existing_file_before_insert',{block_id:occupied,children:childIds(b)});
      }
    }else{
      check(index===undefined&&target.block_type===23&&target.file&&!target.file.token,'file_block_must_be_empty');
    }
    const plan={path:p,mode,index,uploaded_file_token,...details,document_revision_id:rev};
    const expected_hash=validatePlan(args,plan);
    if(args.dry_run!==false)return {status:'preview',...plan,expected_hash};
    let fileId=p.block_id;
    if(mode==='insert'){
      const key=ctx.progress.create_client_token=ctx.uuid();
      const result=await ctx.request(blockUrl(p)+'/children'+query(rev,key),'POST',{index,children:[{block_type:23,file:{token:''}}]});
      const wrapper=result.children?.[0];
      check(wrapper?.block_type===33&&childIds(wrapper).length===1,'inspect_new_file_block');
      ctx.progress.view_block_id=checkId(wrapper.block_id);
      fileId=childIds(wrapper)[0];
      rev=await revision(ctx,id);
      check(childIds(await block(ctx,p,rev))[index]===wrapper.block_id,'view_position_mismatch');
    }
    ctx.progress.file_block_id=fileId;
    const fp={document_id:id,block_id:fileId};
    const empty=async()=>{
      const b=await block(ctx,fp,rev);
      check(b.block_type===23&&b.file&&!b.file.token&&(!ctx.progress.view_block_id||b.parent_id===ctx.progress.view_block_id),'file_block_must_be_empty');
    };
    await empty();
    const data={parent_type:'docx_file',parent_node:fileId,extra:{drive_route_token:id}};
    if(uploaded_file_token)await download(ctx,mediaPath(uploaded_file_token),{expected_sha256:s.sha256});
    const token=uploaded_file_token||await upload(ctx,data,s);
    ctx.progress.file_token=token;
    check(await revision(ctx,id)===rev,'document_changed_before_bind');
    await empty();
    const key=ctx.progress.bind_client_token=ctx.uuid();
    await ctx.request(blockUrl(fp)+query(rev,key),'PATCH',{replace_file:{token}});
    const latest=await revision(ctx,id);
    const saved=await block(ctx,fp,latest);
    check(latest>rev&&saved.file?.token===token,'file_binding_mismatch');
    const result=await download(ctx,mediaPath(token),{expected_sha256:s.sha256});
    check(result.size===s.size,'file_size_mismatch');
    return {status:'verified',file_block_id:fileId,view_block_id:saved.parent_id,file_token:token,document_revision_id:latest,...details};
  });
}
function registerMedia({z,id,hash,guarded,tool}){
  const file_path=z.string().min(1).max(4096).describe('明确获准的本机原件绝对路径。禁止目录、网络路径、配置文件和密钥。');
  const file=z.strictObject({file_token:id});
  const checks={expected_sha256:hash.optional(),save_local:z.boolean().default(false).describe('默认只回传大小和摘要，设 true 保存到本机企业 Downloads 专用目录。'),
    include_image:z.boolean().default(false).describe('设 true 可直接在 MCP 返回不超过 4 MiB 的 PNG、JPEG、GIF、WebP。仅用于获准查看的图片。')};
  const permission=z.strictObject({table_id:id,field_id:id,record_id:id}).optional();
  tool('drive_v1_media_uploadAll','上传受支持的本地图片或文档附件。docx_file 用真实文件块和 extra.drive_route_token 文档 ID，bitable_file 用 app_token。文件上传传预览 expected_hash，超过 20 MiB 自动分片。上传后仍须绑定并回读。',
    {data:z.strictObject({file_path,parent_type:z.enum(['docx_image','bitable_image','bitable_file','whiteboard','sheet_image','mindnote_image','docx_file']),parent_node:id,extra:z.strictObject({drive_route_token:id}).optional()}),...guarded},[scopes.attachments[0]],uploadTool);
  tool('drive_v1_media_download','下载文档图片或附件并计算 SHA-256。高级权限表传 bitable 的表、字段和记录 ID。不得执行下载内容。',
    {path:file,...checks,bitable:permission},[scopes.attachments[1]],(c,a)=>download(c,mediaPath(a.path.file_token,a.bitable),a),{localWrite:true});
  tool('drive_v1_file_download','按普通云空间文件标识下载并校验。文档中的素材请用 media_download。',
    {path:file,...checks},scopes.file_download,(c,a)=>download(c,'/open-apis/drive/v1/files/'+a.path.file_token+'/download',a),{localWrite:true});
  tool('board_v1_whiteboard_downloadAsImage','获取飞书画板的实际缩略图并计算摘要。可保存本机，用于核对导图，不代表整页显示。',
    {path:z.strictObject({whiteboard_id:id}),...checks},[scopes.board[0]],(c,a)=>download(c,'/open-apis/board/v1/whiteboards/'+a.path.whiteboard_id+'/download_as_image',a),{localWrite:true});
  tool('docx_v1_documentFile_attach','新增原件时 mode=insert，block_id 指父块，index 为插入位置。接续用 mode=bind_empty，block_id 指已有空文件块，可传同目标已上传的 uploaded_file_token。先传回预览 expected_hash，完成上传、回绑、回读和字节比对，不覆盖已有原件。',
    {path:z.strictObject({document_id:id,block_id:id}),...guarded,data:z.strictObject({mode:z.enum(['insert','bind_empty']),file_path,
      index:z.number().int().min(0).optional(),uploaded_file_token:id.optional()})},[...scopes.document,...scopes.attachments],attach);
}
module.exports={registerMedia};
~~~
<!-- /feishu-src -->

### board-guard.cjs

<!-- feishu-src board-guard.cjs aefcc0c92737cb2cf879a8f975c3b0c324d48cf57d17f2c8d8d7cc73ec59966a -->
~~~javascript
'use strict';

const { createHash, randomUUID } = require('node:crypto');
const { execFile } = require('node:child_process');
const { DatabaseSync } = require('node:sqlite');
const fs = require('node:fs');
const path = require('node:path');
const { setTimeout: delay } = require('node:timers/promises');

class BoardError extends Error {}
function ensure(ok, message) {
  if (!ok) throw new BoardError(message);
}
const digest = bytes => createHash('sha256').update(bytes).digest('hex');
function stable(value) {
  if (Array.isArray(value)) return value.map(stable);
  if (value && typeof value === 'object') {
    return Object.fromEntries(Object.keys(value).sort().map(k => [k,stable(value[k])]));
  }
  return value;
}
const fingerprint = value => digest(JSON.stringify(stable(value)));
const sorted = nodes => nodes.slice().sort((a,b) => a.id < b.id ? -1 : a.id > b.id ? 1 : 0);
function validateSnapshot(current, allowEmpty = false) {
  const nodes = current?.nodes;
  ensure(!current?.has_more && Array.isArray(nodes) && (allowEmpty || nodes.length > 0) &&
    nodes.every(n => typeof n?.id === 'string' && n.id && n.type) &&
    new Set(nodes.map(n=>n.id)).size === nodes.length, '未获取完整画板，禁止覆盖。请重新读取画板。');
  return nodes;
}

// 同一画板的多个本机进程使用同一 SQLite 写事务锁。锁与备份分开存储。
// 不依赖时间戳、PID 或手工删锁。进程异常退出时由系统释放。
async function withBoardLock(root, board, action) {
  let db;
  try {
    const locks = path.join(root,'locks');
    fs.mkdirSync(locks,{recursive:true});
    db = new DatabaseSync(path.join(locks,digest(board)+'.sqlite'), { timeout:0 });
    db.exec('PRAGMA busy_timeout=0; BEGIN IMMEDIATE');
  } catch (e) {
    db?.close();
    if (e.errcode === 5 || e.errcode === 6) {
      throw new BoardError('本机另一个任务正在写入同一画板，本次请求已拦截。请等待完成后重新读取和预览。');
    }
    throw new BoardError('无法取得本机画板锁，未执行写入。');
  }
  try {
    return await action();
  } finally {
    db.close();
  }
}

function runBackup(location,bytes,kind='board') {
  // 只通过子进程管道收发，备份与授权均使用当前操作系统用户独立的密钥。
  const env=Object.fromEntries(Object.entries(process.env).filter(([k])=>
    /^(SYSTEMROOT|SYSTEMDRIVE|WINDIR|LOCALAPPDATA|APPDATA|USERPROFILE|USERNAME|HOMEDRIVE|HOMEPATH|PATH|PATHEXT|TEMP|TMP|COMSPEC|OS|HOME|USER|LANG|XDG_RUNTIME_DIR|DBUS_SESSION_BUS_ADDRESS|DISPLAY|WAYLAND_DISPLAY)$/i.test(k)));
  return new Promise((resolve,reject)=>{
    const child=execFile(process.env.FEISHU_KIT_PY, ['-E','-s','-X','utf8',path.join(__dirname,'vault.py'),
      kind+(bytes?'-save':'-read'),location], {env,windowsHide:true,timeout:15000,maxBuffer:bytes?8192:64*1024*1024,encoding:'buffer'}, (err,stdout)=>{
      if(err) reject(new Error('backup I/O')); else resolve(stdout);
    });
    child.stdin.on('error',reject);
    child.stdin.end(bytes);
  });
}

const backupFolder = (root,board) => path.join(root,'backups',digest(board));
const filePattern = /^\d{4}-\d{2}-\d{2}T\d{2}-\d{2}-\d{2}-\d{3}Z-[a-f0-9]{8}(?:-[a-f0-9]{4}){3}-[a-f0-9]{12}\.json\.sealed$/;
function checkFolder(root,folder) {
  for (const dir of [root,path.join(root,'backups'),folder]) {
    const stat=fs.lstatSync(dir);
    ensure(stat.isDirectory()&&!stat.isSymbolicLink(),'备份目录无效。');
  }
}
function listBackups(root,board) {
  const folder=backupFolder(root,board);
  if (!fs.existsSync(folder)) return [];
  checkFolder(root,folder);
  return fs.readdirSync(folder,{withFileTypes:true}).filter(f=>f.isFile()&&filePattern.test(f.name))
    .map(f=>path.join(folder,f.name)).sort().reverse();
}
async function loadBackup(root,board,location) {
  let bytes;
  try {
    const folder=backupFolder(root,board);
    const name=path.basename(location);
    ensure(filePattern.test(name)&&location===path.join(folder,name),'必须选择此画板的本机备份。');
    checkFolder(root,folder);
    const info=fs.lstatSync(location);
    ensure(info.isFile()&&!info.isSymbolicLink()&&info.nlink===1&&info.size<=64*1024*1024,'备份文件无效。');
    bytes=await runBackup(location);
    const data=JSON.parse(bytes.toString('utf8'));
    ensure(data.whiteboard_id===board&&data.format==='feishu-board-v1'&&
      data.node_count===data.nodes?.length&&typeof data.captured_at==='string','备份与目标不匹配。');
    return {nodes:validateSnapshot(data),sha256:digest(bytes),captured_at:data.captured_at};
  } catch {
    throw new BoardError('无法恢复。请选择当前画板的有效非空加密备份，核对原系统账号、文件路径和完整性。');
  } finally { bytes?.fill(0); }
}

async function backup(root,board,nodes,expectedHash,clientToken) {
  const captured = new Date().toISOString();
  const folder = backupFolder(root,board);
  await fs.promises.mkdir(folder,{recursive:true});
  checkFolder(root,folder);
  // 空板留存加密凭据，但不能用来发起清空操作，不列入可恢复快照。
  const suffix = nodes.length ? '.json.sealed' : '.empty.json.sealed';
  const location = path.join(folder,captured.replace(/[:.]/g,'-')+'-'+randomUUID()+suffix);
  const bytes = Buffer.from(JSON.stringify({
    format:'feishu-board-v1', whiteboard_id:board, captured_at:captured,
    node_count:nodes.length, expected_hash:expectedHash, client_token:clientToken,
    ...(nodes.length?{}:{empty_board:true}),nodes
  }),'utf8');
  ensure(bytes.length<=63*1024*1024,'快照超过可恢复大小，已停止。');
  const output = await runBackup(location,bytes);
  const verified = JSON.parse(output.toString('utf8').trim());
  ensure(verified.sha256 === digest(bytes) && verified.node_count === nodes.length &&
    verified.format === 'feishu-board-v1', '备份回读校验失败。');
  return { backup_path:location, backup_sha256:verified.sha256, backup_at:captured };
}

function inspectBoard(board,nodes,current) {
  const before = validateSnapshot(current);
  const types = new Map(before.map(n => [n.id,n.type]));
  ensure(before.length === nodes.length && nodes.every(n => types.get(n.id) === n.type),
    '整板更新必须保留全部节点 ID 和类型，新增请用追加。');
  // 保持旧版预览校验值的算法，只忽略 GET 顶层列表的顺序。
  return fingerprint({board,before:sorted(before),nodes});
}

function compareNodes(expected,actual) {
  const index = nodes => new Map(nodes.map(n=>[n.id,fingerprint(n)]));
  const target = index(expected), found = index(actual);
  let missing=0, added=0, changed=0;
  for (const [id,hash] of target) {
    if (!found.has(id)) missing++;
    else if (found.get(id) !== hash) changed++;
  }
  for (const id of found.keys()) if (!target.has(id)) added++;
  return { match:!missing && !added && !changed, node_count:actual.length, missing, added, changed };
}

// 写请求只发送一次。回读遇到短暂延迟或网络错误时，最多多读一次。
async function readBack(read,before,nodes,compare=compareNodes) {
  let last;
  for (let attempt=1;attempt<=2;attempt++) {
    if (attempt>1) await delay(350);
    try {
      const actual = validateSnapshot(await read(),before.length===0);
      last = { ...compare(nodes,actual),attempts:attempt };
      if (last.match || !compareNodes(before,actual).match) return last;
    } catch {
      if (attempt===2) return {match:null,attempts:attempt};
    }
  }
  return last;
}

// 调用方在进入此函数前必须持有该画板的本机锁，且完成用户和覆盖确认校验。
async function guardedOverwrite({root,board,nodes,expectedHash,clientToken,read,submit,rebuild}) {
  const inspect = rebuild ? rebuild.inspect : current=>inspectBoard(board,nodes,current);
  const current = await read();
  ensure(inspect(current) === expectedHash,
    '画板或待写内容在预览后发生变化，请重新读取和预览。');
  if(rebuild) {
    const details=rebuild.summary(current);
    if(details.content_already_matches)return {...details,status:'already_equivalent',submitted:false};
  }
  let saved;
  try {
    saved = await backup(root,board,current.nodes,expectedHash,clientToken);
  } catch {
    throw new BoardError('未能保存并验证加密备份，已停止，未提交覆盖。');
  }
  // 备份耗时期间可能有人编辑。紧邻提交再校验一次，失败时保留备份。
  let lastHash;
  try {
    lastHash = inspect(await read());
  } catch {
    return {...saved,status:'not_submitted',error:'备份后无法核对完整画板，未提交覆盖。请重新读取和预览。'};
  }
  if (lastHash !== expectedHash) {
    return {...saved,status:'not_submitted',error:'备份期间画板发生变化，未提交覆盖。请重新读取和预览。'};
  }
  let data, acknowledged=false;
  try {
    data = await submit();
    acknowledged = true;
  } catch {
    // 超时不代表飞书没有落盘。即使 POST 未获确认也只回读，禁止自动重试或回滚。
  }
  const readback = await readBack(read,current.nodes,nodes,rebuild?.compare);
  const details = {...saved,acknowledged,readback};
  if (!acknowledged) {
    return {...details,status:'submission_unconfirmed',
      error:'提交未获飞书确认，已尝试回读。请核对现状，不要重复提交或自动回滚。'};
  }
  if (readback.match !== true) {
    return {...details,status:readback.match===false?'readback_mismatch':'readback_failed',
      error:readback.match===false?'飞书已确认提交，但回读与提案不一致。请核对，未自动重试或回滚。':
        '飞书已确认提交，但回读失败。请先核对画板，不要重复提交。'};
  }
  return {...details,status:'verified',data};
}
module.exports = { BoardError, withBoardLock, inspectBoard, guardedOverwrite, runBackup,
  fingerprint,sorted,ensure,validateSnapshot,compareNodes,listBackups,loadBackup };
~~~
<!-- /feishu-src -->

### board-rebuild.cjs

<!-- feishu-src board-rebuild.cjs 96d17161bfecb12f6605a31a9162bd8bc26bd89a3b60caebdb43775dfdd5b828 -->
~~~javascript
'use strict';

// 仅重建入口使用。普通更新仍须逐项保留 ID 和类型。
const { ensure,validateSnapshot,sorted,fingerprint,compareNodes }=require('./board-guard.cjs');
const directions=['left_children','right_children','up_children','down_children'];
const knownTypes=new Set(['image','text_shape','group','composite_shape','svg','connector','table',
  'life_line','activation','section','table_uml','table_er','sticky_note','mind_map','paint','combined_fragment']);
const bad='备份节点引用不完整、重复或存在循环，无法安全重建。';
const same=(a,b)=>fingerprint(a)===fingerprint(b);

// 统一为可写格式。保留所有非标识字段，包括原始文字、样式和连接线坐标。
function normalize(nodes) {
  validateSnapshot({nodes});
  const copy=structuredClone(nodes);
  for(const n of copy) {
    ensure(knownTypes.has(n.type),'备份中存在无法识别的节点类型。');
    if(n.type==='mind_map') {
      ensure(!!n.mind_map_node!==!!n.mind_map_root,'缺少完整的可写思维导图结构，不能仅凭旧版属性恢复。');
      const parent=n.mind_map_node?.parent_id??'';
      if(n.mind_map_node)ensure(typeof parent==='string'&&parent,bad);
      if(n.mind_map!=null) {
        ensure(Object.keys(n.mind_map).every(k=>k==='parent_id')&&(n.mind_map.parent_id??'')===parent,bad);
        delete n.mind_map; // 飞书 v1 的只读冗余父引用
      }
    } else ensure(!n.mind_map_node&&!n.mind_map_root&&!n.mind_map,bad);
    if(n.type==='connector') {
      const c=n.connector;
      ensure(c&&typeof c==='object',bad);
      for(const side of ['start','end']) {
        const alias=side+'_object';
        if(c[alias]) {
          c[side]??={};
          if(c[side].attached_object)ensure(same(c[side].attached_object,c[alias]),bad);
          c[side].attached_object=c[alias];
          delete c[alias];
        }
        ensure(c[side]?.attached_object?.id||c[side]?.position,bad);
      }
    }
  }
  return copy;
}

// 只遍历已定义的引用字段，不对文本、链接、图片 token 做全局字符串替换。
function visit(n,fn) {
  function one(o,key,label) {
    if(o?.[key]!=null&&o[key]!=='')o[key]=fn(o[key],label);
  }
  function many(o,key,label) {
    if(o?.[key]==null)return;
    ensure(Array.isArray(o[key])&&new Set(o[key]).size===o[key].length,bad);
    o[key]=o[key].map((id,i)=>fn(id,label+'['+i+']'));
  }
  one(n,'parent_id','parent');many(n,'children','child');
  one(n.mind_map_node,'parent_id','mind.parent');
  many(n.mind_map_node,'children','mind.child');
  for(const dir of directions)many(n.mind_map_root,dir,'mind.'+dir);
  for(const side of ['start','end'])one(n.connector?.[side]?.attached_object,'id','connector.'+side);
}
function remap(nodes,map) {
  const out=structuredClone(nodes);
  const resolve=id=>{ensure(map.has(id),bad);return map.get(id)};
  for(const n of out) {
    n.id=resolve(n.id);
    visit(n,resolve);
  }
  return out;
}
function validateGraph(nodes) {
  const index=new Map(nodes.map(n=>[n.id,n]));
  const childParents=new Map(),containerParents=new Map();
  for(const n of nodes) {
    visit(n,(id,label)=>{
      ensure(index.has(id)&&id!==n.id,bad);
      if(label.startsWith('mind.')&&label!=='mind.parent') {
        ensure(!childParents.has(id)&&index.get(id).mind_map_node?.parent_id===n.id,bad);
        childParents.set(id,n.id);
      }
      if(label.startsWith('child[')) {
        const parent=index.get(id).parent_id;
        ensure(!containerParents.has(id)&&(!parent||parent===n.id),bad);
        containerParents.set(id,n.id);
      }
      return id;
    });
  }
  for(const n of nodes) {
    if(n.mind_map_node)ensure(childParents.get(n.id)===n.mind_map_node.parent_id,bad);
    if(n.parent_id) {
      const parent=index.get(n.parent_id);
      ensure(!parent.children||parent.children.includes(n.id),bad);
      containerParents.set(n.id,n.parent_id);
    }
  }
  for(const parents of [childParents,containerParents]) {
    const done=new Set();
    for(const id of parents.keys()) {
      const path=new Set();
      let at=id;
      while(parents.has(at)&&!done.has(at)) {
        ensure(!path.has(at),bad);path.add(at);at=parents.get(at);
      }
      for(const item of path)done.add(item);
    }
  }
}

// 回读不假定飞书 ID 列表和节点顺序相同。先按全部非 ID 字段分组，
// 再用有方向、有序号的入边和出边消歧，最后用完整映射逐字段复核。
function signatures(nodes) {
  const links=new Map(nodes.map(n=>[n.id,[]]));
  let colors=new Map();
  for(const n of nodes) {
    const item=structuredClone(n);
    delete item.id;
    visit(item,(id,label)=>{
      links.get(n.id).push(['out',label,id]);links.get(id).push(['in',label,n.id]);
      return '*';
    });
    colors.set(n.id,fingerprint(item));
  }
  let distinct=new Set(colors.values()).size;
  for(let pass=0;distinct<nodes.length && pass<32;pass++) {
    const next=new Map();
    for(const [id,edges] of links) {
      const adjacent=edges.map(([kind,tag,to])=>JSON.stringify([kind,tag,colors.get(to)])).sort();
      next.set(id,fingerprint([colors.get(id),adjacent]));
    }
    colors=next;
    const size=new Set(colors.values()).size;
    if(size===distinct)break;
    distinct=size;
  }
  return colors;
}
function compareRebuilt(expected,actual) {
  const fail=reason=>({match:false,reason,node_count:actual.length});
  if(expected.length!==actual.length)return fail('node_count');
  try {
    const a=normalize(expected),b=normalize(actual);
    validateGraph(a);validateGraph(b);
    if(same(sorted(a),sorted(b)))return {match:true,node_count:b.length,remapped:0};
    const left=signatures(a),right=signatures(b);
    const reverse=new Map([...right].map(([id,key])=>[key,id]));
    if(reverse.size!==b.length||new Set(left.values()).size!==a.length)return fail('ambiguous_ids');
    const map=new Map();
    for(const [id,key] of left) {
      if(!reverse.has(key))return fail('attributes_or_links');
      map.set(id,reverse.get(key));
    }
    if(!same(sorted(remap(a,map)),sorted(b)))return fail('relationships');
    return {match:true,node_count:b.length,remapped:[...map].filter(([old,id])=>old!==id).length};
  } catch {return fail('invalid_graph')}
}

function prepareRebuild(board,source) {
  const original=normalize(source.nodes);validateGraph(original);
  ensure(new Set(signatures(original).values()).size===original.length,
    '有节点在内容、坐标和连接关系上无法区分，更换 ID 后无法可靠核对。已停止重建。');
  // 请求内标识仅用于关联，同一份备份始终生成同一组标识与相同的节点顺序。
  const map=new Map(original.map((n,i)=>[n.id,'r'+(i+1)]));
  const nodes=remap(original,map);
  validateGraph(nodes);
  ensure(same(remap(nodes,new Map([...map].map(([a,b])=>[b,a]))),original),bad);
  const inspect=current=>fingerprint({
    operation:'rebuild-v1',board,source:source.sha256,
    before:sorted(validateSnapshot(current,true)),nodes
  });
  function summary(current) {
    const before=validateSnapshot(current,true);
    const delta=compareNodes(source.nodes,before);
    const content=compareRebuilt(source.nodes,before);
    return {
      current_node_count:before.length,restore_node_count:nodes.length,
      source_sha256:source.sha256,source_captured_at:source.captured_at,
      missing_original_ids:delta.missing,current_only_ids:delta.added,changed_same_id:delta.changed,
      content_already_matches:content.match,
      ...(content.match?{equivalent_with_new_ids:content.remapped}:{}),
      warning:'整板重建会替换当前内容，备份后新增的编辑可能丢失，飞书可能更换节点 ID。'
    };
  }
  return {nodes,inspect,summary,compare:compareRebuilt};
}

module.exports={prepareRebuild,compareRebuilt};
~~~
<!-- /feishu-src -->

### selftest.py

<!-- feishu-src selftest.py b037d50971effcfe7094da681df791ea5c6cee84c4699a9b26e991d800b64cde -->
~~~python
"""Mock tests only. No real credentials, system task registration or cloud requests."""
import datetime as dt, sys, tempfile,os, json, secrets, time,contextlib,io,webbrowser,threading,builtins,getpass,socket
from pathlib import Path
import urllib.parse as U, http.client as H
from unittest.mock import patch
import authkit as A,manage as M,schedule as S

def main(td):
    fake=Path(td);p='enterprise'
    os.environ['CODEX_HOME']=str(fake/'codex')
    if os.name=='nt':os.environ['LOCALAPPDATA']=str(fake/'local')
    else:os.environ['HOME']=str(fake)
    assert A.base().resolve().is_relative_to(fake.resolve())
    f=M.config_path()
    f.parent.mkdir(parents=True)
    f.write_bytes(b'# test\n[other]\nimportant = "keep"\n[mcp_servers.existing]\ncommand="fixture"\n')
    initial=M.tomllib.loads(f.read_text())
    A.PROFILES[p]['port']=0
    with socket.socket() as sock:
        sock.bind(('127.0.0.1',0))
        port=A.PROFILES[p]['port']=sock.getsockname()[1]
    def mock_open(link):
        def local_browser():
            conn=H.HTTPConnection('127.0.0.1',port,timeout=5)
            def send(path):
                conn.request('GET',path,headers={'Host':'localhost:'+str(port)})
                result=conn.getresponse()
                result.read()
                return result
            res=send(U.urlsplit(link).path)
            assert res.status==302
            q=U.parse_qs(U.urlsplit(res.getheader('Location')).query)
            checks['pkce']=q['code_challenge'][0]
            assert q['code_challenge_method']==['S256']
            assert set(q['scope'][0].split())==set(A.PROFILES[p]['scopes'])
            assert send('/callback?state=invalid&code=test').status==404
            res=send('/callback?state='+q['state'][0]+'&code=test')
            assert res.status==200
            conn.close()
        threading.Thread(target=local_browser,daemon=True).start()
    checks={'rotations':0}
    def fake_post(url,body):
        if url.endswith('/internal'):return {'app_access_token':'sample'}
        assert url==A.TOKEN
        if body['grant_type']=='authorization_code':
            code=body['code_verifier'].encode()
            assert A.base64.urlsafe_b64encode(A.hashlib.sha256(code).digest()).decode().rstrip('=')==checks['pkce']
        else:
            assert body['refresh_token']==checks['refresh']
            checks['rotations']+=1
        checks['refresh']=secrets.token_urlsafe(28)
        return dict(access_token=secrets.token_urlsafe(24),refresh_token=checks['refresh'],
            expires_in=7200,refresh_token_expires_in=604800,scope=' '.join(A.PROFILES[p]['scopes']))
    out=io.StringIO()
    with contextlib.redirect_stdout(out), patch.object(A,'post',fake_post),patch.object(webbrowser,'open',mock_open),\
         patch.object(sys.stdin,'isatty',return_value=True),patch.object(builtins,'input',return_value='cli_'+'testonly'),\
         patch.object(getpass,'getpass',return_value='not-a-real-credential'):
        assert A.login(p)['refreshable']
        before=A.load(p)
        assert A.active(p)[1]=='valid'
        first=dt.datetime.now(A.BJ).replace(microsecond=0)-dt.timedelta(days=10)
        A.atomic(A.folder(p)/'first.json',json.dumps(dict(first=first.isoformat())).encode(),True)
        before['expires']=1;A.save(p,before)
        assert S.tick(p)==0 and checks['rotations']==1
        assert S.tick(p)==0 and checks['rotations']==1
        assert S.period(first,first+dt.timedelta(days=10))==first+dt.timedelta(days=9)
        r=A.load(p)
        assert r['refresh']!=before['refresh'] and not A.missing(p,r)
        assert r['refresh'].encode() not in (A.folder(p)/'grant.sealed').read_bytes()
        assert r['refresh'] not in out.getvalue()
        M.register(p);saved=f.read_bytes()
        M.register(p);assert f.read_bytes()==saved
        M.register('personal')
        assert M.tomllib.loads(f.read_text())['other']==initial['other']
        M.unregister(p);M.unregister('personal')
        assert M.tomllib.loads(f.read_text())==initial
        with f.open('ab') as w:w.write(b'\n[mcp_servers.feishu_enterprise]\ncommand="already-set"\n')
        conflict=f.read_bytes()
        try:M.register(p);raise AssertionError()
        except A.Stop as e:assert str(e)=='config_name_conflict' and f.read_bytes()==conflict
    if os.name=='nt':
        # New child gets the same temporary LOCALAPPDATA, an offline mock login, and only tools/list.
        assert M.rpc(M.config(p))['tools']==len(A.PROFILES[p]['expected'])
    print('OK: local callback, PKCE, state, encrypted record, rotation, catch-up, deduplication, TOML merge and conflict checks')
def dual_test(td):
    """Two roles, one disposable test home. Never install a live task."""
    tmp=Path(td)
    os.environ['CODEX_HOME']=str(tmp/'codex')
    if os.name=='nt':os.environ['LOCALAPPDATA']=str(tmp/'local')
    else:os.environ['HOME']=str(tmp)
    assert A.base().resolve().is_relative_to(tmp.resolve())
    file=M.config_path()
    file.parent.mkdir(parents=True)
    file.write_bytes(b'[other]\nimportant = "untouched"\n')
    both=('personal','enterprise')
    out=io.StringIO();tasks=[];logins=[]
    def fake_login(p,change=False):
        logins.append(p)
        app='cli_'+'mock'+p
        A.app_binding(p,app,True)
        r=A.make_record(p,app,secrets.token_hex(18),
          dict(access_token=secrets.token_hex(12),refresh_token=secrets.token_hex(20),
               expires_in=7200,refresh_token_expires_in=604800,scope=' '.join(A.PROFILES[p]['scopes'])))
        A.save(p,r)
        return A.describe(p,r,'authorized')
    def fake_task(p,action):
        if action=='install':tasks.append(p)
    def fake_refresh(url,payload):
        p=next(k for k in both if payload['client_id'].endswith(k))
        assert payload['refresh_token']==A.load(p)['refresh']
        return dict(access_token=secrets.token_hex(12),refresh_token=secrets.token_hex(20),
            expires_in=7200,refresh_token_expires_in=604800,scope=' '.join(A.PROFILES[p]['scopes']))
    with contextlib.redirect_stdout(out),patch.object(M,'task',fake_task),patch.object(M,'login',fake_login),\
        patch.object(M,'rpc',return_value={'simulation':True}),patch.object(A,'post',fake_refresh):
        with patch.object(sys.stdin,'isatty',return_value=True):
            for key,wanted in [('',both),('1',both),('2',('personal',)),('3',('enterprise',)),('0',())]:
                with patch.object(builtins,'input',return_value=key):assert M.choose(None)==wanted
            with patch.object(builtins,'input',side_effect=['doubao','0']):assert not M.choose(None)
        with patch.object(sys.stdin,'isatty',return_value=False):
            try:M.choose(None);raise AssertionError()
            except A.Stop as e:assert str(e)=='account_choice_required'
        assert M.setup(['--accounts','cancel'])==0 and not tasks and not logins
        assert M.setup(['--plan'])==0 and not tasks and not logins
        assert not (A.base()/'state').exists()
        assert M.setup(['--accounts','personal'])==0
        assert tasks==logins==['personal'] and not (A.base()/'state'/'enterprise').exists()
        first=(A.folder('personal')/'grant.sealed').read_bytes()
        assert M.setup(['--accounts','enterprise'])==0
        assert tuple(tasks)==tuple(logins)==both
        assert first==(A.folder('personal')/'grant.sealed').read_bytes()
        assert M.setup(['--accounts','both'])==0 and tuple(logins)==both
        parsed=M.tomllib.loads(file.read_text('utf-8'))
        assert parsed['other']['important']=='untouched'
        assert set(parsed['mcp_servers'])=={'feishu','feishu_enterprise'}
        assert {r['args'][1] for r in parsed['mcp_servers'].values()}==set(both)
        try:A.app_binding('enterprise',A.load('personal')['app_id']);raise AssertionError()
        except A.Stop as e:assert str(e)=='use_separate_apps'
        try:A.protect(first,'oauth/enterprise',True)
        except Exception:pass
        else:raise AssertionError('cross-role decryption')
        for p in both:
            t=dt.datetime.now(A.BJ).replace(microsecond=0)-dt.timedelta(days=6)
            A.atomic(A.folder(p)/'first.json',json.dumps(dict(first=t.isoformat())).encode(),True)
            r=A.load(p);r['expires']=1;A.save(p,r)
        for p,other in [both,both[::-1]]:
            untouched=(A.folder(other)/'grant.sealed').read_bytes()
            before=A.load(p)['refresh']
            assert S.tick(p)==0 and A.load(p)['refresh']!=before
            assert (A.folder(other)/'grant.sealed').read_bytes()==untouched
            assert json.loads((A.folder(p)/'renewal-status.json').read_bytes())['status']=='renewed'
            assert A.load(p)['access'] not in out.getvalue() and A.load(p)['refresh'] not in out.getvalue()
        tasks.clear()
        with patch.object(M,'collision_check',side_effect=[A.Stop('config_name_conflict'),None]):
            assert M.setup(['--accounts','both'])==2
        assert tasks==['enterprise']
        old=file.read_bytes()
        tasks.clear()
        assert M.setup(['--accounts','personal','--client','stdio'])==0 and file.read_bytes()==old
        assert tasks==['personal']
    print('OK: both by default, individual choices, cancellation, foreign choice, independent auth, storage, renewal, client selection and partial failure')

def legacy_test(td):
    root=Path(td);p='enterprise'
    os.environ['CODEX_HOME']=str(root/'codex')
    if os.name=='nt':os.environ['LOCALAPPDATA']=str(root/'local')
    else:os.environ['HOME']=str(root)
    assert A.base().resolve().is_relative_to(root.resolve())
    cfg=A.PROFILES[p];old=cfg['baseline_scopes']
    added=json.loads((A.HERE/'scopes-enterprise-delta.json').read_bytes())['scopes']['user']
    assert cfg['scopes']==old+added and len(old)==22 and len(added)==14
    def example():
        return dict(access_token=secrets.token_hex(20),refresh_token=secrets.token_hex(20),
                    expires_in=7200,refresh_token_expires_in=604800,scope=' '.join(old))
    r=A.make_record(p,'cli_'+'legacy',secrets.token_hex(18),example());r['expires']=1;A.save(p,r)
    with patch.object(A,'post',return_value=example()) as post:
        r,action=A.active(p)
        assert action=='renewed' and post.call_count==1 and A.missing(p,r)==sorted(added)
    old_file=A.folder(p)/'grant.sealed';before=old_file.read_bytes()
    try:M.main('verify',p,[]);raise AssertionError('partial consent accepted')
    except A.Stop as exc:assert str(exc).startswith('scope_missing ')
    if os.name=='nt':assert M.rpc(M.config(p))['tools']==len(cfg['expected'])
    with contextlib.redirect_stdout(io.StringIO()) as out,patch.object(M,'task') as task,patch.object(M,'login') as login,patch.object(M,'rpc',return_value={}):
        assert M.setup(['--accounts','enterprise'])==2
        assert 'scope_upgrade_required' in out.getvalue()
        assert not login.called and not any(call.args[1]=='install' for call in task.call_args_list)
    assert old_file.read_bytes()==before and not M.config_path().exists()
    assert not (A.base()/'state'/'personal').exists()
    print('OK: legacy renewal and MCP startup, explicit scope delta, no implicit consent, registration or personal changes')

if __name__=='__main__':
    if not __debug__:raise SystemExit('Tests must run without -O')
    with tempfile.TemporaryDirectory(prefix='feishu-kit-test-') as d:main(d)
    with tempfile.TemporaryDirectory(prefix='feishu-dual-test-') as d:dual_test(d)
    with tempfile.TemporaryDirectory(prefix='feishu-upgrade-test-') as d:legacy_test(d)
~~~
<!-- /feishu-src -->

### test-board-rebuild.cjs

<!-- feishu-src test-board-rebuild.cjs 66c4a0a84faff920c06572fd9592f870fc26f76741029783d05f98382a7ee1de -->
~~~javascript
'use strict';

// 独立进程内 MCP。只注入内存响应和测试用户，不加载企业凭证或实际网络传输。
const assert=require('node:assert/strict');
const fs=require('node:fs'),os=require('node:os'),path=require('node:path');
const fromCli=require('node:module').createRequire(fs.realpathSync(path.join(__dirname,'node_modules/@larksuiteoapi/lark-mcp/dist/cli.js')));
const {McpServer}=fromCli('@modelcontextprotocol/sdk/server/mcp.js');
const {Client}=fromCli('@modelcontextprotocol/sdk/client/index.js');
const {InMemoryTransport}=fromCli('@modelcontextprotocol/sdk/inMemory.js');
const {registerEnterpriseTools}=require('./enterprise-tools.cjs');
const {loadBackup,withBoardLock}=require('./board-guard.cjs');
const {prepareRebuild,compareRebuilt}=require('./board-rebuild.cjs');
const restore='board_v1_whiteboardNode_restore',update='board_v1_whiteboardNode_update';
const grant=['read','create','update'].map(action=>'board:whiteboard:node:'+action);
const clone=x=>JSON.parse(JSON.stringify(x));
const ordered=nodes=>nodes.slice().sort((a,b)=>a.id<b.id?-1:a.id>b.id?1:0);
const check=(ok,tag)=>assert.ok(ok,tag);

// 模拟服务端重新编号。实现与生产代码独立，同时生成旧版读取字段。
function rekey(nodes,ids) {
  const map=new Map(nodes.map((n,i)=>[n.id,ids[i]]));
  const get=id=>{check(map.has(id),'test invalid reference');return map.get(id)};
  const output=clone(nodes);
  for(const n of output) {
    n.id=get(n.id);
    if(n.parent_id)n.parent_id=get(n.parent_id);
    if(n.children)n.children=n.children.map(get);
    if(n.mind_map_root) {
      for(const k of Object.keys(n.mind_map_root))if(k.endsWith('_children'))n.mind_map_root[k]=n.mind_map_root[k].map(get);
      n.mind_map={parent_id:''};
    }
    if(n.mind_map_node) {
      const item=n.mind_map_node;
      item.parent_id=get(item.parent_id);
      if(item.children)item.children=item.children.map(get);
      n.mind_map={parent_id:item.parent_id};
    }
    if(n.connector)for(const side of ['start','end']) {
      const attached=n.connector[side]?.attached_object;
      if(attached) {
        attached.id=get(attached.id);
        n.connector[side+'_object']=clone(attached);
      }
    }
  }
  return output;
}
function trimBranch(original) {
  const nodes=clone(original);
  const child=nodes.find(n=>n.mind_map_node?.children?.length&&
    nodes.some(r=>r.mind_map_root?.right_children?.includes(n.id)));
  const parent=nodes.find(n=>n.id===child.mind_map_node.parent_id);
  parent.mind_map_root.right_children=parent.mind_map_root.right_children.filter(x=>x!==child.id);
  const remove=new Set([child.id]);
  for(const id of remove)for(const sub of nodes.find(n=>n.id===id).mind_map_node.children||[])remove.add(sub);
  return nodes.filter(n=>!remove.has(n.id));
}
async function harness(input) {
  const original=clone(input.nodes),target=clone(input.path);
  const server=new McpServer({name:'offline-rebuild',version:'1'});
  const client=new Client({name:'offline-client',version:'1'});
  const tmp=fs.mkdtempSync(path.join(os.tmpdir(),'board-rebuild-test-'));
  const c={tmp,root:path.join(tmp,'Boards'),target,original,methods:[],state:clone(original),scopes:grant,
    reset(nodes){c.state=clone(nodes);c.methods=[];c.intercept=null;c.afterPost=null;c.remap=true},
    async cleanup(){
      try{await client.close();await server.close()}finally{
        assert.equal(path.dirname(fs.realpathSync(tmp)),fs.realpathSync(os.tmpdir()));
        check(path.basename(tmp).startsWith('board-rebuild-test-'),'invalid temp path');
        fs.rmSync(tmp,{recursive:true,force:true});
      }
    }
  };
  const ok=data=>Response.json({code:0,data});
  try {
    registerEnterpriseTools(server,{
      fromCli,boardStateDir:c.root,grant:async()=>c.scopes,token:async()=>({token:'offline-no-such-user',scopes:c.scopes}),
      fetchImpl:async (url,options)=>{
        c.methods.push(options.method);
        check(url.includes('/whiteboards/'+target.whiteboard_id+'/nodes'),'target');
        if(c.intercept)await c.intercept(options);
        if(options.method==='GET')return ok({nodes:c.state});
        check(options.method==='POST','unexpected method');
        const body=JSON.parse(options.body);
        check(body.overwrite===true&&body.nodes.length,'batch');
        if(!c.remap){c.state=body.nodes;return ok({})}
        check(body.nodes.every(n=>!('mind_map' in n)),'legacy write');
        const ids=body.nodes.map((_,i)=>'srv'+(i+1));
        c.serverIds=ids;
        c.state=rekey(body.nodes,ids).reverse();
        if(c.afterPost)await c.afterPost();
        return ok({ids:ids.slice().reverse()});
      }
    });
    const [a,b]=InMemoryTransport.createLinkedPair();await server.connect(a);await client.connect(b);
    c.tools=async()=>(await client.listTools()).tools;
    c.call=async(name,params,shouldFail=false)=>{
      const r=await client.callTool({name,arguments:{path:target,useUAT:true,...params}});
      check(!!r.isError===shouldFail,'MCP error unexpected: '+name+' '+c.methods.join('/'));
      let value;
      try{value=JSON.parse(r.content[0].text)}catch{value={error:'schema'}}
      return value;
    };
    c.preview=()=>c.call(restore,{backup_path:c.file});
    c.confirm=pre=>({backup_path:c.file,expected_hash:pre.expected_hash,dry_run:false,
      confirm_restore:true,confirm_overwrite:true,params:{client_token:pre.client_token}});
    const proposal=clone(original);proposal[input.pos].text.text+='（重建演练）';
    const pre=await c.call(update,{data:{nodes:proposal},dry_run:true});
    if(input.expected_hash)check(pre.expected_hash===input.expected_hash,'fixture differs from actual preview');
    const snapshot=await c.call(update,{data:{nodes:proposal},dry_run:false,
      expected_hash:pre.expected_hash,confirm_overwrite:true});
    check(snapshot.status==='verified','source backup');
    c.file=snapshot.backup_path;
    const source=await loadBackup(c.root,target.whiteboard_id,c.file);
    assert.deepStrictEqual(source.nodes,original);
    assert.equal(source.sha256,snapshot.backup_sha256);
    c.reset(original);
    return c;
  } catch(e){await c.cleanup();throw e}
}

async function rehearse(input) {
  const c=await harness(input);
  const {original}=c;
  const report={originalNodes:original.length,encryptedSourceMatched:true,sourceBoundToPreview:!!input.expected_hash};
  try{
    const listed=await c.call(restore,{});
    check(listed.status==='select_backup'&&listed.backup_count===1&&listed.backup_paths[0]===c.file,'listing');
    const counts=nodes=>({maps:nodes.filter(n=>n.type==='mind_map').length,
      texts:nodes.filter(n=>n.text).length,characters:nodes.reduce((a,n)=>a+Array.from(n.text?.text||'').length,0),
      rich_text:nodes.filter(n=>n.text?.rich_text).length,roots:nodes.filter(n=>n.mind_map_root).length,
      parents:nodes.filter(n=>n.mind_map_node?.parent_id).length,connectors:nodes.filter(n=>n.connector).length,
      layout:nodes.filter(n=>[n.x,n.y,n.width,n.height,n.angle,n.z_index].every(Number.isFinite)).length});
    report.fields=counts(original);
    async function run(nodes) {
      c.reset(nodes);
      const pre=await c.preview();
      check(pre.dry_run&&pre.status==='preview'&&!pre.content_already_matches,'expected change');
      check(c.methods.join()==='GET','preview must not write');
      c.methods=[];
      const result=await c.call(restore,c.confirm(pre));
      check(result.status==='verified'&&result.readback.match,'verification');
      check(c.methods.join()==='GET,GET,POST,GET','read-check-rebuild-read');
      check(fs.existsSync(result.backup_path)&&result.backup_path!==c.file,'secondary backup');
      if(nodes.length){
        const undo=await loadBackup(c.root,c.target.whiteboard_id,result.backup_path);
        assert.deepStrictEqual(undo.nodes,nodes);
      }
      // 独立逆映射并比较每个原始字段。即便校验工具误判，这里也必须通过。
      const inverse=new Map(c.serverIds.map((id,i)=>[id,original[i].id]));
      const recovered=rekey(c.state,c.state.map(n=>inverse.get(n.id)));
      assert.deepStrictEqual(ordered(recovered),ordered(original));
      return {before:nodes.length,after:c.state.length,missingOriginalIds:pre.missing_original_ids,
        status:result.status,newServerIds:result.readback.remapped,allFieldsMatched:true,preRestoreBackup:true};
    }
    report.deletedBranch=await run(trimBranch(original));
    const changed=rekey(original,original.map((_,i)=>'new'+i)).reverse();
    c.reset(changed);
    const same=await c.preview(),skip=await c.call(restore,c.confirm(same));
    check(same.content_already_matches&&skip.status==='already_equivalent'&&!c.methods.includes('POST'),'equivalent IDs');
    report.onlyNewIds={count:same.equivalent_with_new_ids,status:skip.status,simulatedPosts:0};
    const root=changed.find(n=>n.mind_map_root?.right_children?.length>=2);
    root.mind_map_root.right_children.reverse();root.text.text+=' (test)';root.x+=100;
    changed.find(n=>n.connector).connector.end.position.x+=50;
    report.newIdsAndDamage=await run(changed);
    report.newIdsAndDeletion=await run(trimBranch(changed));
    report.emptyBoard=await run([]);
    const choices=await c.call(restore,{});
    check(choices.backup_count===4&&!choices.backup_paths.some(x=>x.endsWith('.empty.json.sealed')),'no empty source');
    report.noPlaintextFiles=!fs.readdirSync(c.root,{recursive:true}).some(x=>x.endsWith('.json'));
  }finally{
    await c.cleanup();report.cleaned=!fs.existsSync(c.tmp);
  }
  return report;
}
module.exports={rehearse};

if(require.main===module) {
  const {test}=require('node:test');
  const fixture={path:{whiteboard_id:'fixtureBoard'},pos:0,nodes:[
    {id:'top',type:'mind_map',text:{text:'top'},x:0,mind_map:{parent_id:''},mind_map_root:{right_children:['a','b'],layout:'left_right'}},
    {id:'a',type:'mind_map',text:{text:'a'},mind_map:{parent_id:'top'},mind_map_node:{parent_id:'top',children:['leaf']}},
    {id:'leaf',type:'mind_map',text:{text:'leaf'},mind_map:{parent_id:'a'},mind_map_node:{parent_id:'a'}},
    {id:'b',type:'mind_map',text:{text:'b'},mind_map:{parent_id:'top'},mind_map_node:{parent_id:'top'}},
    {id:'link',type:'connector',connector:{start:{attached_object:{id:'top'}},start_object:{id:'top'},end:{position:{x:4,y:10}}}}
  ]};
  const source={nodes:fixture.nodes,sha256:'a'.repeat(64)};
  const fresh=async t=>{
    const c=await harness(fixture);t.after(()=>c.cleanup());
    c.reset(trimBranch(c.original));return c;
  };

  test('恢复工具在删除、换号、混合损坏与清空场景中完整重建，等价时无写入',async()=>{
    const r=await rehearse(fixture);
    assert.equal(r.deletedBranch.before,3);
    assert.equal(r.newIdsAndDeletion.after,5);
    assert.ok(r.noPlaintextFiles&&r.cleaned);
  });

  test('默认预览，缺确认、非用户身份、传入节点、权限不足均禁止提交',async t=>{
    const c=await fresh(t);
    const tool=(await c.tools()).find(x=>x.name===restore);
    assert.ok(tool.annotations.destructiveHint&&tool.inputSchema.properties.dry_run.default);
    const pre=await c.preview(),a=c.confirm(pre);
    assert.equal(pre.missing_original_ids,2);
    assert.equal(pre.current_only_ids,0);
    assert.equal(pre.restore_node_count,5);
    assert.equal(pre.current_node_count,3);
    const again=await c.preview();
    assert.equal(again.expected_hash,pre.expected_hash);
    c.methods=[];
    for(const extra of [{confirm_overwrite:false},{confirm_restore:false},{expected_hash:undefined},
      {backup_path:undefined},{useUAT:false},{data:{nodes:fixture.nodes}},{params:{client_token:'../invalid'}}]){
      await c.call(restore,{...a,...extra},true);
    }
    c.scopes=grant.slice(0,-1);await c.call(restore,a,true);
    assert.deepEqual(c.methods,[]);
  });

  test('恢复拒绝跨画板、目录外路径、损坏的密文和不同来源快照',async t=>{
    const c=await fresh(t);
    const pre=await c.preview(),a=c.confirm(pre);
    c.methods=[];
    const outside=path.join(c.tmp,path.basename(c.file));
    fs.copyFileSync(c.file,outside);
    for(const extra of [{backup_path:outside},{path:{whiteboard_id:'anotherBoard'}},
      {backup_path:c.file+':stream'},{backup_path:path.join(c.root,'file.json')}]){
      await c.call(restore,{...a,...extra},true);
    }
    const encrypted=fs.readFileSync(c.file);
    fs.writeFileSync(c.file,encrypted.subarray(0,24));
    await c.call(restore,a,true);
    assert.deepEqual(c.methods,[]);
    const alt=clone(fixture);alt.nodes[0].text.text='another backup';
    const other=await harness(alt);
    try{fs.copyFileSync(other.file,c.file)}finally{await other.cleanup()}
    const mismatch=await c.call(restore,a,true);
    assert.match(mismatch.error,/变化/);
    assert.deepEqual(c.methods,['GET']);
  });

  test('普通覆盖不能用来修复缺失节点，恢复与普通更新共用锁，画板变动会拦截',async t=>{
    const c=await fresh(t);
    const a=c.confirm(await c.preview());
    await c.call(update,{data:{nodes:c.original},dry_run:false,confirm_overwrite:true,expected_hash:a.expected_hash},true);
    c.methods=[];
    await withBoardLock(c.root,c.target.whiteboard_id,async()=>{
      const blocked=await c.call(restore,a,true);
      assert.match(blocked.error,/正在写入/);
    });
    assert.deepEqual(c.methods,[]);
    c.state[0].x=15;
    await c.call(restore,a,true);
    assert.deepEqual(c.methods,['GET']);
    c.reset(trimBranch(c.original));
    c.intercept=()=>{if(c.methods.length===2)c.state[0].x=15};
    const result=await c.call(restore,a,true);
    assert.equal(result.status,'not_submitted');
    assert.deepEqual(c.methods,['GET','GET']);
    assert.ok(fs.existsSync(result.backup_path));
  });

  test('恢复只提交一次，回读拒绝文字差异和连线错接，断线后不报成功',async t=>{
    const c=await fresh(t);
    const a=c.confirm(await c.preview());
    for(const kind of ['text','link','network']){
      c.reset(trimBranch(c.original));
      c.afterPost=()=>{
        if(kind==='network')throw Error('offline');
        if(kind==='text')c.state.find(n=>n.text).text.text+='!';
        if(kind==='link'){
          const x=c.state.find(n=>n.connector).connector;
          x.start.attached_object.id=x.start_object.id=c.state.find(n=>n.mind_map_node).id;
        }
      };
      const r=await c.call(restore,a,true);
      assert.equal(r.status,kind==='network'?'submission_unconfirmed':'readback_mismatch');
      assert.equal(r.readback.match,kind==='network');
      assert.deepEqual(c.methods,['GET','GET','POST','GET']);
    }
  });

  test('拒绝悬空、重复、循环、旧版只读结构和连接线冲突',()=>{
    for(const edit of [
      a=>a[0].mind_map_root.right_children.push('nonexistent'),
      a=>a[0].mind_map_root.right_children.push('a'),
      a=>a[2].mind_map.parent_id='b',
      a=>delete a[0].mind_map_root,
      a=>a[4].connector.start_object.id='b',
      a=>a[3].id='top',
      a=>{a[1].parent_id='b';a[3].parent_id='a'},
      a=>{a[4].connector.start_object.id=a[4].connector.start.attached_object.id='missing'}
    ]){
      const nodes=clone(source.nodes);edit(nodes);
      assert.throws(()=>prepareRebuild('board',{...source,nodes}));
    }
  });

  test('ID 映射保留同名文字、所有分支方向及顺序，识别图结构改变',()=>{
    const nodes=clone(source.nodes);
    const root=nodes[0].mind_map_root;
    root.up_children=root.right_children.splice(1,1);
    for(const [id,key] of [['l','left_children'],['d','down_children']]) {
      nodes.push({...clone(nodes[3]),id});
      root[key]=[id];
    }
    const p=prepareRebuild('test',{...source,nodes});
    assert.equal(p.nodes[0].text.text,'top');
    assert.deepEqual(p.nodes[0].mind_map_root.up_children,['r4']);
    const newIds=rekey(nodes,nodes.map((_,i)=>'other'+i)).reverse();
    assert.equal(compareRebuilt(nodes,newIds).match,true);
    newIds.find(x=>x.connector).connector.end.position.x=99;
    assert.equal(compareRebuilt(nodes,newIds).match,false);
    const reversed=clone(source.nodes);reversed[0].mind_map_root.right_children.reverse();
    assert.equal(compareRebuilt(source.nodes,reversed).match,false);
  });

  test('完全重复且不能推断映射的节点不能通过回读，空目标须明确返回完整数组',()=>{
    const nodes=[{type:'text_shape',id:'p',text:{text:'A'}},{type:'text_shape',id:'q',text:{text:'A'}}];
    assert.equal(compareRebuilt(nodes,rekey(nodes,['other1','other2'])).reason,'ambiguous_ids');
    assert.throws(()=>prepareRebuild('test',{...source,nodes}),/无法区分/);
    const plan=prepareRebuild('test',source);
    for(const current of [{},{nodes:null},{nodes:[],has_more:true},{nodes:[source.nodes[0],source.nodes[0]]}])assert.throws(()=>plan.inspect(current));
    assert.match(plan.inspect({nodes:[]}),/^[0-9a-f]{64}$/);
  });
}
~~~
<!-- /feishu-src -->

### test-migration.cjs

<!-- feishu-src test-migration.cjs c154bb2fca67ac8a0bb64075d1a062d821d5e44fe8cf26d5ced7e3cfa4dc24a3 -->
~~~javascript
'use strict';
// Real MCP transport and schemas, disposable state, no requests to external services.
const {test}=require('node:test');
const assert=require('node:assert/strict');
const fs=require('node:fs'),path=require('node:path'),os=require('node:os');
const {createHash}=require('node:crypto');
const fromCli=require('node:module').createRequire(fs.realpathSync(path.join(__dirname,'node_modules/@larksuiteoapi/lark-mcp/dist/cli.js')));
const {McpServer}=fromCli('@modelcontextprotocol/sdk/server/mcp.js');
const {Client}=fromCli('@modelcontextprotocol/sdk/client/index.js');
const {InMemoryTransport}=fromCli('@modelcontextprotocol/sdk/inMemory.js');
const {registerMigrationTools}=require('./migration-tools.cjs');
const {enterprise,personal}=require('./profiles.json');
const calc=data=>createHash('sha256').update(data).digest('hex');
const names={report:'migration_v1_capabilities',base:'docx_v1_documentBitable_ensure',table:'docx_v1_documentTable_create',
  del:'docx_v1_documentBlockChildren_batchDelete',backup:'docx_v1_document_snapshot',upload:'drive_v1_media_uploadAll',
  file:'docx_v1_documentFile_attach',down:'drive_v1_media_download',drive:'drive_v1_file_download',
  image:'board_v1_whiteboard_downloadAsImage',move:'wiki_v2_spaceNode_move'};
const p={document_id:'paper',block_id:'paper'};
const good=data=>Response.json({code:0,data});
const fail=()=>Response.json({code:99991679,msg:'do-not-forward'},{status:403,headers:{'x-tt-logid':'case1'}});
async function fixture(t){
  const dir=fs.mkdtempSync(path.join(fs.realpathSync(os.tmpdir()),'feishu-migration-'));
  const server=new McpServer({name:'mock',version:'1'}),client=new Client({name:'test',version:'1'});
  t.after(async()=>{
    await client.close();await server.close();
    assert.equal(path.dirname(fs.realpathSync(dir)),fs.realpathSync(os.tmpdir()));
    assert.ok(path.basename(dir).startsWith('feishu-migration-'));
    fs.rmSync(dir,{recursive:true,force:true});
  });
  const root={block_id:'paper',block_type:1,children:['old','keep']};
  const blocks=[root,{block_id:'old',parent_id:'paper',block_type:14,code:{elements:[{text_run:{content:'archived row'}}]}},
    {block_id:'keep',parent_id:'paper',block_type:2,text:{elements:[{text_run:{content:'preserve'}}]}}];
  const state={dir,rev:8,root,blocks,writes:[],requests:[],grants:enterprise.scopes,net:()=>undefined};
  const lookup=id=>blocks.find(b=>b.block_id===id);
  const fetchImpl=async(url,req)=>{
    const {pathname,origin,searchParams:q}=new URL(url);
    assert.equal(origin,'https://open.feishu.cn');assert.equal(req.redirect,'error');
    const route=pathname.replace(/^\/open-apis/,'');
    const data=req.body instanceof FormData?req.body:req.body&&JSON.parse(req.body);
    const call={route,q,data,method:req.method};
    state.requests.push(call);
    if(req.method!=='GET')state.writes.push(call);
    const special=await state.net(call);if(special)return special;
    if(route==='/docx/v1/documents/paper')return good({document:{document_id:'paper',revision_id:state.rev}});
    if(route.startsWith('/docx/')){
      assert.equal(q.get('document_revision_id'),String(state.rev));
      if(req.method!=='GET')assert.match(q.get('client_token'),/^[a-f0-9-]{36}$/);
      const [,id,suffix]=/^\/docx\/v1\/documents\/paper\/blocks(?:\/([^/]+)(.*))?$/.exec(route);
      if(req.method==='GET'){
        if(id&&!suffix)return good({block:lookup(id)});
        const items=id?lookup(id).children.map(lookup):blocks;
        return q.has('page_token')?good({items:items.slice(1),has_more:false}):
          good({items:items.slice(0,1),has_more:items.length>1,page_token:'page two/+'});
      }
      if(req.method==='DELETE'&&id==='paper'&&suffix==='/children/batch_delete'){
        root.children.splice(data.start_index,data.end_index-data.start_index);
        return good({document_revision_id:++state.rev});
      }
      if(req.method==='POST'&&id==='paper'&&suffix==='/children'){
        const input=data.children[0];let n;
        if(input.block_type===18){
          assert.deepEqual(input,{block_type:18,bitable:{view_type:1}});
          n={block_id:'embedded',block_type:18,bitable:{token:'appX_tblX',view_type:1}};
        }else{
          assert.deepEqual(input,{block_type:23,file:{token:''}});
          n={block_id:'view',block_type:33,children:['actualFile']};
          blocks.push({block_id:'actualFile',parent_id:'view',block_type:23,file:{}});
        }
        blocks.push(n);root.children.splice(data.index,0,n.block_id);
        return good({children:[n],document_revision_id:++state.rev});
      }
      if(req.method==='PATCH'&&id==='actualFile'){
        lookup(id).file.token=data.replace_file.token;return good({document_revision_id:++state.rev});
      }
      if(req.method==='POST'&&id==='paper'&&suffix==='/descendant'){
        assert.equal(data.descendants[0].block_type,31);
        const prefix='new'+state.rev+'_';
        const refs=data.descendants.map(b=>({temporary_block_id:b.block_id,block_id:prefix+b.block_id}));
        const added=structuredClone(data.descendants);
        for(const b of added){b.block_id=prefix+b.block_id;b.children=b.children.map(x=>prefix+x);}
        added[0].table.cells=added[0].children;
        if(state.alter)added[2].text.elements[0].text_run.content='wrong';
        blocks.push(...added);root.children.splice(data.index,0,added[0].block_id);
        return good({block_id_relations:refs,document_revision_id:++state.rev});
      }
    }
    if(route==='/bitable/v1/apps/appX/tables')return good({items:[{table_id:'tblX'}],has_more:false});
    if(route==='/drive/v1/medias/upload_all'){
      state.bytes=Buffer.from(await data.get('file').arrayBuffer());return good({file_token:'asset'});
    }
    if(route==='/drive/v1/medias/asset/download')return new Response(state.bytes);
    throw Error('unexpected request');
  };
  registerMigrationTools(server,{stateDir:dir,fromCli,grant:async()=>state.grants,token:async()=>({token:'ephemeral',scopes:state.after??state.grants}),fetchImpl});
  const [a,b]=InMemoryTransport.createLinkedPair();await Promise.all([server.connect(a),client.connect(b)]);
  const call=async(name,args={},error=false)=>{
    const result=await client.callTool({name:names[name],arguments:{useUAT:true,...args}});
    assert.equal(!!result.isError,error,result.content[0].text.slice(0,300));
    assert.ok(!JSON.stringify(result).includes('do-not-forward'));
    try{return JSON.parse(result.content[0].text);}catch{if(error)return {};throw Error('invalid test result');}
  };
  const submit=async(name,args,extra={},error=false)=>{
    const n=state.writes.length;const pre=await call(name,args);assert.equal(pre.dry_run,true);
    assert.equal(state.writes.length,n);assert.ok(pre.expected_hash);
    return call(name,{...args,dry_run:false,expected_hash:pre.expected_hash,...extra},error);
  };
  return Object.assign(state,{client,call,submit,lookup,local:(name,bytes)=>{const f=path.join(dir,name);fs.writeFileSync(f,bytes);return f;}});
}
test('工具注册、授权差异、旧授权可诊断且不外发，企业权限不进入个人版',async t=>{
  const s=await fixture(t);
  assert.deepEqual((await s.client.listTools()).tools.map(t=>t.name).sort(),Object.values(names).sort());
  assert.equal(enterprise.expected.length,60);assert.equal(personal.expected.length,19);
  assert.deepEqual(enterprise.scopes,require('./scopes-enterprise.json').scopes.user);
  assert.deepEqual(enterprise.scopes.slice(22),require('./scopes-enterprise-delta.json').scopes.user);
  assert.equal(personal.scopes.length,6);
  assert.ok(!personal.expected.some(n=>Object.values(names).includes(n)));
  s.grants=enterprise.baseline_scopes;
  const d=await s.call('report');assert.equal(d.missing_scopes.length,14);
  assert.deepEqual(d.missing_by_operation.new_app,['base:app:create']);
  assert.deepEqual(d.missing_by_operation.remove_blocks,['docx:document']);
  assert.deepEqual((await s.call('down',{path:{file_token:'asset'}},true)).missing_scopes,['docs:document.media:download']);
  await s.call('report',{useUAT:false},true);
  s.after=s.grants;s.grants=enterprise.scopes;
  await s.call('down',{path:{file_token:'asset'}},true);
  assert.equal(s.requests.length,0);
});
test('内嵌表先创建再回读，分页复用，多个候选拒绝猜测',async t=>{
  const s=await fixture(t);
  const r=await s.submit('base',{path:p,index:1});
  assert.equal(r.app_token,'appX');assert.equal(r.table_id,'tblX');assert.equal(r.status,'verified');
  assert.equal((await s.call('base',{path:p,dry_run:false})).status,'reused');
  s.blocks.push({...s.lookup('embedded'),block_id:'another'});s.root.children.push('another');
  assert.equal((await s.call('base',{path:p},true)).error,'select_existing_block');
  assert.equal((await s.call('base',{path:p,existing_block_id:'embedded'})).status,'reused');assert.equal(s.writes.length,1);
});
test('原生表格按单元格及链接回读，保留旧代码，错值拦截',async t=>{
  const s=await fixture(t);const args={path:p,data:{index:0,rows:[['名称','值'],[{text:'步骤',link:'https://example.org/page#row'},'0.025']]}};
  const r=await s.submit('table',args);assert.equal(r.cells,4);assert.equal(r.source_removed,false);
  assert.ok(s.root.children.includes('old'));assert.equal(s.writes[0].data.descendants[1].block_type,32);
  s.alter=true;const bad=await s.submit('table',args,{},true);assert.deepEqual(bad.failed_cells,[[0,0]]);
  await s.call('table',{path:p,data:{index:0,rows:[['x'],['x','y']]}},true);
  assert.equal(s.writes.length,2);
});
const remove={path:p,data:{start_index:0,end_index:1}};
const confirmed={expected_block_ids:['old'],confirm_delete:true,backup_verified:true};
test('删除需要确认、备份与相同版本，区间和协作变更均检查',async t=>{
  const s=await fixture(t);const preview=await s.call('del',remove);assert.deepEqual(preview.block_ids,['old']);
  await s.submit('del',remove,{...confirmed,backup_verified:false},true);
  await s.submit('del',remove,{...confirmed,expected_block_ids:['keep']},true);
  s.rev++;await s.call('del',{...remove,dry_run:false,expected_hash:preview.expected_hash,...confirmed},true);
  await s.call('del',{path:p,data:{start_index:1,end_index:1}},true);
  assert.equal(s.writes.length,0);
});
test('加密快照读回、半开区间删除、分页查看与拒绝损坏快照',async t=>{
  const s=await fixture(t);const r=await s.submit('del',remove,confirmed);
  assert.equal(r.status,'verified');assert.deepEqual(s.root.children,['keep']);
  assert.equal(s.writes[0].q.get('document_revision_id'),'8');assert.equal(s.writes[0].method,'DELETE');
  const a={path:{document_id:'paper'},backup_id:r.snapshot.backup_id,offset:1,count:1};
  const current=await s.call('backup',a);assert.equal(current.items[0].block_id,'old');assert.equal(current.sha256,r.snapshot.sha256);
  const dir=path.join(s.dir,'DocBackups'),file=path.join(dir,fs.readdirSync(dir)[0]);
  assert.ok(!fs.readFileSync(file).includes('archived row'));fs.writeFileSync(file,'corrupt');
  await s.call('backup',a,true);await s.call('backup',{...a,path:{document_id:'other'}},true);
});
test('分页中断、授权错误和写请求断线都不得记作成功或重发',async t=>{
  const s=await fixture(t);
  s.net=({route})=>route.endsWith('/blocks')?good({items:[s.root],has_more:true}):undefined;
  await s.submit('del',remove,confirmed,true);assert.equal(s.writes.length,0);
  s.net=()=>fail();const r=await s.call('base',{path:p},true);assert.equal(r.code,99991679);assert.equal(r.log_id,'case1');
  s.net=({method})=>{if(method==='POST')throw Error('do-not-forward');};
  const d=await s.submit('base',{path:p},{},true);assert.equal(d.error,'submission_unconfirmed');assert.equal(s.writes.length,1);
});
test('HTML 原件创建视图，使用内层文件块上传和回绑，下载校验相同字节',async t=>{
  const s=await fixture(t);const body='<html><body>内容</body></html>';
  const file_path=s.local('原件 1.html',body);
  const r=await s.submit('file',{path:p,data:{mode:'insert',file_path,index:2}});
  assert.equal(r.status,'verified');assert.equal(r.sha256,calc(body));
  assert.equal(r.file_block_id,'actualFile');assert.equal(r.view_block_id,'view');
  const form=s.writes[1].data;assert.equal(form.get('parent_type'),'docx_file');assert.equal(form.get('parent_node'),'actualFile');
  assert.equal(JSON.parse(form.get('extra')).drive_route_token,'paper');assert.equal(form.get('file_name'),'原件 1.html');
  assert.equal(s.writes[2].data.replace_file.token,'asset');assert.equal(s.writes[2].method,'PATCH');
  await s.call('file',{path:p,data:{mode:'insert',file_path,index:2}},true);
  await s.call('file',{path:{...p,block_id:'actualFile'},data:{mode:'bind_empty',file_path}},true);
  assert.equal(s.writes.length,3);
});
test('PDF 绑定前版本变化，回传空块和素材标识，接续不重传',async t=>{
  const s=await fixture(t);const file_path=s.local('slides.pdf','%PDF-1.7 test');
  s.net=({route})=>{if(route.endsWith('upload_all'))s.rev++;};
  const fail=await s.submit('file',{path:p,data:{mode:'insert',file_path,index:2}},{},true);
  assert.equal(fail.progress.file_block_id,'actualFile');assert.equal(fail.progress.file_token,'asset');
  assert.equal(fail.error,'document_changed_before_bind');assert.equal(s.writes.length,2);
  s.net=()=>undefined;
  const r=await s.submit('file',{path:{...p,block_id:'actualFile'},data:{mode:'bind_empty',file_path,uploaded_file_token:'asset'}});
  assert.equal(r.status,'verified');assert.equal(s.writes.length,3);
});
test('多维表格附件的高级权限参数、字节差异、临时文件清理和其他二进制接口',async t=>{
  const s=await fixture(t);s.bytes=Buffer.from('sample');
  const params={path:{file_token:'asset'},bitable:{table_id:'tblX',field_id:'field',record_id:'row'},save_local:true};
  await s.call('down',{...params,expected_sha256:'0'.repeat(64)},true);
  assert.equal(fs.readdirSync(path.join(s.dir,'Downloads')).length,0);
  const r=await s.call('down',{...params,expected_sha256:calc(s.bytes)});
  assert.equal(r.status,'verified');assert.deepEqual(fs.readFileSync(r.saved_path),s.bytes);
  assert.deepEqual(JSON.parse(s.requests[0].q.get('extra')),{bitablePerm:{tableId:'tblX',attachments:{field:{row:['asset']}}}});
  s.net=()=>new Response(s.bytes,{status:206});await s.call('down',params,true);
  s.net=()=>new Response(s.bytes);await s.call('image',{path:{whiteboard_id:'diagram'}});
  assert.equal(s.requests.at(-1).route,'/board/v1/whiteboards/diagram/download_as_image');
  const png=Buffer.from('89504e470d0a1a0a','hex');s.net=()=>new Response(png);
  const response=await s.client.callTool({name:names.image,arguments:{path:{whiteboard_id:'diagram'},include_image:true}});
  assert.equal(response.content[1].type,'image');assert.equal(response.content[1].data,png.toString('base64'));
  await s.call('drive',{path:{file_token:'plain'}});assert.equal(s.requests.at(-1).route,'/drive/v1/files/plain/download');
  assert.equal(s.writes.length,0);
});
test('旧版图片上传兼容，文件不冒充图片，预览后改动与非法路径被拒绝',async t=>{
  const s=await fixture(t);const picture=Buffer.concat([Buffer.from('89504e470d0a1a0a','hex'),Buffer.alloc(12)]);
  const file_path=s.local('pic.png',picture);
  const data={file_path,parent_type:'docx_image',parent_node:'image'};
  assert.equal((await s.call('upload',{data,dry_run:false})).data.file_token,'asset');
  const doc=s.local('demo.pdf','%PDF-1.7');
  await s.call('upload',{data:{...data,file_path:doc}},true);
  const other={...data,file_path:doc,parent_type:'bitable_file',parent_node:'appX'};
  const r=await s.call('upload',{data:other});fs.appendFileSync(doc,'change');
  await s.call('upload',{data:other,expected_hash:r.expected_hash,dry_run:false},true);
  for(const name of ['https://example.org/source.pdf','../note.txt',s.local('bad.pdf','not a pdf'),s.local('settings.ini',''),s.local('secrets.txt','')])
    await s.call('upload',{data:{...other,file_path:name}},true);
  assert.equal(s.writes.length,1);
});
test('超过 20 MiB 自动分片，按服务端策略校验分片数量和最后一片，失败不重复提交',async t=>{
  const s=await fixture(t);const size=20*1024*1024+27;const file_path=s.local('movie.mp4',Buffer.alloc(size,1));
  const data={parent_type:'bitable_file',parent_node:'appX',file_path};
  const parts=[];let reject=false;
  s.net=({route,data})=>{
    if(route.endsWith('upload_prepare')){
      assert.equal(data.size,size);assert.equal(data.parent_type,'bitable_file');assert.equal(JSON.parse(data.extra).drive_route_token,'appX');
      return good({upload_id:'batch',block_num:6,block_size:4194304});
    }
    if(route.endsWith('upload_part')){
      if(reject)return fail();
      assert.equal(data.get('upload_id'),'batch');assert.equal(+data.get('seq'),parts.length);
      assert.equal(+data.get('size'),data.get('file').size);parts.push(+data.get('size'));return good({});
    }
    if(route.endsWith('upload_finish')){assert.deepEqual(data,{upload_id:'batch',block_num:6});return good({file_token:'asset'});}
  };
  const out=await s.submit('upload',{data});assert.equal(out.data.file_token,'asset');assert.equal(out.transfer,'chunked');
  assert.equal(parts.reduce((x,y)=>x+y),size);assert.equal(parts.at(-1),27);
  reject=true;await s.submit('upload',{data},{},true);assert.equal(s.writes.length,10);assert.ok(s.writes.at(-1).route.endsWith('upload_part'));
});
test('知识库归档检查树、跨空间确认与移动后父节点，禁止移动到自己的下级',async t=>{
  const s=await fixture(t);
  const node=(name,space,child,parent)=>({node_token:name,space_id:space,has_child:child,parent_node_token:parent,obj_token:'doc'+name,obj_type:'docx',title:name});
  const nodes={a:node('a','1',true,'base'),b:node('b','2',false,'library'),c:node('c','1',false,'a')};
  s.net=({route,q,data})=>{
    if(route.endsWith('get_node'))return good({node:nodes[q.get('token')]});
    if(route.endsWith('/nodes'))return good({items:[nodes.c],has_more:false});
    if(route==='/wiki/v2/spaces/1/nodes/a/move'){
      assert.equal(data.target_parent_token,'b');nodes.a.parent_node_token='b';nodes.a.space_id=nodes.c.space_id='2';return good({node:nodes.a});
    }
  };
  const common={path:{space_id:'1',node_token:'a'},data:{target_space_id:'2',target_parent_token:'b'}};
  const flags={confirm_move:true,backup_verified:true,confirm_subtree:true,confirm_cross_space:true};
  await s.call('move',{...common,data:{target_parent_token:'c',target_space_id:'1'}},true);
  await s.submit('move',common,{...flags,confirm_subtree:false},true);await s.submit('move',common,{...flags,confirm_cross_space:false},true);
  assert.equal(s.writes.length,0);
  const r=await s.submit('move',common,flags);assert.equal(r.moved_count,2);assert.equal(r.node.parent_node_token,'b');
  assert.equal(s.writes.length,1);
});
~~~
<!-- /feishu-src -->

### pnpm-lock.yaml

<!-- feishu-src pnpm-lock.yaml 8ec48606bc3b83dc321c89a22235c22763c92b773e84d3e05fee0b1b0ebc6a3b -->
~~~yaml
lockfileVersion: '9.0'

settings:
  autoInstallPeers: true
  excludeLinksFromLockfile: false

importers:

  .:
    dependencies:
      '@larksuiteoapi/lark-mcp':
        specifier: 0.5.1
        version: 0.5.1(debug@4.4.3)(zod@4.6.7)

packages:

  '@hono/node-server@2.1.11':
    resolution: {integrity: sha512-KzKz9vl4vvr1vgLHamj+g5uonbrj5NwAdO3yzOS6cd2HjALVeOgTgeZOyAzNxejbkfOOPIcvuf/Tg8l1pEFLog==}
    engines: {node: '>=20'}
    peerDependencies:
      hono: ^4 || ^5.0.0-0

  '@larksuiteoapi/lark-mcp@0.5.1':
    resolution: {integrity: sha512-KgSzQIvVFUTHKjmTvAg3sSeyIZJ35CXMZQ3HygwT8/tQzDkuM4RsUSoVK4TVJKVsKCHP3QBOV9sAyBmMCBNc9g==}
    engines: {node: '>=20.0.0'}
    hasBin: true

  '@larksuiteoapi/node-sdk@1.77.0':
    resolution: {integrity: sha512-ms59x9idWwH86jnxKPspxvo9g5dZev9Ixx0G/uPxNSfPYkhBA76tLljS90NXcqV7tU8RHgdcMS87+z+D03yWTg==}

  '@modelcontextprotocol/sdk@1.32.2':
    resolution: {integrity: sha512-SWsVtH/0vULSQStoZ6xxH2K09Li8fXYTMC64ZeogCdpZ3XSi1eCPOByV1OpuJxuI3OcmHhosDWYyii07tpPsLw==}
    engines: {node: '>=18'}
    peerDependencies:
      '@cfworker/json-schema': ^4.1.1
      zod: ^3.25 || ^4.0
    peerDependenciesMeta:
      '@cfworker/json-schema':
        optional: true

  '@protobufjs/aspromise@1.1.2':
    resolution: {integrity: sha512-j+gKExEuLmKwvz3OgROXtrJ2UG2x8Ch2YZUxahh+s1F2HZ+wAceUNLkvy6zKCPVRkU++ZWQrdxsUeQXmcg4uoQ==}

  '@protobufjs/base64@1.1.2':
    resolution: {integrity: sha512-AZkcAA5vnN/v4PDqKyMR5lx7hZttPDgClv83E//FMNhR2TMcLUhfRUBHCmSl0oi9zMgDDqRUJkSxO3wm85+XLg==}

  '@protobufjs/codegen@2.0.5':
    resolution: {integrity: sha512-zgXFLzW3Ap33e6d0Wlj4MGIm6Ce8O89n/apUaGNB/jx+hw+ruWEp7EwGUshdLKVRCxZW12fp9r40E1mQrf/34g==}

  '@protobufjs/eventemitter@1.1.1':
    resolution: {integrity: sha512-vW1GmwMZNnL+gMRaovlh9yZX74kc+TTU3FObkkurpMaRtBfLP3ldjS9KQWlwZgraRE0+dheEEoAxdzcJQ8eXZg==}

  '@protobufjs/fetch@1.1.1':
    resolution: {integrity: sha512-GpptLrs57adMSuHi3VNj0mAF8dwh36LMaYF6XyJ6JMWlVsc+t42tm1HSEDmOs3A8fC9yyeisgLhsTVQokOZ0zw==}

  '@protobufjs/float@1.0.2':
    resolution: {integrity: sha512-Ddb+kVXlXst9d+R9PfTIxh1EdNkgoRe5tOX6t01f1lYWOvJnSPDBlG241QLzcyPdoNTsblLUdujGSE4RzrTZGQ==}

  '@protobufjs/path@1.1.2':
    resolution: {integrity: sha512-6JOcJ5Tm08dOHAbdR3GrvP+yUUfkjG5ePsHYczMFLq3ZmMkAD98cDgcT2iA1lJ9NVwFd4tH/iSSoe44YWkltEA==}

  '@protobufjs/pool@1.1.0':
    resolution: {integrity: sha512-0kELaGSIDBKvcgS4zkjz1PeddatrjYcmMWOlAuAPwAeccUrPHdUqo/J6LiymHHEiJT5NrF1UVwxY14f+fy4WQw==}

  '@protobufjs/utf8@1.1.2':
    resolution: {integrity: sha512-b1UQwcEZ4yCnMCD8DAL1VlbvBJE9/IX4FTIp7BG1xYpf29SLazLSrqUkj4w7Y5y7cCVP6E5tcqqcI0xemPkHug==}

  '@tootallnate/quickjs-emscripten@0.23.0':
    resolution: {integrity: sha512-C5Mc6rdnsaJDjO3UpGW/CQTHtCKaYlScZTly4JIu97Jxo/odCiH0ITnDXSJPTOrEKk/ycSZ0AOgTmkDtkOsvIA==}

  '@types/node@26.6.11':
    resolution: {integrity: sha512-uUyQ2XLEz+EXh34lmS3GhKrkqn/8FU7KUiKRpk347At2bmnMVWss45yz8b4FG/tUtmV1tV/+TVkITItPROyeeQ==}

  accepts@2.0.0:
    resolution: {integrity: sha512-5cvg6CtKwfgdmVqY1WIiXKc3Q1bkRqGLi+2W/6ao+6Y7gu/RCwRuAhGEzh5B4KlszSuTLgZYuqFqo5bImjNKng==}
    engines: {node: '>= 0.6'}

  agent-base@6.0.2:
    resolution: {integrity: sha512-RZNwNclF7+MS/8bDg70amg32dyeZGZxiDuQmZxKLAlQjr3jGyLx+4Kkk58UO7D2QdgFIQCovuSuZESne6RG6XQ==}
    engines: {node: '>= 6.0.0'}

  agent-base@7.1.4:
    resolution: {integrity: sha512-MnA+YT8fwfJPgBx3m60MNqakm30XOkyIoH1y6huTQvC0PwZG7ki8NacLBcrPbNoo8vEZy7Jpuk7+jMO+CUovTQ==}
    engines: {node: '>= 14'}

  ajv-formats@3.0.1:
    resolution: {integrity: sha512-8iUql50EUR+uUcdRQ3HDqa6EVyo3docL8g5WJ3FNcWmu62IbkGUue/pEyLBW8VGKKucTPgqeks4fIU1DA4yowQ==}
    peerDependencies:
      ajv: ^8.0.0
    peerDependenciesMeta:
      ajv:
        optional: true

  ajv@8.20.0:
    resolution: {integrity: sha512-Thbli+OlOj+iMPYFBVBfJ3OmCAnaSyNn4M1vz9T6Gka5Jt9ba/HIR56joy65tY6kx/FCF5VXNB819Y7/GUrBGA==}

  ast-types@0.13.4:
    resolution: {integrity: sha512-x1FCFnFifvYDDzTaLII71vG5uvDwgtmDTEVWAxrgeiR8VjMONcCXJx7E+USjDtHlwFmt9MysbqgF9b9Vjr6w+w==}
    engines: {node: '>=4'}

  asynckit@0.4.0:
    resolution: {integrity: sha512-Oei9OH4tRh0YqU3GxhX79dM/mwVgvbZJaSNaRk+bshkj0S5cfHcgYakreBjrHwatXKbz+IoIdYLxrKim2MjW0Q==}

  axios@1.22.0:
    resolution: {integrity: sha512-lVasoE0YvI6ep7jo1dAsukB7lV6VO7uqQZv03ylIc4g7Y2Vamnl0Fim+EBPgp24gUPgqbDXRAMvynAW4KK119g==}

  base64-js@1.5.1:
    resolution: {integrity: sha512-AKpaYlHn8t4SVbOHCy+b5+KKgvR4vrsD8vbvrbiQJps7fKDTkjkDry6ji0rUJjC0kzbNePLwzxq8iypo41qeWA==}

  basic-ftp@5.3.1:
    resolution: {integrity: sha512-bopVNp6ugyA150DDuZfPFdt1KZ5a94ZDiwX4hMgZDzF+GttD80lEy8kj98kbyhLXnPvhtIo93mdnLIjpCAeeOw==}
    engines: {node: '>=10.0.0'}

  bl@4.1.0:
    resolution: {integrity: sha512-1W07cM9gS6DcLperZfFSj+bWLtaPGSOHWhPiGzXmvVJbRLdG82sH/Kn8EtW1VqWVA54AKf2h5k5BbnIbwF3h6w==}

  body-parser@2.4.0:
    resolution: {integrity: sha512-Ifk1KcLrxaGt1occQagQNFNNOqRt1LFuehEnHHzB8Z6cRgIxRU1TBaiIsUiCdA+gy5PL7Y1IX31DNKkRmxtXjQ==}
    engines: {node: '>=18'}

  buffer@5.7.1:
    resolution: {integrity: sha512-EHcyIPBQ4BSGlvjB16k5KgAJ27CIsHY/2JBmCRReo48y9rQ3MaUzWX3KVlBa4U7MyX02HdVj0K7C3WaB3ju7FQ==}

  bytes@3.1.2:
    resolution: {integrity: sha512-/Nf7TyzTx6S3yRJObOAV7956r8cr2+Oj8AC5dt8wSP3BQAoeX58NoHyCU8P8zGkNXStjTSi6fzO6F0pBdcYbEg==}
    engines: {node: '>= 0.8'}

  call-bind-apply-helpers@1.0.2:
    resolution: {integrity: sha512-Sp1ablJ0ivDkSzjcaJdxEunN5/XvksFJ2sMBFfq6x0ryhQV/2b/KwFe21cMpmHtPOSij8K99/wSfoEuTObmuMQ==}
    engines: {node: '>= 0.4'}

  call-bound@1.0.4:
    resolution: {integrity: sha512-+ys997U96po4Kx/ABpBCqhA9EuxJaQWDQg7295H4hBphv3IZg0boBKuwYpt4YXp6MZ5AmZQnU/tyMTlRpaSejg==}
    engines: {node: '>= 0.4'}

  chownr@1.1.4:
    resolution: {integrity: sha512-jJ0bqzaylmJtVnNgzTeSOs8DPavpbYgEr/b0YL8/2GO3xJEhInFmhKMUnEJQjZumK7KXGFhUy89PrsJWlakBVg==}

  combined-stream@1.0.8:
    resolution: {integrity: sha512-FQN4MRfuJeHf7cBbBMJFXhKSDq+2kAArBlmRBvcvFE5BB1HZKXtSFASDhdlz9zOYwxh8lDdnvmMOe/+5cdoEdg==}
    engines: {node: '>= 0.8'}

  commander@13.1.0:
    resolution: {integrity: sha512-/rFeCpNJQbhSZjGVwO9RFV3xPqbnERS8MmIQzCtD/zl6gpJuV/bMLuN92oG3F7d8oDEHHRrujSXNUr8fpjntKw==}
    engines: {node: '>=18'}

  content-disposition@2.0.1:
    resolution: {integrity: sha512-e+H0ZXHSWYrENhQzw1LPuP4oF5MzVKmDU6d3hxlvaPEYLLg62MxtQNPRx4SYSuYJSBUgnQIG4HIN2tEtNv7Dog==}
    engines: {node: '>=18'}

  content-type@1.0.5:
    resolution: {integrity: sha512-nTjqfcBFEipKdXCv4YDQWCfmcLZKm81ldF0pAopTvyrFGVbcR6P/VAAd5G7N+0tTr8QqiU0tFadD6FK4NtJwOA==}
    engines: {node: '>= 0.6'}

  content-type@2.1.0:
    resolution: {integrity: sha512-mj7UPXE0jaqaOsukNZRUEfEi2AcL7C/vwmwcHV0O97eO1E1pxBZuyjlZrx5seTaNBg1U6+o35wpa35Qfcc+7ag==}
    engines: {node: '>=18'}

  cookie-signature@1.2.2:
    resolution: {integrity: sha512-D76uU73ulSXrD1UXF4KE2TMxVVwhsnCgfAyTg9k8P6KGZjlXKrOLe4dJQKI3Bxi5wjesZoFXJWElNWBjPZMbhg==}
    engines: {node: '>=6.6.0'}

  cookie@0.7.2:
    resolution: {integrity: sha512-yki5XnKuf750l50uGTllt6kKILY4nQ1eNIQatoXEByZ5dWgnKqbnqmTrBE5B4N7lrMJKQ2ytWMiTO2o0v6Ew/w==}
    engines: {node: '>= 0.6'}

  cors@2.8.6:
    resolution: {integrity: sha512-tJtZBBHA6vjIAaF6EnIaq6laBBP9aq/Y3ouVJjEfoHbRBcHBAHYcMh/w8LDrk2PvIMMq8gmopa5D4V8RmbrxGw==}
    engines: {node: '>= 0.10'}

  cross-spawn@7.1.2:
    resolution: {integrity: sha512-8BPK2r+sKWC8sDinRwLwrFMq2lXTBBwzYYEB9LiCznfMurOi4FOvQflq3XOLGG+HPdMSVpe+k/s96+AtDEOgPg==}
    engines: {node: '>= 8'}

  data-uri-to-buffer@6.0.2:
    resolution: {integrity: sha512-7hvf7/GW8e86rW0ptuwS3OcBGDjIi6SZva7hCyWC0yYry2cOPmLIjXAUHI6DK2HsnwJd9ifmt57i8eV2n4YNpw==}
    engines: {node: '>= 14'}

  debug@4.4.3:
    resolution: {integrity: sha512-RGwwWnwQvkVfavKVt22FGLw+xYSdzARwm0ru6DhTVA3umU5hZc28V3kO4stgYryrTlLpuvgI9GiijltAjNbcqA==}
    engines: {node: '>=6.0'}
    peerDependencies:
      supports-color: '*'
    peerDependenciesMeta:
      supports-color:
        optional: true

  decompress-response@6.0.0:
    resolution: {integrity: sha512-aW35yZM6Bb/4oJlZncMH2LCoZtJXTRxES17vE3hoRiowU2kWHaJKFkSBDnDR+cm9J+9QhXmREyIfv0pji9ejCQ==}
    engines: {node: '>=10'}

  deep-extend@0.6.0:
    resolution: {integrity: sha512-LOHxIOaPYdHlJRtCQfDIVZtfw/ufM8+rVj649RIHzcm/vGwQRXFt6OPqIFWsm2XEMrNIEtWR64sY1LEKD2vAOA==}
    engines: {node: '>=4.0.0'}

  define-lazy-prop@2.0.0:
    resolution: {integrity: sha512-Ds09qNh8yw3khSjiJjiUInaGX9xlqZDY7JVryGxdxV7NPeuqQfplOpQ66yJFZut3jLa5zOwkXw1g9EI2uKh4Og==}
    engines: {node: '>=8'}

  degenerator@5.0.1:
    resolution: {integrity: sha512-TllpMR/t0M5sqCXfj85i4XaAzxmS5tVA16dqvdkMwGmzI+dXLXnw3J+3Vdv7VKw+ThlTMboK6i9rnZ6Nntj5CQ==}
    engines: {node: '>= 14'}

  delayed-stream@1.0.0:
    resolution: {integrity: sha512-ZySD7Nf91aLB0RxL4KGrKHBXl7Eds1DAmEdcoVawXnLD7SDhpNgtuII2aAkg7a7QS41jxPSZ17p4VdGnMHk3MQ==}
    engines: {node: '>=0.4.0'}

  depd@2.0.0:
    resolution: {integrity: sha512-g7nH6P6dyDioJogAAGprGpCtVImJhpPk/roCzdb3fIh61/s/nPsfR6onyMwkCAR/OlC3yBC0lESvUoQEAssIrw==}
    engines: {node: '>= 0.8'}

  detect-libc@2.1.2:
    resolution: {integrity: sha512-Btj2BOOO83o3WyH59e8MgXsxEQVcarkUOpEYrubB0urwnN10yQ364rsiByU11nZlqWYZm05i/of7io4mzihBtQ==}
    engines: {node: '>=8'}

  dotenv@16.6.1:
    resolution: {integrity: sha512-uBq4egWHTcTt33a72vpSG0z3HnPuIl6NqYcTrKEg2azoEyl2hpW0zqlxysq2pK9HlDIHyHyakeYaYnSAwd8bow==}
    engines: {node: '>=12'}

  dunder-proto@1.0.1:
    resolution: {integrity: sha512-KIN/nDJBQRcXw0MLVhZE9iQHmG68qAVIBg9CqmUYjmQIhgij9U5MFvrqkUL5FbtyyzZuOeOt0zdeRe4UY7ct+A==}
    engines: {node: '>= 0.4'}

  ee-first@1.1.1:
    resolution: {integrity: sha512-WMwm9LhRUo+WUaRN+vRuETqG89IgZphVSNkdFgeb6sS/E4OrDIN7t48CAewSHXc6C8lefD8KKfr5vY61brQlow==}

  encodeurl@2.0.3:
    resolution: {integrity: sha512-mIteYONiEfc4xWf2F1WXovh1c8npzS00vNeiUPdwFF+QlVJni+gNvpQltLMQhob8rew/bWWc/bGTuUr0EUGt0w==}
    engines: {node: '>= 0.8'}

  end-of-stream@1.4.5:
    resolution: {integrity: sha512-ooEGc6HP26xXq/N+GCGOT0JKCLDGrq2bQUZrQ7gyrJiZANJ/8YDTxTpQBXGMn+WbIQXNVpyWymm7KYVICQnyOg==}

  env-paths@2.2.1:
    resolution: {integrity: sha512-+h1lkLKhZMTYjog1VEpJNG7NZJWcuc2DDk/qsqSTRRCOXiLjeQ1d1/udrUGhqMxUgAlwKNZ0cf2uqan5GLuS2A==}
    engines: {node: '>=6'}

  es-define-property@1.0.1:
    resolution: {integrity: sha512-e3nRfgfUZ4rNGL232gUgX06QNyyez04KdjFrF+LTRoOXmrOgFKDg4BCdsjW8EnT69eqdYGmRpJwiPVYNrCaW3g==}
    engines: {node: '>= 0.4'}

  es-errors@1.3.0:
    resolution: {integrity: sha512-Zf5H2Kxt2xjTvbJvP2ZWLEICxA6j+hAmMzIlypy4xcBg1vKVnx89Wy0GbS+kf5cwCVFFzdCFh2XSCFNULS6csw==}
    engines: {node: '>= 0.4'}

  es-object-atoms@1.1.2:
    resolution: {integrity: sha512-HWcBoN6NileqtSydK2FqHbS/LoDd2pqrnQHLyJzBj4kOp/ky2MWMN694xOfkK8/SnUsW2DH7EfyVlydKCsm1Zw==}
    engines: {node: '>= 0.4'}

  es-set-tostringtag@2.1.0:
    resolution: {integrity: sha512-j6vWzfrGVfyXxge+O0x5sh6cvxAog0a/4Rdd2K36zCMV5eJ+/+tOAngRO8cODMNWbVRdVlmGZQL2YS3yR8bIUA==}
    engines: {node: '>= 0.4'}

  escape-html@1.0.3:
    resolution: {integrity: sha512-NiSupZ4OeuGwr68lGIeym/ksIZMJodUGOSCZ/FSnTxcrekbvqrgdUxlJOMpijaKZVjAJrWrGs/6Jy8OMuyj9ow==}

  escodegen@2.1.0:
    resolution: {integrity: sha512-2NlIDTwUWJN0mRPQOdtQBzbUHvdGY2P1VXSyU83Q3xKxM7WHX2Ql8dKq782Q9TgQUNOLEzEYu9bzLNj1q88I5w==}
    engines: {node: '>=6.0'}
    hasBin: true

  esprima@4.0.1:
    resolution: {integrity: sha512-eGuFFw7Upda+g4p+QHvnW0RyTX/SVeJBDM/gCtMARO0cLuT2HcEKnTPvhjV6aGeqrCB/sbNop0Kszm0jsaWU4A==}
    engines: {node: '>=4'}
    hasBin: true

  estraverse@5.3.0:
    resolution: {integrity: sha512-MMdARuVEQziNTeJD8DgMqmhwR11BRQ/cBP+pLtYdSTnf3MIO8fFeiINEbX36ZdNlfU/7A9f3gUw49B3oQsvwBA==}
    engines: {node: '>=4.0'}

  esutils@2.0.3:
    resolution: {integrity: sha512-kVscqXk4OCp68SZ0dkgEKVi6/8ij300KBWTJq32P/dYeWTSwK41WyTxalN1eRmA5Z9UU/LX9D7FWSmV9SAYx6g==}
    engines: {node: '>=0.10.0'}

  etag@1.8.1:
    resolution: {integrity: sha512-aIL5Fx7mawVa300al2BnEE4iNvo1qETxLrPI/o05L7z6go7fCw1J6EQmbK4FmJ2AS7kgVF/KEZWufBfdClMcPg==}
    engines: {node: '>= 0.6'}

  eventsource-parser@3.1.1:
    resolution: {integrity: sha512-EKN1vKAMcZ8MlYMpaNuxN6R9yakzH6uajHcHVTqWJzvu5pWw9DyhbP35HH8MVBQ+dZjAfDxk+A8NiR9KWaXiyQ==}
    engines: {node: '>=18.0.0'}

  eventsource@3.0.7:
    resolution: {integrity: sha512-CRT1WTyuQoD771GW56XEZFQ/ZoSfWid1alKGDYMmkt2yl8UXrVR4pspqWNEcqKvVIzg6PAltWjxcSSPrboA4iA==}
    engines: {node: '>=18.0.0'}

  expand-template@2.0.3:
    resolution: {integrity: sha512-XYfuKMvj4O35f/pOXLObndIRvyQ+/+6AhODh+OKWj9S9498pHHn/IMszH+gt0fBCRWMNfk1ZSp5x3AifmnI2vg==}
    engines: {node: '>=6'}

  express-rate-limit@8.7.5:
    resolution: {integrity: sha512-wi+v38cx2EqD0JnhE/e74o5tFqKWUOAPFJIgyEiqJ8v2MNpoOAA3kI2hXYOI+YM+HE5yqbdAlVxm2GqOIeYOgA==}
    engines: {node: '>= 16'}
    peerDependencies:
      express: '>= 4.11'

  express@5.3.0:
    resolution: {integrity: sha512-qCqy1xSoaugxOD4IVHb1ZWdkvCF2W3aE2okKouWj8VwJ+ztskSiXoBnCSJqfKT+cVPJhuJqe9YLbY425+Zh00g==}
    engines: {node: '>= 18'}

  fast-deep-equal@3.1.3:
    resolution: {integrity: sha512-f3qQ9oQy9j2AhBe/H9VC91wLmKBCCU/gDOnKNAYG5hswO7BLKj09Hc5HYNz9cGI++xlpDCIgDaitVs03ATR84Q==}

  fast-uri@3.1.9:
    resolution: {integrity: sha512-hS/0Wt3Ya043oKXs0sIxrMpKQITXhMLIrVAKKXi4gozGC9v7YRWVnXIZzjNPTO02M9BdxLCWqK1yRXgNziVyJQ==}

  finalhandler@2.1.1:
    resolution: {integrity: sha512-S8KoZgRZN+a5rNwqTxlZZePjT/4cnm0ROV70LedRHZ0p8u9fRID0hJUZQpkKLzro8LfmC8sx23bY6tVNxv8pQA==}
    engines: {node: '>= 18.0.0'}

  follow-redirects@1.16.3:
    resolution: {integrity: sha512-toOSoqN6d51Wjf1aOFJYcoVv1aND9rj/CwjLU0Vz40oDuSpWDayCeKe4JpL5NL0WdFvoOOCI3BRo69HahjbR1A==}
    engines: {node: '>=4.0'}
    peerDependencies:
      debug: '*'
    peerDependenciesMeta:
      debug:
        optional: true

  form-data@4.0.6:
    resolution: {integrity: sha512-vKatAh4SlVfgbv+YtmhiRjhEMJsYpsG1Y2rMQtR+SVSbytsSD1YGzDIcrAJmdFec88u/+VoGmxnl+80gL1tRCQ==}
    engines: {node: '>= 6'}

  forwarded@0.2.0:
    resolution: {integrity: sha512-buRG0fpBtRHSTCOASe6hD258tEubFoRLb4ZNA6NxMVHNw2gOcwHo9wyablzMzOA5z9xA9L1KNjk/Nt6MT9aYow==}
    engines: {node: '>= 0.6'}

  fresh@2.0.0:
    resolution: {integrity: sha512-Rx/WycZ60HOaqLKAi6cHRKKI7zxWbJ31MhntmtwMoaTeF7XFH9hhBp8vITaMidfljRQ6eYWCKkaTK+ykVJHP2A==}
    engines: {node: '>= 0.8'}

  fs-constants@1.0.0:
    resolution: {integrity: sha512-y6OAwoSIf7FyjMIv94u+b5rdheZEjzR63GTyZJm5qh4Bi+2YgwLCcI/fPFZkL5PSixOt6ZNKm+w+Hfp/Bciwow==}

  function-bind@1.1.2:
    resolution: {integrity: sha512-7XHNxH7qX9xG5mIwxkhumTox/MIRNcOgDrxWsMt2pAr23WHp6MrRlN7FBSFpCpr+oVO0F744iUgR82nJMfG2SA==}

  get-intrinsic@1.3.0:
    resolution: {integrity: sha512-9fSjSaos/fRIVIp+xSJlE6lfwhES7LNtKaCBIamHsjr2na1BiABJPo0mOjjz8GJDURarmCPGqaiVg5mfjb98CQ==}
    engines: {node: '>= 0.4'}

  get-proto@1.0.1:
    resolution: {integrity: sha512-sTSfBjoXBp89JvIKIefqw7U2CCebsc74kiY6awiGogKtoSGbgjYE/G/+l9sF3MWFPNc9IcoOC4ODfKHfxFmp0g==}
    engines: {node: '>= 0.4'}

  get-uri@6.0.5:
    resolution: {integrity: sha512-b1O07XYq8eRuVzBNgJLstU6FYc1tS6wnMtF1I1D9lE8LxZSOGZ7LhxN54yPP6mGw5f2CkXY2BQUL9Fx41qvcIg==}
    engines: {node: '>= 14'}

  github-from-package@0.0.0:
    resolution: {integrity: sha512-SyHy3T1v2NUXn29OsWdxmK6RwHD+vkj3v8en8AOBZ1wBQ/hCAQ5bAQTD02kW4W9tUp/3Qh6J8r9EvntiyCmOOw==}

  gopd@1.2.0:
    resolution: {integrity: sha512-ZUKRh6/kUFoAiTAtTYPZJ3hw9wNxx+BIBOijnlG9PnrJsCcSjs1wyyD6vJpaYtgnzDrKYRSqf3OO6Rfa93xsRg==}
    engines: {node: '>= 0.4'}

  has-symbols@1.1.0:
    resolution: {integrity: sha512-1cDNdwJ2Jaohmb3sg4OmKaMBwuC48sYni5HUw2DvsC8LjGTLK9h+eb1X6RyuOHe4hT0ULCW68iomhjUoKUqlPQ==}
    engines: {node: '>= 0.4'}

  has-tostringtag@1.0.2:
    resolution: {integrity: sha512-NqADB8VjPFLM2V0VvHUewwwsw0ZWBaIdgo+ieHtK3hasLz4qeCRjYcqfB6AQrBggRKppKF8L52/VqdVsO47Dlw==}
    engines: {node: '>= 0.4'}

  hasown@2.0.4:
    resolution: {integrity: sha512-T2UbfbBEF32wiepXIsMlTW9+dDYC6wMh/t/vYA4tuOMKqWz/n3vr1NFSxQiyP+zk2mXsoMA/i/7qV6LKut1t1A==}
    engines: {node: '>= 0.4'}

  hono@4.13.23:
    resolution: {integrity: sha512-OS90dj7dcsftEEWCOef8jRbnHE5lbrOq0hNRqjSyPsOnaGZvvfof1KS05hQNb4kUOCfDq1mG3PmHoX37DMnHQg==}
    engines: {node: '>=16.9.0'}

  http-errors@2.0.1:
    resolution: {integrity: sha512-4FbRdAX+bSdmo4AUFuS0WNiPz8NgFt+r8ThgNWmlrjQjt1Q7ZR9+zTlce2859x4KSXrwIsaeTqDoKQmtP8pLmQ==}
    engines: {node: '>= 0.8'}

  http-proxy-agent@7.0.2:
    resolution: {integrity: sha512-T1gkAiYYDWYx3V5Bmyu7HcfcvL7mUrTWiM6yOfa3PIphViJ/gFPbvidQ+veqSOHci/PxBcDabeUNCzpOODJZig==}
    engines: {node: '>= 14'}

  https-proxy-agent@5.0.1:
    resolution: {integrity: sha512-dFcAjpTQFgoLMzC2VwU+C/CbS7uRL0lWmxDITmqm7C+7F0Odmj6s9l6alZc6AELXhrnggM2CeWSXHGOdX2YtwA==}
    engines: {node: '>= 6'}

  https-proxy-agent@7.0.6:
    resolution: {integrity: sha512-vK9P5/iUfdl95AI+JVyUuIcVtd4ofvtrOr3HNtM2yxC9bnMbEdp3x01OhQNnjb8IJYi38VlTE3mBXwcfvywuSw==}
    engines: {node: '>= 14'}

  iconv-lite@0.7.3:
    resolution: {integrity: sha512-IKXpvIzjnC9XTAUbVBcMfGS0EPaIXtW6v+zr+RRp+hqULEpo0owZax6wyRwPOJbWbzjYspQwusTsfVr0ifh4uQ==}
    engines: {node: '>=0.10.0'}

  ieee754@1.2.1:
    resolution: {integrity: sha512-dcyqhDvX1C46lXZcVqCpK+FtMRQVdIMN6/Df5js2zouUsqG7I6sFxitIC+7KYK29KdXOLHdu9zL4sFnoVQnqaA==}

  inherits@2.0.4:
    resolution: {integrity: sha512-k/vGaX4/Yla3WzyMCvTQOXYeIHvqOKtnqBduzTHpzpQZzAskKMhZ2K+EnBiSM9zGSoIFeMpXKxa4dYeZIQqewQ==}

  ini@1.3.8:
    resolution: {integrity: sha512-JV/yugV2uzW5iMRSiZAyDtQd+nxtUnjeLt0acNdw98kKLrvuRVyB80tsREOE7yvGVgalhZ6RNXCmEHkUKBKxew==}

  ip-address@10.7.7:
    resolution: {integrity: sha512-He15rAs4jip5AEAz7XM9L+S6Y8LBMIDj6YewbYuJfmDnOCKWb+3TLOGnHFBTAIW7wpm5ohtZ+Xyo5PEaG+O2vQ==}
    engines: {node: '>= 12'}

  ipaddr.js@1.9.1:
    resolution: {integrity: sha512-0KI/607xoxSToH7GjN1FfSbLoU0+btTicjsQSWQlh/hZykN8KpmMf7uYwPW3R+akZ6R/w18ZlXSHBYXiYUPO3g==}
    engines: {node: '>= 0.10'}

  is-docker@2.2.1:
    resolution: {integrity: sha512-F+i2BKsFrH66iaUFc0woD8sLy8getkwTwtOBjvs56Cx4CgJDeKQeqfz8wAYiSb8JOprWhHH5p77PbmYCvvUuXQ==}
    engines: {node: '>=8'}
    hasBin: true

  is-promise@4.0.0:
    resolution: {integrity: sha512-hvpoI6korhJMnej285dSg6nu1+e6uxs7zG3BYAm5byqDsgJNWwxzM6z6iZiAgQR4TJ30JmBTOwqZUw3WlyH3AQ==}

  is-wsl@2.2.0:
    resolution: {integrity: sha512-fKzAra0rGJUUBwGBgNkHZuToZcn+TtXHpeCgmkMJMMYx1sQDYaCSyjJBSCa2nH1DGm7s3n1oBnohoVTBaN7Lww==}
    engines: {node: '>=8'}

  isexe@2.0.0:
    resolution: {integrity: sha512-RHxMLp9lnKHGHRng9QFhRCMbYAcVpn69smSGcq3f36xjgVVWThj4qqLbTLlq7Ssj8B+fIQ1EuCEGI2lKsyQeIw==}

  jose@6.3.0:
    resolution: {integrity: sha512-LlJZRLi7aBKfJWPFaikQ28HrxWWDU6a0j6zW0L/N+4rpZ5zdTWuf6QlBwGlsJufZuh/rajqt1Hx4JIZ6LaSqFg==}

  json-schema-traverse@1.0.0:
    resolution: {integrity: sha512-NM8/P9n3XjXhIZn1lLhkFaACTOURQXjWhV4BA/RnOv8xvgqtqpAX9IO4mRQxSx1Rlo4tqzeqb0sOlruaOy3dug==}

  json-schema-typed@8.0.2:
    resolution: {integrity: sha512-fQhoXdcvc3V28x7C7BMs4P5+kNlgUURe2jmUT1T//oBRMDrqy1QPelJimwZGo7Hg9VPV3EQV5Bnq4hbFy2vetA==}

  keytar@7.9.0:
    resolution: {integrity: sha512-VPD8mtVtm5JNtA2AErl6Chp06JBfy7diFQ7TQQhdpWOl6MrCRB+eRbvAZUsbGQS9kiMq0coJsy0W0vHpDCkWsQ==}

  lodash.identity@3.0.0:
    resolution: {integrity: sha512-AupTIzdLQxJS5wIYUQlgGyk2XRTfGXA+MCghDHqZk0pzUNYvd3EESS6dkChNauNYVIutcb0dfHw1ri9Q1yPV8Q==}

  lodash.merge@4.6.2:
    resolution: {integrity: sha512-0KpjqXRVvrYyCsX1swR/XTK0va6VQkQM6MNo7PqW77ByjAhoARA8EfrP1N4+KlKj8YS0ZUCtRT/YUuhyYDujIQ==}

  lodash.pickby@4.6.0:
    resolution: {integrity: sha512-AZV+GsS/6ckvPOVQPXSiFFacKvKB4kOQu6ynt9wz0F3LO4R9Ij4K1ddYsIytDpSgLz88JHd9P+oaLeej5/Sl7Q==}

  long@5.3.2:
    resolution: {integrity: sha512-mNAgZ1GmyNhD7AuqnTG3/VQ26o760+ZYBPKjPvugO8+nLbYfX6TVpJPseBvopbdY+qpZ/lKUnmEc1LeZYS3QAA==}

  lru-cache@7.18.3:
    resolution: {integrity: sha512-jumlc0BIUrS3qJGgIkWZsyfAM7NCWiBcCDhnd+3NNM5KbBmLTgHVfWBcg6W+rLUsIpzpERPsvwUP7CckAQSOoA==}
    engines: {node: '>=12'}

  math-intrinsics@1.1.0:
    resolution: {integrity: sha512-/IXtbwEk5HTPyEwyKX6hGkYXxM9nbj64B+ilVJnC/R6B0pH5G4V3b0pVbL7DBj4tkhBAppbQUlf6F6Xl9LHu1g==}
    engines: {node: '>= 0.4'}

  media-typer@1.1.1:
    resolution: {integrity: sha512-yz3xRaG20c6/BOzvYoDaGtPmGscs7YivItZEEqe6GbwNfHuxu9YNmvnEkMzKldAGY4/80pRcQRZSEnhquk9XuQ==}
    engines: {node: '>= 0.8'}

  merge-descriptors@2.0.0:
    resolution: {integrity: sha512-Snk314V5ayFLhp3fkUREub6WtjBfPdCPY1Ln8/8munuLuiYhsABgBVWsozAG+MWMbVEvcdcpbi9R7ww22l9Q3g==}
    engines: {node: '>=18'}

  mime-db@1.52.0:
    resolution: {integrity: sha512-sPU4uV7dYlvtWJxwwxHD0PuihVNiE7TyAbQ5SWxDCB9mUYvOgroQOwYQQOKPJ8CIbE+1ETVlOoK1UC2nU3gYvg==}
    engines: {node: '>= 0.6'}

  mime-db@1.54.0:
    resolution: {integrity: sha512-aU5EJuIN2WDemCcAp2vFBfp/m4EAhWJnUNSSw0ixs7/kXbd6Pg64EmwJkNdFhB8aWt1sH2CTXrLxo/iAGV3oPQ==}
    engines: {node: '>= 0.6'}

  mime-types@2.1.35:
    resolution: {integrity: sha512-ZDY+bPm5zTTF+YpCrAU9nK0UgICYPT0QtT1NZWFv4s++TNkcgVaT0g6+4R2uI4MjQjzysHB1zxuWL50hzaeXiw==}
    engines: {node: '>= 0.6'}

  mime-types@3.0.2:
    resolution: {integrity: sha512-Lbgzdk0h4juoQ9fCKXW4by0UJqj+nOOrI9MJ1sSj4nI8aI2eo1qmvQEie4VD1glsS250n15LsWsYtCugiStS5A==}
    engines: {node: '>=18'}

  mimic-response@3.1.0:
    resolution: {integrity: sha512-z0yWI+4FDrrweS8Zmt4Ej5HdJmky15+L2e6Wgn3+iK5fWzb6T3fhNFq2+MeTRb064c6Wr4N/wv0DzQTjNzHNGQ==}
    engines: {node: '>=10'}

  minimist@1.2.8:
    resolution: {integrity: sha512-2yyAR8qBkN3YuheJanUpWC5U3bb5osDywNB8RzDVlDwDHbocAJveqqj1u8+SVD7jkWT4yvsHCpWqqWqAxb0zCA==}

  mkdirp-classic@0.5.3:
    resolution: {integrity: sha512-gKLcREMhtuZRwRAfqP3RFW+TK4JqApVBtOIftVgjuABpAtpxhPGaDcfvbhNvD0B8iD1oUr/txX35NjcaY6Ns/A==}

  ms@2.1.3:
    resolution: {integrity: sha512-6FlzubTLZG3J2a/NVCAleEhjzq5oxgHyaCU9yYXvcLsvoVaHJq/s5xXI6/XXP6tz7R9xAOtHnSO/tXtF3WRTlA==}

  napi-build-utils@2.0.0:
    resolution: {integrity: sha512-GEbrYkbfF7MoNaoh2iGG84Mnf/WZfB0GdGEsM8wz7Expx/LlWf5U8t9nvJKXSp3qr5IsEbK04cBGhol/KwOsWA==}

  negotiator@1.1.0:
    resolution: {integrity: sha512-NMPBRMJgiQHjbd8phG3Vebdx4kZ1H121rbl5IkMqeOsahptB9BKo/d7oJ3zTXqTgagn2bWlNSXkh0QUGM31RYg==}
    engines: {node: '>=18'}

  netmask@2.1.2:
    resolution: {integrity: sha512-In/qjEgPWP3EEKRBrATKSHRCcempKN/gUl97rrB1mTreVQfvPGthTJVwNXwbQHtIzzLf1bYyh8M50xpeYk0r6Q==}
    engines: {node: '>= 0.4.0'}

  node-abi@3.104.0:
    resolution: {integrity: sha512-J2lVAHTQ8v1J7hl2k1eX70d/Fm+HE1EyUes2dOew59JgBlAW6NB7DABI8kdrgRPehhepJd18p1ivekA8BF7AOg==}
    engines: {node: '>=10'}

  node-addon-api@4.3.0:
    resolution: {integrity: sha512-73sE9+3UaLYYFmDsFZnqCInzPyh3MqIwZO9cw58yIqAZhONrrabrYyYe3TuIqtIiOuTXVhsGau8hcrhhwSsDIQ==}

  object-assign@4.1.1:
    resolution: {integrity: sha512-rJgTQnkUnH1sFw8yT6VSU3zD3sWmu6sZhIseY8VX+GRu3P6F7Fu+JNDoXfklElbLJSnc3FUQHVe4cU5hj+BcUg==}
    engines: {node: '>=0.10.0'}

  object-inspect@1.14.0:
    resolution: {integrity: sha512-IVgHNlp/jwQX271+Xzoq9LZNTWXxZK+cEOrGBOBxXNbn7fapnZ+Ts6TVMgNOuAezwG2wdtnMX97tTPK6VEnuOQ==}
    engines: {node: '>= 0.4'}

  on-finished@2.4.2:
    resolution: {integrity: sha512-ATWUv387i+nLD49EiDoOft5scf32Vsdz3ktrQJG9bi7jRFmaXTssvyvj1EmeKVVgvesbqUtvQQvaS2TpTukAZQ==}
    engines: {node: '>= 0.8'}

  once@1.4.0:
    resolution: {integrity: sha512-lNaJgI+2Q5URQBkccEKHTQOPaXdUxnZZElQTZY0MFUAuaEqe1E+Nyvgdz/aIyNi6Z9MzO5dv1H8n58/GELp3+w==}

  open@8.4.2:
    resolution: {integrity: sha512-7x81NCL719oNbsq/3mh+hVrAWmFuEYUqrq/Iw3kUzH8ReypT9QQ0BLoJS7/G9k6N81XjW4qHWtjWwe/9eLy1EQ==}
    engines: {node: '>=12'}

  pac-proxy-agent@7.2.0:
    resolution: {integrity: sha512-TEB8ESquiLMc0lV8vcd5Ql/JAKAoyzHFXaStwjkzpOpC5Yv+pIzLfHvjTSdf3vpa2bMiUQrg9i6276yn8666aA==}
    engines: {node: '>= 14'}

  pac-resolver@7.0.1:
    resolution: {integrity: sha512-5NPgf87AT2STgwa2ntRMr45jTKrYBGkVU36yT0ig/n/GMAa3oPqhZfIQ2kMEimReg0+t9kZViDVZ83qfVUlckg==}
    engines: {node: '>= 14'}

  parseurl@1.3.3:
    resolution: {integrity: sha512-CiyeOxFT/JZyN5m0z9PfXw4SCBJ6Sygz1Dpl0wqjlhDEGGBP1GnsUVEL0p63hoG1fcj3fHynXi9NYO4nWOL+qQ==}
    engines: {node: '>= 0.8'}

  path-key@3.1.1:
    resolution: {integrity: sha512-ojmeN0qd+y0jszEtoY48r0Peq5dwMEkIlCOu6Q5f41lfkswXuKtYrhgoTpLnyIcHm24Uhqx+5Tqm2InSwLhE6Q==}
    engines: {node: '>=8'}

  path-to-regexp@8.4.2:
    resolution: {integrity: sha512-qRcuIdP69NPm4qbACK+aDogI5CBDMi1jKe0ry5rSQJz8JVLsC7jV8XpiJjGRLLol3N+R5ihGYcrPLTno6pAdBA==}

  pkce-challenge@5.0.2:
    resolution: {integrity: sha512-vCc54+qyIfKC5e2UN28AZKElwqjLINgiIV3RKI8pDu93TjaAJoB3QrgMzEBouy8yOKsXVXdAinO1QArJf9x5WA==}
    engines: {node: '>=16.20.0'}

  prebuild-install@7.1.3:
    resolution: {integrity: sha512-8Mf2cbV7x1cXPUILADGI3wuhfqWvtiLA1iclTDbFRZkgRQS0NqsPZphna9V+HyTEadheuPmjaJMsbzKQFOzLug==}
    engines: {node: '>=10'}
    deprecated: No longer maintained. Please contact the author of the relevant native addon; alternatives are available.
    hasBin: true

  protobufjs@7.6.6:
    resolution: {integrity: sha512-dYDWdjSl5RNb7SgPxGQcRU+GtvP7s2fpkrY0r432PcOIaZ0/rBcxEZnQN67iJhFuQiVw754JDoPruPCNdGsbjg==}
    engines: {node: '>=12.0.0'}

  proxy-addr@2.0.8:
    resolution: {integrity: sha512-5nnx0yGyVUcY6t9RnWcARWtwT9F1D8O9rt08htPvnd49W1IgZtmLkhu9WfMzQj1cFxjHIO6connUNVW5k7AVyQ==}
    engines: {node: '>= 0.10'}

  proxy-agent@6.5.0:
    resolution: {integrity: sha512-TmatMXdr2KlRiA2CyDu8GqR8EjahTG3aY3nXjdzFyoZbmB8hrBsTyMezhULIXKnC0jpfjlmiZ3+EaCzoInSu/A==}
    engines: {node: '>= 14'}

  proxy-from-env@1.1.0:
    resolution: {integrity: sha512-D+zkORCbA9f1tdWRK0RaCR3GPv50cMxcrz4X8k5LTSUD1Dkw47mKJEZQNunItRTkWwgtaUSo1RVFRIG9ZXiFYg==}

  pump@3.0.4:
    resolution: {integrity: sha512-VS7sjc6KR7e1ukRFhQSY5LM2uBWAUPiOPa/A3mkKmiMwSmRFUITt0xuj+/lesgnCv+dPIEYlkzrcyXgquIHMcA==}

  qs@6.17.1:
    resolution: {integrity: sha512-jd3COkaKVgGUW+ZHyEHCG9bH7RoaaiWuMgzsIBjUMVjLAaWGWpoUAVwljVvBHxRu/2qEHnadLGZrkutYUBPQJA==}
    engines: {node: '>=0.6'}

  range-parser@1.3.0:
    resolution: {integrity: sha512-hek2mFQpPuI4E1BBKrSto+BU3e3x4xuarsbiwr3+lf7p44juvFMV0XFWQAP3xUyqXA4RrXLIoaSUGbSt056ZMw==}
    engines: {node: '>= 0.6'}

  raw-body@3.0.2:
    resolution: {integrity: sha512-K5zQjDllxWkf7Z5xJdV0/B0WTNqx6vxG70zJE4N0kBs4LovmEYWJzQGxC9bS9RAKu3bgM40lrd5zoLJ12MQ5BA==}
    engines: {node: '>= 0.10'}

  rc@1.2.8:
    resolution: {integrity: sha512-y3bGgqKj3QBdxLbLkomlohkvsA8gdAiUQlSBJnBhfn+BPxg4bc62d8TcBW15wavDfgexCgccckhcZvywyQYPOw==}
    hasBin: true

  readable-stream@3.6.2:
    resolution: {integrity: sha512-9u/sniCrY3D5WdsERHzHE4G2YCXqoG5FTHUiCC4SIbr6XcLZBY05ya9EKjYek9O5xOAwjGq+1JdGBAS7Q9ScoA==}
    engines: {node: '>= 6'}

  require-from-string@2.0.2:
    resolution: {integrity: sha512-Xf0nWe6RseziFMu+Ap9biiUbmplq6S9/p+7w7YXP/JBHhrUDDUhwa+vANyubuqfZWTveU//DYVGsDG7RKL/vEw==}
    engines: {node: '>=0.10.0'}

  router@2.3.0:
    resolution: {integrity: sha512-bpowRfGjEPe8t9R6fJIzhwmyCGAXwKvxBUsgJm+bJukwdcWmUXbMo7p22w7aYmQBPQTUMNqMV39YX0kMou3z8w==}
    engines: {node: '>= 18'}

  safe-buffer@5.2.1:
    resolution: {integrity: sha512-rp3So07KcdmmKbGvgaNxQSJr7bGVSVk5S9Eq1F+ppbRo70+YeaDxkw5Dd8NPN+GD6bjnYm2VuPuCXmpuYvmCXQ==}

  safer-buffer@2.1.2:
    resolution: {integrity: sha512-YZo3K82SD7Riyi0E1EQPojLz7kpepnSQI9IyPbHHg1XXXevb5dJI7tpyN2ADxGcQbHG7vcyRHk0cbwqcQriUtg==}

  semver@7.8.6:
    resolution: {integrity: sha512-9lpSSU4Mly3mrtruwLs1eLK6+gzbzqeBFwRNjIjE+9LuDpWdYctrQlQ3ej1Ilgi7gknpsTRnPoLP8DpCHqHIJw==}
    engines: {node: '>=10'}
    hasBin: true

  send@1.2.1:
    resolution: {integrity: sha512-1gnZf7DFcoIcajTjTwjwuDjzuz4PPcY2StKPlsGAQ1+YH20IRVrBaXSWmdjowTJ6u8Rc01PoYOGHXfP1mYcZNQ==}
    engines: {node: '>= 18'}

  serve-static@2.2.1:
    resolution: {integrity: sha512-xRXBn0pPqQTVQiC8wyQrKs2MOlX24zQ0POGaj0kultvoOCstBQM5yvOhAVSUwOMjQtTvsPWoNCHfPGwaaQJhTw==}
    engines: {node: '>= 18'}

  setprototypeof@1.2.0:
    resolution: {integrity: sha512-E5LDX7Wrp85Kil5bhZv46j8jOeboKq5JMmYM3gVGdGH8xFpPWXUMsNrlODCrkoxMEeNi/XZIwuRvY4XNwYMJpw==}

  shebang-command@2.0.0:
    resolution: {integrity: sha512-kHxr2zZpYtdmrN1qDjrrX/Z1rR1kG8Dx+gkpK1G4eXmvXswmcE1hTWBWYUzlraYw1/yZp6YuDY77YtvbN0dmDA==}
    engines: {node: '>=8'}

  shebang-regex@3.0.0:
    resolution: {integrity: sha512-7++dFhtcx3353uBaq8DDR4NuxBetBzC7ZQOhmTQInHEd6bSrXdiEyzCvG07Z44UYdLShWUyXt5M/yhz8ekcb1A==}
    engines: {node: '>=8'}

  side-channel-list@1.0.1:
    resolution: {integrity: sha512-mjn/0bi/oUURjc5Xl7IaWi/OJJJumuoJFQJfDDyO46+hBWsfaVM65TBHq2eoZBhzl9EchxOijpkbRC8SVBQU0w==}
    engines: {node: '>= 0.4'}

  side-channel-map@1.0.1:
    resolution: {integrity: sha512-VCjCNfgMsby3tTdo02nbjtM/ewra6jPHmpThenkTYh8pG9ucZ/1P8So4u4FGBek/BjpOVsDCMoLA/iuBKIFXRA==}
    engines: {node: '>= 0.4'}

  side-channel-weakmap@1.0.2:
    resolution: {integrity: sha512-WPS/HvHQTYnHisLo9McqBHOJk2FkHO/tlpvldyrnem4aeQp4hai3gythswg6p01oSoTl58rcpiFAjF2br2Ak2A==}
    engines: {node: '>= 0.4'}

  side-channel@1.1.1:
    resolution: {integrity: sha512-6x6dK6zJdpTzF4sQeNYxwtvBzf6Eg4GtlesS94HOvTudUeyK2WXAaIfmDgsyslYrRBeFIlsi54AYsFGUuhmvrQ==}
    engines: {node: '>= 0.4'}

  simple-concat@1.0.1:
    resolution: {integrity: sha512-cSFtAPtRhljv69IK0hTVZQ+OfE9nePi/rtJmw5UjHeVyVroEqJXP1sFztKUy1qU+xvz3u/sfYJLa947b7nAN2Q==}

  simple-get@4.0.1:
    resolution: {integrity: sha512-brv7p5WgH0jmQJr1ZDDfKDOSeWWg+OVypG99A/5vYGPqJ6pxiaHLy8nxtFjBA7oMa01ebA9gfh1uMCFqOuXxvA==}

  smart-buffer@4.2.0:
    resolution: {integrity: sha512-94hK0Hh8rPqQl2xXc3HsaBoOXKV20MToPkcXvwbISWLEs+64sBq5kFgn2kJDHb1Pry9yrP0dxrCI9RRci7RXKg==}
    engines: {node: '>= 6.0.0', npm: '>= 3.0.0'}

  socks-proxy-agent@8.0.5:
    resolution: {integrity: sha512-HehCEsotFqbPW9sJ8WVYB6UbmIMv7kUUORIF2Nncq4VQvBfNBLibW9YZR5dlYCSUhwcD628pRllm7n+E+YTzJw==}
    engines: {node: '>= 14'}

  socks@2.8.11:
    resolution: {integrity: sha512-2H/uQ7+SNP0hK16RorTak0mWrFoqo4AnAVGSUl2dT07obgWdWt9grml+VDl1LklgUOPWM4Abo0u86Cvp8vFjYw==}
    engines: {node: '>= 10.0.0', npm: '>= 3.0.0'}

  source-map@0.6.1:
    resolution: {integrity: sha512-UjgapumWlbMhkBgzT7Ykc5YXUT46F0iKu8SGXq0bcwP5dz/h0Plj6enJqjz1Zbq2l5WaqYnrVbwWOWMyF3F47g==}
    engines: {node: '>=0.10.0'}

  statuses@2.0.2:
    resolution: {integrity: sha512-DvEy55V3DB7uknRo+4iOGT5fP1slR8wQohVdknigZPMpMstaKJQWhwiYBACJE3Ul2pTnATihhBYnRhZQHGBiRw==}
    engines: {node: '>= 0.8'}

  string_decoder@1.4.0:
    resolution: {integrity: sha512-r8azg21Y67ckRmeG0hHol5CeDXMs4ZFkFT6eXMO39hX7khvJcopBcYTCeWZ0rQXkMoPh8lVdbjmsOMGL8krxRQ==}

  strip-json-comments@2.0.1:
    resolution: {integrity: sha512-4gB8na07fecVVkOI6Rs4e7T6NOTki5EmL7TUduTs6bu3EdnSycntVJ4re8kgZA+wx9IueI2Y11bfbgwtzuE0KQ==}
    engines: {node: '>=0.10.0'}

  tar-fs@2.1.6:
    resolution: {integrity: sha512-vsdruOmnweDIXJXWpfc5aszWMVOj6qFI+dXxNuprh6Kt+WrGJh1MQL/2xYUEzI3EX86o9b2Rop8ziIF5Ol/UoQ==}

  tar-stream@2.2.0:
    resolution: {integrity: sha512-ujeqbceABgwMZxEJnk2HDY2DlnUZ+9oEcb1KzTVfYHio0UE6dG71n60d8D2I4qNvleWrrXpmjpt7vZeF1LnMZQ==}
    engines: {node: '>=6'}

  toidentifier@1.0.1:
    resolution: {integrity: sha512-o5sSPKEkg/DIQNmH43V0/uerLrpzVedkUh8tGNvaeXpfpuwjKenlSox/2O/BTlZUtEe+JG7s5YhEz608PlAHRA==}
    engines: {node: '>=0.6'}

  tslib@2.9.1:
    resolution: {integrity: sha512-a4Ux9VKuIMHsOS7ENbEq6hK2ZGYIT27Rtl0E4eD9KqwxhKiQeMZE/9xb3IdYwWaSOyIBQLExhQgXDTYoiCxnWA==}

  tunnel-agent@0.6.0:
    resolution: {integrity: sha512-McnNiV1l8RYeY8tBgEpuodCC1mLUdbSN+CYBL7kJsJNInOP8UjDDEwdk6Mw60vdLLrr5NHKZhMAOSrR2NZuQ+w==}

  type-is@2.1.0:
    resolution: {integrity: sha512-faYHw0anBbc/kWF3zFTEnxSFOAGUX9GFbOBthvDdLsIlEoWOFOtS0zgCiQYwIskL9iGXZL3kAXD8OoZ4GmMATA==}
    engines: {node: '>= 18'}

  undici-types@8.9.0:
    resolution: {integrity: sha512-KTDyRTYX8sWmKXAikPHHSyc63CRPETMctyjKFupcC6OBLXT3xsN0e9aF7m+mIXutFWpUXuedtowG7iLOzp0kQg==}

  unpipe@1.0.0:
    resolution: {integrity: sha512-pjy2bYhSsufwWlKwPc+l3cN7+wuJlK6uz0YdJEOlQDbl6jo/YlPi4mb8agUkVC8BF7V8NuzeyPNqRksA3hztKQ==}
    engines: {node: '>= 0.8'}

  util-deprecate@1.0.2:
    resolution: {integrity: sha512-EPD5q1uXyFxJpCrLnCc1nHnq3gOa6DZBocAIiI2TaSCA7VCJ1UJDMagCzIkXNsUYfD1daK//LTEQ8xiIbrHtcw==}

  vary@1.1.2:
    resolution: {integrity: sha512-BNGbWLfd0eUPabhkXUVm0j8uuvREyTh5ovRa/dyow/BqAbZJyC+5fU+IzQOzmAKzYqYRAISoRhdQr3eIZ/PXqg==}
    engines: {node: '>= 0.8'}

  which@2.0.2:
    resolution: {integrity: sha512-BLI3Tl1TW3Pvl70l3yq3Y64i+awpwXqsGBYWkkqMtnbXgrMD+yj7rhW0kuEDxzJaYXGjEW5ogapKNMEKNMjibA==}
    engines: {node: '>= 8'}
    hasBin: true

  wrappy@1.0.2:
    resolution: {integrity: sha512-l4Sp/DRseor9wL6EvV2+TuQn63dMkPjZ/sp9XkghTEbV9KlPS1xUsZ3u7/IQO4wxtcFB4bgpQPRcR3QCvezPcQ==}

  ws@8.23.1:
    resolution: {integrity: sha512-1rzWDSN0NOi3tpwgHsQExjWRoKUGtjCkJ2gZRaaRtzhYLboMytOI9pj9PU7yCgY37auqdd4OyLofZDbkeuZmPA==}
    engines: {node: '>=10.0.0'}
    peerDependencies:
      bufferutil: ^4.0.1
      utf-8-validate: '>=5.0.2'
    peerDependenciesMeta:
      bufferutil:
        optional: true
      utf-8-validate:
        optional: true

  zod-to-json-schema@3.25.2:
    resolution: {integrity: sha512-O/PgfnpT1xKSDeQYSCfRI5Gy3hPf91mKVDuYLUHZJMiDFptvP41MSnWofm8dnCm0256ZNfZIM7DSzuSMAFnjHA==}
    peerDependencies:
      zod: ^3.25.28 || ^4

  zod@4.6.7:
    resolution: {integrity: sha512-g8W2D2kU6a8untc053fX1uVBKzM7yqAxW/3zwk83+6RyF2+SKOuV+c0wBDhUwzV1PaGapmZH+rmcUzPf+3CGwg==}

snapshots:

  '@hono/node-server@2.1.11(hono@4.13.23)':
    dependencies:
      hono: 4.13.23

  '@larksuiteoapi/lark-mcp@0.5.1(debug@4.4.3)(zod@4.6.7)':
    dependencies:
      '@larksuiteoapi/node-sdk': 1.77.0(debug@4.4.3)
      '@modelcontextprotocol/sdk': 1.32.2(zod@4.6.7)
      axios: 1.22.0(debug@4.4.3)
      commander: 13.1.0
      dotenv: 16.6.1
      env-paths: 2.2.1
      express: 5.3.0
      keytar: 7.9.0
      open: 8.4.2
      proxy-agent: 6.5.0
    transitivePeerDependencies:
      - '@cfworker/json-schema'
      - bufferutil
      - debug
      - supports-color
      - utf-8-validate
      - zod

  '@larksuiteoapi/node-sdk@1.77.0(debug@4.4.3)':
    dependencies:
      axios: 1.22.0(debug@4.4.3)
      lodash.identity: 3.0.0
      lodash.merge: 4.6.2
      lodash.pickby: 4.6.0
      protobufjs: 7.6.6
      qs: 6.17.1
      ws: 8.23.1
    transitivePeerDependencies:
      - bufferutil
      - debug
      - supports-color
      - utf-8-validate

  '@modelcontextprotocol/sdk@1.32.2(zod@4.6.7)':
    dependencies:
      '@hono/node-server': 2.1.11(hono@4.13.23)
      ajv: 8.20.0
      ajv-formats: 3.0.1(ajv@8.20.0)
      content-type: 1.0.5
      cors: 2.8.6
      cross-spawn: 7.1.2
      eventsource: 3.0.7
      eventsource-parser: 3.1.1
      express: 5.3.0
      express-rate-limit: 8.7.5(express@5.3.0)
      hono: 4.13.23
      jose: 6.3.0
      json-schema-typed: 8.0.2
      pkce-challenge: 5.0.2
      raw-body: 3.0.2
      zod: 4.6.7
      zod-to-json-schema: 3.25.2(zod@4.6.7)
    transitivePeerDependencies:
      - supports-color

  '@protobufjs/aspromise@1.1.2': {}

  '@protobufjs/base64@1.1.2': {}

  '@protobufjs/codegen@2.0.5': {}

  '@protobufjs/eventemitter@1.1.1': {}

  '@protobufjs/fetch@1.1.1':
    dependencies:
      '@protobufjs/aspromise': 1.1.2

  '@protobufjs/float@1.0.2': {}

  '@protobufjs/path@1.1.2': {}

  '@protobufjs/pool@1.1.0': {}

  '@protobufjs/utf8@1.1.2': {}

  '@tootallnate/quickjs-emscripten@0.23.0': {}

  '@types/node@26.6.11':
    dependencies:
      undici-types: 8.9.0

  accepts@2.0.0:
    dependencies:
      mime-types: 3.0.2
      negotiator: 1.1.0

  agent-base@6.0.2:
    dependencies:
      debug: 4.4.3
    transitivePeerDependencies:
      - supports-color

  agent-base@7.1.4: {}

  ajv-formats@3.0.1(ajv@8.20.0):
    optionalDependencies:
      ajv: 8.20.0

  ajv@8.20.0:
    dependencies:
      fast-deep-equal: 3.1.3
      fast-uri: 3.1.9
      json-schema-traverse: 1.0.0
      require-from-string: 2.0.2

  ast-types@0.13.4:
    dependencies:
      tslib: 2.9.1

  asynckit@0.4.0: {}

  axios@1.22.0(debug@4.4.3):
    dependencies:
      follow-redirects: 1.16.3(debug@4.4.3)
      form-data: 4.0.6
      https-proxy-agent: 5.0.1
    transitivePeerDependencies:
      - debug
      - supports-color

  base64-js@1.5.1: {}

  basic-ftp@5.3.1: {}

  bl@4.1.0:
    dependencies:
      buffer: 5.7.1
      inherits: 2.0.4
      readable-stream: 3.6.2

  body-parser@2.4.0:
    dependencies:
      bytes: 3.1.2
      content-type: 2.1.0
      debug: 4.4.3
      http-errors: 2.0.1
      iconv-lite: 0.7.3
      on-finished: 2.4.2
      qs: 6.17.1
      raw-body: 3.0.2
      type-is: 2.1.0
    transitivePeerDependencies:
      - supports-color

  buffer@5.7.1:
    dependencies:
      base64-js: 1.5.1
      ieee754: 1.2.1

  bytes@3.1.2: {}

  call-bind-apply-helpers@1.0.2:
    dependencies:
      es-errors: 1.3.0
      function-bind: 1.1.2

  call-bound@1.0.4:
    dependencies:
      call-bind-apply-helpers: 1.0.2
      get-intrinsic: 1.3.0

  chownr@1.1.4: {}

  combined-stream@1.0.8:
    dependencies:
      delayed-stream: 1.0.0

  commander@13.1.0: {}

  content-disposition@2.0.1: {}

  content-type@1.0.5: {}

  content-type@2.1.0: {}

  cookie-signature@1.2.2: {}

  cookie@0.7.2: {}

  cors@2.8.6:
    dependencies:
      object-assign: 4.1.1
      vary: 1.1.2

  cross-spawn@7.1.2:
    dependencies:
      path-key: 3.1.1
      shebang-command: 2.0.0
      which: 2.0.2

  data-uri-to-buffer@6.0.2: {}

  debug@4.4.3:
    dependencies:
      ms: 2.1.3

  decompress-response@6.0.0:
    dependencies:
      mimic-response: 3.1.0

  deep-extend@0.6.0: {}

  define-lazy-prop@2.0.0: {}

  degenerator@5.0.1:
    dependencies:
      ast-types: 0.13.4
      escodegen: 2.1.0
      esprima: 4.0.1

  delayed-stream@1.0.0: {}

  depd@2.0.0: {}

  detect-libc@2.1.2: {}

  dotenv@16.6.1: {}

  dunder-proto@1.0.1:
    dependencies:
      call-bind-apply-helpers: 1.0.2
      es-errors: 1.3.0
      gopd: 1.2.0

  ee-first@1.1.1: {}

  encodeurl@2.0.3: {}

  end-of-stream@1.4.5:
    dependencies:
      once: 1.4.0

  env-paths@2.2.1: {}

  es-define-property@1.0.1: {}

  es-errors@1.3.0: {}

  es-object-atoms@1.1.2:
    dependencies:
      es-errors: 1.3.0

  es-set-tostringtag@2.1.0:
    dependencies:
      es-errors: 1.3.0
      get-intrinsic: 1.3.0
      has-tostringtag: 1.0.2
      hasown: 2.0.4

  escape-html@1.0.3: {}

  escodegen@2.1.0:
    dependencies:
      esprima: 4.0.1
      estraverse: 5.3.0
      esutils: 2.0.3
    optionalDependencies:
      source-map: 0.6.1

  esprima@4.0.1: {}

  estraverse@5.3.0: {}

  esutils@2.0.3: {}

  etag@1.8.1: {}

  eventsource-parser@3.1.1: {}

  eventsource@3.0.7:
    dependencies:
      eventsource-parser: 3.1.1

  expand-template@2.0.3: {}

  express-rate-limit@8.7.5(express@5.3.0):
    dependencies:
      debug: 4.4.3
      express: 5.3.0
      ip-address: 10.7.7
    transitivePeerDependencies:
      - supports-color

  express@5.3.0:
    dependencies:
      accepts: 2.0.0
      body-parser: 2.4.0
      content-disposition: 2.0.1
      content-type: 2.1.0
      cookie: 0.7.2
      cookie-signature: 1.2.2
      debug: 4.4.3
      depd: 2.0.0
      encodeurl: 2.0.3
      escape-html: 1.0.3
      etag: 1.8.1
      finalhandler: 2.1.1
      fresh: 2.0.0
      http-errors: 2.0.1
      merge-descriptors: 2.0.0
      mime-types: 3.0.2
      on-finished: 2.4.2
      once: 1.4.0
      parseurl: 1.3.3
      proxy-addr: 2.0.8
      qs: 6.17.1
      range-parser: 1.3.0
      router: 2.3.0
      send: 1.2.1
      serve-static: 2.2.1
      statuses: 2.0.2
      type-is: 2.1.0
      vary: 1.1.2
    transitivePeerDependencies:
      - supports-color

  fast-deep-equal@3.1.3: {}

  fast-uri@3.1.9: {}

  finalhandler@2.1.1:
    dependencies:
      debug: 4.4.3
      encodeurl: 2.0.3
      escape-html: 1.0.3
      on-finished: 2.4.2
      parseurl: 1.3.3
      statuses: 2.0.2
    transitivePeerDependencies:
      - supports-color

  follow-redirects@1.16.3(debug@4.4.3):
    optionalDependencies:
      debug: 4.4.3

  form-data@4.0.6:
    dependencies:
      asynckit: 0.4.0
      combined-stream: 1.0.8
      es-set-tostringtag: 2.1.0
      hasown: 2.0.4
      mime-types: 2.1.35

  forwarded@0.2.0: {}

  fresh@2.0.0: {}

  fs-constants@1.0.0: {}

  function-bind@1.1.2: {}

  get-intrinsic@1.3.0:
    dependencies:
      call-bind-apply-helpers: 1.0.2
      es-define-property: 1.0.1
      es-errors: 1.3.0
      es-object-atoms: 1.1.2
      function-bind: 1.1.2
      get-proto: 1.0.1
      gopd: 1.2.0
      has-symbols: 1.1.0
      hasown: 2.0.4
      math-intrinsics: 1.1.0

  get-proto@1.0.1:
    dependencies:
      dunder-proto: 1.0.1
      es-object-atoms: 1.1.2

  get-uri@6.0.5:
    dependencies:
      basic-ftp: 5.3.1
      data-uri-to-buffer: 6.0.2
      debug: 4.4.3
    transitivePeerDependencies:
      - supports-color

  github-from-package@0.0.0: {}

  gopd@1.2.0: {}

  has-symbols@1.1.0: {}

  has-tostringtag@1.0.2:
    dependencies:
      has-symbols: 1.1.0

  hasown@2.0.4:
    dependencies:
      function-bind: 1.1.2

  hono@4.13.23: {}

  http-errors@2.0.1:
    dependencies:
      depd: 2.0.0
      inherits: 2.0.4
      setprototypeof: 1.2.0
      statuses: 2.0.2
      toidentifier: 1.0.1

  http-proxy-agent@7.0.2:
    dependencies:
      agent-base: 7.1.4
      debug: 4.4.3
    transitivePeerDependencies:
      - supports-color

  https-proxy-agent@5.0.1:
    dependencies:
      agent-base: 6.0.2
      debug: 4.4.3
    transitivePeerDependencies:
      - supports-color

  https-proxy-agent@7.0.6:
    dependencies:
      agent-base: 7.1.4
      debug: 4.4.3
    transitivePeerDependencies:
      - supports-color

  iconv-lite@0.7.3:
    dependencies:
      safer-buffer: 2.1.2

  ieee754@1.2.1: {}

  inherits@2.0.4: {}

  ini@1.3.8: {}

  ip-address@10.7.7: {}

  ipaddr.js@1.9.1: {}

  is-docker@2.2.1: {}

  is-promise@4.0.0: {}

  is-wsl@2.2.0:
    dependencies:
      is-docker: 2.2.1

  isexe@2.0.0: {}

  jose@6.3.0: {}

  json-schema-traverse@1.0.0: {}

  json-schema-typed@8.0.2: {}

  keytar@7.9.0:
    dependencies:
      node-addon-api: 4.3.0
      prebuild-install: 7.1.3

  lodash.identity@3.0.0: {}

  lodash.merge@4.6.2: {}

  lodash.pickby@4.6.0: {}

  long@5.3.2: {}

  lru-cache@7.18.3: {}

  math-intrinsics@1.1.0: {}

  media-typer@1.1.1: {}

  merge-descriptors@2.0.0: {}

  mime-db@1.52.0: {}

  mime-db@1.54.0: {}

  mime-types@2.1.35:
    dependencies:
      mime-db: 1.52.0

  mime-types@3.0.2:
    dependencies:
      mime-db: 1.54.0

  mimic-response@3.1.0: {}

  minimist@1.2.8: {}

  mkdirp-classic@0.5.3: {}

  ms@2.1.3: {}

  napi-build-utils@2.0.0: {}

  negotiator@1.1.0:
    dependencies:
      content-type: 2.1.0

  netmask@2.1.2: {}

  node-abi@3.104.0:
    dependencies:
      semver: 7.8.6

  node-addon-api@4.3.0: {}

  object-assign@4.1.1: {}

  object-inspect@1.14.0: {}

  on-finished@2.4.2:
    dependencies:
      ee-first: 1.1.1

  once@1.4.0:
    dependencies:
      wrappy: 1.0.2

  open@8.4.2:
    dependencies:
      define-lazy-prop: 2.0.0
      is-docker: 2.2.1
      is-wsl: 2.2.0

  pac-proxy-agent@7.2.0:
    dependencies:
      '@tootallnate/quickjs-emscripten': 0.23.0
      agent-base: 7.1.4
      debug: 4.4.3
      get-uri: 6.0.5
      http-proxy-agent: 7.0.2
      https-proxy-agent: 7.0.6
      pac-resolver: 7.0.1
      socks-proxy-agent: 8.0.5
    transitivePeerDependencies:
      - supports-color

  pac-resolver@7.0.1:
    dependencies:
      degenerator: 5.0.1
      netmask: 2.1.2

  parseurl@1.3.3: {}

  path-key@3.1.1: {}

  path-to-regexp@8.4.2: {}

  pkce-challenge@5.0.2: {}

  prebuild-install@7.1.3:
    dependencies:
      detect-libc: 2.1.2
      expand-template: 2.0.3
      github-from-package: 0.0.0
      minimist: 1.2.8
      mkdirp-classic: 0.5.3
      napi-build-utils: 2.0.0
      node-abi: 3.104.0
      pump: 3.0.4
      rc: 1.2.8
      simple-get: 4.0.1
      tar-fs: 2.1.6
      tunnel-agent: 0.6.0

  protobufjs@7.6.6:
    dependencies:
      '@protobufjs/aspromise': 1.1.2
      '@protobufjs/base64': 1.1.2
      '@protobufjs/codegen': 2.0.5
      '@protobufjs/eventemitter': 1.1.1
      '@protobufjs/fetch': 1.1.1
      '@protobufjs/float': 1.0.2
      '@protobufjs/path': 1.1.2
      '@protobufjs/pool': 1.1.0
      '@protobufjs/utf8': 1.1.2
      '@types/node': 26.6.11
      long: 5.3.2

  proxy-addr@2.0.8:
    dependencies:
      forwarded: 0.2.0
      ipaddr.js: 1.9.1

  proxy-agent@6.5.0:
    dependencies:
      agent-base: 7.1.4
      debug: 4.4.3
      http-proxy-agent: 7.0.2
      https-proxy-agent: 7.0.6
      lru-cache: 7.18.3
      pac-proxy-agent: 7.2.0
      proxy-from-env: 1.1.0
      socks-proxy-agent: 8.0.5
    transitivePeerDependencies:
      - supports-color

  proxy-from-env@1.1.0: {}

  pump@3.0.4:
    dependencies:
      end-of-stream: 1.4.5
      once: 1.4.0

  qs@6.17.1:
    dependencies:
      es-define-property: 1.0.1
      side-channel: 1.1.1

  range-parser@1.3.0: {}

  raw-body@3.0.2:
    dependencies:
      bytes: 3.1.2
      http-errors: 2.0.1
      iconv-lite: 0.7.3
      unpipe: 1.0.0

  rc@1.2.8:
    dependencies:
      deep-extend: 0.6.0
      ini: 1.3.8
      minimist: 1.2.8
      strip-json-comments: 2.0.1

  readable-stream@3.6.2:
    dependencies:
      inherits: 2.0.4
      string_decoder: 1.4.0
      util-deprecate: 1.0.2

  require-from-string@2.0.2: {}

  router@2.3.0:
    dependencies:
      debug: 4.4.3
      depd: 2.0.0
      is-promise: 4.0.0
      parseurl: 1.3.3
      path-to-regexp: 8.4.2
    transitivePeerDependencies:
      - supports-color

  safe-buffer@5.2.1: {}

  safer-buffer@2.1.2: {}

  semver@7.8.6: {}

  send@1.2.1:
    dependencies:
      debug: 4.4.3
      encodeurl: 2.0.3
      escape-html: 1.0.3
      etag: 1.8.1
      fresh: 2.0.0
      http-errors: 2.0.1
      mime-types: 3.0.2
      ms: 2.1.3
      on-finished: 2.4.2
      range-parser: 1.3.0
      statuses: 2.0.2
    transitivePeerDependencies:
      - supports-color

  serve-static@2.2.1:
    dependencies:
      encodeurl: 2.0.3
      escape-html: 1.0.3
      parseurl: 1.3.3
      send: 1.2.1
    transitivePeerDependencies:
      - supports-color

  setprototypeof@1.2.0: {}

  shebang-command@2.0.0:
    dependencies:
      shebang-regex: 3.0.0

  shebang-regex@3.0.0: {}

  side-channel-list@1.0.1:
    dependencies:
      es-errors: 1.3.0
      object-inspect: 1.14.0

  side-channel-map@1.0.1:
    dependencies:
      call-bound: 1.0.4
      es-errors: 1.3.0
      get-intrinsic: 1.3.0
      object-inspect: 1.14.0

  side-channel-weakmap@1.0.2:
    dependencies:
      call-bound: 1.0.4
      es-errors: 1.3.0
      get-intrinsic: 1.3.0
      object-inspect: 1.14.0
      side-channel-map: 1.0.1

  side-channel@1.1.1:
    dependencies:
      es-errors: 1.3.0
      object-inspect: 1.14.0
      side-channel-list: 1.0.1
      side-channel-map: 1.0.1
      side-channel-weakmap: 1.0.2

  simple-concat@1.0.1: {}

  simple-get@4.0.1:
    dependencies:
      decompress-response: 6.0.0
      once: 1.4.0
      simple-concat: 1.0.1

  smart-buffer@4.2.0: {}

  socks-proxy-agent@8.0.5:
    dependencies:
      agent-base: 7.1.4
      debug: 4.4.3
      socks: 2.8.11
    transitivePeerDependencies:
      - supports-color

  socks@2.8.11:
    dependencies:
      ip-address: 10.7.7
      smart-buffer: 4.2.0

  source-map@0.6.1:
    optional: true

  statuses@2.0.2: {}

  string_decoder@1.4.0:
    dependencies:
      safe-buffer: 5.2.1

  strip-json-comments@2.0.1: {}

  tar-fs@2.1.6:
    dependencies:
      chownr: 1.1.4
      mkdirp-classic: 0.5.3
      pump: 3.0.4
      tar-stream: 2.2.0

  tar-stream@2.2.0:
    dependencies:
      bl: 4.1.0
      end-of-stream: 1.4.5
      fs-constants: 1.0.0
      inherits: 2.0.4
      readable-stream: 3.6.2

  toidentifier@1.0.1: {}

  tslib@2.9.1: {}

  tunnel-agent@0.6.0:
    dependencies:
      safe-buffer: 5.2.1

  type-is@2.1.0:
    dependencies:
      content-type: 2.1.0
      media-typer: 1.1.1
      mime-types: 3.0.2

  undici-types@8.9.0: {}

  unpipe@1.0.0: {}

  util-deprecate@1.0.2: {}

  vary@1.1.2: {}

  which@2.0.2:
    dependencies:
      isexe: 2.0.0

  wrappy@1.0.2: {}

  ws@8.23.1: {}

  zod-to-json-schema@3.25.2(zod@4.6.7):
    dependencies:
      zod: 4.6.7

  zod@4.6.7: {}
~~~
<!-- /feishu-src -->

</details>
