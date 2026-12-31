# Project Rules & Design System (iOS Dynamic Island & Liquid Glass UI)

## 1. Tech Stack & Architecture
- Language: Kotlin, UI: Jetpack Compose (custom iOS-style components, avoiding stock Material look).
- Build System: Gradle (Kotlin DSL), target Android 13+ (API 33+) with graceful fallback down to API 26.
- Overlays: WindowManager (`TYPE_APPLICATION_OVERLAY`) and `AccessibilityService` (`TYPE_ACCESSIBILITY_OVERLAY`) for lockscreen and system-wide display on HyperOS.
- Live Activities Data: `MediaSessionManager`, `TelecomManager`, `NotificationListenerService`, `AudioManager`, and `BroadcastReceiver` (battery, Bluetooth, ringer mode, flashlight, screen recording).
- Graphics & Shaders: AGSL (`RuntimeShader` on Android 13+) for Liquid Glass optical refraction, specular edge highlights, and metaball merging (`RenderEffect`).

## 2. Strict Anti-Slop & Iconography Rules
- **NO EMOJIS:** Never use Unicode emojis (e.g. 🚀, ✨, 🎵, 🤖, ⚙️, 📞, 🎉) anywhere in UI text, buttons, titles, notifications, logs, or comments.
- **SF Symbols Style Icons Only:** Use clean, minimalist vector icons (`Icons.Rounded.*` or custom `ImageVector` / XML paths) matching Apple SF Symbols stroke weight and proportions.
- **No Cheap AI Gradients:** Never use generic purple/cyan Material defaults, heavy black drop shadows, or cluttered text walls.

## 3. Liquid Glass & iOS 26 Visual Specification
- **Optical Liquid Glass (for app screens, settings cards, modals, and floating controls):**
  - **Multi-layered translucency:** Combine background blur (`RenderEffect.createBlurEffect` on Android 12+ with translucent frosted fallback on older versions) + ultra-subtle tint (`Color.White.copy(alpha = 0.08f)` in dark mode / `0.22f` in light mode).
  - **Specular Rim Lighting (Glass Edge):** Every glass container must have a crisp `0.75.dp` to `1.dp` gradient border simulating light catching curved glass — brighter top-left highlight (`Color.White.copy(alpha = 0.35f)`) fading to soft bottom-right reflection (`Color.White.copy(alpha = 0.08f)`).
  - **AGSL Edge Refraction (Android 13+):** Where supported, apply a subtle chromatic/optical edge distortion shader near container borders so background content bends realistically like thick curved glass.
  - **Concentric Corner Radii:** Outer and inner rounded corners must share the same center (`innerRadius = outerRadius - padding`) so nested cards and buttons look organically aligned.
- **True OLED Dynamic Island:**
  - Always inspect all reference images in `/design_refs` before building UI components to match exact proportions, padding, and layouts.
  - The Dynamic Island capsule itself must use pure OLED black (`#000000`) to blend seamlessly with the front camera cutout, framed by a hairline specular glass rim (`0.5.dp` gradient from `White 0.18f` to `White 0.04f`).
  - **Liquid Metaball Physics:** When splitting into two capsules (Compact + Minimal) or expanding, use `RenderEffect` blur + alpha threshold or smooth path morphing so capsules merge and separate like real liquid droplets.
- **Motion & Spring Physics:**
  - Never use linear animations. Use damped `spring()` physics (`dampingRatio = 0.72f..0.78f`, `stiffness = 380f..440f`) with subtle scale-on-press tactile feedback (`0.96f`).

## 4. Coding, Build & Git Discipline
- Never replace existing code with placeholders like `// TODO` or `// rest of code unchanged`. Always write complete, compilable files.
- Keep foreground/overlay services lightweight, pause animations on `ACTION_SCREEN_OFF`, and prevent HyperOS background killing.
- Ensure `.github/workflows/build.yml` builds `app-debug.apk` and uploads it to GitHub Actions Artifacts on every push.
- Verify all imports, Gradle dependencies, and Kotlin types before finishing any task so GitHub Actions builds cleanly.
