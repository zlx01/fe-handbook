# Flutter 框架与 React Native（RN）对比

## 一、Flutter 是什么？

Flutter 是 Google 推出的开源跨平台 UI 开发框架，使用 **Dart 语言**，可以通过一套代码开发多个平台的应用。

React Native（简称 RN）是 Meta（原 Facebook）推出的开源跨平台应用开发框架，使用 **JavaScript / TypeScript + React** 开发原生应用。

两者都是目前主流的跨平台移动端开发方案。

| 对比项 | Flutter | React Native |
|---|---|---|
| 所属公司 | Google | Meta |
| 开源时间 | 2017 年（公开 Alpha） | 2015 年 |
| 开发语言 | Dart | JavaScript / TypeScript |
| UI 编写 | Widget | React + JSX |
| 渲染方式 | 自带渲染引擎绘制 | 映射到原生 UI 组件 |
| 布局方式 | Widget + 约束布局 | Flexbox（Yoga） |
| Android | ✅ | ✅ |
| iOS | ✅ | ✅ |
| Web | ✅ 官方支持 | ✅ React Native Web |
| Windows | ✅ 官方支持 | ✅ 微软维护的扩展 |
| macOS | ✅ 官方支持 | ✅ 微软维护的扩展 |
| Linux | ✅ 官方支持 | 社区方案 |
| 热重载 | Hot Reload | Fast Refresh |
| 前端学习成本 | 较高 | 较低 |
| UI 跨平台一致性 | 很高 | 存在平台差异 |
| 原生 UI 风格 | 框架模拟或自定义 | 天然具备部分原生特性 |
| 安装包基础开销 | 通常较大 | 同样存在运行时开销 |
| 第三方生态 | pub.dev | npm |
| 开源协议 | BSD-3-Clause | MIT |

## 二、核心区别：渲染原理

### 1. Flutter 渲染架构

Flutter 拥有自己的渲染引擎，绝大部分 UI 组件由 Flutter 自己绘制。

```mermaid
flowchart TD
    A["开发者编写 Dart 代码"] --> B
    subgraph Framework["Flutter Framework（Dart）"]
        B["Widgets"] --> C["Element"]
        C --> D["RenderObject"]
        D --> E["布局、绘制、图层合成"]
    end
    subgraph Engine["Flutter Engine（C++）"]
        E --> F["Impeller / Skia"]
        F --> G["图形 API"]
    end
    subgraph OS["操作系统"]
        G --> H["GPU"]
        H --> I["屏幕显示"]
    end
    style Framework fill:#e3f2fd,stroke:#2196f3
    style Engine fill:#fff3e0,stroke:#ff9800
    style OS fill:#e8f5e9,stroke:#4caf50
```

例如，你使用 Flutter 编写一个按钮：

```dart
ElevatedButton(
  onPressed: () {
    print('点击按钮');
  },
  child: const Text('登录'),
)
```

Flutter 会自行处理按钮的布局、背景、圆角、文字、点击效果等绘制工作。即使运行在 Android 和 iOS 上，也可以呈现高度一致的视觉效果。

Flutter 也提供 Platform Views 机制，在需要时嵌入地图、WebView 等原生控件。[Flutter 架构原理](https://docs.flutter.dev/resources/architectural-overview)

### 2. React Native 渲染架构

RN 使用 React 描述 UI，通过 Fabric 渲染系统创建、更新平台原生视图。

```mermaid
flowchart TD
    A["JavaScript / TypeScript"] --> B["React + JSX"]
    B --> C["Hermes JS 引擎"]
    C --> D["JSI"]
    subgraph RN["React Native 新架构"]
        D --> E["Fabric 渲染系统"]
        E --> F["Shadow Tree"]
        F --> G["Yoga 布局计算"]
        D --> M["TurboModules"]
    end
    G --> H["Android 原生 View"]
    G --> I["iOS 原生 UIView"]
    M --> N["原生系统能力"]
    H --> J["Android 渲染系统"]
    I --> K["iOS 渲染系统"]
    J --> L["屏幕显示"]
    K --> L
    style RN fill:#e3f2fd,stroke:#2196f3
    style H fill:#e8f5e9,stroke:#4caf50
    style I fill:#e8f5e9,stroke:#4caf50
```

例如：

```tsx
<View>
  <Text>你好</Text>
  <TextInput placeholder="请输入用户名" />
</View>
```

对应的底层原生组件可以简化理解为：

| RN 组件 | Android | iOS |
|---|---|---|
| `<View>` | ViewGroup | UIView |
| `<Text>` | TextView | 原生文本视图 |
| `<Image>` | ImageView | UIImageView |
| `<TextInput>` | EditText | UITextField / UITextView |
| `<ScrollView>` | ScrollView | UIScrollView |

实际实现可能使用定制原生类，部分视图还会被渲染系统优化合并。[RN 核心组件与原生组件](https://reactnative.dev/docs/intro-react-native-components)

### 注意 RN 的新架构

很多早期文章介绍 RN 性能时，都会提到 Bridge 通信瓶颈。现代 RN 已经采用新架构。

| 技术 | 作用 |
|---|---|
| Hermes | JavaScript 执行引擎 |
| JSI | JavaScript 与 C++ 之间的交互接口 |
| Fabric | 新一代 UI 渲染系统 |
| TurboModules | 新一代原生模块系统 |
| Yoga | 跨平台布局计算引擎 |
| Codegen | 根据类型声明生成原生交互代码 |

[新架构](https://reactnative.dev/architecture/landing-page)消除了旧 Bridge 对异步序列化通信的依赖，支持直接交互和同步调用。

因此，不能再用早期 RN 的性能表现评价现在的 RN。

## 三、与传统 H5 混合开发的区别

结合你之前接触的 WebView Hybrid App，可以将三个方案放在一起理解。

```mermaid
flowchart TD
    A["跨平台应用开发"]
    A --> B["H5 Hybrid"]
    A --> C["React Native"]
    A --> D["Flutter"]
    B --> B1["HTML + CSS + JS"]
    B1 --> B2["WebView 浏览器内核"]
    B2 --> B3["DOM / CSSOM / Layout"]
    C --> C1["TS + React"]
    C1 --> C2["Fabric + Yoga"]
    C2 --> C3["系统原生 UI 控件"]
    D --> D1["Dart + Widget"]
    D1 --> D2["Flutter Engine"]
    D2 --> D3["自行绘制 UI"]
    B3 --> E["屏幕显示"]
    C3 --> E
    D3 --> E
    style B fill:#fff3e0,stroke:#ff9800
    style C fill:#e3f2fd,stroke:#2196f3
    style D fill:#e8f5e9,stroke:#4caf50
```

| 对比项 | H5 Hybrid | RN | Flutter |
|---|---|---|---|
| 依赖 WebView | 是 | 否 | 否 |
| DOM | 有 | 无 | 无 |
| CSS | 支持 | 类 CSS 样式 | 不支持 CSS |
| 浏览器 API | 支持 | 部分兼容 | 通过 Dart API 或插件 |
| 直接复用 Vue 页面 | ✅ | ❌ | ❌ |
| 复用 JS 业务逻辑 | ✅ | ✅ | 较困难 |
| 复杂动画 | 一般 | 优秀 | 优秀 |
| 原生能力调用 | JSBridge | TurboModules | Platform Channels |
| 独立更新业务页面 | 容易 | 有条件支持 | 相对困难 |
| 开发成本 | 低 | 中 | 中高 |

这里的 Flutter 指移动端应用。

## 四、代码编写方式对比

以实现一个计数器为例。

### 1. React Native

```tsx
import React, { useState } from 'react';
import { View, Text, Button } from 'react-native';

export default function App() {
  const [count, setCount] = useState(0);

  return (
    <View
      style={{
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center',
      }}
    >
      <Text>当前计数：{count}</Text>
      <Button
        title="点击加一"
        onPress={() => setCount(count + 1)}
      />
    </View>
  );
}
```

对于熟悉 React 的开发者，基本可以直接上手。

### 2. Flutter

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MaterialApp(home: CounterPage()));
}

class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int count = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('当前计数：$count'),
            ElevatedButton(
              onPressed: () {
                setState(() {
                  count++;
                });
              },
              child: const Text('点击加一'),
            ),
          ],
        ),
      ),
    );
  }
}
```

Flutter 的一个明显特点是 **Everything is a Widget（万物皆组件）**。

布局、间距、对齐、背景等功能都可以通过 Widget 组合实现。

### 3. 布局语法对比

实现一个带有背景色、内边距、圆角的容器。

**React Native**

```tsx
<View
  style={{
    width: 200,
    height: 100,
    padding: 16,
    backgroundColor: '#2196F3',
    borderRadius: 12,
    justifyContent: 'center',
    alignItems: 'center',
  }}
>
  <Text style={{ color: '#fff' }}>
    Hello World
  </Text>
</View>
```

**Flutter**

```dart
Container(
  width: 200,
  height: 100,
  padding: const EdgeInsets.all(16),
  alignment: Alignment.center,
  decoration: BoxDecoration(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(12),
  ),
  child: const Text(
    'Hello World',
    style: TextStyle(color: Colors.white),
  ),
)
```

Flutter 的不足之一是复杂布局容易产生较深的 Widget 嵌套，需要合理拆分组件。

## 五、技术生态对比

| 功能 | React Native | Flutter |
|---|---|---|
| 开发语言 | TypeScript | Dart |
| 包管理 | npm / pnpm / Yarn | pub |
| 依赖配置 | package.json | pubspec.yaml |
| 开发工具 | VS Code / Android Studio | VS Code / Android Studio |
| 工程方案 | Expo / RN CLI | Flutter SDK |
| 网络请求 | Axios / Fetch | Dio / http |
| 状态管理 | Redux / Zustand | Riverpod / Bloc / Provider |
| 路由 | React Navigation / Expo Router | go_router / Navigator |
| 本地存储 | AsyncStorage / MMKV | shared_preferences |
| SQLite | expo-sqlite | sqflite / Drift |
| 动画 | Reanimated | AnimationController |
| 图形绘制 | React Native Skia | CustomPainter |
| WebView | react-native-webview | webview_flutter |
| 单元测试 | Jest | flutter_test |
| 调试工具 | React Native DevTools | Flutter DevTools |
| 原生扩展 | Kotlin / Swift / C++ | Kotlin / Swift / C++ |

## 六、性能对比

### 1. 代码执行机制

| 对比项 | React Native | Flutter |
|---|---|---|
| 业务代码 | JavaScript / TypeScript | Dart |
| 生产环境 | 通常使用 Hermes 字节码 | 移动端 AOT 编译为机器码 |
| 开发环境 | JS 引擎执行 | Dart JIT |
| 垃圾回收 | 有 | 有 |
| UI 渲染 | 原生视图系统 | Flutter Engine |
| 多线程计算 | 原生模块、额外运行时等 | Isolate |
| 自定义图形绘制 | 通常借助额外库 | 框架内置支持 |

Flutter 的 Dart 代码在移动端 Release 模式下可以提前编译（AOT）为机器码。

RN 通常由 Hermes 执行预编译的 JavaScript 字节码。

### 2. 实际业务表现

| 业务场景 | RN | Flutter |
|---|---|---|
| 登录注册 | 优秀 | 优秀 |
| 表单页面 | 优秀 | 优秀 |
| 电商首页 | 优秀 | 优秀 |
| 新闻资讯 | 优秀 | 优秀 |
| 长列表 | 优秀，需优化 | 优秀，需优化 |
| 复杂手势 | 优秀 | 优秀 |
| 大量自定义动画 | 优秀，依赖实现方案 | 有优势 |
| 高频图形绘制 | 可借助 Skia 等库 | 有优势 |
| 原生控件集成 | 有优势 | 需要考虑混合合成成本 |
| 冷启动 | 取决于工程实现 | 取决于工程实现 |

Flutter 在高度自定义 UI、复杂绘制方面具有架构优势，但无法简单得出 Flutter 所有场景性能都优于 RN 的结论。

## 七、能否集成到已有的原生 App？

**两者都可以。** [Flutter](https://docs.flutter.dev/add-to-app) 和 [React Native](https://reactnative.dev/docs/integration-with-existing-apps) 官方均提供了已有原生工程的集成方案。

例如你目前接触的证券类 App，可以采用下面的架构。

```mermaid
flowchart TD
    A["证券 App 原生宿主（Android / iOS）"]
    A --> B["原生业务模块"]
    A --> C["H5 WebView 模块"]
    A --> D["RN 或 Flutter 模块"]
    B --> B1["交易系统"]
    B --> B2["账户安全"]
    C --> C1["营销活动"]
    C --> C2["资讯详情"]
    D --> D1["任务中心"]
    D --> D2["会员中心"]
    D --> D3["自选股列表"]
    B1 --> E["统一基础能力"]
    C1 --> E
    D1 --> E
    E --> F["登录态 / 网络 / 埋点 / 路由"]
    style A fill:#e3f2fd,stroke:#2196f3
    style B fill:#f3e5f5,stroke:#9c27b0
    style C fill:#fff3e0,stroke:#ff9800
    style D fill:#e8f5e9,stroke:#4caf50
```

| 功能 | React Native | Flutter |
|---|---|---|
| 嵌入完整页面 | ✅ | ✅ |
| 嵌入局部区域 | ✅ | ✅ |
| 调用原生登录能力 | ✅ | ✅ |
| 获取原生登录态 | ✅ | ✅ |
| 调用原生网络请求 | ✅ | ✅ |
| 原生主动发送事件 | ✅ | ✅ |
| 与 WebView 共存 | ✅ | ✅ |
| 复用已有 Vue H5 页面 | 通过 WebView | 通过 WebView |

对于已有大型 App，可以逐步引入跨平台模块，无须一次性重构整个应用。

## 八、如何选择？

| 项目情况 | 推荐方案 |
|---|---|
| 团队主要是 Web 前端开发者 | RN |
| 已经熟悉 React、TypeScript | RN |
| 希望复用现有 JS 工具库 | RN |
| 希望保留平台原生控件体验 | RN |
| 希望快速开发移动端 MVP | RN + Expo |
| 希望 Android、iOS UI 高度一致 | Flutter |
| 大量复杂动画及自定义 UI | Flutter |
| 同时开发移动端和桌面端 | Flutter |
| 自定义行情图、K 线图 | 优先评估 Flutter |
| 高频迭代的营销活动 | H5 |
| 深度依赖系统底层能力 | 原生开发 |

### 官方文档

- [Flutter](https://flutter.dev/)
- [Dart](https://dart.dev/)
- [React Native](https://reactnative.dev/)
- [Expo](https://expo.dev/)
- [Flutter 架构原理](https://docs.flutter.dev/resources/architectural-overview)
- [React Native 新架构](https://reactnative.dev/architecture/landing-page)

