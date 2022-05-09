## Swift Package Manager

Add the following line to the `dependencies` in your [`Package.swift`](https://developer.apple.com/documentation/swift_packages/package) file:

```swift
.package(url: "https://github.com/deveronuas/sssdk.git", .upToNextMajor(from: "1.0.0"))
```

Next, add `sssdk` as a dependency for your targets:

```swift
.target(name: "MyTarget", dependencies: ["sssdk"])
```

Your completed description may look like this:

```swift
// swift-tools-version:5.6

import PackageDescription

let package = Package(
    name: "MyPackage",
    dependencies: [
        .package(url: https://github.com/deveronuas/sssdk.git, .upToNextMajor(from: "1.0.0"))
    ],
    targets: [
        .target(name: "MyTarget", dependencies: ["sssdk"])
    ]
)
```

## Xcode
Select File \> Swift Packages \> Add Package Dependency, then enter the following URL:

```
https://github.com/deveronuas/sssdk.git
```

For more details, see [Adding Package Dependencies to Your App](https://developer.apple.com/documentation/xcode/adding_package_dependencies_to_your_app).