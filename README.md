# 訫云资源

**许可证：** [Unlicense](https://unlicense.org/#unlicensed-free-software)  
**联系邮箱：** 450000318@qq.com

本项目遵循 Unlicense 许可证。

## GitHub Actions 工作流

以下是项目使用的 IPA 自动构建工作流示例：

```yaml
name: Build IPA

on:
  push:
    branches: ["main"]
  workflow_dispatch:

jobs:
  build:
    runs-on: macos-15
    steps:
      - uses: actions/checkout@v3
      - name: Compile
        run: make
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: APP
          path: APP.ipa
```

## Makefile

项目使用以下 Makefile 编译并打包 `APP.ipa`：

```make
BASEDIR = $(shell pwd)
BUILD_DIR = $(BASEDIR)/build
INSTALL_DIR = $(BUILD_DIR)/install
PROJECT = $(BASEDIR)/APP.xcodeproj
SCHEME = APP
CONFIGURATION = Release
SDK = iphoneos
DERIVED_DATA_PATH = $(BUILD_DIR)

all: ipa

# 依赖关系
ipa: $(PROJECT)
	mkdir -p ./build
	xcodebuild -jobs 8 -project $(PROJECT) -scheme $(SCHEME) -configuration $(CONFIGURATION) -sdk $(SDK) -derivedDataPath $(DERIVED_DATA_PATH) CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=NO ALWAYS_EMBED_SWIFT_STANDARD_LIBRARIES=NO DSTROOT=$(INSTALL_DIR)
	rm -rf ./build/APP.ipa
	rm -rf ./build/Payload
	mkdir -p ./build/Payload
	cp -rv ./build/Build/Products/Release-iphoneos/APP.app ./build/Payload
	cd ./build && zip -r APP.ipa Payload
	mv ./build/APP.ipa ./

# 强制重新构建
force: clean ipa

clean:
	rm -rf ./build
	rm -rf ./APP.ipa

.PHONY: all ipa clean force
```

## 本地编译 APP.ipa

1. 在终端进入包含项目文件的 `APP` 文件夹。
2. 执行：

```bash
make
```

编译完成后，`APP.ipa` 会生成在项目根目录。

## 应用预览

| 预览 1 | 预览 2 | 预览 3 |
| --- | --- | --- |
| ![Preview 1](./X/1.PNG) | ![Preview 2](./X/2.PNG) | ![Preview 3](./X/3.PNG) |
| ![Preview 4](./X/4.PNG) | ![Preview 5](./X/5.PNG) | ![Preview 6](./X/6.PNG) |

| 预览 7 | 预览 8 | 预览 9 |
| --- | --- | --- |
| ![Preview 7](./X/7.PNG) | ![Preview 8](./X/8.PNG) | ![Preview 9](./X/9.PNG) |
| ![Preview 10](./X/10.PNG) | ![Preview 11](./X/11.PNG) | ![Preview 12](./X/12.PNG) |

![Preview 13](./X/13.png)

![Preview 14](./X/14.png)
