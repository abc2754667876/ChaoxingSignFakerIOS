# CaptchaRuntime

本地 Swift 包，通过 ONNX Runtime C++ API 为 Swift 提供 CPU 推理接口。Xcode 可直接解析仓库内的 XCFramework ZIP，无需 CocoaPods 或联网下载依赖。

原生库来自微软 NuGet 发布包 `Microsoft.ML.OnnxRuntime 1.29.0`，与安卓项目的运行时版本一致：

- 发布页：https://www.nuget.org/packages/Microsoft.ML.OnnxRuntime/1.29.0
- 下载地址：https://api.nuget.org/v3-flatcontainer/microsoft.ml.onnxruntime/1.29.0/microsoft.ml.onnxruntime.1.29.0.nupkg
- NuGet 包 SHA-256：`4557021fec4da3924e2e12ff44b1cc50b176de0d2c5c7daa89ab11c208b3a454`
- 提取文件：`runtimes/ios/native/onnxruntime.xcframework.zip`
- 仓库内 ZIP SHA-256：`5cf64eb95f16b0690266e5a2d21916ddf8f7fee71b815ef811165236f35507d8`

XCFramework 保留真机、模拟器和 Catalyst 切片，压缩文件约 57 MiB。iOS 真机及模拟器切片的 `Info.plist` 中 `MinimumOSVersion` 从上游的 15.1 调整为项目部署版本 18.0：Xcode 将静态框架封装为动态框架时会把二进制最低版本设为 18.0，但沿用原始 `Info.plist`，版本不一致会触发 App Store Connect 的 ITMS-90208 校验错误。`LICENSE` 和 `ThirdPartyNotices.txt` 同样提取自该发布包。微软 SPM 仓库及原下载域名在本次接入时无法使用，因此采用本地依赖。

升级时应从微软发布包重新提取 XCFramework，将 iOS 切片的 `MinimumOSVersion` 与应用部署版本保持一致，同步更新版本、校验值和许可文件，运行 `CaptchaPredictorTests` 验证现有 ORT 模型与运行时兼容。
