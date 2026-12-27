# Endpoint Badges Directory

![](https://img.shields.io/badge/Endpoint%20Badges-black?style=for-the-badge&logo=shieldsdotio)

A collection of APIs compatible with Shields.io's [endpoint badge](https://shields.io/badges/endpoint-badge).

_While this list is maintained by members of the Shields core team, the underlying APIs are not. Use them at your own risk._

### Build badges

| **Service** | **Endpoint Structure** | **Example URL** | **Example Badge** |
| ----------- | ---------------------- | --------------- | ----------------- |
| [RWX](https://www.rwx.com/), a CI/CD platform | `https://cloud.rwx.com/status_badges/{orgSlug}.json?repo={repo}&branch={branch}&definition={definitionFilePath}` | [Link](https://cloud.rwx.com/status_badges/rwx.json?branch=main&definition=.rwx%2Fmain.yml&repo=rwx) | ![](https://img.shields.io/endpoint?url=https%3A%2F%2Fcloud.rwx.com%2Fstatus_badges%2Frwx.json%3Frepo%3Drwx%26branch%3Dmain%26definition%3D.rwx%2Fmain.yml) |

### Platform & Version Support badges

| **Service** | **Endpoint Structure** | **Example URL** | **Example Badge** |
| ----------- | ---------------------- | --------------- | ----------------- |
| [Swift Package Index](https://swiftpackageindex.com/) (versions) | `https://swiftpackageindex.com/api/packages/{org}/{repo}/badge?type=swift-versions` | [Link](https://swiftpackageindex.com/api/packages/swiftlang/swift-docc/badge?type=swift-versions) | ![](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fswiftlang%2Fswift-docc%2Fbadge%3Ftype%3Dswift-versions) |
| [Swift Package Index](https://swiftpackageindex.com/) (platforms) | `https://swiftpackageindex.com/api/packages/{org}/{repo}/badge?type=platforms` | [Link](https://swiftpackageindex.com/api/packages/swiftlang/swift-docc/badge?type=platforms) | ![](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fswiftlang%2Fswift-docc%2Fbadge%3Ftype%3Dplatforms) |
