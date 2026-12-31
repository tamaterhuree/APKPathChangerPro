# APK Path Changer Pro: all source files

## Files

- `APKPathChangerPro/.gitignore`
- `APKPathChangerPro/README.md`
- `APKPathChangerPro/adapter-sdk/build.gradle.kts`
- `APKPathChangerPro/adapter-sdk/src/main/AndroidManifest.xml`
- `APKPathChangerPro/adapter-sdk/src/main/java/com/apkpathchanger/sdk/GameStorage.kt`
- `APKPathChangerPro/app/build.gradle.kts`
- `APKPathChangerPro/app/src/main/AndroidManifest.xml`
- `APKPathChangerPro/app/src/main/assets/adapters.json`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/core/ApkScanner.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/core/PathRules.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/core/ZipRewriter.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/engine/ApkAnalyzer.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/engine/ApkBuilder.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/engine/PathAdapter.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/files/Library.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/ui/FileManagerActivity.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/ui/InstalledGamesActivity.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/ui/MainActivity.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/ui/SettingsActivity.kt`
- `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/ui/Ui.kt`
- `APKPathChangerPro/app/src/main/res/drawable/banner.xml`
- `APKPathChangerPro/app/src/main/res/drawable/button.xml`
- `APKPathChangerPro/app/src/main/res/drawable/ic_launcher.xml`
- `APKPathChangerPro/app/src/main/res/layout/activity_main.xml`
- `APKPathChangerPro/app/src/main/res/values/colors.xml`
- `APKPathChangerPro/app/src/main/res/values/strings.xml`
- `APKPathChangerPro/app/src/main/res/values/styles.xml`
- `APKPathChangerPro/app/src/main/res/xml/file_paths.xml`
- `APKPathChangerPro/app/src/test/java/com/apkpathchanger/pro/CoreTest.kt`
- `APKPathChangerPro/build.gradle.kts`
- `APKPathChangerPro/gradle.properties`
- `APKPathChangerPro/gradle/wrapper/gradle-wrapper.jar`
- `APKPathChangerPro/gradle/wrapper/gradle-wrapper.properties`
- `APKPathChangerPro/gradlew`
- `APKPathChangerPro/gradlew.bat`
- `APKPathChangerPro/samplegame/build.gradle.kts`
- `APKPathChangerPro/samplegame/src/main/AndroidManifest.xml`
- `APKPathChangerPro/samplegame/src/main/assets/pathchanger.json`
- `APKPathChangerPro/samplegame/src/main/java/com/example/samplegame/MainActivity.kt`
- `APKPathChangerPro/settings.gradle.kts`

## `APKPathChangerPro/.gitignore`

```
.gradle/
build/
local.properties
.idea/
```

## `APKPathChangerPro/adapter-sdk/build.gradle.kts`

```
plugins {
    id("com.android.library")
    id("org.jetbrains.kotlin.android")
}
android {
    namespace = "com.apkpathchanger.sdk"
    compileSdk = 34
    defaultConfig { minSdk = 29 }
    compileOptions { sourceCompatibility = JavaVersion.VERSION_17; targetCompatibility = JavaVersion.VERSION_17 }
    kotlinOptions { jvmTarget = "17" }
}
```

## `APKPathChangerPro/adapter-sdk/src/main/AndroidManifest.xml`

```
<manifest />
```

## `APKPathChangerPro/adapter-sdk/src/main/java/com/apkpathchanger/sdk/GameStorage.kt`

```
package com.apkpathchanger.sdk

import android.Manifest
import android.content.Context
import android.content.pm.PackageManager
import android.os.Build
import android.os.Environment
import org.json.JSONObject
import java.io.File

/**
 * For games you have the source of. Ship assets/pathchanger.json: {"schema":1,"customRoot":""}
 * and load files only from obbDir / dataDir. There is deliberately no silent fallback.
 */
class GameStorage(private val context: Context) {
    val customRoot: String = JSONObject(
        context.assets.open("pathchanger.json").bufferedReader().use { it.readText() }
    ).getString("customRoot").also {
        require(!it.startsWith("/") && ".." !in it.split('/')) { "Unsafe storage path" }
    }

    val isCustom get() = customRoot.isNotEmpty()

    @Suppress("DEPRECATION")
    private fun base() = File(Environment.getExternalStorageDirectory(), customRoot)

    val obbDir: File get() = if (isCustom) File(base(), "OBB") else context.obbDir
    val dataDir: File get() = if (isCustom) File(base(), "Data") else context.getExternalFilesDir(null)!!

    fun hasAccess(): Boolean = when {
        !isCustom -> true
        Build.VERSION.SDK_INT >= 30 -> Environment.isExternalStorageManager()
        else -> context.checkSelfPermission(Manifest.permission.READ_EXTERNAL_STORAGE) == PackageManager.PERMISSION_GRANTED
    }
}
```

## `APKPathChangerPro/app/build.gradle.kts`

```
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}
android {
    namespace = "com.apkpathchanger.pro"
    compileSdk = 34
    defaultConfig {
        applicationId = "com.apkpathchanger.pro"
        minSdk = 29
        targetSdk = 32
        versionCode = 1
        versionName = "1.0"
    }
    compileOptions { sourceCompatibility = JavaVersion.VERSION_17; targetCompatibility = JavaVersion.VERSION_17 }
    kotlinOptions { jvmTarget = "17" }
    lint { disable += "ExpiredTargetSdkVersion" }
}
dependencies {
    implementation("androidx.core:core-ktx:1.13.1")
    implementation("androidx.activity:activity-ktx:1.9.0")
    implementation("androidx.documentfile:documentfile:1.0.1")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.3")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")
    implementation("com.android.tools.build:apksig:8.5.2")
    testImplementation("junit:junit:4.13.2")
}
```

## `APKPathChangerPro/app/src/main/AndroidManifest.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
    <uses-feature android:name="android.hardware.touchscreen" android:required="false" />
    <uses-feature android:name="android.software.leanback" android:required="false" />

    <!-- Lets "Installed Games" see launchable apps on Android 11+. -->
    <queries>
        <intent>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent>
        <intent>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
        </intent>
    </queries>

    <application
        android:allowBackup="false"
        android:label="@string/app_name"
        android:icon="@drawable/ic_launcher"
        android:banner="@drawable/banner"
        android:theme="@style/AppTheme">

        <activity
            android:name=".ui.MainActivity"
            android:exported="true"
            android:configChanges="orientation|screenSize|screenLayout|smallestScreenSize|keyboard|keyboardHidden|navigation|uiMode">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
                <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
            </intent-filter>
            <!-- "Open with" from a TV file manager, for boxes with no system file picker. -->
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <data android:scheme="content" android:mimeType="application/vnd.android.package-archive" />
            </intent-filter>
        </activity>
        <activity android:name=".ui.FileManagerActivity" android:configChanges="orientation|screenSize|keyboard|keyboardHidden|navigation" />
        <activity android:name=".ui.InstalledGamesActivity" android:configChanges="orientation|screenSize|keyboard|keyboardHidden|navigation" />
        <activity android:name=".ui.SettingsActivity" android:configChanges="orientation|screenSize|keyboard|keyboardHidden|navigation" />

        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="${applicationId}.files"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data android:name="android.support.FILE_PROVIDER_PATHS" android:resource="@xml/file_paths" />
        </provider>
    </application>
</manifest>
```

## `APKPathChangerPro/app/src/main/assets/adapters.json`

```
[]
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/core/ApkScanner.kt`

```
package com.apkpathchanger.pro.core

import java.io.File
import java.io.InputStream
import java.util.zip.ZipFile

data class ScanResult(
    val abis: Set<String>,
    val engine: String,
    val references: Map<String, List<String>>,
)

/** Static string scan. A hit means "referenced", not "used at runtime"; obfuscated code can be missed. */
object ApkScanner {
    private val markers = listOf(
        "getObbDir", "getObbDirs", "/Android/obb", "Android/obb", "APKExpansion", ".obb",
        "OnObbStateChangeListener", "getExternalFilesDir", "Android/data", "getExternalStorageDirectory",
    )

    fun scan(apk: File): ScanResult = ZipFile(apk).use { zip ->
        val abis = sortedSetOf<String>()
        val libs = mutableSetOf<String>()
        val refs = linkedMapOf<String, MutableList<String>>()
        for (e in zip.entries()) {
            val parts = e.name.split('/')
            if (parts.size == 3 && parts[0] == "lib" && parts[2].endsWith(".so")) {
                abis += parts[1]; libs += parts[2]
            }
            val code = (parts.size == 1 && e.name.endsWith(".dex")) || (parts[0] == "lib" && e.name.endsWith(".so"))
            if (code) zip.getInputStream(e).use { input ->
                find(input, markers).forEach { refs.getOrPut(it) { mutableListOf() }.add(e.name) }
            }
        }
        val engine = when {
            "libunity.so" in libs -> "Unity"
            "libUE4.so" in libs || "libUnreal.so" in libs -> "Unreal"
            libs.any { it.startsWith("libcocos") } -> "Cocos"
            libs.isNotEmpty() -> "Native / unknown"
            else -> "Java/Kotlin / unknown"
        }
        ScanResult(abis, engine, refs)
    }

    fun find(input: InputStream, needles: List<String>): Set<String> {
        val found = mutableSetOf<String>()
        val overlap = needles.maxOf { it.length }
        val buf = ByteArray(65536 + overlap)
        var kept = 0
        while (found.size < needles.size) {
            val n = input.read(buf, kept, 65536)
            if (n < 0) break
            val total = kept + n
            val text = String(buf, 0, total, Charsets.ISO_8859_1)
            needles.filterTo(found) { it in text }
            kept = minOf(overlap, total)
            System.arraycopy(buf, total - kept, buf, 0, kept)
        }
        return found
    }
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/core/PathRules.kt`

```
package com.apkpathchanger.pro.core

object PathRules {
    const val ROOT = "Android Game Name"

    fun safeName(raw: String): String {
        val cleaned = raw.replace(Regex("[\\\\/:*?\"<>|\\p{Cntrl}]"), " ")
            .replace(Regex("\\s+"), " ").trim().trim('.').take(80).trim()
        return cleaned.ifEmpty { "Other Games" }
    }

    fun expectedObb(name: String, packageName: String, versionCode: Long): Boolean {
        val m = Regex("(main|patch)\\.(\\d+)\\.(.+)\\.obb").matchEntire(name) ?: return false
        val v = m.groupValues[2].toLongOrNull() ?: return false
        // Expansion files may legitimately carry an older versionCode.
        return m.groupValues[3] == packageName && v <= versionCode
    }
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/core/ZipRewriter.kt`

```
package com.apkpathchanger.pro.core

import java.io.File
import java.io.FilterOutputStream
import java.io.OutputStream
import java.util.zip.CRC32
import java.util.zip.ZipEntry
import java.util.zip.ZipFile
import java.util.zip.ZipOutputStream

/**
 * Copies an APK, replacing selected existing entries, dropping the old v1 signature,
 * and keeping uncompressed entries aligned (16 KiB for native libs, 4 bytes otherwise).
 */
object ZipRewriter {
    private class Counter(out: OutputStream) : FilterOutputStream(out) {
        var count = 0L
        override fun write(b: Int) { out.write(b); count++ }
        override fun write(b: ByteArray, off: Int, len: Int) { out.write(b, off, len); count += len }
    }

    private val signatureFile = Regex("META-INF/([^/]+\\.(SF|RSA|DSA|EC)|MANIFEST\\.MF)", RegexOption.IGNORE_CASE)

    fun rewrite(input: File, output: File, replacements: Map<String, ByteArray>) {
        ZipFile(input).use { zip ->
            val missing = replacements.keys.filter { zip.getEntry(it) == null }
            require(missing.isEmpty()) { "Entries not found in APK: $missing" }
            val counter = Counter(output.outputStream().buffered())
            ZipOutputStream(counter).use { out ->
                for (src in zip.entries()) {
                    if (signatureFile.matches(src.name)) continue
                    val data = replacements[src.name]
                    val entry = ZipEntry(src.name)
                    entry.time = 1_600_000_000_000L
                    entry.method = src.method
                    if (src.method == ZipEntry.STORED) {
                        val size = data?.size?.toLong() ?: src.size
                        entry.size = size
                        entry.compressedSize = size
                        entry.crc = if (data != null) CRC32().apply { update(data) }.value else src.crc
                        val align = if (src.name.endsWith(".so")) 16384 else 4
                        entry.extra = padding(counter.count + 30 + src.name.toByteArray().size, align)
                    }
                    out.putNextEntry(entry)
                    if (data != null) out.write(data) else zip.getInputStream(src).use { it.copyTo(out) }
                    out.closeEntry()
                }
            }
        }
    }

    /** Extra field using the Android alignment id 0xd935: id, size, alignment, zero fill. */
    private fun padding(base: Long, align: Int): ByteArray {
        var length = 6
        while ((base + length) % align != 0L) length++
        val extra = ByteArray(length)
        extra[0] = 0x35; extra[1] = 0xd9.toByte()
        val body = length - 4
        extra[2] = body.toByte(); extra[3] = (body shr 8).toByte()
        extra[4] = align.toByte(); extra[5] = (align shr 8).toByte()
        return extra
    }
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/engine/ApkAnalyzer.kt`

```
package com.apkpathchanger.pro.engine

import android.content.Context
import android.content.pm.PackageManager
import android.os.Build
import com.apkpathchanger.pro.core.ApkScanner
import com.apkpathchanger.pro.core.ScanResult
import java.io.File

data class Analysis(
    val packageName: String,
    val label: String,
    val versionName: String,
    val versionCode: Long,
    val minSdk: Int,
    val targetSdk: Int,
    val permissions: List<String>,
    val splitRequired: Boolean,
    val scan: ScanResult,
) {
    val obbReferenced get() = scan.references.keys.any { it.contains("obb", true) || it == "APKExpansion" || it.contains("Obb") }

    fun report(): String = buildString {
        appendLine("$label\nPackage: $packageName\nVersion: $versionName ($versionCode)")
        appendLine("Minimum Android API: $minSdk   Target: $targetSdk")
        appendLine("This device API: ${Build.VERSION.SDK_INT}")
        appendLine("CPU: ${scan.abis.ifEmpty { setOf("no native libraries (any CPU)") }.joinToString()}")
        if (scan.abis.isNotEmpty() && scan.abis.none { it in Build.SUPPORTED_ABIS })
            appendLine("WARNING: none of these architectures run on this device.")
        appendLine("Engine: ${scan.engine}")
        appendLine("OBB: " + if (obbReferenced) "referenced in code (may be required)" else "no reference found (not proof it is unused)")
        scan.references.forEach { (marker, files) -> appendLine("  $marker → ${files.take(3).joinToString()}") }
        if (splitRequired) appendLine("WARNING: split APK. A single base APK cannot be rebuilt into an installable game.")
    }
}

object ApkAnalyzer {
    @Suppress("DEPRECATION")
    fun analyse(context: Context, apk: File): Analysis {
        val pm = context.packageManager
        val info = pm.getPackageArchiveInfo(apk.path, PackageManager.GET_META_DATA or PackageManager.GET_PERMISSIONS)
            ?: error("Android could not parse this file. It may be damaged, a split, an XAPK/APKS bundle, or too new.")
        val app = info.applicationInfo ?: error("APK has no application entry")
        app.sourceDir = apk.path
        app.publicSourceDir = apk.path
        val meta = app.metaData
        val split = meta != null && (meta.getBoolean("com.android.vending.splits.required", false) ||
            meta.containsKey("com.android.vending.splits"))
        return Analysis(
            info.packageName,
            pm.getApplicationLabel(app).toString(),
            info.versionName ?: "?",
            info.longVersionCode,
            app.minSdkVersion,
            app.targetSdkVersion,
            info.requestedPermissions?.toList().orEmpty(),
            split,
            ApkScanner.scan(apk),
        )
    }
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/engine/ApkBuilder.kt`

```
package com.apkpathchanger.pro.engine

import android.content.Context
import android.security.keystore.KeyGenParameterSpec
import android.security.keystore.KeyProperties
import com.android.apksig.ApkSigner
import com.android.apksig.ApkVerifier
import com.apkpathchanger.pro.core.ZipRewriter
import java.io.File
import java.security.KeyPairGenerator
import java.security.KeyStore
import java.security.PrivateKey
import java.security.cert.X509Certificate
import java.util.zip.ZipFile

object ApkBuilder {
    private const val ALIAS = "apk_path_changer_signing"

    private fun key(): Pair<PrivateKey, X509Certificate> {
        val store = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
        if (!store.containsAlias(ALIAS)) {
            val spec = KeyGenParameterSpec.Builder(ALIAS, KeyProperties.PURPOSE_SIGN)
                .setKeySize(2048)
                .setDigests(KeyProperties.DIGEST_SHA1, KeyProperties.DIGEST_SHA256, KeyProperties.DIGEST_SHA512)
                .setSignaturePaddings(KeyProperties.SIGNATURE_PADDING_RSA_PKCS1)
                .build()
            KeyPairGenerator.getInstance(KeyProperties.KEY_ALGORITHM_RSA, "AndroidKeyStore")
                .apply { initialize(spec) }.generateKeyPair()
        }
        return (store.getKey(ALIAS, null) as PrivateKey) to (store.getCertificate(ALIAS) as X509Certificate)
    }

    /** Rewrites, signs and checks. Throws rather than returning a partly verified APK. */
    fun build(context: Context, original: File, analysis: Analysis, plan: PathPlan): File {
        require(!analysis.splitRequired) { "Split APK games are not supported for rebuilding." }
        val dir = File(context.cacheDir, "built").apply { mkdirs() }
        check(dir.usableSpace > original.length() * 3) { "Not enough free space to rebuild this APK." }
        val unsigned = File(dir, "unsigned.tmp")
        val signed = File(dir, "${analysis.packageName}-${analysis.versionCode}-pathpatched.apk")
        try {
            ZipRewriter.rewrite(original, unsigned, plan.replacements)
            val (privateKey, cert) = key()
            val signer = ApkSigner.SignerConfig.Builder("CERT", privateKey, listOf(cert)).build()
            ApkSigner.Builder(listOf(signer))
                .setInputApk(unsigned).setOutputApk(signed)
                .setMinSdkVersion(analysis.minSdk)
                .setV1SigningEnabled(true).setV2SigningEnabled(true)
                .build().sign()

            val result = ApkVerifier.Builder(signed).setMinCheckedPlatformVersion(analysis.minSdk).build().verify()
            check(result.isVerified) { "Signature verification failed: ${result.errors.take(3)}" }
            ZipFile(signed).use { zip ->
                plan.replacements.forEach { (name, bytes) ->
                    val actual = zip.getInputStream(zip.getEntry(name)).use { it.readBytes() }
                    check(actual.contentEquals(bytes)) { "Patched entry $name does not match" }
                }
            }
            check(context.packageManager.getPackageArchiveInfo(signed.path, 0)?.packageName == analysis.packageName) {
                "Android cannot parse the rebuilt APK"
            }
            return signed
        } catch (t: Throwable) {
            signed.delete()
            throw t
        } finally {
            unsigned.delete()
        }
    }
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/engine/PathAdapter.kt`

```
package com.apkpathchanger.pro.engine

import android.content.Context
import org.json.JSONArray
import org.json.JSONObject
import java.io.File
import java.util.zip.ZipFile

/** A patch is a set of replacement APK entries. Adapters only edit data files the game is known to read. */
data class PathPlan(val adapter: String, val replacements: Map<String, ByteArray>, val key: String, val path: String)

interface PathAdapter {
    val name: String
    /** Returns null when this adapter does not apply to the game. */
    fun plan(analysis: Analysis, apk: File, path: String): PathPlan?
}

private fun ZipFile.json(entryName: String): JSONObject? {
    val e = getEntry(entryName) ?: return null
    require(e.size in 1..1_000_000) { "$entryName has an unexpected size" }
    return JSONObject(getInputStream(e).use { it.readBytes() }.toString(Charsets.UTF_8))
}

/** Games built with the bundled adapter-sdk declare assets/pathchanger.json. */
class DeclaredConfigAdapter : PathAdapter {
    override val name = "Declared storage config (adapter-sdk)"
    override fun plan(analysis: Analysis, apk: File, path: String): PathPlan? = ZipFile(apk).use { zip ->
        val json = zip.json(ENTRY) ?: return@use null
        if (json.optInt("schema") != 1 || !json.has("customRoot")) return@use null
        json.put("customRoot", path)
        PathPlan(name, mapOf(ENTRY to json.toString().toByteArray()), "customRoot", path)
    }
    companion object { const val ENTRY = "assets/pathchanger.json" }
}

/**
 * Game-specific rules from assets/adapters.json, for games you have verified and may legally modify:
 * [{"packageName":"…","versionCode":12,"asset":"assets/settings.json","key":"storageRoot"}]
 */
class RuleAdapter(private val context: Context) : PathAdapter {
    override val name = "Game-specific rule"
    override fun plan(analysis: Analysis, apk: File, path: String): PathPlan? {
        val rules = JSONArray(context.assets.open("adapters.json").bufferedReader().use { it.readText() })
        for (i in 0 until rules.length()) {
            val rule = rules.getJSONObject(i)
            if (rule.getString("packageName") != analysis.packageName ||
                rule.getLong("versionCode") != analysis.versionCode) continue
            val asset = rule.getString("asset")
            val key = rule.getString("key")
            ZipFile(apk).use { zip ->
                val json = zip.json(asset)
                if (json != null && json.has(key)) {
                    json.put(key, path)
                    return PathPlan(name, mapOf(asset to json.toString().toByteArray()), key, path)
                }
            }
        }
        return null
    }
}

object Adapters {
    fun plan(context: Context, analysis: Analysis, apk: File, path: String): PathPlan? =
        listOf(DeclaredConfigAdapter(), RuleAdapter(context)).firstNotNullOfOrNull { it.plan(analysis, apk, path) }

    fun unsupported(a: Analysis) = "UNSUPPORTED: no path adapter matches ${a.packageName} (${a.versionCode}).\n\n" +
        "This ${a.scan.engine} game chooses its OBB/Data folders in compiled code, so it will keep using " +
        "Android/obb and Android/data. Editing AndroidManifest.xml would not change that. " +
        "Nothing was modified.\n\nYou can still keep a backup of the APK, OBB and data in your game folder."
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/files/Library.kt`

```
package com.apkpathchanger.pro.files

import android.content.Context
import android.net.Uri
import android.provider.DocumentsContract
import androidx.documentfile.provider.DocumentFile
import com.apkpathchanger.pro.core.PathRules
import java.io.File
import java.io.InputStream
import java.io.OutputStream
import java.security.MessageDigest

/** File engine on DocumentFile, so SAF folders and app storage share one code path. Never overwrites. */
class Library(private val context: Context) {
    private val prefs = context.getSharedPreferences("settings", Context.MODE_PRIVATE)
    private val resolver get() = context.contentResolver

    var rootSetting: String?
        get() = prefs.getString("root", null)
        set(v) { prefs.edit().putString("root", v).apply() }

    fun root(): DocumentFile {
        val setting = rootSetting ?: error("Choose a storage folder first (Settings).")
        if (setting == APP_STORAGE) {
            val dir = File(context.getExternalFilesDir(null), PathRules.ROOT).apply { mkdirs() }
            return DocumentFile.fromFile(dir)
        }
        val tree = DocumentFile.fromTreeUri(context, Uri.parse(setting))
        check(tree != null && tree.canWrite()) { "Storage folder is no longer accessible. Choose it again in Settings." }
        return if (tree.name == PathRules.ROOT) tree else folder(tree, PathRules.ROOT)
    }

    /** True only when the library is <internal storage>/Android Game Name. */
    fun isStandardLocation(): Boolean {
        val s = rootSetting ?: return false
        if (s == APP_STORAGE) return false
        val id = DocumentsContract.getTreeDocumentId(Uri.parse(s))
        return id == "primary:${PathRules.ROOT}" || id == "primary:"
    }

    fun folder(parent: DocumentFile, name: String): DocumentFile {
        parent.findFile(name)?.let {
            check(it.isDirectory) { "A file named $name is in the way." }
            return it
        }
        return parent.createDirectory(name) ?: error("Could not create folder $name")
    }

    fun gameFolder(name: String): DocumentFile {
        val root = root()
        folder(root, "Other Games")
        val game = folder(root, PathRules.safeName(name))
        listOf("APK", "OBB", "Data").forEach { folder(game, it) }
        return game
    }

    fun sha256(input: InputStream, output: OutputStream? = null): String {
        val digest = MessageDigest.getInstance("SHA-256")
        val buf = ByteArray(128 * 1024)
        while (true) {
            val n = input.read(buf)
            if (n < 0) break
            digest.update(buf, 0, n)
            output?.write(buf, 0, n)
        }
        output?.flush()
        return digest.digest().joinToString("") { "%02x".format(it) }
    }

    fun hash(uri: Uri): String = resolver.openInputStream(uri)?.use { sha256(it) } ?: error("Cannot read file")

    fun displayName(uri: Uri): String {
        if (uri.scheme == "file") return File(uri.path!!).name
        resolver.query(uri, arrayOf(android.provider.OpenableColumns.DISPLAY_NAME), null, null, null)?.use {
            if (it.moveToFirst()) return it.getString(0)
        }
        return uri.lastPathSegment ?: "file"
    }

    /** Copies and re-reads the result to verify it. Fails if the name already exists. */
    fun copy(source: Uri, dir: DocumentFile, name: String): String {
        check(dir.findFile(name) == null) { "$name already exists. It was NOT overwritten." }
        val target = dir.createFile("application/octet-stream", name) ?: error("Could not create $name")
        try {
            check(target.name == name) { "Storage provider changed the file name to ${target.name}" }
            val written = resolver.openInputStream(source)?.use { input ->
                resolver.openOutputStream(target.uri, "w")?.use { sha256(input, it) }
            } ?: error("Cannot open source or destination")
            check(hash(target.uri) == written) { "Integrity check failed for $name" }
            return written
        } catch (t: Throwable) {
            target.delete() // only the partial file created just above
            throw t
        }
    }

    fun uniqueName(dir: DocumentFile, name: String): String {
        if (dir.findFile(name) == null) return name
        val stem = name.substringBeforeLast('.')
        val ext = name.substringAfterLast('.', "").let { if (it.isEmpty()) "" else ".$it" }
        return generateSequence(1) { it + 1 }.map { "$stem ($it)$ext" }.first { dir.findFile(it) == null }
    }

    /** Merges a folder or file into destination. Returns copied to skipped counts. */
    fun copyTree(source: DocumentFile, destination: DocumentFile): Pair<Int, Int> {
        val name = source.name ?: error("Unnamed source")
        if (source.isFile) {
            if (destination.findFile(name) != null) return 0 to 1
            copy(source.uri, destination, name)
            return 1 to 0
        }
        val target = folder(destination, name)
        return source.listFiles().fold(0 to 0) { total, child ->
            val r = copyTree(child, target)
            (total.first + r.first) to (total.second + r.second)
        }
    }

    fun isInside(child: Uri, parent: Uri): Boolean {
        val c = Uri.decode(child.toString())
        val p = Uri.decode(parent.toString()).trimEnd('/')
        return c == p || c.startsWith("$p/")
    }

    /** User-requested move: the source is removed only after every file was copied and verified. */
    fun move(source: DocumentFile, destination: DocumentFile): String {
        check(!isInside(destination.uri, source.uri)) { "Cannot move a folder into itself." }
        val (copied, skipped) = copyTree(source, destination)
        if (skipped > 0) return "Copied $copied, skipped $skipped existing. Source kept."
        check(source.delete()) { "Copied, but the source could not be removed." }
        return "Moved $copied file(s)."
    }

    fun size(file: DocumentFile): Long =
        if (file.isDirectory) file.listFiles().sumOf { size(it) } else file.length()

    private fun walk(dir: DocumentFile, prefix: String = ""): List<Pair<String, DocumentFile>> =
        dir.listFiles().flatMap {
            if (it.isDirectory) walk(it, "$prefix${it.name}/") else listOf("$prefix${it.name}" to it)
        }

    fun recordChecksums(dir: DocumentFile): String {
        val lines = walk(dir).filterNot { it.first.substringAfterLast('/').startsWith("checksums-") }
            .joinToString("\n") { (path, f) -> "${hash(f.uri)}  $path" }
        val name = uniqueName(dir, "checksums-${System.currentTimeMillis()}.txt")
        val file = dir.createFile("application/octet-stream", name) ?: error("Cannot write checksums")
        resolver.openOutputStream(file.uri, "w")!!.use { it.write(lines.toByteArray()) }
        return "Saved $name"
    }

    fun verifyChecksums(dir: DocumentFile): String {
        val record = dir.listFiles().filter { it.name?.startsWith("checksums-") == true }
            .maxByOrNull { it.name!! } ?: return "No checksum record in this folder. Record one first."
        val files = walk(dir).toMap()
        val problems = resolver.openInputStream(record.uri)!!.bufferedReader().use { r ->
            r.readLines().filter { it.length > 66 }.mapNotNull { line ->
                val path = line.substring(66)
                val f = files[path]
                when {
                    f == null -> "MISSING $path"
                    hash(f.uri) != line.substring(0, 64) -> "CHANGED $path"
                    else -> null
                }
            }
        }
        return if (problems.isEmpty()) "All recorded files match." else problems.joinToString("\n")
    }

    fun obbStatus(game: DocumentFile, packageName: String, versionCode: Long): String {
        val names = game.findFile("OBB")?.listFiles()?.mapNotNull { it.name }.orEmpty()
        val good = names.filter { PathRules.expectedObb(it, packageName, versionCode) }
        return if (good.none { it.startsWith("main.") })
            "MISSING OBB: no main.<version>.$packageName.obb in the OBB folder (only a problem if the game needs one)."
        else "OBB present: ${good.joinToString()}"
    }

    companion object { const val APP_STORAGE = "app" }
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/ui/FileManagerActivity.kt`

```
package com.apkpathchanger.pro.ui

import android.app.AlertDialog
import android.os.Bundle
import android.widget.*
import androidx.activity.ComponentActivity
import androidx.activity.OnBackPressedCallback
import androidx.documentfile.provider.DocumentFile
import com.apkpathchanger.pro.core.PathRules
import com.apkpathchanger.pro.files.Library

class FileManagerActivity : ComponentActivity() {
    private val library by lazy { Library(this) }
    private val stack = mutableListOf<DocumentFile>()
    private var items = listOf<Pair<DocumentFile, Long>>()
    private var clipboard: Pair<DocumentFile, Boolean>? = null // file, isMove
    private lateinit var header: TextView
    private lateinit var list: ListView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        header = TextView(this).apply { textSize = 18f; setPadding(24, 24, 24, 8) }
        list = ListView(this)
        val bar = LinearLayout(this)
        fun button(label: String, action: () -> Unit) = bar.addView(
            Button(this).apply { text = label; setOnClickListener { action() } },
            LinearLayout.LayoutParams(0, LinearLayout.LayoutParams.WRAP_CONTENT, 1f).apply { marginEnd = 8 },
        )
        button("Up") { up() }
        button("Paste") { paste() }
        button("Record checksums") { current()?.let { d -> task("Hashing", { library.recordChecksums(d) }) { message("Checksums", it); refresh() } } }
        button("Verify") { current()?.let { d -> task("Verifying", { library.verifyChecksums(d) }) { message("Integrity", it) } } }
        setContentView(LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            addView(header)
            addView(bar)
            addView(list, LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, 0, 1f))
        })
        list.setOnItemClickListener { _, _, i, _ -> open(items[i].first) }
        onBackPressedDispatcher.addCallback(this, object : OnBackPressedCallback(true) {
            override fun handleOnBackPressed() { if (stack.size > 1) up() else finish() }
        })
        task("Opening library", { library.root() }) { stack.add(it); refresh() }
    }

    private fun current() = stack.lastOrNull()
    private fun up() { if (stack.size > 1) { stack.removeAt(stack.lastIndex); refresh() } }

    private fun refresh() {
        val dir = current() ?: return
        task("Calculating sizes", {
            dir.listFiles().sortedWith(compareBy({ !it.isDirectory }, { it.name })).map { it to library.size(it) }
        }) { result ->
            items = result
            val path = stack.drop(1).joinToString("") { "/${it.name}" }
            header.text = "${PathRules.ROOT}$path — ${bytes(result.sumOf { it.second })}"
            list.adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1, result.map { (f, size) ->
                "${if (f.isDirectory) "📁" else "📄"} ${f.name}   ${bytes(size)}"
            })
        }
    }

    private fun open(file: DocumentFile) {
        val options = mutableListOf("Copy", "Move", "Rename")
        if (file.isDirectory) options.add(0, "Open")
        AlertDialog.Builder(this).setTitle(file.name).setItems(options.toTypedArray()) { _, i ->
            when (options[i]) {
                "Open" -> { stack.add(file); refresh() }
                "Copy" -> clipboard = file to false
                "Move" -> clipboard = file to true
                "Rename" -> ask("New name", file.name.orEmpty()) { rename(file, PathRules.safeName(it)) }
            }
            Unit
        }.show()
    }

    private fun rename(file: DocumentFile, name: String) {
        if (current()?.findFile(name) != null) return message("Not renamed", "$name already exists.")
        task("Renaming", { check(file.renameTo(name)) { "Rename is not supported here." } }) { refresh() }
    }

    private fun paste() {
        val (source, isMove) = clipboard ?: return message("Nothing to paste", "Choose Copy or Move on an item first.")
        val dir = current() ?: return
        val run = {
            task(if (isMove) "Moving" else "Copying", {
                check(!library.isInside(dir.uri, source.uri)) { "Cannot paste a folder into itself." }
                if (isMove) library.move(source, dir)
                else library.copyTree(source, dir).let { "Copied ${it.first}, skipped ${it.second} existing." }
            }) { clipboard = null; message("Done", it); refresh() }
        }
        if (isMove) confirm("Move ${source.name}?", "The source is removed after all copies are verified.") { run() } else run()
    }
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/ui/InstalledGamesActivity.kt`

```
package com.apkpathchanger.pro.ui

import android.content.Intent
import android.content.pm.ApplicationInfo
import android.net.Uri
import android.os.Bundle
import android.widget.*
import androidx.activity.ComponentActivity
import com.apkpathchanger.pro.core.PathRules
import java.io.File

class InstalledGamesActivity : ComponentActivity() {
    private var showAll = false
    private var apps = listOf<ApplicationInfo>()
    private lateinit var list: ListView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        list = ListView(this)
        val toggle = Button(this).apply {
            text = "Show all apps (many games are not tagged as games)"
            setOnClickListener { showAll = !showAll; load() }
        }
        setContentView(LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(24, 24, 24, 24)
            addView(toggle)
            addView(list, LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, 0, 1f))
        })
        list.setOnItemClickListener { _, _, i, _ -> details(apps[i]) }
        load()
    }

    private fun load() {
        task("Reading installed apps", {
            listOf(Intent.CATEGORY_LAUNCHER, Intent.CATEGORY_LEANBACK_LAUNCHER)
                .flatMap { packageManager.queryIntentActivities(Intent(Intent.ACTION_MAIN).addCategory(it), 0) }
                .map { it.activityInfo.applicationInfo }
                .distinctBy { it.packageName }
                .filter { showAll || it.category == ApplicationInfo.CATEGORY_GAME }
                .map { it to packageManager.getApplicationLabel(it).toString() }
                .sortedBy { it.second.lowercase() }
        }) { result ->
            apps = result.map { it.first }
            list.adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1,
                result.map { "${it.second}\n${it.first.packageName}" })
        }
    }

    private fun details(app: ApplicationInfo) {
        val splits = app.splitSourceDirs?.size ?: 0
        val label = PathRules.safeName(packageManager.getApplicationLabel(app).toString())
        if (splits > 0) return message(label, "Installed as split APKs ($splits splits). Rebuilding is unsupported.")
        confirm(label, "Load this game's APK for analysis? (${bytes(File(app.sourceDir).length())})") {
            startActivity(Intent(this, MainActivity::class.java)
                .setData(Uri.fromFile(File(app.sourceDir)))
                .addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP or Intent.FLAG_ACTIVITY_SINGLE_TOP))
            finish()
        }
    }
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/ui/MainActivity.kt`

```
package com.apkpathchanger.pro.ui

import android.content.Intent
import android.net.Uri
import android.os.Bundle
import android.widget.TextView
import androidx.activity.ComponentActivity
import androidx.activity.result.contract.ActivityResultContracts.*
import androidx.core.content.FileProvider
import androidx.documentfile.provider.DocumentFile
import com.apkpathchanger.pro.R
import com.apkpathchanger.pro.core.PathRules
import com.apkpathchanger.pro.engine.*
import com.apkpathchanger.pro.files.Library
import java.io.File

class MainActivity : ComponentActivity() {
    private lateinit var status: TextView
    private val library by lazy { Library(this) }
    private val selected by lazy { File(filesDir, "work/selected.apk") }
    private var analysis: Analysis? = null
    private var plan: PathPlan? = null
    private val prefs by lazy { getSharedPreferences("session", MODE_PRIVATE) }

    private val apkPicker = registerForActivityResult(OpenDocument()) { uri -> uri?.let(::load) }

    private val obbPicker = registerForActivityResult(OpenMultipleDocuments()) { uris ->
        if (uris.isNotEmpty()) withGame { a, name ->
            task("Importing and verifying OBB", {
                val game = library.gameFolder(name)
                val obb = library.folder(game, "OBB")
                val results = uris.map { uri ->
                    val file = library.displayName(uri)
                    if (!PathRules.expectedObb(file, a.packageName, a.versionCode))
                        "REJECTED $file: does not match ${a.packageName}"
                    else if (obb.findFile(file) != null) "SKIPPED $file: already exists"
                    else { library.copy(uri, obb, file); "Imported and verified $file" }
                }
                results.joinToString("\n") + "\n\n" + library.obbStatus(game, a.packageName, a.versionCode)
            }) { show(it) }
        }
    }

    private val dataPicker = registerForActivityResult(OpenDocumentTree()) { uri ->
        if (uri != null) withGame { _, name ->
            task("Importing data", {
                val source = DocumentFile.fromTreeUri(this, uri) ?: error("Cannot open folder")
                val data = library.folder(library.gameFolder(name), "Data")
                check(!library.isInside(data.uri, source.uri)) { "That folder contains the destination." }
                library.copyTree(source, data)
            }) { (copied, skipped) -> show("Data import: $copied copied and verified, $skipped existing files skipped.") }
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        status = findViewById(R.id.status)
        fun on(id: Int, action: () -> Unit) = findViewById<android.view.View>(id).setOnClickListener { action() }

        on(R.id.select_apk) { pick(apkPicker, arrayOf("application/vnd.android.package-archive", "application/octet-stream")) }
        on(R.id.analyse_apk) { analyse() }
        on(R.id.create_folder) { createFolder() }
        on(R.id.modify_apk) { modify() }
        on(R.id.import_obb) { withGame { _, _ -> pick(obbPicker, arrayOf("*/*")) } }
        on(R.id.import_data) {
            withGame { _, _ ->
                confirm("Import Data", "Choose a folder holding the game's data. Android 11+ does not allow picking Android/data or Android/obb.") {
                    pick(dataPicker, null)
                }
            }
        }
        on(R.id.build_apk) { build() }
        on(R.id.installed_games) { startActivity(Intent(this, InstalledGamesActivity::class.java)) }
        on(R.id.file_manager) { startActivity(Intent(this, FileManagerActivity::class.java)) }
        on(R.id.settings) { startActivity(Intent(this, SettingsActivity::class.java)) }
        findViewById<android.view.View>(R.id.select_apk).requestFocus()

        show("Welcome. Select an APK to begin.\n\nCustom paths work only for supported games. Most commercial games are not supported." +
            if (selected.exists()) "\n\nAn APK is already selected. Press Analyse APK." else "")
        if (savedInstanceState == null) handle(intent)
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        handle(intent)
    }

    private fun handle(intent: Intent) {
        intent.data?.let(::load)
    }

    private fun show(text: String) { status.text = text }

    private fun load(uri: Uri) {
        task("Copying APK", {
            selected.parentFile!!.mkdirs()
            val temp = File(filesDir, "work/incoming.tmp")
            contentResolver.openInputStream(uri)?.use { input ->
                temp.outputStream().use { input.copyTo(it) }
            } ?: error("Cannot read the selected file")
            check(temp.renameTo(selected)) { "Could not store the working copy" }
        }) {
            analysis = null
            plan = null
            prefs.edit().remove("game").apply()
            analyse()
        }
    }

    private fun analyse() {
        if (!selected.exists()) return show("Select an APK first.")
        task("Analysing", {
            val a = ApkAnalyzer.analyse(this, selected)
            // Dry run with a placeholder path; nothing is written.
            val adapter = if (a.splitRequired) null else
                runCatching { Adapters.plan(this, a, selected, PathRules.ROOT)?.adapter }.getOrNull()
            a to adapter
        }) { (a, adapter) ->
            analysis = a
            plan = null
            val verdict = if (adapter != null) "CUSTOM PATH: supported by $adapter"
                else "CUSTOM PATH: unsupported. The game will keep using Android/obb and Android/data."
            show("$verdict\n\n${a.report()}")
        }
    }

    private fun gameName(a: Analysis) = prefs.getString("game", null) ?: PathRules.safeName(a.label)

    private fun withGame(action: (Analysis, String) -> Unit) {
        val a = analysis ?: return show("Analyse an APK first.")
        if (library.rootSetting == null) return message("No storage folder", "Open Settings and choose a storage folder.")
        action(a, gameName(a))
    }

    private fun createFolder() = withGame { a, current ->
        ask("Game folder name", current) { typed ->
            val name = PathRules.safeName(typed)
            prefs.edit().putString("game", name).apply()
            plan = null
            task("Creating folders and backing up APK", {
                val game = library.gameFolder(name)
                backup(game, a) + "\n" + library.obbStatus(game, a.packageName, a.versionCode)
            }) { show("Folder ${PathRules.ROOT}/$name is ready (APK, OBB, Data).\n$it") }
        }
    }

    /** Keeps the untouched original. An identical backup is reused; nothing is replaced. */
    private fun backup(game: DocumentFile, a: Analysis): String {
        val dir = library.folder(game, "APK")
        val hash = selected.inputStream().use { library.sha256(it) }
        val name = "original-${a.packageName}-${a.versionCode}-${hash.take(8)}.apk"
        val existing = dir.findFile(name)
        if (existing != null) {
            check(library.hash(existing.uri) == hash) { "Existing backup $name is damaged. Rename it and retry." }
            return "Original backup already present: $name"
        }
        library.copy(Uri.fromFile(selected), dir, name)
        return "Original backed up and verified: $name"
    }

    private fun modify() = withGame { a, name ->
        val path = "${PathRules.ROOT}/$name"
        task("Checking compatibility", { Adapters.plan(this, a, selected, path) }) { found ->
            plan = found
            if (found == null) {
                show(Adapters.unsupported(a))
            } else {
                val warnings = buildString {
                    if (!library.isStandardLocation())
                        appendLine("WARNING: your library is not <internal storage>/${PathRules.ROOT}. The game will look there, not in your selected folder.")
                    if (a.permissions.none { it.endsWith("EXTERNAL_STORAGE") })
                        appendLine("WARNING: the game requests no storage permission and will probably fail to read this path.")
                    if (a.splitRequired) appendLine("WARNING: split APK, cannot be built.")
                }
                show("Supported by: ${found.adapter}\nPrepared: ${found.key} = ${found.path}\n$warnings\nNothing is modified yet. Press Build APK.")
            }
        }
    }

    private fun build() = withGame { a, name ->
        val p = plan ?: return@withGame show("Press Modify Supported APK first. Only supported games can be built.")
        confirm(
            "New signature",
            "The rebuilt APK is signed with this app's own key, not the publisher's. It cannot update the installed game. " +
                "Uninstalling the original deletes its saves and OBB/data: back them up first. Online login, purchases and integrity checks may stop working. " +
                "Only modify games you are allowed to modify.",
        ) {
            task("Rebuilding, signing and verifying", {
                val game = library.gameFolder(name)
                backup(game, a)
                val apk = ApkBuilder.build(this, selected, a, p)
                val dir = library.folder(game, "APK")
                val target = library.uniqueName(dir, apk.name)
                library.copy(Uri.fromFile(apk), dir, target)
                apk to target
            }) { (apk, target) ->
                show("Built $target\nConfig value and signature verified.\n\nNOT verified: that the game really reads ${p.path} at runtime. " +
                    "Install it, grant storage access and check. Copy files into the OBB and Data folders first.")
                confirm("Install now?", "Android will ask for your approval.") { install(apk) }
            }
        }
    }

    private fun install(apk: File) {
        val uri = FileProvider.getUriForFile(this, "$packageName.files", apk)
        try {
            startActivity(Intent(Intent.ACTION_VIEW)
                .setDataAndType(uri, "application/vnd.android.package-archive")
                .addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION))
        } catch (e: Exception) {
            message("Cannot open installer", "Install the APK from your game folder with a file manager.")
        }
    }
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/ui/SettingsActivity.kt`

```
package com.apkpathchanger.pro.ui

import android.content.Intent
import android.os.Bundle
import android.widget.*
import androidx.activity.ComponentActivity
import androidx.activity.result.contract.ActivityResultContracts.OpenDocumentTree
import com.apkpathchanger.pro.core.PathRules
import com.apkpathchanger.pro.files.Library

class SettingsActivity : ComponentActivity() {
    private val library by lazy { Library(this) }
    private lateinit var info: TextView

    private val tree = registerForActivityResult(OpenDocumentTree()) { uri ->
        if (uri != null) {
            contentResolver.takePersistableUriPermission(uri,
                Intent.FLAG_GRANT_READ_URI_PERMISSION or Intent.FLAG_GRANT_WRITE_URI_PERMISSION)
            library.rootSetting = uri.toString()
            update()
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        info = TextView(this).apply { textSize = 16f; setPadding(0, 0, 0, 24) }
        val choose = Button(this).apply {
            text = "Choose storage folder"
            setOnClickListener {
                confirm("Storage folder", "In the picker, open Internal storage, create a folder named \"${PathRules.ROOT}\", then choose 'Use this folder'. Android 11+ does not allow choosing the storage root itself.") {
                    pick(tree, null)
                }
            }
        }
        val app = Button(this).apply {
            text = "Use app storage (no file picker needed)"
            setOnClickListener {
                confirm("App storage", "Files go in this app's own folder. Uninstalling this app DELETES them, and modified games cannot read them.") {
                    library.rootSetting = Library.APP_STORAGE
                    update()
                }
            }
        }
        setContentView(ScrollView(this).apply {
            addView(LinearLayout(this@SettingsActivity).apply {
                orientation = LinearLayout.VERTICAL
                setPadding(48, 48, 48, 48)
                addView(info); addView(choose); addView(app)
            })
        })
        update()
    }

    private fun update() {
        val s = library.rootSetting
        info.text = "Current library: " + when {
            s == null -> "not chosen"
            s == Library.APP_STORAGE -> "app storage"
            else -> android.net.Uri.decode(s.substringAfterLast('/'))
        } + "\n\nRebuilt APKs are signed with a key kept on this device. Uninstalling this app destroys that key."
    }
}
```

## `APKPathChangerPro/app/src/main/java/com/apkpathchanger/pro/ui/Ui.kt`

```
package com.apkpathchanger.pro.ui

import android.app.AlertDialog
import android.content.ActivityNotFoundException
import android.text.format.Formatter
import android.widget.EditText
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.result.ActivityResultLauncher
import androidx.lifecycle.lifecycleScope
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext

fun ComponentActivity.message(title: String, text: String) {
    AlertDialog.Builder(this).setTitle(title).setMessage(text).setPositiveButton("OK", null).show()
}

fun ComponentActivity.confirm(title: String, text: String, action: () -> Unit) {
    AlertDialog.Builder(this).setTitle(title).setMessage(text)
        .setPositiveButton("Continue") { _, _ -> action() }
        .setNegativeButton("Cancel", null).show()
}

fun ComponentActivity.ask(title: String, initial: String, action: (String) -> Unit) {
    val input = EditText(this).apply { setText(initial); setSingleLine() }
    AlertDialog.Builder(this).setTitle(title).setView(input)
        .setPositiveButton("OK") { _, _ -> action(input.text.toString()) }
        .setNegativeButton("Cancel", null).show()
}

/** Runs file work off the main thread behind a modal dialog, so two jobs cannot overlap. */
fun <T> ComponentActivity.task(label: String, work: () -> T, done: (T) -> Unit) {
    val dialog = AlertDialog.Builder(this).setMessage("$label…").setCancelable(false).show()
    lifecycleScope.launch {
        try {
            val result = withContext(Dispatchers.IO) { work() }
            dialog.dismiss()
            done(result)
        } catch (e: CancellationException) {
            throw e
        } catch (e: Throwable) {
            dialog.dismiss()
            message("Failed", e.message ?: e.javaClass.simpleName)
        }
    }
}

fun <I> ComponentActivity.pick(launcher: ActivityResultLauncher<I>, input: I) {
    try {
        launcher.launch(input)
    } catch (e: ActivityNotFoundException) {
        Toast.makeText(this, "This box has no system file picker. See Settings and the README.", Toast.LENGTH_LONG).show()
    }
}

fun ComponentActivity.bytes(n: Long): String = Formatter.formatFileSize(this, n)
```

## `APKPathChangerPro/app/src/main/res/drawable/banner.xml`

```
<vector xmlns:android="http://schemas.android.com/apk/res/android" android:width="320dp" android:height="180dp" android:viewportWidth="320" android:viewportHeight="180">
    <path android:fillColor="#1565C0" android:pathData="M0,0h320v180h-320z"/>
    <path android:fillColor="#00E5FF" android:pathData="M100,50h45l15,17h60v63h-120z"/>
    <path android:fillColor="#0A1228" android:pathData="M135,90h30v-14l32,23l-32,23v-14h-30z"/>
</vector>
```

## `APKPathChangerPro/app/src/main/res/drawable/button.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_focused="true">
        <shape><solid android:color="@color/blue_focus"/><stroke android:width="3dp" android:color="@color/accent"/><corners android:radius="10dp"/></shape>
    </item>
    <item android:state_pressed="true">
        <shape><solid android:color="@color/blue_focus"/><corners android:radius="10dp"/></shape>
    </item>
    <item android:state_hovered="true">
        <shape><solid android:color="@color/blue_focus"/><corners android:radius="10dp"/></shape>
    </item>
    <item>
        <shape><solid android:color="@color/blue"/><corners android:radius="10dp"/></shape>
    </item>
</selector>
```

## `APKPathChangerPro/app/src/main/res/drawable/ic_launcher.xml`

```
<vector xmlns:android="http://schemas.android.com/apk/res/android" android:width="108dp" android:height="108dp" android:viewportWidth="108" android:viewportHeight="108">
    <path android:fillColor="#1565C0" android:pathData="M0,0h108v108h-108z"/>
    <path android:fillColor="#00E5FF" android:pathData="M22,32h24l8,9h32v38h-64z"/>
    <path android:fillColor="#0A1228" android:pathData="M42,55h16v-8l18,13l-18,13v-8h-16z"/>
</vector>
```

## `APKPathChangerPro/app/src/main/res/layout/activity_main.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="horizontal"
    android:padding="24dp">

    <ScrollView
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:layout_weight="2">
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:padding="4dp">
            <Button android:id="@+id/select_apk" style="@style/BigButton" android:text="@string/select_apk" />
            <Button android:id="@+id/analyse_apk" style="@style/BigButton" android:text="@string/analyse_apk" />
            <Button android:id="@+id/create_folder" style="@style/BigButton" android:text="@string/create_folder" />
            <Button android:id="@+id/modify_apk" style="@style/BigButton" android:text="@string/modify_apk" />
            <Button android:id="@+id/import_obb" style="@style/BigButton" android:text="@string/import_obb" />
            <Button android:id="@+id/import_data" style="@style/BigButton" android:text="@string/import_data" />
            <Button android:id="@+id/build_apk" style="@style/BigButton" android:text="@string/build_apk" />
            <Button android:id="@+id/installed_games" style="@style/BigButton" android:text="@string/installed_games" />
            <Button android:id="@+id/file_manager" style="@style/BigButton" android:text="@string/file_manager" />
            <Button android:id="@+id/settings" style="@style/BigButton" android:text="@string/settings" />
        </LinearLayout>
    </ScrollView>

    <ScrollView
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:layout_weight="3"
        android:layout_marginStart="16dp"
        android:background="@color/panel"
        android:focusable="true">
        <TextView
            android:id="@+id/status"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="16dp"
            android:textSize="16sp"
            android:textColor="@color/text" />
    </ScrollView>
</LinearLayout>
```

## `APKPathChangerPro/app/src/main/res/values/colors.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="bg">#0A1228</color>
    <color name="panel">#111D3D</color>
    <color name="blue">#1565C0</color>
    <color name="blue_focus">#2196F3</color>
    <color name="accent">#00E5FF</color>
    <color name="text">#EAF2FF</color>
</resources>
```

## `APKPathChangerPro/app/src/main/res/values/strings.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">APK Path Changer Pro</string>
    <string name="select_apk">Select APK</string>
    <string name="analyse_apk">Analyse APK</string>
    <string name="create_folder">Create Game Folder</string>
    <string name="modify_apk">Modify Supported APK</string>
    <string name="import_obb">Import OBB</string>
    <string name="import_data">Import Data</string>
    <string name="build_apk">Build APK</string>
    <string name="installed_games">Installed Games</string>
    <string name="file_manager">File Manager</string>
    <string name="settings">Settings</string>
</resources>
```

## `APKPathChangerPro/app/src/main/res/values/styles.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="AppTheme" parent="android:Theme.Material.NoActionBar">
        <item name="android:windowBackground">@color/bg</item>
        <item name="android:colorAccent">@color/accent</item>
        <item name="android:textColorPrimary">@color/text</item>
        <item name="android:buttonStyle">@style/BigButton</item>
    </style>
    <style name="BigButton" parent="android:Widget.Material.Button">
        <item name="android:layout_width">match_parent</item>
        <item name="android:layout_height">wrap_content</item>
        <item name="android:layout_marginBottom">8dp</item>
        <item name="android:minHeight">56dp</item>
        <item name="android:textSize">18sp</item>
        <item name="android:textColor">@color/text</item>
        <item name="android:textAllCaps">false</item>
        <item name="android:background">@drawable/button</item>
    </style>
</resources>
```

## `APKPathChangerPro/app/src/main/res/xml/file_paths.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <cache-path name="built" path="built/" />
</paths>
```

## `APKPathChangerPro/app/src/test/java/com/apkpathchanger/pro/CoreTest.kt`

```
package com.apkpathchanger.pro

import com.apkpathchanger.pro.core.*
import org.junit.Assert.*
import org.junit.Test
import java.io.ByteArrayInputStream
import java.io.File
import java.util.zip.*

class CoreTest {
    private fun stored(out: ZipOutputStream, name: String, data: ByteArray) {
        val e = ZipEntry(name)
        e.method = ZipEntry.STORED
        e.size = data.size.toLong()
        e.compressedSize = e.size
        e.crc = CRC32().apply { update(data) }.value
        out.putNextEntry(e); out.write(data); out.closeEntry()
    }

    private fun dataOffset(f: File, data: ByteArray): Int =
        String(f.readBytes(), Charsets.ISO_8859_1).indexOf(String(data, Charsets.ISO_8859_1))

    @Test fun rewriteReplacesDropsSignatureAndAligns() {
        val input = File.createTempFile("input", ".apk")
        val output = File.createTempFile("output", ".apk")
        ZipOutputStream(input.outputStream()).use {
            it.putNextEntry(ZipEntry("classes.dex")); it.write(ByteArray(5000) { 7 }); it.closeEntry()
            stored(it, "resources.arsc", ByteArray(101) { 1 })
            stored(it, "lib/arm64-v8a/libgame.so", ByteArray(333) { 2 })
            stored(it, "assets/pathchanger.json", "old".toByteArray())
            stored(it, "META-INF/CERT.SF", "sig".toByteArray())
        }
        ZipRewriter.rewrite(input, output, mapOf("assets/pathchanger.json" to "new value".toByteArray()))
        assertEquals(0, dataOffset(output, ByteArray(101) { 1 }) % 4)
        assertEquals(0, dataOffset(output, ByteArray(333) { 2 }) % 16384)
        ZipFile(output).use { z ->
            assertNull(z.getEntry("META-INF/CERT.SF"))
            assertEquals("new value", z.getInputStream(z.getEntry("assets/pathchanger.json")).readBytes().decodeToString())
            assertEquals(333, z.getInputStream(z.getEntry("lib/arm64-v8a/libgame.so")).readBytes().size)
        }
    }

    @Test(expected = IllegalArgumentException::class) fun rewriteRefusesUnknownEntry() {
        val input = File.createTempFile("input", ".apk")
        ZipOutputStream(input.outputStream()).use { stored(it, "a", byteArrayOf(1)) }
        ZipRewriter.rewrite(input, File.createTempFile("output", ".apk"), mapOf("missing" to byteArrayOf()))
    }

    @Test fun findsMarkerAcrossBuffers() {
        val data = ByteArray(65530) + "getObbDir".toByteArray() + ByteArray(10)
        assertEquals(setOf("getObbDir"), ApkScanner.find(ByteArrayInputStream(data), listOf("getObbDir", "absent")))
    }

    @Test fun names() {
        assertEquals("a b", PathRules.safeName("../a/b"))
        assertEquals("Other Games", PathRules.safeName(".."))
        assertTrue(PathRules.expectedObb("main.3.com.x.obb", "com.x", 5))
        assertFalse(PathRules.expectedObb("main.9.com.x.obb", "com.x", 5))
        assertFalse(PathRules.expectedObb("main.3.com.y.obb", "com.x", 5))
    }
}
```

## `APKPathChangerPro/build.gradle.kts`

```
plugins {
    id("com.android.application") version "8.5.2" apply false
    id("com.android.library") version "8.5.2" apply false
    id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}
```

## `APKPathChangerPro/gradle.properties`

```
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.suppressUnsupportedCompileSdk=34
```

## `APKPathChangerPro/gradle/wrapper/gradle-wrapper.properties`

```
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.7-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

## `APKPathChangerPro/gradlew`

```
#!/bin/sh

#
# Copyright © 2015-2021 the original authors.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      https://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#
# SPDX-License-Identifier: Apache-2.0
#

##############################################################################
#
#   Gradle start up script for POSIX generated by Gradle.
#
#   Important for running:
#
#   (1) You need a POSIX-compliant shell to run this script. If your /bin/sh is
#       noncompliant, but you have some other compliant shell such as ksh or
#       bash, then to run this script, type that shell name before the whole
#       command line, like:
#
#           ksh Gradle
#
#       Busybox and similar reduced shells will NOT work, because this script
#       requires all of these POSIX shell features:
#         * functions;
#         * expansions «$var», «${var}», «${var:-default}», «${var+SET}»,
#           «${var#prefix}», «${var%suffix}», and «$( cmd )»;
#         * compound commands having a testable exit status, especially «case»;
#         * various built-in commands including «command», «set», and «ulimit».
#
#   Important for patching:
#
#   (2) This script targets any POSIX shell, so it avoids extensions provided
#       by Bash, Ksh, etc; in particular arrays are avoided.
#
#       The "traditional" practice of packing multiple parameters into a
#       space-separated string is a well documented source of bugs and security
#       problems, so this is (mostly) avoided, by progressively accumulating
#       options in "$@", and eventually passing that to Java.
#
#       Where the inherited environment variables (DEFAULT_JVM_OPTS, JAVA_OPTS,
#       and GRADLE_OPTS) rely on word-splitting, this is performed explicitly;
#       see the in-line comments for details.
#
#       There are tweaks for specific operating systems such as AIX, CygWin,
#       Darwin, MinGW, and NonStop.
#
#   (3) This script is generated from the Groovy template
#       https://github.com/gradle/gradle/blob/HEAD/platforms/jvm/plugins-application/src/main/resources/org/gradle/api/internal/plugins/unixStartScript.txt
#       within the Gradle project.
#
#       You can find Gradle at https://github.com/gradle/gradle/.
#
##############################################################################

# Attempt to set APP_HOME

# Resolve links: $0 may be a link
app_path=$0

# Need this for daisy-chained symlinks.
while
    APP_HOME=${app_path%"${app_path##*/}"}  # leaves a trailing /; empty if no leading path
    [ -h "$app_path" ]
do
    ls=$( ls -ld "$app_path" )
    link=${ls#*' -> '}
    case $link in             #(
      /*)   app_path=$link ;; #(
      *)    app_path=$APP_HOME$link ;;
    esac
done

# This is normally unused
# shellcheck disable=SC2034
APP_BASE_NAME=${0##*/}
# Discard cd standard output in case $CDPATH is set (https://github.com/gradle/gradle/issues/25036)
APP_HOME=$( cd -P "${APP_HOME:-./}" > /dev/null && printf '%s\n' "$PWD" ) || exit

# Use the maximum available, or set MAX_FD != -1 to use that value.
MAX_FD=maximum

warn () {
    echo "$*"
} >&2

die () {
    echo
    echo "$*"
    echo
    exit 1
} >&2

# OS specific support (must be 'true' or 'false').
cygwin=false
msys=false
darwin=false
nonstop=false
case "$( uname )" in                #(
  CYGWIN* )         cygwin=true  ;; #(
  Darwin* )         darwin=true  ;; #(
  MSYS* | MINGW* )  msys=true    ;; #(
  NONSTOP* )        nonstop=true ;;
esac

CLASSPATH="\\\"\\\""


# Determine the Java command to use to start the JVM.
if [ -n "$JAVA_HOME" ] ; then
    if [ -x "$JAVA_HOME/jre/sh/java" ] ; then
        # IBM's JDK on AIX uses strange locations for the executables
        JAVACMD=$JAVA_HOME/jre/sh/java
    else
        JAVACMD=$JAVA_HOME/bin/java
    fi
    if [ ! -x "$JAVACMD" ] ; then
        die "ERROR: JAVA_HOME is set to an invalid directory: $JAVA_HOME

Please set the JAVA_HOME variable in your environment to match the
location of your Java installation."
    fi
else
    JAVACMD=java
    if ! command -v java >/dev/null 2>&1
    then
        die "ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH.

Please set the JAVA_HOME variable in your environment to match the
location of your Java installation."
    fi
fi

# Increase the maximum file descriptors if we can.
if ! "$cygwin" && ! "$darwin" && ! "$nonstop" ; then
    case $MAX_FD in #(
      max*)
        # In POSIX sh, ulimit -H is undefined. That's why the result is checked to see if it worked.
        # shellcheck disable=SC2039,SC3045
        MAX_FD=$( ulimit -H -n ) ||
            warn "Could not query maximum file descriptor limit"
    esac
    case $MAX_FD in  #(
      '' | soft) :;; #(
      *)
        # In POSIX sh, ulimit -n is undefined. That's why the result is checked to see if it worked.
        # shellcheck disable=SC2039,SC3045
        ulimit -n "$MAX_FD" ||
            warn "Could not set maximum file descriptor limit to $MAX_FD"
    esac
fi

# Collect all arguments for the java command, stacking in reverse order:
#   * args from the command line
#   * the main class name
#   * -classpath
#   * -D...appname settings
#   * --module-path (only if needed)
#   * DEFAULT_JVM_OPTS, JAVA_OPTS, and GRADLE_OPTS environment variables.

# For Cygwin or MSYS, switch paths to Windows format before running java
if "$cygwin" || "$msys" ; then
    APP_HOME=$( cygpath --path --mixed "$APP_HOME" )
    CLASSPATH=$( cygpath --path --mixed "$CLASSPATH" )

    JAVACMD=$( cygpath --unix "$JAVACMD" )

    # Now convert the arguments - kludge to limit ourselves to /bin/sh
    for arg do
        if
            case $arg in                                #(
              -*)   false ;;                            # don't mess with options #(
              /?*)  t=${arg#/} t=/${t%%/*}              # looks like a POSIX filepath
                    [ -e "$t" ] ;;                      #(
              *)    false ;;
            esac
        then
            arg=$( cygpath --path --ignore --mixed "$arg" )
        fi
        # Roll the args list around exactly as many times as the number of
        # args, so each arg winds up back in the position where it started, but
        # possibly modified.
        #
        # NB: a `for` loop captures its iteration list before it begins, so
        # changing the positional parameters here affects neither the number of
        # iterations, nor the values presented in `arg`.
        shift                   # remove old arg
        set -- "$@" "$arg"      # push replacement arg
    done
fi


# Add default JVM options here. You can also use JAVA_OPTS and GRADLE_OPTS to pass JVM options to this script.
DEFAULT_JVM_OPTS='"-Xmx64m" "-Xms64m"'

# Collect all arguments for the java command:
#   * DEFAULT_JVM_OPTS, JAVA_OPTS, and optsEnvironmentVar are not allowed to contain shell fragments,
#     and any embedded shellness will be escaped.
#   * For example: A user cannot expect ${Hostname} to be expanded, as it is an environment variable and will be
#     treated as '${Hostname}' itself on the command line.

set -- \
        "-Dorg.gradle.appname=$APP_BASE_NAME" \
        -classpath "$CLASSPATH" \
        -jar "$APP_HOME/gradle/wrapper/gradle-wrapper.jar" \
        "$@"

# Stop when "xargs" is not available.
if ! command -v xargs >/dev/null 2>&1
then
    die "xargs is not available"
fi

# Use "xargs" to parse quoted args.
#
# With -n1 it outputs one arg per line, with the quotes and backslashes removed.
#
# In Bash we could simply go:
#
#   readarray ARGS < <( xargs -n1 <<<"$var" ) &&
#   set -- "${ARGS[@]}" "$@"
#
# but POSIX shell has neither arrays nor command substitution, so instead we
# post-process each arg (as a line of input to sed) to backslash-escape any
# character that might be a shell metacharacter, then use eval to reverse
# that process (while maintaining the separation between arguments), and wrap
# the whole thing up as a single "set" statement.
#
# This will of course break if any of these variables contains a newline or
# an unmatched quote.
#

eval "set -- $(
        printf '%s\n' "$DEFAULT_JVM_OPTS $JAVA_OPTS $GRADLE_OPTS" |
        xargs -n1 |
        sed ' s~[^-[:alnum:]+,./:=@_]~\\&~g; ' |
        tr '\n' ' '
    )" '"$@"'

exec "$JAVACMD" "$@"
```

## `APKPathChangerPro/gradlew.bat`

```
@rem
@rem Copyright 2015 the original author or authors.
@rem
@rem Licensed under the Apache License, Version 2.0 (the "License");
@rem you may not use this file except in compliance with the License.
@rem You may obtain a copy of the License at
@rem
@rem      https://www.apache.org/licenses/LICENSE-2.0
@rem
@rem Unless required by applicable law or agreed to in writing, software
@rem distributed under the License is distributed on an "AS IS" BASIS,
@rem WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
@rem See the License for the specific language governing permissions and
@rem limitations under the License.
@rem
@rem SPDX-License-Identifier: Apache-2.0
@rem

@if "%DEBUG%"=="" @echo off
@rem ##########################################################################
@rem
@rem  Gradle startup script for Windows
@rem
@rem ##########################################################################

@rem Set local scope for the variables with windows NT shell
if "%OS%"=="Windows_NT" setlocal

set DIRNAME=%~dp0
if "%DIRNAME%"=="" set DIRNAME=.
@rem This is normally unused
set APP_BASE_NAME=%~n0
set APP_HOME=%DIRNAME%

@rem Resolve any "." and ".." in APP_HOME to make it shorter.
for %%i in ("%APP_HOME%") do set APP_HOME=%%~fi

@rem Add default JVM options here. You can also use JAVA_OPTS and GRADLE_OPTS to pass JVM options to this script.
set DEFAULT_JVM_OPTS="-Xmx64m" "-Xms64m"

@rem Find java.exe
if defined JAVA_HOME goto findJavaFromJavaHome

set JAVA_EXE=java.exe
%JAVA_EXE% -version >NUL 2>&1
if %ERRORLEVEL% equ 0 goto execute

echo. 1>&2
echo ERROR: JAVA_HOME is not set and no 'java' command could be found in your PATH. 1>&2
echo. 1>&2
echo Please set the JAVA_HOME variable in your environment to match the 1>&2
echo location of your Java installation. 1>&2

goto fail

:findJavaFromJavaHome
set JAVA_HOME=%JAVA_HOME:"=%
set JAVA_EXE=%JAVA_HOME%/bin/java.exe

if exist "%JAVA_EXE%" goto execute

echo. 1>&2
echo ERROR: JAVA_HOME is set to an invalid directory: %JAVA_HOME% 1>&2
echo. 1>&2
echo Please set the JAVA_HOME variable in your environment to match the 1>&2
echo location of your Java installation. 1>&2

goto fail

:execute
@rem Setup the command line

set CLASSPATH=


@rem Execute Gradle
"%JAVA_EXE%" %DEFAULT_JVM_OPTS% %JAVA_OPTS% %GRADLE_OPTS% "-Dorg.gradle.appname=%APP_BASE_NAME%" -classpath "%CLASSPATH%" -jar "%APP_HOME%\gradle\wrapper\gradle-wrapper.jar" %*

:end
@rem End local scope for the variables with windows NT shell
if %ERRORLEVEL% equ 0 goto mainEnd

:fail
rem Set variable GRADLE_EXIT_CONSOLE if you need the _script_ return code instead of
rem the _cmd.exe /c_ return code!
set EXIT_CODE=%ERRORLEVEL%
if %EXIT_CODE% equ 0 set EXIT_CODE=1
if not ""=="%GRADLE_EXIT_CONSOLE%" exit %EXIT_CODE%
exit /b %EXIT_CODE%

:mainEnd
if "%OS%"=="Windows_NT" endlocal

:omega
```

## `APKPathChangerPro/samplegame/build.gradle.kts`

```
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}
android {
    namespace = "com.example.samplegame"
    compileSdk = 34
    defaultConfig { applicationId = "com.example.samplegame"; minSdk = 29; targetSdk = 32; versionCode = 1; versionName = "1.0" }
    compileOptions { sourceCompatibility = JavaVersion.VERSION_17; targetCompatibility = JavaVersion.VERSION_17 }
    kotlinOptions { jvmTarget = "17" }
    lint { disable += "ExpiredTargetSdkVersion" }
}
dependencies { implementation(project(":adapter-sdk")) }
```

## `APKPathChangerPro/samplegame/src/main/AndroidManifest.xml`

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.MANAGE_EXTERNAL_STORAGE" />
    <uses-feature android:name="android.hardware.touchscreen" android:required="false" />
    <application android:label="Path Sample Game" android:requestLegacyExternalStorage="true">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
                <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

## `APKPathChangerPro/samplegame/src/main/assets/pathchanger.json`

```
{"schema":1,"customRoot":""}
```

## `APKPathChangerPro/samplegame/src/main/java/com/example/samplegame/MainActivity.kt`

```
package com.example.samplegame

import android.Manifest
import android.app.Activity
import android.content.Intent
import android.net.Uri
import android.os.Build
import android.os.Bundle
import android.provider.Settings
import android.widget.*
import com.apkpathchanger.sdk.GameStorage
import java.io.File

class MainActivity : Activity() {
    private lateinit var text: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        text = TextView(this).apply { textSize = 18f }
        val grant = Button(this).apply { this.text = "Grant storage access"; setOnClickListener { grant() } }
        setContentView(LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(48, 48, 48, 48)
            addView(grant); addView(text)
        })
    }

    override fun onResume() { super.onResume(); update() }
    override fun onRequestPermissionsResult(code: Int, p: Array<out String>, r: IntArray) = update()

    private fun grant() {
        if (Build.VERSION.SDK_INT < 30) return requestPermissions(arrayOf(Manifest.permission.READ_EXTERNAL_STORAGE), 1)
        try {
            startActivity(Intent(Settings.ACTION_MANAGE_APP_ALL_FILES_ACCESS_PERMISSION, Uri.parse("package:$packageName")))
        } catch (e: Exception) {
            text.text = "This box has no All Files Access screen. Run:\nadb shell appops set $packageName MANAGE_EXTERNAL_STORAGE allow"
        }
    }

    private fun update() {
        val storage = GameStorage(this)
        val obb = File(storage.obbDir, "main.1.$packageName.obb")
        val result = when {
            !storage.hasAccess() -> "NO ACCESS: grant storage permission"
            !obb.canRead() -> "OBB NOT FOUND"
            else -> "LOADED: " + obb.inputStream().use { val b = ByteArray(80); val n = it.read(b); String(b, 0, maxOf(n, 0)) }
        }
        text.text = "Custom path: ${storage.isCustom}\nOBB file: ${obb.absolutePath}\n$result"
    }
}
```

## `APKPathChangerPro/settings.gradle.kts`

```
pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "APKPathChangerPro"
include(":app", ":adapter-sdk", ":samplegame")
```
