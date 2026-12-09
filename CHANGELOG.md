# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.1.0] - 2026-12-09

- Improved database encryption key protection
  
## [3.0.1] - 2026-10-27

Security improvement
- Strengthened validation of data received from the OBU over Bluetooth.
  
## [3.0.0] - 2026-07-27

### New Features

- Added support for upcoming OBU functions: Location Based Charging, Roadside Electronic Parking (REP), and Checkpoint Tolling (CPT)
- `ERPMessage` — a new public sealed class representing all ERP/roadside messages, with these subtypes:
  - AlertPointMessage, ChargingMessage, DeductionSuccessfulMessage, DeductionFailureMessage etc.
  - Each carries a businessFunction: OBUBusinessFunction and type-specific fields.
- Added support for Android 16 (API level 36)

### Breaking Changes

- `OBUChargingInformation` API has been replaced by a new `ERPMessage` API.
- `OBUDataListener` callbacks renamed:
  - `onChargingInformation(chargingInfo: List<OBUChargingInformation>)` → `onERPMessage(erpMessages: List<ERPMessage>)`
  - `onErpChargingAndTrafficInfo(trafficInfo, chargingInfo)` → `onERPMessageAndTrafficInfo(trafficInfo, erpMessages: List<ERPMessage>?)`
- `OBUData` — `chargingInformations: List<OBUChargingInformation>?` property is removed and replaced by `erpMessages: List<ERPMessage>?`
- `OBUChargingType` — the `Common` enum value is removed.
- Mock ERP events are now grouped by message type and created with Mock factory helpers. For example, `CommonAlertPointDetected()` becomes `ERPEvent.CommonAlertMessage.Mock.erp(...)`
- `MockEvent` constructor fields renamed — `electronics: List<ERPEvent>?` → `erpEvents`, and `tdcid: TdcidEvent` → `tdcidEvent`.
- `MockedConnectionHandler.Builder.setTimeInterval(...)` now takes the interval in **seconds** instead of milliseconds.

### Note

- On Android 16, the system now shows the user a discovery timeout dialog

## [2.1.1] - 2026-07-01

- Removed the Appmattus Certificate Transparency library from the SDK. The library depends on Google's Certificate Transparency (CT) log list, which is now frozen for third-party libraries. Certificate Transparency is already enforced at the Android platform level on supported devices.

Note: No API changes. This is a drop-in replacement for 2.1.0.
  
## [2.1.0] - 2025-07-25

### New Features

- Added support for Android 15 (API level 35) with 16KB page support
- Added icons for Traffic Messages

## [2.0.0] - 2024-09-30

### New Features

- Added support for Android 14 (API level 34).

### Changes

- Renamed `MockedConnectionHandler.Builder.setFastestInterval` to
  `MockedConnectionHandler.Builder.setTimeInterval`.
- Renamed `OBUChargingMessageType.Common` to `OBUChargingMessageType.DetectAlertPointCommonAlert`.
- Removed `roadName` from `OBUChargingInformation`; use `content1` and `content2` to get the road
  name. Please refer to the section 'Common Alert' in the developer guide for more info.
- Removed `cardBalance` from `OBUChargingInformation`; to get the card balance, please refer
  to `balance` in `OBUDataListener.onCardInformation`.
- Minor fixes in the mock manager.
  
## [1.1.1] - 2024-02-19

- Minor fixes

## [1.1.0] - 2023-09-29

- Updated targetSdkVersion to 33
- Minor fixes

## [1.0.1] 

- Added TDCID icon 9011
- Minor fixes

## [1.0.0] 

- Initial Release



