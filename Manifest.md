<sup>This manifest is based on [SwiftOS, a proposal](https://forums.swift.org/t/swiftos-a-proposal/72048) by [MadeByDouglas](https://forums.swift.org/u/MadeByDouglas).</sup>

## The Problem

Independent device makers trying to do something novel generally use Android for ease of use and its open nature, however Android has a number of disadvantages in performance and memory management compared to Apple technologies present in Darwin and Swift, such as ARC, among others. The world should benefit from the efficiencies of Apple’s Swift programming language.

## The Solution

Swifty-OS would have the following main goal and differentiated from other open source OS attempts in both the FreeBSD (PureDarwin, DarwinBSD, etc.) and Linux community (elementaryOS etc.) which are not XNU based, and other attempts try to have AppKit compatibility or reproduce macOS from 20 years ago. Instead, the goal is to go where the hockey puck is going, not where it has been.

Swifty-OS should be a common standard layer that can run on small microcontrollers or large multi-core ARM servers. It should support ARM, RISC-V, and X86/AMD64. It should run on small devices like the Raspberry Pi Zero 2 W, SBCs like the Raspberry Pi 3B+ to Raspberry Pi 5, RISC-V SBCs, PCs with x64/AMD64 processors and virtual machines. The Swifty-OS kernel shall be a microkernel that only contains low-level memory management, process management, and inter-process communication.

SwiftUI shall be API to use for developing user interface on the different device types seamlessly, like smartphones, tablets, computers, micro controllers etc. It should focus on a compelling OS alternative for the future, not try to replicate past desktop experiences.

It should enforce the latest Swift 6 concurrency requirements. Things like Swift Charts and Swift Data should work as well (mapped to a different db and ORM than CoreData as necessary). The community would have to build the UI layer in lieu of UIKit / AppKit that SwiftUI hooks into. Of course, the SwiftUI implementation should also be open sourced. All of this should emphasize the SwiftUI maxim, learn once, apply anywhere.