name: APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with: {distribution: temurin, java-version: '17'}
      - uses: gradle/actions/setup-gradle@v4
        with: {gradle-version: '8.9'}
      - name: Код приложения
        run: |
          mkdir -p src/main/java
          echo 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 | base64 -d > k.p12
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = 'pricel'
          EOF
          cat > build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.5.2' }
          android {
            namespace 'app.pricel'
            compileSdk 34
            defaultConfig { minSdk 26; targetSdk 33; versionCode 3; versionName '3.0' }
            signingConfigs { debug { storeFile file('k.p12'); storeType 'pkcs12'; storePassword 'android'; keyAlias 'k'; keyPassword 'android' } }
          }
          EOF
          cat > src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
            <uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>
            <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
            <application android:label="Мой прицел" android:theme="@android:style/Theme.DeviceDefault">
              <activity android:name=".MainActivity" android:exported="true">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
              <service android:name=".OverlayService"/>
              <receiver android:name=".BootReceiver" android:exported="true">
                <intent-filter><action android:name="android.intent.action.BOOT_COMPLETED"/></intent-filter>
              </receiver>
            </application>
          </manifest>
          EOF
          cat > src/main/java/MainActivity.java <<'EOF'
          package app.pricel;
          import android.app.Activity;
          import android.os.Bundle;
          import android.widget.ScrollView;

          public class MainActivity extends Activity {
            private Panel panel;
            @Override protected void onCreate(Bundle state) {
              super.onCreate(state);
              panel = new Panel(this, null);
              ScrollView scroll = new ScrollView(this);
              scroll.addView(panel);
              setContentView(scroll);
            }
            @Override protected void onResume() { super.onResume(); panel.build(); }
          }
          EOF
          cat > src/main/java/BootReceiver.java <<'EOF'
          package app.pricel;
          import android.content.*;
          import android.provider.Settings;

          public class BootReceiver extends BroadcastReceiver {
            @Override public void onReceive(Context c, Intent i) {
              if (Intent.ACTION_BOOT_COMPLETED.equals(i.getAction())
                  && c.getSharedPreferences("x", 0).getBoolean("boot", false) && Settings.canDrawOverlays(c))
                c.startForegroundService(new Intent(c, OverlayService.class));
            }
          }
          EOF
          cat > src/main/java/OverlayService.java <<'EOF'
          package app.pricel;
          import android.app.*;
          import android.content.*;
          import android.graphics.*;
          import android.graphics.drawable.*;
          import android.net.Uri;
          import android.os.*;
          import android.provider.Settings;
          import android.util.DisplayMetrics;
          import android.view.*;
          import android.widget.*;
          import java.util.*;
          import java.util.function.Consumer;

          public class OverlayService extends Service {
            private WindowManager wm;
            private View cross, button, menu;
            private WindowManager.LayoutParams crossLp;
            private SharedPreferences p;
            private final SharedPreferences.OnSharedPreferenceChangeListener listener = (s, key) -> move();
            @Override public IBinder onBind(Intent i) { return null; }
            int dp(int v) { return (int) (v * getResources().getDisplayMetrics().density); }
            WindowManager.LayoutParams params(int w, int h, int extra) {
              WindowManager.LayoutParams lp = new WindowManager.LayoutParams(w, h,
                  WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
                  WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE | WindowManager.LayoutParams.FLAG_LAYOUT_IN_SCREEN | extra,
                  PixelFormat.TRANSLUCENT);
              if (Build.VERSION.SDK_INT >= 28)
                lp.layoutInDisplayCutoutMode = WindowManager.LayoutParams.LAYOUT_IN_DISPLAY_CUTOUT_MODE_SHORT_EDGES;
              if (Build.VERSION.SDK_INT >= 30) lp.setFitInsetsTypes(0);
              return lp;
            }
            void move() {
              crossLp.x = CrosshairView.get(p, "dx");
              crossLp.y = CrosshairView.get(p, "dy");
              wm.updateViewLayout(cross, crossLp);
              cross.invalidate();
            }
            @Override public void onCreate() {
              getSystemService(NotificationManager.class).createNotificationChannel(
                  new NotificationChannel("x", "Прицел", NotificationManager.IMPORTANCE_LOW));
              startForeground(1, new Notification.Builder(this, "x")
                  .setSmallIcon(android.R.drawable.ic_menu_mylocation)
                  .setContentTitle("Прицел включён").build());
              wm = getSystemService(WindowManager.class);
              p = getSharedPreferences("x", 0);
              cross = new CrosshairView(this);
              crossLp = params(dp(130), dp(130),
                  WindowManager.LayoutParams.FLAG_NOT_TOUCHABLE | WindowManager.LayoutParams.FLAG_LAYOUT_NO_LIMITS);
              crossLp.alpha = 0.8f;
              wm.addView(cross, crossLp);
              move();
              p.registerOnSharedPreferenceChangeListener(listener);
              TextView b = new TextView(this);
              b.setText("✛"); b.setTextSize(24); b.setTextColor(Color.WHITE);
              b.setGravity(Gravity.CENTER); b.setBackgroundColor(0x99000000);
              WindowManager.LayoutParams bp = params(dp(40), dp(40), 0);
              bp.gravity = Gravity.TOP | Gravity.LEFT;
              bp.y = dp(90);
              b.setOnTouchListener(new View.OnTouchListener() {
                float sx, sy; int ox, oy; boolean moved;
                public boolean onTouch(View v, MotionEvent e) {
                  float dx = e.getRawX() - sx, dy = e.getRawY() - sy;
                  if (e.getAction() == MotionEvent.ACTION_DOWN) {
                    sx = e.getRawX(); sy = e.getRawY(); ox = bp.x; oy = bp.y; moved = false;
                  } else if (e.getAction() == MotionEvent.ACTION_MOVE) {
                    if (Math.abs(dx) + Math.abs(dy) > dp(8)) moved = true;
                    if (moved) { bp.x = ox + (int) dx; bp.y = oy + (int) dy; wm.updateViewLayout(v, bp); }
                  } else if (e.getAction() == MotionEvent.ACTION_UP && !moved) toggle();
                  return true;
                }
              });
              button = b;
              wm.addView(button, bp);
            }
            void toggle() {
              if (menu != null) { wm.removeView(menu); menu = null; return; }
              ScrollView scroll = new ScrollView(this);
              scroll.addView(new Panel(this, this));
              menu = scroll;
              WindowManager.LayoutParams m = params(dp(290), -2, 0);
              m.x = dp(48);
              m.gravity = Gravity.LEFT | Gravity.CENTER_VERTICAL;
              wm.addView(menu, m);
            }
            void flip() { cross.setVisibility(cross.getVisibility() == View.VISIBLE ? View.GONE : View.VISIBLE); }
            @Override public void onDestroy() {
              p.unregisterOnSharedPreferenceChangeListener(listener);
              for (View v : new View[]{cross, button, menu}) if (v != null) wm.removeView(v);
            }
          }

          class Panel extends LinearLayout {
            private final SharedPreferences p;
            private final OverlayService service;
            private View preview;
            private TextView info;
            Panel(Context c, OverlayService s) {
              super(c);
              service = s;
              p = c.getSharedPreferences("x", 0);
              setOrientation(VERTICAL);
              setBackgroundColor(0xF01C2029);
              setPadding(dp(10), dp(10), dp(10), dp(10));
              build();
            }
            void build() {
              removeAllViews();
              preview = new CrosshairView(getContext());
              preview.setBackgroundColor(0xFF5A6470);
              addView(preview, -1, dp(130));
              info = label("");
              LinearLayout shapes = row();
              String[] names = {"Точка", "Квадрат", "Круг", "Крест"};
              for (int i = 0; i < 4; i++) {
                int bit = 1 << i;
                chip(shapes, names[i], (get("mask") & bit) != 0, () -> { set("mask", get("mask") ^ bit); build(); });
              }
              label("Цвет прицела"); swatches("color");
              label("Цвет обводки"); swatches("oc");
              bar("Толщина обводки (0 — без неё)", "ow", 0, 4);
              bar("Размер", "size", 8, 80);
              bar("Толщина", "width", 1, 8);
              bar("Крест: пустота в середине", "gap", 0, 20);
              bar("Размер точки", "dot", 1, 15);
              bar("Прозрачность (вправо — ярче)", "alpha", 10, 100);
              bar("Сдвиг влево / вправо", "dx", -100, 100);
              bar("Сдвиг вверх / вниз", "dy", -100, 100);
              LinearLayout actions = row();
              if (service == null) {
                chip(actions, "Включить прицел", true, () -> {
                  Context c = getContext();
                  if (Settings.canDrawOverlays(c)) c.startForegroundService(new Intent(c, OverlayService.class));
                  else c.startActivity(new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION, Uri.parse("package:" + c.getPackageName())));
                });
                chip(actions, "Выключить", false, () -> getContext().stopService(new Intent(getContext(), OverlayService.class)));
                boolean boot = p.getBoolean("boot", false);
                chip(row(), (boot ? "☑" : "☐") + " Запускать при включении телефона", boot,
                    () -> { p.edit().putBoolean("boot", !boot).apply(); build(); });
              } else {
                chip(actions, "Скрыть/показать", false, service::flip);
                chip(actions, "Закрыть", true, service::toggle);
                chip(actions, "Выключить", false, service::stopSelf);
              }
              label("Архив прицелов");
              List<String> list = new ArrayList<>(Arrays.asList(p.getString("lib", "").split("\n")));
              list.removeIf(String::isEmpty);
              for (int i = 0; i < list.size(); i++) {
                int n = i;
                String[] item = list.get(i).split("\t");
                LinearLayout r = row();
                chip(r, item[0], false, () -> load(item[1]));
                ((LayoutParams) r.getChildAt(0).getLayoutParams()).weight = 4;
                if (service == null) {
                  chip(r, "✎", false, () -> ask(item[0], name -> { list.set(n, name + "\t" + item[1]); store(list); }));
                  chip(r, "✕", false, () -> { list.remove(n); store(list); });
                }
              }
              if (service == null)
                chip(row(), "+ Сохранить этот прицел", true,
                    () -> ask("Прицел " + (list.size() + 1), name -> { list.add(name + "\t" + pack()); store(list); }));
              update();
            }
            int dp(int v) { return (int) (v * getResources().getDisplayMetrics().density); }
            int get(String key) { return CrosshairView.get(p, key); }
            void set(String key, int value) {
              p.edit().putInt(key, value).apply();
              preview.invalidate();
              update();
            }
            void store(List<String> list) { p.edit().putString("lib", String.join("\n", list)).apply(); build(); }
            String pack() {
              StringBuilder b = new StringBuilder();
              for (String k : CrosshairView.KEYS) b.append(get(k)).append(',');
              return b.toString();
            }
            void load(String values) {
              String[] v = values.split(",");
              SharedPreferences.Editor ed = p.edit();
              for (int i = 0; i < v.length; i++) ed.putInt(CrosshairView.KEYS[i], Integer.parseInt(v[i]));
              ed.apply();
              build();
            }
            void ask(String current, Consumer<String> ok) {
              EditText input = new EditText(getContext());
              input.setSingleLine();
              input.setText(current);
              new AlertDialog.Builder(getContext()).setTitle("Название").setView(input)
                  .setPositiveButton("OK", (dialog, which) -> {
                    String s = input.getText().toString().replace('\t', ' ').replace('\n', ' ').trim();
                    if (!s.isEmpty()) ok.accept(s);
                  })
                  .setNegativeButton("Отмена", null).show();
            }
            LinearLayout row() { LinearLayout r = new LinearLayout(getContext()); addView(r); return r; }
            TextView label(String text) {
              TextView t = new TextView(getContext());
              t.setText(text); t.setTextColor(Color.WHITE); t.setGravity(Gravity.CENTER);
              addView(t);
              return t;
            }
            void chip(LinearLayout row, String text, boolean on, Runnable action) {
              TextView t = new TextView(getContext());
              t.setText(text); t.setTextColor(Color.WHITE); t.setGravity(Gravity.CENTER);
              t.setBackgroundColor(on ? 0xFF3D6BFF : 0xFF3A4150);
              t.setOnClickListener(v -> action.run());
              LayoutParams q = new LayoutParams(0, dp(40), 1);
              q.setMargins(dp(2), dp(2), dp(2), dp(2));
              row.addView(t, q);
            }
            void swatches(String key) {
              LinearLayout r = null;
              for (int i = 0; i <= CrosshairView.COLORS.length; i++) {
                if (i % 9 == 0) r = row();
                int n = i;
                TextView s = new TextView(getContext());
                s.setBackground(i < CrosshairView.COLORS.length ? new ColorDrawable(CrosshairView.COLORS[i])
                    : new GradientDrawable(GradientDrawable.Orientation.TL_BR, CrosshairView.RAINBOW));
                s.setText(get(key) == i ? "✓" : "");
                s.setTextColor(i == 15 ? Color.WHITE : Color.BLACK);
                s.setGravity(Gravity.CENTER);
                s.setOnClickListener(v -> { set(key, n); build(); });
                LayoutParams q = new LayoutParams(0, dp(30), 1);
                q.setMargins(dp(2), dp(2), dp(2), dp(2));
                r.addView(s, q);
              }
            }
            void bar(String title, String key, int min, int max) {
              label(title);
              SeekBar s = new SeekBar(getContext());
              s.setMin(min); s.setMax(max); s.setProgress(get(key));
              s.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
                public void onProgressChanged(SeekBar b, int v, boolean user) { if (user) set(key, v); }
                public void onStartTrackingTouch(SeekBar b) {}
                public void onStopTrackingTouch(SeekBar b) {}
              });
              addView(s);
            }
            void update() {
              DisplayMetrics m = getResources().getDisplayMetrics();
              int mask = get("mask");
              int outer = 0;
              if ((mask & 8) != 0) outer = get("size") + 2 * get("gap");
              if ((mask & 6) != 0) outer = Math.max(outer, get("size") + get("width"));
              if ((mask & 1) != 0) outer = Math.max(outer, 2 * get("dot"));
              int h = Math.round(m.density * (outer == 0 ? 0 : outer + 2 * get("ow")));
              int t = Math.round(m.density * (mask == 1 ? 2 * get("dot") : get("width")));
              float mm = 25.4f / m.ydpi;
              info.setText(String.format("Высота: %d px (≈ %.1f мм)\nТолщина: %d px (≈ %.1f мм)", h, h * mm, t, t * mm));
            }
          }

          class CrosshairView extends View {
            static final String[] KEYS = {"mask", "color", "size", "width", "gap", "dot", "alpha", "oc", "ow", "dx", "dy"};
            static final int[] DEF = {8, 0, 30, 2, 6, 3, 100, 15, 1, 0, 0};
            static final int[] COLORS = {0xFFFF2D2D, 0xFFFF7A00, 0xFFFFE52D, 0xFFB4FF00, 0xFF2DFF6A, 0xFF00FFC8, 0xFF2DD9FF,
                0xFF2D8CFF, 0xFF2D3CFF, 0xFF8A2DFF, 0xFFFF2DF5, 0xFFFF4FA0, 0xFF8B4513, 0xFFFFFFFF, 0xFF9A9A9A, 0xFF000000};
            static final int[] RAINBOW = {0xFFFF0000, 0xFFFFFF00, 0xFF00FF00, 0xFF00FFFF, 0xFF0000FF, 0xFFFF00FF, 0xFFFF0000};
            static int get(SharedPreferences p, String k) { return p.getInt(k, DEF[Arrays.asList(KEYS).indexOf(k)]); }
            private final Paint paint = new Paint(Paint.ANTI_ALIAS_FLAG);
            private final Runnable tick = this::invalidate;
            CrosshairView(Context c) { super(c); }
            @Override protected void onDraw(Canvas canvas) {
              SharedPreferences p = getContext().getSharedPreferences("x", 0);
              float o = get(p, "ow") * getResources().getDisplayMetrics().density;
              int color = get(p, "color"), oc = get(p, "oc");
              int layer = canvas.saveLayerAlpha(null, get(p, "alpha") * 255 / 100);
              if (o > 0) shapes(canvas, p, oc, o);
              shapes(canvas, p, color, 0);
              canvas.restoreToCount(layer);
              removeCallbacks(tick);
              if (color == COLORS.length || (o > 0 && oc == COLORS.length)) postDelayed(tick, 33);
            }
            private void shapes(Canvas c, SharedPreferences p, int color, float o) {
              float d = getResources().getDisplayMetrics().density, x = getWidth() / 2f, y = getHeight() / 2f;
              float r = get(p, "size") * d / 2, w = get(p, "width") * d, g = get(p, "gap") * d;
              int mask = get(p, "mask");
              boolean rainbow = color == COLORS.length;
              long t = SystemClock.uptimeMillis();
              paint.setShader(null);
              paint.setColor(rainbow ? Color.BLACK : COLORS[color]);
              if (rainbow) {
                SweepGradient s = new SweepGradient(x, y, RAINBOW, null);
                Matrix m = new Matrix();
                m.setRotate((t / 4) % 360, x, y);
                s.setLocalMatrix(m);
                paint.setShader(s);
              }
              paint.setStyle(Paint.Style.STROKE);
              paint.setStrokeWidth(w + 2 * o);
              if ((mask & 2) != 0) c.drawRect(x - r, y - r, x + r, y + r, paint);
              if ((mask & 4) != 0) c.drawCircle(x, y, r, paint);
              paint.setStyle(Paint.Style.FILL);
              if ((mask & 8) != 0) {
                float a = g - o, b = g + r + o, h = w / 2 + o;
                c.drawRect(x + a, y - h, x + b, y + h, paint);
                c.drawRect(x - b, y - h, x - a, y + h, paint);
                c.drawRect(x - h, y + a, x + h, y + b, paint);
                c.drawRect(x - h, y - b, x + h, y - a, paint);
              }
              if ((mask & 1) != 0) {
                if (rainbow) {
                  paint.setShader(null);
                  paint.setColor(Color.HSVToColor(new float[]{(t / 6) % 360, 1, 1}));
                }
                c.drawCircle(x, y, get(p, "dot") * d + o, paint);
              }
            }
          }
          EOF
      - run: gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with: {name: pricel, path: build/outputs/apk/debug/*.apk}
