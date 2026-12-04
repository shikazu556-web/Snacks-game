name: Build Snake Game APK

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.11.1'

      - name: Create Android project
        run: |
          test -f index.html || { echo "index.html repository mein nahi mili"; exit 1; }
          P=android
          mkdir -p $P/app/src/main/java/com/shikazu/snakegame $P/app/src/main/assets $P/app/src/main/res/values $P/app/src/main/res/mipmap-anydpi-v26
          cp index.html $P/app/src/main/assets/index.html

          cat > $P/settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = "SnakeGame"
          include ':app'
          EOF

          cat > $P/build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.7.3' apply false }
          EOF

          cat > $P/gradle.properties <<'EOF'
          org.gradle.jvmargs=-Xmx2g
          EOF

          cat > $P/app/build.gradle <<'EOF'
          plugins { id 'com.android.application' }
          def run = Integer.parseInt(System.getenv('GITHUB_RUN_NUMBER') ?: '1')
          android {
              namespace 'com.shikazu.snakegame'
              compileSdk 35
              defaultConfig {
                  applicationId 'com.shikazu.snakegame'
                  minSdk 24
                  targetSdk 35
                  versionCode run
                  versionName "1.0." + run
              }
              compileOptions {
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }
          }
          EOF

          cat > $P/app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <application
                  android:label="Snake Game"
                  android:icon="@mipmap/ic_launcher"
                  android:roundIcon="@mipmap/ic_launcher"
                  android:theme="@style/AppTheme"
                  android:allowBackup="true">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true"
                      android:screenOrientation="portrait"
                      android:configChanges="orientation|screenSize|keyboardHidden">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF

          cat > $P/app/src/main/res/values/colors.xml <<'EOF'
          <resources>
              <color name="bg">#FFE9C7</color>
              <color name="icon_bg">#FF8A1F</color>
          </resources>
          EOF

          cat > $P/app/src/main/res/values/styles.xml <<'EOF'
          <resources>
              <style name="AppTheme" parent="android:Theme.Material.Light.NoActionBar">
                  <item name="android:windowBackground">@color/bg</item>
                  <item name="android:statusBarColor">@color/bg</item>
                  <item name="android:navigationBarColor">@color/bg</item>
                  <item name="android:windowLightStatusBar">true</item>
              </style>
          </resources>
          EOF

          cat > $P/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml <<'EOF'
          <adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
              <background android:drawable="@color/icon_bg" />
              <foreground android:drawable="@mipmap/ic_fg" />
          </adaptive-icon>
          EOF

          cat > $P/app/src/main/java/com/shikazu/snakegame/MainActivity.java <<'EOF'
          package com.shikazu.snakegame;

          import android.app.Activity;
          import android.os.Bundle;
          import android.webkit.WebSettings;
          import android.webkit.WebView;
          import android.webkit.WebViewClient;
          import android.widget.FrameLayout;

          public class MainActivity extends Activity {
              private WebView web;

              @Override
              protected void onCreate(Bundle state) {
                  super.onCreate(state);
                  FrameLayout root = new FrameLayout(this);
                  root.setBackgroundColor(0xFFFFE9C7);
                  web = new WebView(this);
                  web.setBackgroundColor(0xFFFFE9C7);
                  WebSettings s = web.getSettings();
                  s.setJavaScriptEnabled(true);
                  s.setDomStorageEnabled(true);
                  s.setMediaPlaybackRequiresUserGesture(false);
                  web.setWebViewClient(new WebViewClient());
                  root.addView(web, new FrameLayout.LayoutParams(-1, -1));
                  root.setOnApplyWindowInsetsListener((v, in) -> {
                      v.setPadding(in.getSystemWindowInsetLeft(), in.getSystemWindowInsetTop(),
                              in.getSystemWindowInsetRight(), in.getSystemWindowInsetBottom());
                      return in;
                  });
                  setContentView(root);
                  if (state != null) web.restoreState(state);
                  else web.loadUrl("file:///android_asset/index.html");
              }

              @Override
              protected void onSaveInstanceState(Bundle out) {
                  super.onSaveInstanceState(out);
                  web.saveState(out);
              }

              @Override
              protected void onPause() { super.onPause(); web.onPause(); }

              @Override
              protected void onResume() { super.onResume(); web.onResume(); }
          }
          EOF

      - name: Draw app icon
        run: |
          pip install -q pillow
          cat > icon.py <<'EOF'
          from PIL import Image, ImageDraw
          import os
          R = "android/app/src/main/res"
          def art(size, full):
              k = 4; S = size * k
              im = Image.new("RGBA", (S, S), (0, 0, 0, 0))
              d = ImageDraw.Draw(im)
              if full:
                  d.rounded_rectangle([0, 0, S - 1, S - 1], radius=S // 5, fill=(255, 138, 31, 255))
              def p(x, y):
                  return (S * x, S * y)
              pts = [p(.30, .70), p(.30, .45), p(.55, .45), p(.55, .33), p(.68, .33)]
              w = int(S * .11)
              d.line([(x + S * .015, y + S * .02) for x, y in pts], fill=(120, 50, 0, 110), width=w, joint="curve")
              for x, y in pts:
                  d.ellipse([x - w / 2 + S * .015, y - w / 2 + S * .02, x + w / 2 + S * .015, y + w / 2 + S * .02], fill=(120, 50, 0, 110))
              d.line(pts, fill=(255, 210, 61, 255), width=w, joint="curve")
              for x, y in pts:
                  d.ellipse([x - w / 2, y - w / 2, x + w / 2, y + w / 2], fill=(255, 210, 61, 255))
              hx, hy = pts[-1]; hr = w * .62
              d.ellipse([hx - hr, hy - hr, hx + hr, hy + hr], fill=(255, 196, 30, 255))
              for ey in (hy - hr * .45, hy + hr * .45):
                  er = hr * .3
                  d.ellipse([hx + hr * .2 - er, ey - er, hx + hr * .2 + er, ey + er], fill="white")
                  d.ellipse([hx + hr * .3 - er * .5, ey - er * .5, hx + hr * .3 + er * .5, ey + er * .5], fill="black")
              bx, by, br = S * .66, S * .66, S * .085
              d.ellipse([bx - br, by - br, bx + br, by + br], fill=(230, 32, 31, 255))
              d.ellipse([bx - br * .55, by - br * .6, bx - br * .1, by - br * .25], fill=(255, 190, 180, 255))
              return im.resize((size, size), Image.LANCZOS)
          for name, scale in [("mdpi", 1), ("hdpi", 1.5), ("xhdpi", 2), ("xxhdpi", 3), ("xxxhdpi", 4)]:
              folder = f"{R}/mipmap-{name}"
              os.makedirs(folder, exist_ok=True)
              art(int(48 * scale), True).save(f"{folder}/ic_launcher.png")
              art(int(108 * scale), False).save(f"{folder}/ic_fg.png")
          EOF
          python3 icon.py

      - name: Build APK
        working-directory: android
        run: gradle assembleDebug --no-daemon

      - name: Rename APK
        run: cp android/app/build/outputs/apk/debug/app-debug.apk SnakeGame.apk

      - uses: actions/upload-artifact@v4
        with:
          name: SnakeGame-apk
          path: SnakeGame.apk

      - name: Publish download on Releases page
        uses: softprops/action-gh-release@v2
        with:
          tag_name: v1.0.${{ github.run_number }}
          name: Snake Game v1.0.${{ github.run_number }}
          body: Phone par SnakeGame.apk download karke install karein.
          files: SnakeGame.apk
          
