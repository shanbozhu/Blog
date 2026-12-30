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

## git merge

```
git merge develop/combo/450_silkworm_0629 --no-ff -m "【功能】优化小蚕一期做任务相关逻辑，存储任务中间状态"

git merge develop/7.00.31 --no-ff --no-commit -m "【功能】提供无他相机 sdk"
```

## Pod 头文件配置

以下针对 **CocoaPods 源码构建 Framework** 的场景：

| 配置 | Framework 中的默认结果 |
|---|---|
| `public_header_files` | 复制到 `Headers`，加入自动生成的公开 umbrella |
| `private_header_files` | 复制到 `PrivateHeaders`，不加入公开 umbrella |
| `project_header_files` | 参与源码编译，不复制到 Framework |
| **只列公开头文件（白名单）**：仅设置 `public_header_files = 'Public/**/*.h'`，不额外设置 private / project 列表 | 匹配的头文件按 **Public** 处理；其余头文件按 **Project** 处理，不复制到 Framework |

白名单配置示例：

```ruby
s.source_files = 'Sources/**/*.{h,m}'
s.public_header_files = 'Sources/Public/**/*.h'
```

> **注意**：公开列表须实际匹配到头文件。未设置公开列表或未匹配到文件时，会默认将 `source_files` 中的头文件视为公开，再排除显式指定为 private / project 的部分。

## Pod 发布相关命令

### 注册

```
pod trunk register zbflying@qq.com/mentasdk.vip@gmail.com
```

### 打 tag

```
# 推荐使用带说明的 tag（-a）来记录正式发布版本。下面以 7.06.01 为例，请替换为实际版本号。

# 1. 创建本地 tag
git tag -a 7.06.01 -m "Release 7.06.01"

# 2. 推送到远程
git push origin 7.06.01

# 如果要给某个历史提交打 tag，在创建命令中指定提交编号即可，例如：
# abc1234 替换为实际提交编号
git tag -a 7.06.01 abc1234 -m "Release 7.06.01"
```

### 发布至公共仓库

```
# 删除公共仓库源 trunk 上的具体 pod 组件版本
pod trunk delete MentaVlionBaseSDK 7.00.33

# 列出本地 pod 源
pod repo list

# 发布 pod 组件到公共仓库源 trunk
pod trunk push #{sdk_name}.podspec --verbose --allow-warnings --skip-import-validation --synchronous
```

### 发布至私有仓库

```
# 添加本地 pod 源，别名为 Menta
pod repo add Menta https://github.com/mentasdk/menta-specs.git

# 发布 pod 组件到私有仓库源 Menta
# 找到本机名为 Menta 的 Specs 仓库，把这个 podspec 发布到它对应的远程 Git 仓库。因此你需要有该远程仓库的写入权限。
pod repo push Menta #{sdk_name}.podspec --verbose --allow-warnings --skip-import-validation

# 删除 Menta 私有仓库源上的具体 pod 组件版本
cd ~/.cocoapods/repos/Menta
git pull --ff-only

git rm -r MentaVlionBaseSDK/7.00.33
git commit -m "Remove MentaVlionBaseSDK 7.00.33"
git push

# 删除本地 pod 源
pod repo remove Menta
```

## 通过 fastlane 发布 Pod 组件到私有仓库源 Menta

```
bundle exec fastlane ios PublishMultipleSDKs \
  merge_adapters:"MentaFunLinkAdapter,MentaJiaTouAdapter,MentaQimingAdapter,MentaLTMBAdapter,MentaWangMaiAdapter" \
  build_only:true \
  use_private_repo:true
```

当前所有发布命令默认就是发布至私有仓库的，`use_private_repo` 可省略。如果要发布至公共仓库源，则需要将 `use_private_repo` 设置为 false。

## SDK 仅打包、不上传 GitHub（podspec）、不上传 Aliyun（framework）

```
bundle exec fastlane ios PublishMultipleSDKs \
  build_only:true
```

```
bundle exec fastlane ios PublishSingleSDK \
  sdk_name:MentaVlionBaseSDK \
  pod_version:7.00.33 \
  build_only:true
```

## SDK 仅打包、Adapter 聚合

```
bundle exec fastlane ios PublishMultipleSDKs \
  merge_adapters:"MentaFunLinkAdapter,MentaJiaTouAdapter,MentaQimingAdapter,MentaLTMBAdapter,MentaWangMaiAdapter" \
  build_only:true
```

```
bundle exec fastlane ios PublishMultipleSDKs \
  merge_adapters:"MentaFunLinkAdapter,MentaJiaTouAdapter,MentaQimingAdapter,MentaLTMBAdapter,MentaWangMaiAdapter" \
  publish_merged_adapters:true \
  build_only:true
```

```
bundle exec fastlane ios PublishSingleSDK \
  sdk_name:MentaVlionAdapter \
  pod_version:7.00.33 \
  merge_adapters:"MentaFunLinkAdapter,MentaJiaTouAdapter,MentaQimingAdapter,MentaLTMBAdapter,MentaWangMaiAdapter" \
  build_only:true
```

## IPA 仅打包、不上传蒲公英、不发送钉钉群通知

```
bundle exec fastlane ios build \
  build_only:true
```

## IPA 打包、上传蒲公英、发送钉钉群通知

```
bundle exec fastlane ios build \
  pgyer_update_description:"<br> 1. 版本号：7.01.00 <br> 2. 修复地理位置经纬度 lat、lon、long 字段的数据类型错误问题，需要传入 NSNumber 类型"
```

## IPA 仅打包、指定 Bundle ID 和 Provisioning Profile

```
IPA_BUNDLE_IDENTIFIER=com.menta.insidetest.demo \
IPA_PROVISIONING_PROFILE="8811aeef-15d9-46a0-a508-bd708603c2a9" \
bundle exec fastlane ios build \
  build_only:true
```

## 静态 XCFramework 组件聚合

```bash
./scripts/merge_binary_components.py \
  --aggregate MentaUnifiedSDK \
  --component MentaVlionAdapter \
  --component MentaVlionSDK \
  --component MentaVlionBaseSDK
```

## SDK 前缀替换脚本 - 更新为「前呈」前缀

```
python3 scripts/replace_component_prefixes.py \
  --prefix MentaVlionSDK=MedproSOV \
  --product-name MentaVlionSDK=MedproSO_Vlion_AdSDK \
  --prefix MentaVlionBaseSDK=MedproSOB \
  --product-name MentaVlionBaseSDK=MedproSO_VlionBase_AdSDK \
  --prefix MentaUnifiedSDK=MedproSOU \
  --product-name MentaUnifiedSDK=MedproSO_VlionUnified_AdSDK \
  --prefix MentaVlionLiteAdapter=MedproSOA \
  --product-name MentaVlionLiteAdapter=MedproSO_VlionAdapter_AdSDK \
  --bundle-name MedproSOBaseResources \
  --bundle-resource-prefix MedproSO_ \
  --apply
```

## SDK 前缀替换脚本 - 更新为「莱特」前缀

```
python3 scripts/replace_component_prefixes.py \
  --prefix MentaVlionSDK=LTMBV \
  --product-name MentaVlionSDK=LTMB_Vlion_AdSDK \
  --prefix MentaVlionBaseSDK=LTMBB \
  --product-name MentaVlionBaseSDK=LTMB_VlionBase_AdSDK \
  --prefix MentaUnifiedSDK=LTMBU \
  --product-name MentaUnifiedSDK=LTMB_VlionUnified_AdSDK \
  --prefix MentaVlionAdapter=LTMBA \
  --product-name MentaVlionAdapter=LTMB_VlionAdapter_AdSDK \
  --bundle-name LTMBBaseResources \
  --bundle-resource-prefix lm_ \
  --apply
```

## App 逻辑体积差分脚本

```
scripts/measure_app_size.sh \
  --with-component ./packages/WithComponent.ipa \
  --without-component ./packages/WithoutComponent.ipa \
  --component ComponentA
```

## 查看单个文件的实际字节数

```
stat -f '%z' /Users/zhushanbo/Desktop/11/Menta-iOS_Example.ipa
```

## 导出 Demo

```sh
ruby scripts/export_media_demo.rb --output /tmp/media-demo/Example
# 当前 SDK 尚未发布时，指定已发布版本：
ruby scripts/export_media_demo.rb --output /tmp/media-demo/Example --sdk-version YOUR_PUBLISHED_VERSION
ruby scripts/tests/test_export_media_demo.rb
```

## LinkMap 体积分析脚本

```bash
python3 scripts/measure_linkmap_size.py \
  --target Menta-iOS_Example
```

```bash
python3 scripts/measure_linkmap_size.py \
  --linkmap /path/to/Menta-iOS_Example-LinkMap-normal-arm64.txt
```

```bash
python3 scripts/measure_linkmap_size.py
```

```bash
python3 scripts/measure_linkmap_size.py \
  --target Menta-iOS_Example \
  --sdk-framework MentaVlionBaseSDK \
  --sdk-framework MentaUnifiedSDK \
  --sdk-framework MentaVlionAdapter \
  --sdk-framework MentaVlionSDK
```
