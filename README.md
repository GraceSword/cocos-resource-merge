# Cocos Resource Merge

团队共享的 Codex Skill，用于 Cocos Creator 2.4.11 资源预览、路径解析、离线 meta、依赖检查、气泡九宫格继承、合入和回退。

## 安装

Windows PowerShell：

    $repo = "$env:TEMP\cocos-resource-merge"
    if (Test-Path $repo) { Remove-Item -LiteralPath $repo -Recurse -Force }
    git clone https://github.com/GraceSword/cocos-resource-merge.git $repo
    powershell -ExecutionPolicy Bypass -File "$repo\install.ps1"

安装脚本会将 Skill 解压到 $env:USERPROFILE\.codex\skills\cocos-resource-merge，并安装 Pillow 依赖。重新打开 Codex 对话后使用 $cocos-resource-merge。

## 每台电脑登记分支

    $skill = "$env:USERPROFILE\.codex\skills\cocos-resource-merge"
    py -3 -B "$skill\scripts\merge.py" register "小游戏" "C:\SVN\minigame-ob-2.4"
    py -3 -B "$skill\scripts\merge.py" register "欧美" "C:\SVN\us-ob-2.4"
    py -3 -B "$skill\scripts\merge.py" list

登记和备份保存在本机 .cocos-resource-merge，不会上传。

## 日常指令

    检查 D:\待合入 里的素材，预览合入小游戏分支
    将 D:\待合入\气泡_52 合入小游戏，自动生成 meta 并继承临近九宫格
    检查并预览这批家具资源，按配置表重命名后合入欧美
    撤回批次 20261223-172722-dc4fd302

AI 先预览，确认分支、配置 ID、文件数量、覆盖范围和阻断项。明确要求合入后才写入。默认不启动 Cocos，不修改配置表，不执行 SVN add 或 commit。

## 素材命名

支持 类别_ID_编号、类别_资源_资源名 或完整名称。例子：

    待合入/气泡_52/主图.png
    待合入/气泡_52/图标.png

复杂动效按配置资源名建子目录，并带配套 meta。未知素材、路径歧义、缺依赖、UUID 冲突和同名冲突会阻断整批。

## 执行流程

1. 读取目标客户端 assets/resources/setting 配置，目标分支优先。
2. 检查客户端加载路径、扩展名、依赖组合和目标 meta。
3. 生成预览报告，确认配置 ID、目标路径、覆盖范围和阻断项。
4. 写入前检查 SVN 工作区已有改动。
5. 覆盖时保留目标 UUID，新资源沿用有效来源 UUID，缺失时生成 UUID。
6. 写入后逐文件校验，生成 manifest、journal、报告和覆盖备份。
7. 回退时检查文件是否被再次修改，发现修改会停止。
8. 在 Creator 中完成动效和视觉验收。

## 气泡九宫格

只处理聊天气泡主图。已有边距优先保留，新图或全零边距按编号距离选择同目录模板，等距取较小编号。四边顺序为左、右、上、下。无模板、全透明、边距越界或中心无拉伸区域会阻断。图标不继承九宫格。

## 适配范围和边界

已验证路由包含气泡、称号、头像、头像框、宠物、家具、换装场景、CG、随从、Q版随从、服饰、知己服饰和 Q版服饰。共享图集、自定义脚本组件、复杂预制体和未映射配置需人工复核。仓库只放 Skill 和通用规则，不要提交客户端工程、个人路径、登录信息、运行报告、目标分支 meta 或美术源文件。
