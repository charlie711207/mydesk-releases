# MyDesk

自己用的遠端桌面：從另一台電腦或 Android 手機，連回自己的 Windows 電腦。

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

請到本頁右側的 **[Releases](https://github.com/charlie711207/mydesk-releases/releases)** 下載最新版本，每一版有三個檔案：

| 檔案 | 說明 |
|---|---|
| `MyDesk-<版本>-windows.zip` | 電腦版。解壓縮後執行資料夾裡的 `mydesk.exe` |
| `MyDesk-<版本>-android.apk` | 手機版安裝檔 |
| `MyDesk-<版本>-source.zip` | 手機版的完整原始碼（依 GPL-3.0 提供） |

### 第一次執行出現「Windows 已保護您的電腦」

第一次執行 `mydesk.exe` 時，Windows 可能會跳出藍色視窗「Windows 已保護您的電腦」。這不代表程式有問題：Windows 對還沒有很多人下載過、也沒有購買程式碼簽章的新程式都會這樣提醒，MyDesk 是免費軟體，沒有購買簽章。

1. 按視窗裡的 **「其他資訊」**。
2. 下方出現 **「仍要執行」** 按鈕，按下去。

同一台電腦只需要做一次。請只從本頁的 Releases 下載 MyDesk，不要執行別人用訊息或 Email 傳給你的檔案。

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

## 開發者與聯絡方式

- 開發者：Charlie Liu
- Email：contact@aplus.trading
- 網站：https://aplus.trading
- 問題回報與功能建議：[Issues](https://github.com/charlie711207/mydesk-releases/issues)（留言是公開的，請不要貼上密碼、確認碼或裝置位址）

---

# MyDesk (English)

Remote desktop for your own devices: connect to your Windows PC from another PC or an Android phone.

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

Get the latest version from **[Releases](https://github.com/charlie711207/mydesk-releases/releases)**. Each release has three files:

| File | What it is |
|---|---|
| `MyDesk-<version>-windows.zip` | Windows app. Unzip and run `mydesk.exe` |
| `MyDesk-<version>-android.apk` | Android app |
| `MyDesk-<version>-source.zip` | Complete source of the Android app (provided under GPL-3.0) |

### "Windows protected your PC" on first run

The first time you run `mydesk.exe`, Windows may show a blue "Windows protected your PC" window. This does not mean something is wrong: Windows shows it for any new program that is not yet widely downloaded and has no paid code-signing certificate, and MyDesk is free software without one.

1. Click **More info**.
2. Click the **Run anyway** button that appears.

You only need to do this once per PC. Download MyDesk only from the Releases page of this repository, and do not run copies sent to you by message or email.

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

## Developer and contact

- Developer: Charlie Liu
- Email: contact@aplus.trading
- Website: https://aplus.trading
- Bug reports and suggestions: [Issues](https://github.com/charlie711207/mydesk-releases/issues) (public — please do not post passwords, pairing codes or device addresses)
