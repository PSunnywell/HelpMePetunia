WEBSITE: Copy root icon files and manifest into your website folder. Insert website-head.html contents into each page head. Manifest alone does not guarantee PWA installability; serve via HTTPS and configure offline support if needed.
APPLE: Import apple/AppIcon.appiconset into Xcode Assets.xcassets (replace existing set).
ANDROID: Merge android/res into app/src/main/res and set android:icon="@mipmap/ic_launcher" in the application manifest. Use android/play-store.png for the store listing. Adaptive icon foreground is transparent with safe padding.
No device or store submission testing performed.
