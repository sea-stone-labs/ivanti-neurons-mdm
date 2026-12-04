<h1 align="center">Ivanti Neurons MDM - Unified Endpoint Management for Windows 10/11</h1>

<p align="center"><i>Ivanti Neurons MDM is a cloud-based endpoint management platform from Ivanti that brings device enrollment, policy enforcement, patching and remote remediation into a single console. It is aimed at IT administrators who look after mixed fleets of desktops, laptops and mobile devices across an organization, rather than at individual home users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2563eb?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Ivanti Neurons MDM on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sea-stone-labs.github.io/ivanti-neurons-mdm/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Ivanti Neurons MDM

Ivanti Neurons MDM is a unified endpoint management product from Ivanti, the long-standing IT service and security vendor formed from the merger of HEAT Software, LANDESK and other administration tooling. Unlike standalone disk-imaging utilities or single-purpose patch tools, it treats enrollment, configuration, software distribution and remote response as parts of one lifecycle, so a device is governed from the moment it first checks in until it is retired. Its distinguishing trait is breadth: Windows endpoints, macOS machines and mobile platforms are managed from the same policy engine rather than from separate consoles.

The platform was built for organizations that have to keep a heterogeneous estate compliant without sending a technician to every desk. On Windows 10 and 11 it handles device enrollment through Azure AD or on-premises joins, configuration profiles, application deployment, operating system and third-party patching, and remote actions such as lock and wipe. It typically sits alongside existing directory services, ticketing systems and antivirus agents on the machine, acting as the control plane that coordinates them rather than replacing them.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | 1.6 GHz dual-core | 2.4 GHz quad-core or better |
| RAM | 4 GB | 8 GB or more |
| Network | 5 Mbps sustained outbound HTTPS | 25 Mbps with direct access to Ivanti cloud endpoints |
| Storage | 2 GB free for agent and logs | 10 GB free on a managed system drive |
| Product-specific | Device enrolled in Azure AD or on-premises domain | Hybrid Azure AD join with automatic enrollment enabled |

## What It Does

* Enrolls Windows laptops and desktops into a managed tenant, either automatically at first sign-in or through a manual enrollment package pushed by an administrator.
* Applies configuration profiles that set security baselines, Wi-Fi and VPN settings, BitLocker policy and browser restrictions without touching each machine by hand.
* Deploys operating system updates and third-party application patches on a schedule, with reboot windows and maintenance rings defined per device group.
* Distributes and removes software packages, including line-of-business installers, from a catalog the administrator curates in the console.
* Reports hardware inventory, installed applications and compliance status back to the cloud so the fleet can be audited from one dashboard.
* Executes remote actions on a lost or compromised device, including lock, full wipe, selective corporate-data wipe and device retirement.
* Enforces conditional access decisions by feeding device compliance state to the identity provider at sign-in time.

## Why It's Useful

The clearest case is a fleet that has quietly drifted out of compliance. A laptop that missed three patch cycles, a desktop still running an unsupported build of Windows 10, a contractor machine that was never joined to the domain properly: these are the things an administrator discovers by hand at the worst possible moment. With enrollment and policy in one place, the gap shows up on a dashboard instead of in an incident report.

Software rollout is the second situation. Installing a new version of a line-of-business application across two hundred machines is slow and error-prone if it means remote sessions or walk-up visits. A managed deployment ring lets the administrator push it to a pilot group first, watch for failures, then widen the ring, and roll back the package if the pilot goes badly.

Lost devices round it out. When a laptop containing client records goes missing, the difference between a controlled wipe and a hopeful phone call is whether the endpoint was enrolled and reachable. Remote lock and selective wipe turn an open-ended data exposure into a bounded one, and the audit trail records exactly what was removed and when.

## Getting Started

1. Sign in to the Ivanti Neurons console with an administrator account and confirm that your tenant is provisioned and your license count matches the fleet.
2. Open Settings > Enrollment and enable automatic enrollment for your Azure AD or hybrid-joined Windows devices, then download the enrollment package if you also need manual joins.
3. Create a device group for your pilot ring, for example a handful of IT workstations, and assign it as the target for a single configuration profile.
4. Publish one low-risk policy, such as a screen-lock timeout or a required Windows update ring, and save it to the pilot group only.
5. Wait for the pilot machines to check in under Devices and verify that the policy shows as applied with no errors before widening the assignment.
6. Once the pilot is clean, assign the same profile to the wider production group and set a maintenance window for any reboots it requires.

## Common Tasks

**Enroll a new Windows laptop.** Sign the device in with a work account that is in scope for automatic enrollment, then confirm it appears under Devices within a few minutes. If it does not check in, run the enrollment package manually from the console download page.

**Push a patch to a pilot ring.** Open Patches, select the missing update, and assign it to the pilot device group with a reboot window set outside working hours. Review the deployment report the next morning before promoting the same patch to production.

**Wipe a lost device.** Locate the machine under Devices, open its action menu and choose Retire or Wipe depending on whether the hardware will be recovered. The console records the command in the device timeline, and the device acts on it the next time it reaches the network.

**Build a compliance baseline.** Open Policies > Compliance, add rules for encryption state, OS build and antivirus presence, and assign the baseline to all managed Windows devices. Compliance state then flows to your identity provider so non-compliant devices can be blocked at sign-in.

## FAQ

### Can Ivanti Neurons MDM manage devices that are not joined to Azure AD?

Yes. On-premises domain-joined machines can be enrolled through a certificate-based or package-based enrollment flow, and they receive the same policy and patch treatment as cloud-joined devices. Hybrid joins are common in organizations that are partway through a cloud migration.

### How does enrollment interact with existing Group Policy?

Both can apply to the same machine, but conflicting settings resolve according to which one wins for that specific policy area. Many administrators keep Group Policy for legacy domain settings and move new configuration into the MDM console over time, retiring GPOs as the equivalent profiles are proven.

### What happens to a device after it is retired from the console?

Retirement removes management policies and the enrollment relationship, and on a selective wipe it also removes corporate data and profiles while leaving personal files intact. A full wipe is reserved for devices that will not be recovered or will be reimaged before reuse.

### Does the agent work on Windows 11 as well as Windows 10?

Yes. The same agent and enrollment path cover Windows 10 and Windows 11, and version-specific policies such as Windows 11 feature update targeting are handled through update rings rather than a separate product.

## Notes

Ivanti Neurons MDM is a commercial product of Ivanti, Inc. Windows, Azure AD and related marks belong to Microsoft Corporation. Feature availability and console layout vary by tenant version and licensing tier; consult Ivanti's official documentation for the release you are running.