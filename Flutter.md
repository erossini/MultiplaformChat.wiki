Flutter is an open-source UI software development kit (SDK) created by Google. It enables developers to build cross-platform applications from a single codebase, targeting the web, Fuchsia, Android, iOS, Linux, macOS, and Windows.

Originally introduced in 2015, Flutter was officially released in May 2017. Google uses Flutter internally for apps such as Google Pay and Google Earth, and it has also been adopted by major tech companies including ByteDance and Alibaba.

Unlike many UI frameworks that depend on the target platform's native rendering engine—such as Android apps using the Android SDK or iOS apps relying on UIKit—Flutter ships with its own rendering engine. This engine outputs pixel data directly to the screen, giving Flutter full control over the rendering pipeline. As a result, developers can write identical UI code across platforms, simplifying multi-platform support and ensuring consistent visual behaviour.

### What Flutter Is
- Flutter is an open-source UI software development kit created by Google.
- It enables cross-platform app development from a single codebase for Android, iOS, Web, Windows, macOS, Linux, and even Google Fuchsia.

### Technical Highlights
- Written in Dart, with core components in C++ and C.
- Uses its own rendering engine (Skia or Impeller) to draw UI directly, rather than relying on native platform widgets.
- UI is built using widgets, which can be stateless or stateful.
- Supports both Material Design (Google) and Cupertino (Apple) widget sets.

### Development & Compilation
- Uses ahead-of-time (AOT) compilation for most platforms; JavaScript/WebAssembly for web.
- Includes a package manager (Pub) for plugins and libraries.
- Offers direct canvas drawing, which some developers use for game engines.

### Architecture
- The Foundation library provides essential classes and APIs.
- The engine interfaces with platform SDKs for features like accessibility and native plugins.

### History & Milestones
- First introduced as “Sky” in 2015.
- Flutter 1.0 released in December 2018.
- Flutter 2 added web and desktop support in 2021.
- Flutter 3 (2022) made desktop support stable.
- In 2024, a community fork called Flock was announced to encourage easier contributions.

### Adoption
- Used by Google in apps like Google Pay and Google Earth.
- Adopted by major companies including ByteDance, Alibaba, and BMW.