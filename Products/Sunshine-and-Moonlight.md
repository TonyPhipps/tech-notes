Get Moonlight on your TV/Device. The next step is installing and pairing **Sunshine** on your PC so it can capture and stream your screen output to the TV.

1. **Install Sunshine on Your Windows 11 PC:** 3 min.
Download the latest Windows installer (`sunshine-windows-installer.exe`) from `[github.com/LizardByte/Sunshine/releases](https://github.com/LizardByte/Sunshine/releases)` (or `[github.com/SunshineStream/Sunshine/releases](https://github.com/SunshineStream/Sunshine/releases)`) and run it with default options so it registers the Windows background service and firewall rules.
*Verification:* The Sunshine icon appears in your Windows system tray and your browser opens `https://localhost:47990` (accept the local self-signed certificate warning).


2. **Create Your Admin Login and Verify AMD AMF Encoder:** 3 min.
On the initial Sunshine Web UI screen, set a local username and password and sign in. Go to **Advanced** and confirm **Force a Specific Encoder** is either set to **Auto** or explicitly set to **AMD AMF** (`amd_usage = ultralowlatency` by default). Leave **HEVC** enabled in **Configuration → Advanced** (or keep default HEVC settings) so your RX 6700 XT uses its higher-quality HEVC hardware encoder.
*Verification:* Click **Save** and **Apply** at the bottom of the Web UI page without any encoder initialization errors in the **Troubleshooting** log tab.


3. **Configure Virtual Gamepad Support for Your Steam Controller:** 2 min.
In the Sunshine Web UI, go to **Configuration → Input** and make sure **Gamepad** is enabled (`ViGEmBus` or `Auto`). Note that if you leave your 2026 Steam Controller dongle plugged directly into your Windows 11 PC (using your existing SISR / VIIPER / Steam Input setup), Steam Input handles all trackpad and gyro mappings natively without going through the TV's USB bus.
*Verification:* Confirm **Gamepad** is enabled under **Configuration → Input** and saved.


4. **Pair Moonlight on the LG CX to Sunshine:** 2 min.
Open **Moonlight** on your LG CX—your Windows 11 PC should appear automatically on the local network. Select your PC in Moonlight to generate a **4-digit PIN**, then open `https://localhost:47990` on your PC, click the **PIN** tab in the top navigation bar, enter the 4-digit PIN and a name (such as `LG CX`), and click **Send**.
*Verification:* Sunshine displays a green **Success** message, and selecting **Desktop** or **Steam Big Picture** inside Moonlight on your LG CX streams your PC screen to the TV.


### Recommended First-Launch Settings in Moonlight (LG CX)

* **Resolution & FPS:** `3840x2160` at `60 FPS` (the hardware decoder ceiling on your CX's webOS SoC) or `2560x1440` at `120 FPS` for fast shooters.
* **Video Codec:** `HEVC (H.265)`
* **Video Bitrate:** `60–80 Mbps` over the TV's built-in 100 Mbps Ethernet port, or `100–150 Mbps` over 5 GHz Wi-Fi / a USB-to-Gigabit Ethernet adapter.
* **TV Picture Mode:** Switch the LG CX input/app picture mode to **Game** to keep display processing latency at its minimum.


# Throttle Only `sunshine.exe`
Keeps Your PC Network Card at Full 2.5 Gbps without overflowing Moonlight on devices with slower network card.

Fix the Sunshine buffer overflow strictly at the application level using a Windows QoS policy that throttles **only** `sunshine.exe`:

Run this single command in an **Administrator PowerShell** window on your Windows 11 PC:

```powershell
New-NetQosPolicy -Name "Sunshine UDP Upload Throttling" -AppPathNameMatchCondition "sunshine.exe" -ThrottleRateActionBitsPerSecond 90MB

```

* **What this does:** Windows shapes outbound UDP bursts from `sunshine.exe` to ~90 Mbps so your switch buffer never overflows on keyframes, while every other app, browser, and file transfer on your PC stays at full **2.5 Gbps**.
* **How to verify:** Start a Moonlight stream on the LG CX at **65–75 Mbps** (with TV Wi-Fi turned off) and confirm the "Unstable connection" warning no longer triggers.
* **How to undo anytime:** Run `Remove-NetQosPolicy -Name "Sunshine UDP Upload Throttling" -Confirm:$false` in an Administrator PowerShell window.

*(Alternatively, switching the LG CX from its 100 Mbps Ethernet port to **5 GHz Wi-Fi** on a non-DFS channel—or adding a $12 USB 3.0 to Gigabit Ethernet adapter to the TV—also bypasses the 100 Mbps port bottleneck completely.)*