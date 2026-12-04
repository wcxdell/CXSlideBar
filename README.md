# CXSlideBar

横向滑动标签组件。

## 功能与定位

用文字标签和下划线指示器实现横向分类选择，支持点击回调与程序切换。

## 获取与运行

```sh
git clone https://github.com/wcxdell/CXSlideBar.git
cd CXSlideBar
open CXSlideBar.xcodeproj
```

需要 macOS、Xcode 和 iOS UIKit 环境。带演示工程的仓库可选择模拟器运行；真机需要配置自己的签名团队。工程保留历史 SDK 设置，现代 Xcode 可能要求调整部署版本、签名和第三方依赖。仓库未发布可直接承诺兼容的 Swift Package 或 CocoaPods 安装版本。

## 接入示例

```objc
CXSlideBar *bar = [CXSlideBar initWithFrame:CGRectMake(0, 0, 320, 44)
    Array:@[@"全部", @"收藏", @"最近"]];
bar.delegate = self;
[self.view addSubview:bar];
[bar moveTo:1];
```
实现 `-slideBarTouch:atIndex:` 接收用户点击。moveTo: 更新界面，不发送用户点击回调。输入项应为标题字符串。

## 代码结构

CXSlideBar 持有数据副本、滚动容器、标签集合和指示器，Common.h 提供历史样式定义。接入时复制这两个文件及 CXSlideBar.h。

## 本轮维护

修复初始化赋值；标签数据改为 copy；重建前清除旧子视图；空数组安全返回；过滤越界选择；宽度使用组件 bounds，布局更新标签和指示器；限制负的滚动偏移。

## 使用边界

标题宽度按统一策略分配，不按每段文字动态测量。样式来自 Common.h；尚无 RTL、Dynamic Type 或 VoiceOver 专门适配。与外部分页容器的同步由调用方实现。

UIKit 操作应在主线程执行。本轮按维护要求没有运行测试、构建或运行验证，因此未声明对当前 Xcode/iOS 的兼容性验收结果。

## 贡献与授权

欢迎通过 Issue 提交操作步骤、系统版本、期望与实际表现，通过 Pull Request 提交改进。请保留源文件及第三方组件的原有版权声明。公开仓库不自动授予任意使用授权；对外分发或商用前应确认仓库和依赖的适用许可证。
