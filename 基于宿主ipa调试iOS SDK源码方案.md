<h1 style="text-align:center; font-family:Times New Roman; color:black;">
    基于宿主 ipa 调试 iOS SDK 源码方案
</h1>

<style>
    pre {
        word-wrap: break-word;
        white-space: pre-wrap !important;
        overflow-wrap: break-word;
    }
    code, tt {
        white-space: pre-wrap !important;
        word-break: break-all;
        overflow-wrap: break-word;
    }
</style>

## 0. 前提

### 宿主方：ipa 构建设置，确保开启了调试符号

release 默认开启的，debug 需要手动开启
```
DEBUG_INFORMATION_FORMAT = dwarf-with-dsym
GCC_GENERATE_DEBUGGING_SYMBOLS = YES
```

### SDK 方：1. 校验宿主提供的 ipa 和对应 dSYM 的 UUID，确认是否一致；2. 对 ipa 进行重签名，确认是否可以安装

```bash
xcrun dwarfdump --uuid \
  /Users/zhushanbo/Desktop/123/TestOC.app/TestOC

xcrun dwarfdump --uuid \
  /Users/zhushanbo/Desktop/123/TestOC.app.dSYM/Contents/Resources/DWARF/TestOC
```

### SDK 方：运行宿主 App，打开任意 Xcode 工程，通过 `debug -> attach to process`，选择宿主 App 的进程，点击 Xcode 控制台的暂停按钮，激活 lldb 控制台

## 1. 加载符号

```bash
(lldb) target symbols add "/Users/zhushanbo/Desktop/123/TestOC.app.dSYM"
```

## 2. 查询符号源文件路径

```bash
(lldb) image lookup -v -n "-[PBMineSDKController tapClick:]"
```

## 3. 映射源码

```bash
(lldb) settings set target.source-map \
  "/Users/zhushanbo/Desktop/GitCodeBundle2/PBMineSDK" \
  "/Users/zhushanbo/Desktop/GitCodeBundle2/PBMineSDK"

(lldb) settings set target.source-map \
  "/CI上的SDK源码路径" \
  "/你本地的SDK源码路径"
```

## 4. 断点

### 4.1 设置断点

```bash
Objective-C：
(lldb) breakpoint set --name "-[PBMineSDKController tapClick:]"
(lldb) breakpoint set --file PBMineSDKController.m --line 57

Swift：
(lldb) breakpoint set --name "PBMineSDK.SomeClass.someMethod()"
```

### 4.2 删除断点

```bash
Objective-C：
(lldb) breakpoint delete 4
```

4 为断点编号，可通过 `breakpoint list` 查看。

## 5. 查看断点

```bash
breakpoint list
```

正常状态应类似：`locations = 1, resolved = 1, hit count = 0`，表示设置的断点是生效的。

## 6. 开始调试

在宿主 App 中运行，触发断点，会自动跳转至本地 SDK 源码。

## 7. 示例

```
能提供个ipa包和对应的dYSM文件吗？
这个能提供么，我直接调试下
重签名可以的吧
dYSM文件也得给下
方便打debug包的时候开启下生成dYSM文件么，这两都有才能调试
```

```
target symbols add "/Users/zhushanbo/Desktop/ipa/1/YiIoT.app.dSYM"

image lookup -v -n "+[MUAdReport trackingURLForEvent:adSource:extra:]"

settings set target.source-map "/Users/zhushanbo/Desktop/menta-ios3/Menta-iOS/Classes" "/Users/zhushanbo/Desktop/menta-ios2/Menta-iOS/Classes"

breakpoint set --name "+[MUAdReport trackingURLForEvent:adSource:extra:]"
breakpoint set --name "-[MentaVL44NativeExpressAdapter loadAdWithParam:]"
breakpoint set --name "-[MentaVL44InterstitialAdapter interstitialAdDidLoad]"

breakpoint list
```