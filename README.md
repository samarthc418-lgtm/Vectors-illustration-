# NOVA VECTOR
**A Professional Mobile Vector Design Studio**  
Created & Published by Samarth Chougule

## Included working editor foundation
Fresh Java Android project, package `com.nova.vector`, minimum Android 6.0 (API 23). This initial implementation provides a dark workspace, rectangle/ellipse/freehand drawing, object selection and drag-move, color presets, clear, undo/redo, and PNG/SVG export using Android's Storage Access Framework.

## Build with GitHub Actions
1. Create a new GitHub repository.
2. Upload the contents of this folder to the repository root, including the hidden `.github` folder.
3. Open **Actions** and run **NOVA VECTOR Android Build**, or push to `main`/`master`.
4. Open the successful run, find **Artifacts**, and download `NOVA-VECTOR-debug-apk.zip`.
5. Extract the ZIP to get `app-debug.apk` and install it on your Android device.

## Local build
Install JDK 17 and Android SDK platform 35, then run `gradle assembleDebug` from the repository root.

## Incomplete features (not claimed as implemented)
Bezier node editing, advanced brushes, gradients, blend modes/effects, typography/font import, layers/groups, SVG import, PDF support, multiple artboards, project serialization/autosave, and comprehensive object transforms are not implemented. PNG export renders current vector objects. SVG export currently serializes rectangle and ellipse objects only; freehand path SVG serialization remains incomplete. No successful Android build or device test is claimed in this delivery.
