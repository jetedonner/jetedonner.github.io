---
layout: post
title:  Cordova IP Address Infos (cordova-plugin-ip-address-infos)
description: A native Cordova plugin for reading local IPv4 and IPv6 interface addresses on Android and iOS.
author: dave
date:   2026-12-29 21:19:54 +0200
categories: [Cordova, Plugins, Android, iOS, Network]
tags: [Cordova, Plugins, Android, iOS, Network]
published: true
---

# Cordova IP Address Infos

- **Cordova plugin:** `cordova-plugin-ip-address-infos`  
- **npm package:** `@jetedonner/cordova-plugin-ip-address-infos`
- **github repo** [https://github.com/jetedonner/cordova-plugin-ip-address-infos](https://github.com/jetedonner/cordova-plugin-ip-address-infos)
- **test project - github repo** [https://github.com/jetedonner/cordova-plugin-ip-address-infos-testapp](https://github.com/jetedonner/cordova-plugin-ip-address-infos-testapp)
- **github pages** [https://jetedonner.github.io/posts/cordova-plugin-ip-address-infos](https://jetedonner.github.io/posts/cordova-plugin-ip-address-infos)
- **Platforms:** Android and iOS  
- **Current plugin version:** 1.0.6
- **License:** MIT

Cordova IP Address Infos is a small native plugin for reading the device's current **local network interface addresses** from a Cordova application. It exposes IPv4 and IPv6 addresses through the Cordova JavaScript bridge and includes limited, name-based hotspot candidate information.

The plugin was written for applications that need to discover an address for local networking, device-to-device communication, diagnostics, or a display in the application itself. It does not contact an external service and does not return the public IP address reported by a remote website.

> **Use the result as a network snapshot.** Interface names and addresses can change when a device joins or leaves Wi-Fi, enables mobile data, starts a VPN, changes a hotspot, or reconnects a USB or other network interface.

---

## Contents

- [What the plugin provides](#what-the-plugin-provides)
- [What the plugin does not provide](#what-the-plugin-does-not-provide)
- [Requirements](#requirements)
- [Installation](#installation)
- [Platform setup and build](#platform-setup-and-build)
- [JavaScript usage](#javascript-usage)
- [API reference](#api-reference)
- [Response structure](#response-structure)
- [Choosing and using an address](#choosing-and-using-an-address)
- [Hotspot detection](#hotspot-detection)
- [Permissions and privacy](#permissions-and-privacy)
- [Troubleshooting](#troubleshooting)
- [Architecture](#architecture)
- [Developer guide](#developer-guide)
- [Testing recommendations](#testing-recommendations)
- [Contributing](#contributing)
- [License](#license)

---

## What the plugin provides

Call `getIpAddress` after Cordova has initialized the native plugin bridge. By default, the native implementation enumerates active, non-loopback network interfaces; the `showInactive` option also includes interfaces that are not up. It returns address records in one JavaScript object.

A result can contain:

- an interface name, such as `wlan0`, `en0`, or another platform-defined name;
- an IPv4 address;
- an IPv6 address;
- whether the interface is up;
- optional advanced interface metadata, including MTU, point-to-point status, virtual status, and multicast support;
- an optional hotspot-like address candidate.

The result also includes the `isHotspot` boolean.

Both Android and iOS execute the native query asynchronously. JavaScript receives the result through a success callback and receives an error string through an error callback. There is no promise API in the plugin itself, although applications can easily wrap the callback API in a `Promise`.

## What the plugin does not provide

This plugin is intentionally limited to local interface information. It does **not**:

- discover the public IP address seen on the internet;
- perform a public-IP HTTP or DNS lookup;
- scan the local network;
- enumerate other devices;
- measure network quality or latency;
- monitor interface changes in real time;
- guarantee that Wi-Fi is present;
- guarantee that an address belongs to the interface carrying internet traffic;
- verify that a device is acting as a hotspot; or
- return a stable device identifier.

The public address for a device is commonly assigned by its network provider and may differ from every address visible in the local interface list. If a public-IP lookup is required, use a separate, privacy-reviewed service or implement a server-side lookup.

## Requirements

The plugin requires:

- a Cordova application;
- the Cordova CLI;
- Android and/or iOS platform support;
- the native build tools for the selected platforms; and
- a native app run or build rather than a normal browser page.

The plugin metadata declares `cordova-android >= 8.0.0` and `cordova-ios >= 6.0.0`. Android builds also use Kotlin and the plugin configuration supplies Kotlin integration.

### Android requirements

- Cordova Android 8.0.0 or newer;
- Android SDK and build tools supported by the installed Cordova Android version;
- Gradle and Java versions compatible with the Cordova toolchain;
- a minimum Android SDK of 21 by default;
- a compile SDK and target SDK of 34 by default.

The Android Gradle script applies project-provided compile, minimum, and target SDK properties when they exist. Otherwise, it falls back to SDK 34 for compilation and targeting and SDK 21 for the minimum SDK.

### iOS requirements

- macOS with Xcode;
- a Cordova iOS project;
- the Swift implementation included through `plugin.xml`;
- a physical device or simulator for native testing.

The iOS implementation uses Darwin networking APIs (`getifaddrs`, `getnameinfo`, and interface flags), so there is no JavaScript-only substitute for it.

## Installation

Run all installation and build commands from the root of the Cordova application, not from the plugin source directory.

### Option 1: Install by npm package name

The npm package is published as a scoped package:

```bash
cordova plugin add @jetedonner/cordova-plugin-ip-address-infos
```

Cordova can also use the plugin's package metadata and plugin ID for the implementation. Confirm the installation with:

```bash
cordova plugin list
```

The plugin ID is `cordova-plugin-ip-address-infos`.

### Option 2: Install from GitHub

If a GitHub checkout is the preferred source, add the plugin repository or a local plugin directory:

```bash
cordova plugin add https://github.com/jetedonner/cordova-plugin-ip-address-infos.git
```

This assumes the repository root is itself an installable Cordova plugin and contains `plugin.xml` at its root.

### Option 3: Install from a local checkout

This is useful for developing or testing an amended plugin:

```bash
git clone https://github.com/jetedonner/cordova-plugin-ip-address-infos.git
cd your-cordova-app
cordova plugin add /absolute/path/to/cordova-plugin-ip-address-infos
```

The target directory must contain both `plugin.xml` and `package.json`. A relative path is valid too, for example:

```bash
cordova plugin add ../cordova-plugin-ip-address-infos
```

### Remove or reinstall the plugin

To remove it:

```bash
cordova plugin remove cordova-plugin-ip-address-infos
```

After changing plugin source or native dependencies, regenerate the native platform project:

```bash
cordova prepare
cordova build android
cordova build ios
```

Adding or removing plugin code is a native build operation. It is not enough to refresh a browser or restart a JavaScript live-reload session.

## Platform setup and build

Add only the platforms that the application supports:

```bash
cordova platform add android
cordova platform add ios
```

Build Android:

```bash
cordova build android
cordova run android
```

Build iOS:

```bash
cordova build ios
cordova run ios
```

An iOS build requires macOS and Xcode. Android emulator testing is useful for basic verification, but emulator interface data and hotspot behavior can differ substantially from physical hardware.

After installing a plugin, Cordova copies or references its native implementation in the generated platform project. Never treat files under `platforms/android` or `platforms/ios` as the source of truth: Cordova can regenerate these directories.

## JavaScript usage

Cordova's plugin bridge is not available before `deviceready`. Register application initialization inside the Cordova event listener.

### Basic callback example

```javascript
document.addEventListener('deviceready', function () {
  cordova.plugins.ipAddress.getIpAddress(
    function (result) {
      console.log('Network address information:', result);
    },
    function (error) {
      console.error('Could not read network addresses:', error);
    },
    false, // do not include inactive interfaces
    false  // do not request advanced information such as MTU
  );
}, false);
```

The plugin also clobbers `IpAddress` as a global alias:

```javascript
IpAddress.getIpAddress(successCallback, errorCallback);
```

Using `cordova.plugins.ipAddress` is usually clearer because it names the Cordova namespace explicitly. The global alias remains available for compatibility with plugin conventions.

### Promise wrapper

The plugin itself remains callback-based. Applications that prefer promises can add a wrapper:

```javascript
function getIpAddress() {
  return new Promise(function (resolve, reject) {
    cordova.plugins.ipAddress.getIpAddress(resolve, reject);
  });
}

document.addEventListener('deviceready', async function () {
  try {
    var result = await getIpAddress();
    console.log(result);
  } catch (error) {
    console.error(error);
  }
}, false);
```

The optional third and fourth arguments are `showInactive` and `showAdvanced`, in that order. Both default to `false`. `showInactive` includes interfaces that are not up (loopback interfaces are still excluded); `showAdvanced` requests advanced interface metadata, including MTU where available.

### Displaying addresses safely

Do not assume that IPv4, IPv6, `wlanAddresses`, or `hotspotAddresses` is always present:

```javascript
function formatAddresses(result) {
  var records = Array.isArray(result && result.wlanAddresses)
    ? result.wlanAddresses
    : [];

  var addresses = [];

  records.forEach(function (record) {
    if (record && record.ipv4) {
      addresses.push(record.ipv4);
    }
    if (record && record.ipv6) {
      addresses.push(record.ipv6);
    }
  });

  return addresses.filter(function (address, index) {
    return addresses.indexOf(address) === index;
  });
}

document.addEventListener('deviceready', function () {
  cordova.plugins.ipAddress.getIpAddress(function (result) {
    var addresses = formatAddresses(result);
    document.getElementById('addresses').textContent =
      addresses.length ? addresses.join(', ') : 'No address available';
  });
}, false);
```

## API reference

### `getIpAddress(success, error, showInactive, showAdvanced)`

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | `function(result)` | Called once with the native address snapshot. |
| `error` | `function(error)` | Called once if native address enumeration fails. |
| `showInactive` | `boolean` | Optional; defaults to `false`. Includes interfaces that are not up. Loopback interfaces remain excluded. |
| `showAdvanced` | `boolean` | Optional; defaults to `false`. Requests advanced interface metadata, including MTU where the platform can provide it. |

Pass the optional values positionally after the callbacks. The native operation runs on a background thread or Cordova background context.

**Success shape**

```javascript
{
  wlanAddresses: [
    {
      interface: 'en0',
      ipv4: '192.168.1.24',
      ipv6: '2001:db8::1234',
      isActive: true
    }
  ],
  isHotspot: false,
  hotspotAddresses: {
    interface: 'ap0',
    ipv4: '192.168.43.1',
    ipv6: null
  }
}
```

`hotspotAddresses` is optional and may be absent. The address values above are examples, not values from a real device.

**Error shape**

JavaScript receives a string rather than a structured error object. Both platforms prefix enumeration errors with `Failed to read IP address:`. An iOS `getifaddrs` failure includes a `getifaddrs failed with errno N` description after the prefix.

## Response structure

| Field | Type | Description |
| --- | --- | --- |
| `wlanAddresses` | array | Records for eligible, non-loopback interfaces with one or more IP addresses. By default inactive interfaces are omitted; `showInactive: true` includes them. Despite the historical name, this is not restricted to Wi-Fi. |
| `hotspotAddresses` | object, optional | A hotspot-like candidate address, when one is found. |
| `isHotspot` | boolean | Whether a hotspot-like interface name was detected. Android defaults this to `false` if unavailable. |

An individual address record has:

| Field | Type | Description |
| --- | --- | --- |
| `interface` | string, `null`, or omitted | Platform interface name. |
| `ipv4` | string, `null`, or omitted | IPv4 address, if found. |
| `ipv6` | string, `null`, or omitted | Non-link-local IPv6 address, if found. |
| `isActive` | boolean | Whether the interface was reported as up. |
| `mtu` | number, `null`, or omitted | Best-effort interface MTU. Android adds it with other advanced metadata when `showAdvanced` is true. iOS reads it only when `showAdvanced` is true and suitable interface data is available; its field may be null or omitted by serialization and may not correspond to each address's own interface. |
| `isPointToPoint` | boolean, optional | Point-to-point interface flag. Android includes it only with `showAdvanced`; iOS includes it in address records regardless of that option. |
| `isVirtual` | boolean, optional | Whether the interface is considered virtual. Android includes it only with `showAdvanced`; iOS includes it in address records regardless of that option. |
| `supportsMulticast` / `suppoortsMulticast` | boolean, optional | Multicast-support flag. Android uses `supportsMulticast` and includes it only with `showAdvanced`. The current iOS implementation uses the misspelled key `suppoortsMulticast` and includes it regardless of `showAdvanced`. |

The native implementations always remove loopback interfaces. By default, Android skips interfaces that are not reported as up, and iOS requires the `IFF_UP` flag; `showInactive: true` permits those interfaces on both platforms.

IPv6 link-local addresses, including `fe80::` addresses, are excluded. IPv6 scope suffixes are removed by splitting at `%`. An unavailable address property may be `null` or omitted, depending on platform serialization. The same interface or address may appear in a platform-specific shape.

Do not use `wlanAddresses` as proof of a Wi-Fi-only connection. The plugin name and historical field name predate the broader interface enumeration behavior. VPN, mobile network, USB, and other active interfaces can also appear.

Advanced metadata is not exposed consistently between platforms: Android uses `supportsMulticast`, while iOS currently emits `suppoortsMulticast`. Consumers of advanced results should account for both spellings.

## Choosing and using an address

Applications can filter records based on the interface or address family they need. For example:

```javascript
function findIpv4(result) {
  var records = Array.isArray(result.wlanAddresses)
    ? result.wlanAddresses
    : [];

  return records
    .map(function (record) { return record.ipv4; })
    .filter(Boolean);
}
```

Interface names are implementation details rather than portable identifiers:

- Android commonly uses names such as `wlan0`, `rmnet0`, and `ap0`;
- iOS commonly uses names such as `en0` and `pdp_ip0`; and
- OS updates or device hardware can change these names.

A practical application should prefer a family of addresses and validate it in the context of the application's network protocol. It should not require one exact interface name, and it should not assume that the first address is the correct one. Test on Wi-Fi, mobile data, VPN, hotspot, and airplane/offline states as applicable.

### Refreshing the snapshot

Call `getIpAddress` again after the application detects a relevant network change or when it needs a fresh address. Use Cordova network plugins or application-specific connectivity listeners if change notifications are needed. The IP-address plugin itself does not emit continuous updates.

## Hotspot detection

The plugin's hotspot feature is a heuristic. It compares an interface name against lowercase prefixes:

- `ap`
- `softap`
- `swlan`
- `wlan1`
- `rndis`
- `usb`

This can identify an interface name that looks like a hotspot or tethering interface, but it cannot confirm actual tethering state. Manufacturers and operating systems can use unrelated names, and an interface name alone may not indicate whether the hotspot is enabled or currently carrying traffic.

Treat `isHotspot` as a hint. Never use it as an entitlement check or proof of access mode. A missing `hotspotAddresses` field means no candidate was found, not that tethering was definitively ruled out.

The native implementations can differ in which matching interface/address they use for `hotspotAddresses`; it is not guaranteed to be the active tethering interface. `isHotspot` can be true even when no hotspot address record is returned.

On iOS, `hotspotAddresses.isActive` is currently set to `true` by the native implementation rather than read from the interface flags. Do not rely on that field to verify the candidate interface's actual activity.

## Permissions and privacy

The plugin declarations do not add Android permission entries or start an iOS permission prompt. It reads local network-interface information through platform APIs.

The plugin does not transmit address information. It is the application's responsibility to decide whether to display, log, store, or send the result.

Local network addresses can reveal operational context, approximate network membership, or current connectivity details. Before collecting or transmitting them:

- document the purpose;
- disclose collection in the privacy policy;
- minimize logging;
- redact addresses from public bug reports;
- avoid permanent identifiers; and
- allow users to control network-dependent features where appropriate.

Do not use a local IP address as a password, authentication token, stable account ID, or unique user fingerprint. Addresses can be shared, temporary, translated, or changed.

## Troubleshooting

### `cordova.plugins.ipAddress` is undefined

- Verify that the plugin appears in `cordova plugin list`.
- Do not call the plugin before `deviceready`.
- Rebuild and reinstall the native app after plugin installation.
- Confirm that the app is running on Android or iOS.
- Remember that a regular browser does not provide the Cordova native bridge.

### The success callback receives an empty array

The device may have no active, non-loopback interface address exposed by the platform. Verify that the device or emulator has network access, move from airplane mode or Wi-Fi-only mode, and call again after the network is ready.

### IPv6 is missing

The plugin filters IPv6 link-local addresses. IPv6 might not be configured for the network, might not be exposed by the operating system, or might be unavailable in the emulator.

### Android build errors mention Kotlin or Gradle

Check the following versions together:

- Cordova Android;
- Android Gradle Plugin;
- Gradle;
- Kotlin;
- Java; and
- Android SDK properties.

The plugin includes Kotlin integration and pins Kotlin/Android Gradle Plugin versions in its Android Gradle script. Keep custom project overrides compatible rather than changing generated files under `platforms/android`.

### iOS build errors mention missing Swift modules or headers

Regenerate the iOS platform project, confirm that the Swift source was copied into the project, and open the generated project in Xcode if native diagnostics are required. The plugin is not a browser implementation, and Xcode is needed for the full iOS build.

### Hotspot information is unexpected

Interface naming varies by platform and manufacturer. Treat hotspot fields as hints, not verified status. Search for the result's `interface` names in native platform documentation or device-specific logs rather than assuming an exact prefix.

## Architecture

The plugin has four main layers:

```text
Cordova JavaScript application
        |
        | cordova.exec
        v
www/ipAddress.js
        |
        | plugin action: getIpAddress
        v
Native bridge (plugin.xml)
        |
        +-- Android: IpAddressPlugin.kt
        |
        +-- iOS: IpAddressPlugin.swift
        |
        v
Platform network interface APIs
```

### JavaScript bridge

The module in `www/ipAddress.js` calls:

```javascript
exec(success, error, 'IpAddress', 'getIpAddress', [{
  showInactive: showInactive,
  showAdvanced: showAdvanced
}]);
```

The public method defaults both options to `false`. It clobbers `cordova.plugins.ipAddress` and `IpAddress`. It does not implement platform logic or retry policy.

### Plugin registration

`plugin.xml` declares:

- the plugin ID and version;
- the JavaScript module;
- the Android Cordova feature and Kotlin package;
- the Android Kotlin source and Gradle framework;
- the iOS Cordova feature; and
- the iOS Swift source.

Cordova uses this metadata to copy native sources and register the `IpAddress` plugin with the platform bridge.

### Android implementation

The Android implementation:

1. runs the lookup in `cordova.threadPool`;
2. lists `NetworkInterface` instances;
3. skips loopback interfaces and, unless `showInactive` is true, inactive interfaces;
4. collects IPv4 and non-link-local IPv6 address observations for each eligible interface;
5. adds interface-name-based hotspot hints;
6. optionally includes MTU, point-to-point, virtual, and multicast metadata when `showAdvanced` is enabled;
7. creates a Cordova `JSONObject`; and
8. sends success or an error message through `CallbackContext`.

The Kotlin implementation uses Java networking classes and passes nullable address values to Android's `JSONObject`; unavailable fields may consequently be omitted from the result.

### iOS implementation

The iOS implementation:

1. runs in the Cordova background context;
2. calls `getifaddrs`;
3. traverses `ifa_next`;
4. checks `IFF_UP` and `IFF_LOOPBACK`;
5. converts IPv4 and IPv6 socket addresses with `getnameinfo`;
6. strips IPv6 scope suffixes;
7. excludes IPv6 addresses beginning with `fe80`;
8. optionally reads MTU data when `showAdvanced` is enabled, while also reporting point-to-point, virtual, and multicast flags;
9. builds a `CDVPluginResult`; and
10. sends the result to the JavaScript callback.

## Developer guide

### Repository layout

```text
cordova-plugin-ip-address-infos/
├── docs/                 GitHub Pages documentation
├── src/
│   ├── android/
│   │   ├── IpAddressPlugin.kt
│   │   ├── build.gradle
│   │   └── settings.gradle
│   └── ios/
│       └── IpAddressPlugin.swift
├── www/
│   └── ipAddress.js
├── LICENSE
├── README.md
├── package.json
└── plugin.xml
```

### Making changes

Before changing native behavior:

1. identify whether the change belongs in the JavaScript API, Android, iOS, or plugin metadata;
2. update `plugin.xml` if native source registration or engines change;
3. update `package.json` if npm metadata or engine constraints change;
4. keep Android and iOS response shapes consistent;
5. update the README and GitHub Pages documentation; and
6. test both callback and native build paths.

Use a local plugin installation for rapid iteration:

```bash
cordova plugin remove cordova-plugin-ip-address-infos
cordova plugin add --link /absolute/path/to/cordova-plugin-ip-address-infos
```

Cordova support for plugin linking can vary by toolchain. If `--link` is not suitable, remove and add the absolute local path normally.

### Keeping Android and iOS aligned

The public response contract should remain consistent across platforms. The current native implementations differ in advanced metadata: Android gates all advanced fields on `showAdvanced`, while iOS always includes its point-to-point, virtual, and `suppoortsMulticast` fields (the multicast key is currently misspelled). If changing this behavior, update both implementations and document the resulting field names and availability. Consumers should tolerate missing values and platform-specific serialization.

Do not place network filtering logic only in JavaScript. Native implementations control the interface and address data that is available to the app, and a change to the native API should be applied to both platforms.

### Changing SDK versions

The Android build script currently:

- applies the Android library/Kotlin plugins;
- defaults to compile SDK 34;
- defaults to minimum SDK 21;
- uses project-provided target SDK if available;
- pins Android Gradle Plugin 8.7.3; and
- pins Kotlin plugin 1.9.22.

SDK changes must account for Cordova Android compatibility and Gradle/Java requirements. Update package engine metadata and documentation at the same time as build defaults.

iOS deployment and build settings should be coordinated with `cordova-ios` support and Xcode capabilities. Test generated project changes rather than assuming a Swift API works across deployment targets.

### Adding a JavaScript feature

Keep native calls in `www/ipAddress.js` and add only application-facing conveniences unless the change is needed across all consumers. If adding an action to the plugin, register it in both native implementations and handle unknown actions with `false` on Android or a documented Cordova error on iOS.

### Debugging native implementations

- Android: open the generated platform project in Android Studio or inspect Cordova/Gradle output.
- iOS: open the generated Xcode project, build the app, and place breakpoints in the Swift implementation.
- JavaScript: verify that `deviceready` fires before calling the API and inspect the callback result.
- Both: test with and without Wi-Fi, VPN, mobile data, and tethering.

Avoid relying on emulator-specific interface names. Use redacted device output only when diagnosing a reproducible issue.

## Testing recommendations

A useful test matrix covers:

| Scenario | Android | iOS |
| --- | --- | --- |
| Wi-Fi connected | Verify IPv4/IPv6 shape | Verify IPv4/IPv6 shape |
| Mobile data | Check whether interfaces are visible | Check whether interfaces are visible |
| VPN enabled | Validate no assumptions about the first address | Validate no assumptions about the first address |
| Hotspot or tethering | Compare the heuristic result with actual device state | Compare the heuristic result with actual device state |
| Wi-Fi disconnected | Confirm empty or different results are handled | Confirm empty or different results are handled |
| `deviceready` timing | Call only after initialization | Call only after initialization |
| Callback failure | Display a useful error | Display a useful error |

Test on at least one real device for each supported platform if possible. Interface availability, private IP behavior, VPN integration, and hotspot names are hardware and OS dependent.

The test app lockfile currently resolves `cordova-android` 15.1.0 and `cordova-ios` 8.2.0. These are the test app's locked versions, not the plugin's minimum platform requirements.

The plugin does not currently include a formal automated test suite in this source package. Future contributions should add focused tests for:

- unknown plugin actions;
- empty interface lists;
- IPv4-only interfaces;
- IPv6-only interfaces;
- loopback filtering;
- link-local IPv6 filtering;
- scope suffix removal;
- hotspot-prefix matching; and
- JSON/NSDictionary serialization of `null` values.

## Contributing

Contributions are welcome through the GitHub repository:

- [Issue tracker](https://github.com/jetedonner/cordova-plugin-ip-address-infos/issues)
- [Source repository](https://github.com/jetedonner/cordova-plugin-ip-address-infos)

Useful bug reports include:

- platform and OS version;
- Cordova CLI version;
- Cordova Android/iOS platform version;
- plugin version;
- build tool and SDK versions;
- whether the app used Wi-Fi, mobile data, VPN, or tethering;
- the callback error or redacted result; and
- reproducible steps.

Do not publish private addresses or tokens unless they are required to understand the issue and have been redacted or intentionally anonymized.

## License

Cordova IP Address Infos is distributed under the MIT License.

The license file (LICENSE) applies to the plugin source. Application projects remain responsible for the licenses and privacy requirements of their own dependencies and network behavior.

## Author

Created and maintained by [Kim-David Hauser (@jetedonner)](https://github.com/jetedonner).
