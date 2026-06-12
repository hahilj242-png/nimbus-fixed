# Nimbus Link — Android App

ይህ ሙሉ Android Studio ፕሮጀክት ነው። ኮምፒውተር/Android Studio ሳያስፈልግ **GitHub Actions** በመጠቀም በነፃ የ.apk ፋይል ማውጣት ይቻላል።

## 1. APK እንዴት ይገነባል (ኮምፒውተር ሳያስፈልግ)

1. **GitHub** ላይ አካውንት ይክፈቱ (ካልነበረዎት) — github.com
2. አዲስ **repository** ይፍጠሩ (ለምሳሌ ስም: `nimbus-link`), **Public** ወይም **Private** ይሁን ምንም ችግር የለውም።
3. ይህን zip ፍረሉን ካወረዱ በኋላ ሙሉ በሙሉ **extract** ያድርጉት።
4. በ GitHub repository ገጽ ላይ **"Add file" → "Upload files"** ይጫኑ፣ ከextract ያደረጉት ፎልደር ውስጥ ያሉትን ሁሉንም ፋይሎች እና ፎልደሮች (`app`, `.github`, `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`) ይጎትቱና ይጣሉ (drag & drop)።
   - **አስፈላጊ**: `.github` ፎልደር መካተቱን ያረጋግጡ (የተደበቀ ስም ስለሆነ በቀላሉ ይታለፋል)።
5. "Commit changes" ይጫኑ።
6. ወደ repository's **"Actions"** ታብ ይሂዱ። "Build Nimbus Link APK" የሚል workflow በራሱ ይጀምራል (1-3 ደቂቃ ይወስዳል)።
7. workflow ስኪጨርስ (አረንጓዴ ✓ ምልክት) ላይ ይጫኑ፣ ከስር **"Artifacts"** ስር `NimbusLink-debug-apk` ይታያል — ይህን ያውርዱ (zip ይመጣል)።
8. ያወረዱትን zip ይክፈቱ — `app-debug.apk` ፋይል ያገኛሉ።

## 2. በስልክ ላይ መጫን

1. `app-debug.apk` ፋይሉን ወደ Android ስልክዎ ያስተላልፉ (Google Drive, Telegram ለራስዎ, ወዘተ)።
2. ፋይሉን ይክፈቱ። "Install unknown apps" ጥያቄ ሲመጣ ይፍቀዱ።
3. "Install" ይጫኑ።
4. ካሜራ/ድምፅ/ማስታወቂያ ፍቃድ ሲጠይቅ **ሁሉንም ይፍቀዱ** — ካልፈቀዱ ካሜራ/ድምፅ አይሰራም።
5. "ክትትል ጀምር" ሲጫኑ "Battery optimization" ጥያቄ ይመጣል — **"Allow" / "Don't optimize"** ይምረጡ። ይህ ካሜራው ስክሪን ጠፍ ሲል እንዳይቆም ይረዳል።

## 3. እንዴት ይጠቀሙ (Two-phone setup)

- **ስልክ 1 (ቤት ስልክ)**: app ይከፈትና "ቤት ስልክ" mode ላይ ይተወው። 4-ዲጂት ኮድ ይታይዎታል። "ክትትል ጀምር" ይጫኑ።
- **ስልክ 2 (የእኔ ስልክ)**: app ይክፈቱ፣ "የእኔ ስልክ" mode ይምረጡ፣ የቤት ስልክ ኮድ አስገብተው "አገናኝ" ይጫኑ።
- ሁለቱም ስልኮች **ኢንተርኔት** ላይ መሆን አለባቸው (Wi-Fi ወይም ሞባይል ዳታ)።

### ባህሪያት
- ቀጥታ ካሜራ/ድምፅ ዥውውት (ኋላ/ፊት ካሜራ መቀየር ይቻላል)
- ባትሪ መቶኛ + ቻርጅ ሁኔታ (ከቤት ስልክ በቀጥታ)
- ፎቶ መቅረጽ (ከሁለቱም ስልኮች) እና በGallery ማስቀመጥ
- ካሜራ/ድምፅ ማቆም/ማስኬድ ከርቀት
- ስክሪን ክፍት እንዲሆን ማድረግ (ካሜራ እንዳይቆም) + ስክሪን ብርሃን ወደ ዜሮ ማድረግ (ባትሪ ለመቆጠብ)

## 4. ማስታወሻዎች / ገደቦች

- **ግንኙነት**: ሁለቱ ስልኮች በቀጥታ (peer-to-peer / WebRTC) ይገናኛሉ፣ የግንኙነት "መጀመሪያ መግቢያ" (signaling) በነፃው የ PeerJS አገልግሎት (0.peerjs.com) በኩል ያልፋል — ቪድዮ/ድምፅ ግን በቀጥታ ከስልክ ወደ ስልክ ይተላለፋል፣ አይቀመጥም።
- **የስክሪን ጥፍት**: Android አፕ ስለሆነ "ስክሪን ክፍት ያድርግ" ስልኩ እንዳይተኛ በቀጥታ ስለሚቆጣጠር ካሜራው ሳይቆም መስራቱን ይቀጥላል። ይህ ከ web-app በተሻለ በትክክል ይሰራል።
- **ጥሪ ማሳወቂያ (incoming/outgoing calls)**: ይህ ባህሪ ልዩ የ"call log/phone state" ፍቃድ የሚፈልግ ሲሆን በዚህ build ውስጥ አልተካተተም። ከፈለጉ ለብቻው ማከል ይቻላል፣ ግን ይህ ፍቃድ ስሜታዊ ስለሆነ Google Play መመዘኛዎችን ሊነካ ይችላል (sideload ለግል ጥቅም ችግር የለውም)።
- ይህ **debug build** ነው (ራስ-ፈርማ/self-signed) — ለግል ጥቅም ምንም ችግር የለውም፣ ግን Play Store ላይ ለማውጣት ቢሆን "release" signing ይፈልጋል።

## 5. ችግር ካጋጠመ

GitHub Actions "Build" ላይ ❌ (ቀይ) ምልክት ቢታይ፣ ወደ ውስጥ ገብተው የስህተት መልዕክቱን (log) ይቅዱና ለ Claude ይላኩ — ችግሩን አርመው ማስተካከያ እንሰጥዎታለን።
