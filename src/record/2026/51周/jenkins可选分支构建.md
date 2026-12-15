## 一、安装 Git Parameter 插件
- 进入 `Manage Jenkins` (系统管理) → `Plugins` (插件管理) → `Available plugins` (可选插件)。
- 搜索 `Git Parameter`，勾选并安装。
- 安装完成后，建议重启一下 `Jenkins` 以确保插件完全生效。

## 二、在任务中添加“Git Parameter”参数
- 进入 intelligent-web 任务的 配置 页面。
- 在 General 区域，确保已勾选 “参数化构建过程 (This project is parameterized)”。
- 点击 “添加参数”，在下拉列表中选择 Git Parameter。
- 按如下关键项进行配置：
![alt text](./images/jenkins-branch.png)

## 三、展示
如下图所示就可以选择想要构建的分支了。
![alt text](./images/jenkins-branch-choose.png)