# MyDesk

自己用的遠端桌面：從另一台電腦或 Android 手機，連回自己的 Windows 電腦。

**網站與圖解說明：<https://charlie711207.github.io/mydesk-releases/>**

MyDesk 把三套現成的軟體整合在一起，並補上它們之間缺少的部分：

- **Tailscale**：讓你的裝置在任何網路下都能互相連到，連線全程加密。
- **Sunshine**：裝在被控制的電腦上，負責把畫面與聲音送出去。
- **Moonlight**：負責顯示遠端畫面。手機版已內建，電腦版另外安裝。
- **MyDesk 自己做的部分**：安裝檢查與一鍵設定、裝置配對、檔案傳輸、剪貼簿同步、連線中的工具列。

MyDesk 免費提供，沒有自己的伺服器，也不蒐集你的資料。畫面、檔案與剪貼簿只在你自己的裝置之間傳送。

## 畫面

以下畫面裡的電腦名稱、位址與檔案都是示範資料。

**電腦版：安裝檢查。** 逐項列出還缺什麼，按右邊的按鈕就能安裝或完成設定。

<img src="images/pc-setup-check.png" width="760" alt="電腦版的「檢查」分頁：逐項列出 Tailscale、Sunshine、Moonlight、防火牆等項目的狀態，右邊是對應的安裝或設定按鈕">

**電腦版：檔案傳輸。** 左邊是這台電腦，右邊是遠端電腦，勾選後上傳或下載。

<img src="images/pc-files.png" width="760" alt="電腦版的檔案傳輸畫面：左右兩欄分別是本機與遠端的資料夾，中間是上傳與下載按鈕">

**手機版與連線中的工具列。** 左：手機上的電腦清單，可以連線、傳檔、同步剪貼簿。中：手機與電腦互傳剪貼簿。右：電腦版連線中的工具列，可切換畫質、更新率、流量與螢幕，並送出遠端按鍵。

<p>
<img src="images/phone-devices.png" width="250" alt="手機版的電腦清單：每台電腦有連線、檔案、剪貼三個按鈕，下方列出自動發現的電腦">
<img src="images/phone-clipboard.png" width="250" alt="手機版的剪貼簿選單：傳送手機的剪貼簿到電腦，或取得電腦的剪貼簿">
<img src="images/pc-toolbar.png" width="196" alt="電腦版連線中的工具列：畫質、畫面更新率、流量、視窗大小、切換螢幕、遠端按鍵與中斷連線">
</p>

## 下載

請到本頁右側的 **[Releases](https://github.com/charlie711207/mydesk-releases/releases)** 下載最新版本，每一版有四個檔案：

| 檔案 | 說明 |
|---|---|
| `MyDesk-<版本>-windows-setup.exe` | 電腦版安裝檔（建議）。點兩下照畫面安裝，不需要系統管理員權限 |
| `MyDesk-<版本>-windows.zip` | 電腦版免安裝版，內容相同。解壓縮後執行資料夾裡的 `mydesk.exe`，資料夾裡的檔案要放在一起 |
| `MyDesk-<版本>-android.apk` | 手機版安裝檔 |
| `MyDesk-<版本>-source.zip` | 手機版的完整原始碼（依 GPL-3.0 提供） |

### 第一次執行出現「Windows 已保護您的電腦」

第一次執行安裝檔或 `mydesk.exe` 時，Windows 可能會跳出藍色視窗「Windows 已保護您的電腦」。這不代表程式有問題：Windows 對還沒有很多人下載過、也沒有購買程式碼簽章的新程式都會這樣提醒，MyDesk 是免費軟體，沒有購買簽章。

1. 按視窗裡的 **「其他資訊」**。
2. 下方出現 **「仍要執行」** 按鈕，按下去。

同一台電腦只需要做一次。請只從本頁的 Releases 下載 MyDesk，不要執行別人用訊息或 Email 傳給你的檔案。

### 手機版：安裝 APK

MyDesk 手機版不在 Google Play 上架，要自己下載 APK 安裝。Android 對這種安裝方式會多問幾次，照下面做即可。

1. **先裝 Tailscale**：到 Google Play 安裝 Tailscale，登入和電腦相同的帳號。
2. **下載 APK**：用手機的瀏覽器開啟本頁的 [Releases](https://github.com/charlie711207/mydesk-releases/releases/latest)，點 `MyDesk-<版本>-android.apk`。瀏覽器若提示「這類檔案可能有害」，選擇仍要下載。
3. **開啟安裝檔**：下載完成後點通知裡的檔案，或到「檔案」App 的「下載」資料夾點它。
4. **允許這個來源安裝**：第一次會出現「基於安全考量，手機不允許安裝這個來源的不明應用程式」。按「設定」，把「允許這個來源」打開，再按返回，接著按「安裝」。這個開關是針對你用來開啟檔案的那個 App（瀏覽器或檔案管理），只需要開一次。
5. **Google Play 安全防護的提示**：如果跳出「要掃描應用程式嗎」或「不安全的應用程式已遭封鎖」，可以先讓它掃描；要繼續安裝時按「更多詳細資料」→「仍要安裝」。
6. **開啟 MyDesk**：第一次開啟會要求指紋或螢幕鎖驗證，並詢問通知權限，請允許。

**Samsung 手機**：較新的機型預設開啟「自動封鎖程式」，會直接擋下 APK 安裝，而且不會出現上面的「設定」按鈕。請到「設定」→「安全性與隱私權」→「自動封鎖程式」暫時關閉，裝好 MyDesk 後再打開。

**更新版本**：下載新版的 APK 直接安裝即可，會覆蓋舊版並保留設定與已配對的電腦，不需要先移除。

各家手機的選單名稱和提示文字略有不同，以上以 Android 14 之後的版本為準。

## 系統需求

- **電腦**：Windows 10 或 11（64 位元）。
- **手機**：Android 10 以上（64 位元）。
- 一個 Tailscale 帳號（個人使用有免費方案，適用範圍請以 Tailscale 官網為準）。

## 安裝與使用

安裝步驟、使用方式與常見問題都寫在隨程式附上的說明頁裡，含圖解：

- 電腦版：開啟 MyDesk，左側選「說明」。
- 手機版：開啟 MyDesk，下方選「說明」。

大致流程是：每台裝置安裝 Tailscale 並登入同一個帳號 → 被控制的電腦安裝 Sunshine → 安裝 MyDesk → 在 MyDesk 裡配對後連線。電腦版的 MyDesk 會逐項檢查並帶你完成設定。

## 使用前請注意

- MyDesk 只能用在你自己的裝置，或已經取得對方明確同意的裝置。
- 有人打電話或傳訊息要你安裝遠端軟體、唸出確認碼，幾乎都是詐騙。開發者不會主動要求連進你的電腦。
- MyDesk 以「現況」提供，不附任何保證。完整的使用條款與隱私說明在說明頁第 11 章。

## 授權

- **手機版**內含 Moonlight 的程式碼，以 **GPL-3.0** 授權發行；對應的完整原始碼就是每一版附上的 `source.zip`。
- **電腦版**不含 GPL 程式碼。Sunshine、Moonlight（電腦版）與 Tailscale 是由你另外從官方來源安裝的獨立程式，各有自己的授權與條款。
- MyDesk 與 Tailscale Inc.、LizardByte（Sunshine）及 Moonlight 專案沒有隸屬或合作關係；這些名稱是各自所有人的商標。

## 作者與聯絡方式

- 作者：查理愛亂搞
- 聯絡方式：Facebook 粉絲專頁 https://www.facebook.com/CharlieTinkers
- 問題回報與功能建議：[Issues](https://github.com/charlie711207/mydesk-releases/issues)（留言是公開的，請不要貼上密碼、確認碼或裝置位址）

---

# MyDesk (English)

Remote desktop for your own devices: connect to your Windows PC from another PC or an Android phone.

**Website and illustrated guide (Traditional Chinese): <https://charlie711207.github.io/mydesk-releases/>**

MyDesk ties three existing programs together and fills the gaps between them:

- **Tailscale** lets your devices reach each other on any network, encrypted end to end.
- **Sunshine** runs on the PC being controlled and streams its screen and sound.
- **Moonlight** shows the remote screen. It is built into the phone app; on a PC it is installed separately.
- **MyDesk itself** adds setup checks and one-step configuration, device pairing, file transfer, clipboard sync and an in-session toolbar.

MyDesk is free. It has no server of its own and collects no data; your screen, files and clipboard travel only between your own devices.

## Screenshots

The interface is available in English. Device names and addresses shown are sample data; more screenshots are in the Chinese section above.

<img src="images/pc-setup-check-en.png" width="760" alt="The Check tab of the Windows app: the status of Tailscale, Sunshine, Moonlight, the firewall rule and other items, each with a button to install or fix it">

## Download

Get the latest version from **[Releases](https://github.com/charlie711207/mydesk-releases/releases)**. Each release has four files:

| File | What it is |
|---|---|
| `MyDesk-<version>-windows-setup.exe` | Windows installer (recommended). Double-click and follow the steps; no administrator rights needed |
| `MyDesk-<version>-windows.zip` | Portable Windows version with the same contents. Unzip and run `mydesk.exe`; keep the files in the folder together |
| `MyDesk-<version>-android.apk` | Android app |
| `MyDesk-<version>-source.zip` | Complete source of the Android app (provided under GPL-3.0) |

### "Windows protected your PC" on first run

The first time you run the installer or `mydesk.exe`, Windows may show a blue "Windows protected your PC" window. This does not mean something is wrong: Windows shows it for any new program that is not yet widely downloaded and has no paid code-signing certificate, and MyDesk is free software without one.

1. Click **More info**.
2. Click the **Run anyway** button that appears.

You only need to do this once per PC. Download MyDesk only from the Releases page of this repository, and do not run copies sent to you by message or email.

### Installing the Android APK

The phone app is not on Google Play, so you install the APK yourself. Android asks a few extra questions for this kind of install.

1. **Install Tailscale first** from Google Play and sign in with the same account as your PC.
2. **Download the APK**: open [Releases](https://github.com/charlie711207/mydesk-releases/releases/latest) in the phone's browser and tap `MyDesk-<version>-android.apk`. If the browser warns that this type of file can be harmful, choose to download anyway.
3. **Open the file** from the download notification, or from the Downloads folder in the Files app.
4. **Allow this source**: the first time, Android says the phone is not allowed to install unknown apps from this source. Tap **Settings**, turn on **Allow from this source**, go back and tap **Install**. The switch applies to the app you opened the file with and is only needed once.
5. **Google Play Protect**: if it offers to scan the app or says it blocked an unsafe app, you can let it scan; to continue, tap **More details** → **Install anyway**.
6. **Open MyDesk**: it asks for your fingerprint or screen lock and for the notification permission.

**Samsung phones**: recent models have **Auto Blocker** on by default, which blocks APK installs without showing the Settings button above. Turn it off under Settings → Security and privacy → Auto Blocker, install MyDesk, then turn it back on.

**Updating**: install the newer APK over the old one; settings and paired computers are kept.

Menu names and prompts differ slightly between phone makers; the steps above follow Android 14 and later.

## Requirements

- **PC**: Windows 10 or 11, 64-bit.
- **Phone**: Android 10 or later, 64-bit.
- A Tailscale account (a free plan exists for personal use; see Tailscale's site for what it covers).

## Setup and use

The illustrated guide ships with the app: open MyDesk and choose **Help**. The guide is currently in Traditional Chinese only; the app interface is available in English.

## Please note

- Use MyDesk only with your own devices, or with devices whose owner has clearly agreed.
- If someone calls or messages you asking to install remote-access software or read out a code, it is almost certainly a scam.
- MyDesk is provided as is, without warranty of any kind. Terms of use and privacy are in chapter 11 of the guide.

## License

- The **Android app** includes Moonlight and is distributed under **GPL-3.0**; its complete corresponding source is the `source.zip` attached to each release.
- The **Windows app** contains no GPL code. Sunshine, Moonlight for PC and Tailscale are separate programs that you install from their official sources under their own licences and terms.
- MyDesk is not affiliated with or endorsed by Tailscale Inc., LizardByte (Sunshine) or the Moonlight project.

## Author and contact

- Author: 查理愛亂搞 (Charlie Tinkers)
- Contact: Facebook page https://www.facebook.com/CharlieTinkers
- Bug reports and suggestions: [Issues](https://github.com/charlie711207/mydesk-releases/issues) (public — please do not post passwords, pairing codes or device addresses)
