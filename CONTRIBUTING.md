# Contributing to T-Switch

Contributions, bug fixes, and new device audio profiles are very welcome!

## Development Setup

1. Install **JDK 17**, **Android SDK (API 34)**, and **Android NDK** (`cmake;3.22.1`).
2. Run all JVM unit tests and verify compilation before opening a Pull Request:
   ```bash
   ./gradlew testDebugUnitTest assembleDebug --no-daemon
   ```

## Adding Support for a New Android Device (`DeviceProfile.kt`)

If you want to add clean digital GSM ↔ SIP audio routing for another Qualcomm (or Exynos) phone:

1. Check `/sys/devices/soc0/machine`, `ro.board.platform`, and `tinymix` controls on your rooted device.
2. Add a dedicated profile in `app/src/main/java/com/tnoktasi/tswitch/DeviceProfile.kt` with its `Incall_Music` / TX mute controls and capture source preferences.
3. Open a Pull Request describing:
   - Exact phone model & SoC (e.g., `Qualcomm SM7150`)
   - Android / ROM version
   - Whether both downlink (`VOICE_DOWNLINK`) and uplink (`Incall_Music` / `libalsaplay.so`) are verified clean without speaker echo.

## Privacy & Cleanliness Rules

- Never commit personal SIP usernames, passwords, phone numbers, API keys, or unblurred screenshots containing personal data.
- Keep `com.tnoktasi.tswitch` naming consistent across code, XML, and `magisk/` scripts.
