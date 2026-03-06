# Autorun Electerm When Login to OS

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

### ubuntu 16.04+

start panel => startup applications => add =>

name: spice-link, command: spice-link --autohide

### windows

create spice-link.exe's shortcut and move the shortcut to `%appdata%\Microsoft\Windows\Start Menu\Programs\Startup`

### Mac OS

create `spice-link.sh` with content:

```bash
/Applications/spice-link.app/Contents/MacOS/spice-link --autohide
```

```
# make it exe
chmod +x spice-link.sh
```

Then from settings -> Users & Groups -> Your-user -> login items -> add `spice-link.sh`

## 中文

### ubuntu 16.04+

启动面板 => 启动应用程序 => 添加 =>

名称: spice-link, 命令: spice-link --autohide

### windows

创建 spice-link.exe 的快捷方式，并将快捷方式移动到 `%appdata%\Microsoft\Windows\Start Menu\Programs\Startup`

### Mac OS

创建 `spice-link.sh` 文件，内容为：

```bash
/Applications/spice-link.app/Contents/MacOS/spice-link --autohide
```

```
# 使其可执行
chmod +x spice-link.sh
```

然后从设置 -> 用户与群组 -> 您的用户 -> 登录项 -> 添加 `spice-link.sh`