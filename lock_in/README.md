# LockIn

A small iPhone app I started because I wanted a more deliberate way to keep distracting apps out of the way when I need to focus.

LockIn uses Apple's Screen Time APIs. It does not need an account, analytics, or its own server.

## What it does

- Focus sessions of 25, 50, or 90 minutes.
- Optional strict mode during a focus session.
- Quiet hours every night.
- A shared daily time limit for selected apps.

## Built with

- SwiftUI
- Apple's Family Controls / Screen Time APIs

## Run it

You need:

- A Mac with Xcode 15.3 or newer.
- An iPhone running iOS 17.4 or newer.
- A paid Apple Developer account for the Family Controls capability.

1. Install XcodeGen:

   ```bash
   brew install xcodegen
   ```

2. Replace `com.example` with your own bundle identifier in `project.yml` and `Shared/Shield.swift`.
3. Generate and open the project:

   ```bash
   xcodegen
   open LockIn.xcodeproj
   ```

4. Select your development team for both targets and run on a real iPhone.

TestFlight and App Store distribution require Apple's approval of the Family Controls distribution entitlement for each bundle identifier.

## Limits

Strict mode makes ending a session from inside the app more restrictive. It cannot stop someone from revoking Screen Time access in iOS Settings or deleting the app.

## Status

This is an early version. Expect rough edges; bug reports and focused contributions are welcome. Screen Time behavior should be tested on a real device.
