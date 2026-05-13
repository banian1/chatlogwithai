# Oh My Posh 命令解释

## 安装命令

```powershell
winget install JanDeDobbeleer.OhMyPosh
```

**做了什么：**
- 使用 Windows 包管理器 winget 安装 Oh My Posh
- winget 是 Windows 10/11 自带的软件安装工具
- 类似 Linux 的 apt、yum、npm

## 初始化命令

```powershell
oh-my-posh init pwsh --preset jandedobbeleer | Invoke-Expression
```

**拆分解释：**

| 部分 | 含义 |
|-----|------|
| `oh-my-posh` | Oh My Posh 的命令行工具 |
| `init pwsh` | 初始化 PowerShell（pwsh = PowerShell） |
| `--preset jandedobbeleer` | 使用预设主题 "jandedobbeleer" |
| `\| Invoke-Expression` | 把前面命令的输出当作 PowerShell 代码执行 |

**等同于：**
```powershell
# 生成了初始化代码
$initCode = oh-my-posh init pwsh --preset jandedobbeleer
# 执行这段代码
Invoke-Expression $initCode
```

## $PROFILE 文件

```powershell
notepad $PROFILE
```

**做了什么：**
- 打开 PowerShell 的配置文件
- `$PROFILE` 是 PowerShell 启动时自动执行的脚本
- 在这里添加的命令，每次打开 PowerShell 都会自动运行

**常见配置内容：**
```powershell
# 每次启动自动执行
oh-my-posh init pwsh --preset jandedobbeleer | Invoke-Expression

# 别名
function g { git $args }

# 自定义提示符
function prompt { "PS $PWD> " }
```

## 获取所有主题

```powershell
Get-PoshThemes
```

**做了什么：**
- 列出 Oh My Posh 所有可用主题
- 主题定义了终端提示符的样式（颜色、图标、路径显示方式）

## 切换主题

```powershell
oh-my-posh init pwsh --preset <主题名> | Invoke-Expression
```

**做了什么：**
- 用新主题重新初始化
- 把 `<主题名>` 换成 `powerlevel10k_lean`、`paradox` 等

## 让配置生效

```powershell
. $PROFILE
```

**做了什么：**
- `.` 是 `.` 的别名，等同于 `source`
- 重新加载并执行 `$PROFILE` 文件
- 不需要重新打开终端就能看到效果

## 完整流程

```powershell
# 1. 安装
winget install JanDeDobbeleer.OhMyPosh

# 2. 打开配置文件
notepad $PROFILE

# 3. 在文件里添加这一行，保存关闭
oh-my-posh init pwsh | Invoke-Expression

# 4. 让配置生效
. $PROFILE
```

## 效果对比

**Before（默认）：**
```
PS C:\Users\zhaoshibo\Desktop\backend-learning-plan-java-by-ai\blog-frontend>
```

**After（Oh My Posh）：**
```
~/blog-frontend>
```
路径缩短、颜色更清晰