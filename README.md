package com.example.assistant;

import android.app.*;
import android.content.Intent;
import android.content.pm.ServiceInfo;
import android.graphics.Color;
import android.graphics.PixelFormat;
import android.os.*;
import android.view.*;
import android.widget.*;
import java.io.*;
import java.net.*;
import org.json.*;

public class BubbleService extends Service {
    private WindowManager wm;
    private Button bubble;
    private LinearLayout panel;
    private TextView log;
    private final JSONArray history = new JSONArray();
    private final Handler ui = new Handler(Looper.getMainLooper());

    @Override public IBinder onBind(Intent i) { return null; }

    @Override
    public void onCreate() {
        super.onCreate();
        NotificationChannel ch = new NotificationChannel("bubble", "Assistant",
            NotificationManager.IMPORTANCE_LOW);
        getSystemService(NotificationManager.class).createNotificationChannel(ch);
        Notification n = new Notification.Builder(this, "bubble")
            .setContentTitle("Assistant is on")
            .setSmallIcon(android.R.drawable.ic_dialog_info).build();
        if (Build.VERSION.SDK_INT >= 34)
            startForeground(1, n, ServiceInfo.FOREGROUND_SERVICE_TYPE_SPECIAL_USE);
        else startForeground(1, n);
        wm = getSystemService(WindowManager.class);
        buildPanel();
        showBubble();
    }

    private WindowManager.LayoutParams params(int width, int flags) {
        WindowManager.LayoutParams p = new WindowManager.LayoutParams(width,
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY, flags, PixelFormat.TRANSLUCENT);
        p.gravity = Gravity.TOP | Gravity.START;
        p.y = 120;
        return p;
    }

    private void showBubble() {
        bubble = new Button(this);
        bubble.setText("AI");
        WindowManager.LayoutParams p = params(WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE);
        bubble.setOnTouchListener(new View.OnTouchListener() {
            float x, y; int startX, startY; boolean moved;
            @Override public boolean onTouch(View v, MotionEvent e) {
                if (e.getAction() == MotionEvent.ACTION_DOWN) {
                    x = e.getRawX(); y = e.getRawY(); startX = p.x; startY = p.y; moved = false;
                } else if (e.getAction() == MotionEvent.ACTION_MOVE) {
                    float dx = e.getRawX() - x, dy = e.getRawY() - y;
                    if (Math.abs(dx) > 20 || Math.abs(dy) > 20) moved = true;
                    if (moved) {
                        p.x = startX + (int) dx; p.y = startY + (int) dy;
                        wm.updateViewLayout(bubble, p);
                    }
                } else if (e.getAction() == MotionEvent.ACTION_UP && !moved) {
                    bubble.setVisibility(View.GONE);
                    wm.addView(panel, params(WindowManager.LayoutParams.MATCH_PARENT,
                        WindowManager.LayoutParams.FLAG_NOT_TOUCH_MODAL));
                }
                return true;
            }
        });
        wm.addView(bubble, p);
    }

    private void buildPanel() {
        panel = new LinearLayout(this);
        panel.setOrientation(LinearLayout.VERTICAL);
        panel.setBackgroundColor(Color.WHITE);
        panel.setPadding(24, 24, 24, 24);
        log = new TextView(this);
        log.setTextColor(Color.BLACK);
        log.setTextSize(16);
        ScrollView scroll = new ScrollView(this);
        scroll.addView(log);
        EditText input = new EditText(this);
        input.setHint("Ask me anything");
        input.setTextColor(Color.BLACK);
        input.setHintTextColor(Color.GRAY);
        Button send = new Button(this);
        send.setText("Send");
        send.setOnClickListener(v -> {
            String text = input.getText().toString().trim();
            if (text.isEmpty()) return;
            input.setText("");
            send.setEnabled(false);
            log.append("You: " + text + "\n\n");
            new Thread(() -> {
                String reply = ask(text);
                ui.post(() -> {
                    log.append(reply + "\n\n");
                    send.setEnabled(true);
                    scroll.post(() -> scroll.fullScroll(View.FOCUS_DOWN));
                });
            }).start();
        });
        Button close = new Button(this);
        close.setText("Minimize");
        close.setOnClickListener(v -> {
            wm.removeView(panel);
            bubble.setVisibility(View.VISIBLE);
        });
        panel.addView(close);
        panel.addView(scroll, new LinearLayout.LayoutParams(-1, 500));
        panel.addView(input);
        panel.addView(send);
    }

    private String ask(String text) {
        try {
            JSONObject msg = new JSONObject().put("role", "user").put("content", text);
            JSONArray messages = new JSONArray(history.toString()).put(msg);
            JSONObject body = new JSONObject().put("model", "claude-haiku-5-5")
                .put("max_tokens", 1024).put("messages", messages);
            HttpURLConnection c = (HttpURLConnection)
                new URL("https://api.anthropic.com/v1/messages").openConnection();
            c.setRequestMethod("POST");
            c.setDoOutput(true);
            c.setConnectTimeout(20000);
            c.setReadTimeout(60000);
            c.setRequestProperty("content-type", "application/json");
            c.setRequestProperty("anthropic-version", "2023-06-01");
            c.setRequestProperty("x-api-key",
                getSharedPreferences("app", MODE_PRIVATE).getString("key", ""));
            try (OutputStream out = c.getOutputStream()) {
                out.write(body.toString().getBytes("UTF-8"));
            }
            int code = c.getResponseCode();
            InputStream in = code < 400 ? c.getInputStream() : c.getErrorStream();
            ByteArrayOutputStream buf = new ByteArrayOutputStream();
            byte[] chunk = new byte[4096];
            for (int n; (n = in.read(chunk)) > 0; ) buf.write(chunk, 0, n);
            JSONObject res = new JSONObject(buf.toString("UTF-8"));
            if (code >= 400) return "Error: " + res.getJSONObject("error").getString("message");
            JSONArray content = res.getJSONArray("content");
            StringBuilder answer = new StringBuilder();
            for (int i = 0; i < content.length(); i++)
                answer.append(content.getJSONObject(i).optString("text"));
            history.put(msg);
            history.put(new JSONObject().put("role", "assistant").put("content", answer.toString()));
            return answer.toString();
        } catch (Exception e) {
            return "Could not get a reply: " + e.getMessage();
        }
    }

    @Override
    public void onDestroy() {
        if (panel.isAttachedToWindow()) wm.removeView(panel);
        wm.removeView(bubble);
        super.onDestroy();
    }
}

package com.example.assistant;

import android.app.Activity;
import android.content.Intent;
import android.net.Uri;
import android.os.Bundle;
import android.provider.Settings;
import android.text.InputType;
import android.widget.*;

public class MainActivity extends Activity {
    @Override
    protected void onCreate(Bundle state) {
        super.onCreate(state);
        LinearLayout box = new LinearLayout(this);
        box.setOrientation(LinearLayout.VERTICAL);
        box.setPadding(48, 48, 48, 48);
        EditText key = new EditText(this);
        key.setHint("Anthropic API key");
        key.setInputType(InputType.TYPE_CLASS_TEXT | InputType.TYPE_TEXT_VARIATION_PASSWORD);
        key.setText(getSharedPreferences("app", MODE_PRIVATE).getString("key", ""));
        Button start = new Button(this);
        start.setText("Start bubble");
        start.setOnClickListener(v -> {
            getSharedPreferences("app", MODE_PRIVATE).edit()
                .putString("key", key.getText().toString().trim()).apply();
            if (!Settings.canDrawOverlays(this)) {
                Toast.makeText(this, "Allow display over other apps, then tap Start again",
                    Toast.LENGTH_LONG).show();
                startActivity(new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                    Uri.parse("package:" + getPackageName())));
                return;
            }
            startForegroundService(new Intent(this, BubbleService.class));
        });
        Button stop = new Button(this);
        stop.setText("Stop bubble");
        stop.setOnClickListener(v -> stopService(new Intent(this, BubbleService.class)));
        box.addView(key);
        box.addView(start);
        box.addView(stop);
        setContentView(box);
    }
}
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_SPECIAL_USE"/>
    <application android:label="My Assistant" android:allowBackup="false"
        android:theme="@android:style/Theme.DeviceDefault">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
        <service android:name=".BubbleService" android:exported="false"
            android:foregroundServiceType="specialUse">
            <property android:name="android.app.PROPERTY_SPECIAL_USE_FGS_SUBTYPE"
                android:value="floating chat bubble"/>
        </service>
    </application>
</manifest>
plugins { id 'com.android.application' version '8.7.3' }
android {
    namespace 'com.example.assistant'
    compileSdk 35
    defaultConfig {
        applicationId 'com.example.assistant'
        minSdk 26
        targetSdk 34
        versionCode 1
        versionName '1.0'
    }
}pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement { repositories { google(); mavenCentral() } }
rootProject.name = "assistant"
include ":app"
name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: '8.9' }
      - name: Arrange files
        run: |
          mkdir -p app/src/main/java/com/example/assistant
          cp *.java app/src/main/java/com/example/assistant/
          cp AndroidManifest.xml app/src/main/
          mv build.gradle app/
      - run: gradle :app:assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: assistant-apk
          path: app/build/outputs/apk/debug/app-debug.apk
