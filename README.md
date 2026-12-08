# Apollo4 Plus — Transition to Secure LCS Guideline

An independent, laboratory-verified technical guide to OEM provisioning, Secure Boot configuration, and the transition from Device Manufacturer (DM) to Secure Enabled (SE) Life Cycle State on Ambiq Apollo4 Plus devices.

## Documentation

**[Read the complete Apollo4 Plus — Transition to Secure LCS Guideline](./Apollo4_Plus_Transition_to_Secure_LCS_Guideline.md)**

| Item | Details |
| --- | --- |
| Document version | 1.6 |
| Document date | November 6, 2026 |
| Author | Mariusz Łacina |
| Target device | Apollo4 Plus |
| AmbiqSuite SDK | R4.5.0 |
| Host environment | Ubuntu 24.04 LTS |
| Provisioning tools | Python 3.10.12, OpenSSL 1.0.2u, SEGGER J-Link |

## Scope

The guide provides a step-by-step workflow covering:

- Preparation of the host environment and SDK provisioning utilities.
- Generation of OEM cryptographic assets and the OEM certificate chain.
- Preparation of authenticated firmware update packages, INFO0 configuration, and security metadata.
- Single-pass OEM provisioning using J-Link Commander.
- Verification of the Secure LCS transition and Secure Boot configuration, including UART status checks and SOC-ID retrieval.
- Generation, installation, verification, and removal of device-specific Secure Debug certificates.
- Boot Override, wired update access, and firmware recovery considerations.

## Laboratory Validation and Official Support Status

> [!IMPORTANT]
> The Apollo4 Family Feature Support Restrictions Guide (FR-A4-4p0, Revision 4.0, July 2023), cited in the technical guide, lists Secure LCS as unsupported on Apollo4 Plus under restriction **SECURITY-01**.
>
> The successful laboratory provisioning results documented here do not establish official Ambiq support, remove the restriction, or imply production qualification. Consult the latest official Ambiq documentation before evaluating this functionality for a product.

## Before You Begin

> [!WARNING]
> Security provisioning can permanently alter device configuration. Incorrect settings or lost cryptographic assets may prevent firmware execution, recovery, or debug access.

- Read the entire guideline before programming a device.
- Verify the memory layout, security policy, and target configuration.
- Establish and test an independent firmware recovery path before entering Secure LCS.
- Protect OEM private keys and validate the procedure on dedicated laboratory hardware before considering production use.

## Disclaimer

This repository is an independent engineering resource, not an official Ambiq publication. The procedures are provided as-is, without warranty. Users are responsible for independent validation and for the security and suitability of their implementation.

For technical references and the complete disclaimer, see the [full guideline](./Apollo4_Plus_Transition_to_Secure_LCS_Guideline.md).
