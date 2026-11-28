---
layout: page
title: Configuration
subtitle: ShredOS PDF reporting, customer details, and system time settings
---

### 1. Overview
Pressing <kbd>c</kbd> from the main drive selection screen opens the `Configuration` panel. Use this screen to enable or disable PDF erasure certificates, manage organization and customer metadata embedded in those reports, and set the system clock.

Navigating the configuration menu is achieved by using the <kbd>↑</kbd> / <kbd>↓</kbd> arrow keys (or <kbd>K</kbd> / <kbd>J</kbd>) to highlight an entry and pressing <kbd>Return</kbd> to select or edit it. <span style="background-color: #1589f0; color: #ffffff; font-family: monospace; font-weight: bold; padding: 1px 5px; border-radius: 2px;">&gt;</span> indicates the currently highlighted option, while the right-hand side of the panel displays the current status and a brief description of the selected item. Any changes made here are immediately written to the RAM disk in nwipe's configuration (`/etc/nwipe/nwipe.conf`) and customers (`/etc/nwipe/nwipe_customers.csv`) files. When running from a writable ShredOS USB drive, these files are automatically saved back to the USB drive upon exiting nwipe (either by pressing `RETURN` at the end of a wipe or `Ctrl+C` at any time), ensuring your settings persist across reboots.

![nwipe configuration screen in ShredOS](/assets/img/config.png){: .mx-auto.d-block }

### 2. Configuration Panel Descriptions

The configuration screen retains the top `Options` and `Statistics` panels while replacing the main drive list with the `Configuration` menu and a bottom navigation shortcut bar.

**Main Panel `Configuration`**

* **PDF Report - Enable/Disable:** Toggles the automatic generation of PDF erasure reports/certificates (`ENABLED` or `DISABLED`) upon completion of a wipe session. When enabled, nwipe generates an individual PDF certificate for each erased drive containing its SMART data along with speed and temperature profile graphs. It also creates a combined system-wide PDF certificate that summarizes all erased drives in a single document, including host-identifiable details for audit trails alongside the full data from each drive-specific report.
* **PDF Report - Edit Organisation:** Opens an input dialog to configure the details of the organization performing the erasure (such as business name, address, and contact details) printed on the PDF certificate header.
* **PDF Report - Select Customer:** Opens a list of saved customer profiles so you can choose which client the current erasure batch belongs to. The selected customer's details will be printed on generated PDF reports.
* **PDF Report - Add Customer:** Opens a form allowing you to create and save a new customer profile (name, address, contact information) to the `/etc/nwipe/nwipe_customers.csv` file for future selection persisting across reboots.
* **PDF Report - Delete Customer:** Allows you to select and permanently remove an existing customer profile from the saved customer list.
* **PDF Report - Host Info Display:** Toggles whether hardware and system identification details of the host machine running `nwipe` (such as motherboard, CPU, and BIOS information) are included on the PDF report (`ENABLED` or `DISABLED`).
* **PDF Report - User defined tag:** Opens a text prompt to enter a custom identifier, asset batch code, or technician note that will be printed directly onto the generated PDF erasure certificate.
* **PDF Report - Preview Details:** Displays a summary screen of the currently configured organization, customer, and host metadata so you can verify all fields before starting a wipe.
* **PDF Report - Preview at Start:** Toggles whether `nwipe` automatically displays the PDF report details summary screen as a confirmation step right before a wipe session begins (`ENABLED` or `DISABLED`). Enabling this reminds the operator to check the system date and time and correct it if necessary, ensuring the date, time, and duration details are accurately recorded on the PDF certificates.
* **Set System Date & Time:** Opens an interactive date and time adjustment dialog to set the system clock (`YYYY-MM-DD HH:MM:SS`). Ensuring the clock is accurate is critical when running ShredOS offline without NTP so that erasure timestamps on logs and PDF certificates are correct.

### 3. Shortcut Keys

**Bottom Shortcut Bar**

Use the following keyboard shortcuts while inside the `Configuration` screen:

* **`J` / `↓` (Down):** Moves the selection cursor (<span style="background-color: #1589f0; color: #ffffff; font-family: monospace; font-weight: bold; padding: 1px 5px; border-radius: 2px;">&gt;</span>) down to the next configuration entry.
* **`K` / `↑` (Up):** Moves the selection cursor (<span style="background-color: #1589f0; color: #ffffff; font-family: monospace; font-weight: bold; padding: 1px 5px; border-radius: 2px;">&gt;</span>) up to the previous configuration entry.
* **`Return` (Select):** Toggles the highlighted setting or opens its corresponding input/selection dialog.
* **`ESC` / `Backspace` (Back):** Exits the `Configuration` menu and returns to the main drive selection screen.
* **`Ctrl+C` (Quit):** Exits `nwipe` completely back to the ShredOS console.
