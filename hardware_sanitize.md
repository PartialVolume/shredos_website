---
layout: page
title: Sanitize (Purge NIST 800-88)
subtitle: ShredOS native NVMe and ATA Sanitize operations NIST SP 800-88 Rev.1
seo_title: ShredOS native NVMe and ATA Sanitize operations NIST SP 800-88 Rev.1
---

### 1. Overview
Hardware Sanitize allows you to perform an interactive, standalone firmware-level **Purge** (as defined in **NIST SP 800-88 Rev. 1**, *Guidelines for Media Sanitization*) on modern NVMe SSDs and SATA SSDs that support the native Sanitize command set. Unlike traditional block level overwrite methods, which achieve a NIST **Clear** by writing patterns through the host interface and cannot reach over provisioned flash blocks, wear leveling pools, or remapped spare sectors native Sanitize instructs the drive controller itself to erase or cryptographically scramble all user data and internal flash mapping areas at the hardware level.

| NIST 800-88 Level | `nwipe` Method | How It Works | SSD / NVMe Coverage |
| :--- | :--- | :--- | :--- |
| **Clear** | Standard Software Overwrite (Zero Fill, PRNG Stream, DoD, etc.) | Writes patterns to all host-addressable logical sectors (LBAs) via the OS storage interface. | Erases user-accessible space only; cannot reach wear-leveling reserves, over-provisioned NAND, or remapped sectors. |
| **Purge** | Hardware Sanitize (`Block Erase`, `Crypto Erase`, `Overwrite`) | Executes native drive-controller firmware commands to erase NAND blocks or destroy media encryption keys. | Erases all user data **and** hidden internal controller areas (over provisioned pools, wear-leveling blocks, and remapped sectors). |

To open the Sanitize menu, highlight a compatible drive on the main drive selection screen (indicated by the `└─ Secure Erase: Sanitize is available...` sub-line) and press the right arrow key <kbd>→</kbd> or <kbd>e</kbd>. Only one drive can be sanitized at a time.

> **Note:** Older SSDs and mechanical hard drives that do not implement the modern Sanitize command set cannot be erased through this menu. `nwipe` does not support the legacy ATA Security Erase (`SECURITY ERASE UNIT`) command found on early SATA drives; for older SSDs lacking Sanitize support, use `hdparm` from the ShredOS console (`ALT-F2`) instead.

![nwipe NVMe Sanitize screen in ShredOS](/assets/img/sanitize-selection.png){: .mx-auto.d-block }

### 2. Sanitize Panel Descriptions

While inside the Sanitize menu, the top `Options` and `Statistics` panels remain visible while the main lower panel switches to **`NVMe Sanitize`** (or **`ATA Sanitize`** for SATA drives) alongside an updated bottom shortcut bar.

**Main Panel `NVMe Sanitize` / `ATA Sanitize`**

* **Controller / Device Header (`Controller: /dev/nvme0 (Model / Serial) [0x00]`):** Displays the Linux controller or device node, the drive's model string and hardware serial number, and the drive's current sanitize status/capability flags in hexadecimal.
* **Block Erase:** Instructs the drive's flash translation layer (FTL) to perform a low-level physical block erase across all NAND flash blocks, including over-provisioned areas and unmapped spare blocks not reachable by standard host writes. Completes significantly faster than a full, disk software overwrite.
* **Crypto Erase:** Performs a cryptographic erase by regenerating or destroying the internal media encryption key (MEK) used by self encrypting drives (SEDs), instantly rendering all stored data mathematically unrecoverable. Displayed greyed out with `(n/a)` if the drive controller does not support Cryptographic Erase.
* **Overwrite:** Instructs the drive controller to internally overwrite all physical media blocks with a fixed data pattern managed directly by the drive's firmware rather than over the host bus. Displayed greyed out with `(n/a)` if the drive firmware does not support native Sanitize Overwrite.
* **Exit Failure Mode:** Clears a persistent Sanitize Failure state on a drive whose previous hardware sanitize operation was interrupted (for example, by an unexpected power loss) or failed to complete, allowing the controller to resume normal operation or retry a sanitize command.

### 3. Confirmation Prompt & Sanitize Progress

Because firmware level Sanitize operations permanently destroy all data across the entire physical media including hidden and over-provisioned flash areas. `nwipe` requires explicit confirmation before issuing the command to the drive controller.

1. **Confirmation Dialog:** After selecting an available Sanitize method (`Block Erase`, `Crypto Erase`, or `Overwrite`) and pressing <kbd>Enter</kbd>, a confirmation prompt appears displaying the target device node, model, and serial number. If you are sure press <kbd>e</kbd> to initiate the hardware purge, or press <kbd>ESC</kbd> to abort safely.

![nwipe Sanitize confirmation prompt](/assets/img/sanitize-confirmation.png){: .mx-auto.d-block }

2. **Sanitize Execution & Progress:** Once started, the drive controller executes the Sanitize command internally while `nwipe` polls the device's Sanitize Status Log to monitor completion percentage and elapsed time in the `Statistics` panel.
   * **Crypto Erase** and **Block Erase** typically complete within seconds to a few minutes, regardless of drive capacity.
   * **Overwrite** scales with drive capacity and internal NAND write speeds, taking longer on high-capacity SSDs.
   * **Do not power off or disconnect the drive** while a Sanitize operation is in progress. If interrupted by power loss, the drive will remain locked in a Sanitize Failure state until cleared with **Exit Failure Mode** and re-run.

![nwipe Sanitize progress screen](/assets/img/sanitize-progress.png){: .mx-auto.d-block }

### 4. Post-Sanitize Verification & PDF Certificates

Once the drive controller reports that the Sanitize operation has completed (whether successful or not), pressing <kbd>Return</kbd> generates the PDF certificates and session logs, saves them to your writable ShredOS USB drive (or uploads them to a remote server, if configured), and returns to nwipe's drive selection screen.

   * PDF Erasure Certificate: If PDF Report is set to ENABLED in the Configuration menu, nwipe automatically generates a PDF erasure certificate alongside the session log (saved under the /nwipe_reports directory on your ShredOS USB drive or sent to a configured remote server) once you press Return. The certificate records the native Sanitize method used (e.g., NVMe Sanitize - Block Erase), start and finish timestamps, total duration, drive model and serial number, SMART health attributes, and any configured organization, customer, or host metadata.
   * Exiting the Session: Once the Sanitize summary appears, press <kbd>Return</kbd> to trigger report generation and exit back to nwipe's main drive selection screen.
   
![nwipe Sanitize pdf creation and exit ](/assets/img/sanitize-pdf-creation.png){: .mx-auto.d-block }

### 5. Shortcut Keys

**Bottom Shortcut Bar**

Use the following keyboard shortcuts while inside the Sanitize screen:

* **`J` / `↓` (Down):** Moves the selection cursor (<span style="background-color: #1589f0; color: #ffffff; font-family: monospace; font-weight: bold; padding: 1px 5px; border-radius: 2px;">&gt;</span>) down to the next available sanitize operation.
* **`K` / `↑` (Up):** Moves the selection cursor (<span style="background-color: #1589f0; color: #ffffff; font-family: monospace; font-weight: bold; padding: 1px 5px; border-radius: 2px;">&gt;</span>) up to the previous sanitize operation.
* **`Space` / `Enter` (Select):** Opens the confirmation prompt for the highlighted hardware sanitize operation.
* **`ESC` (Cancel):** Cancels and returns to the main drive selection screen without starting a sanitize operation.
