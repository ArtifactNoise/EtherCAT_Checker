# EtherCAT チェッカー

Windows PC 1台で、EtherCATスレーブ機器の動作確認、情報の読み出し、EEPROMの読み書きができるツールです。

1. **[Npcapのインストール方法](docs/EtherCATチェッカー_使い方.md#npcapのインストール)**（初回だけ。先に入れてください）
2. **[ダウンロード（最新版）](https://github.com/ArtifactNoise/EtherCAT_Checker/releases)**

[使い方](docs/EtherCATチェッカー_使い方.md) ｜ [使い方（PDF）](docs/EtherCATチェッカー_使い方.pdf) ｜ [お問い合わせ](https://www.artifactnoise.com/contact.html)

![メイン画面](docs/images/readme_main.png)

## できること

| 機能 | 内容 |
|---|---|
| スキャン | 起動するとスレーブを自動で探し、一覧に表示 |
| EEPROM 読み出し | 内容を項目ごとに解析して表示。HEX表示、バイナリ保存 |
| CiA 402 読み出し | サーボドライブなどの状態や設定値を表示。CSV保存 |
| EEPROM 書き込み | バイナリファイルを書き込み。書き込み前に自動でバックアップし、書き込み後に全体を照合 |
| FoE ファイル転送（有料） | ファームウェアなどのファイルをスレーブへ転送（準備中） |
| 合否チェック（有料） | 試験スクリプトの手順どおりに試験し、合否を表示・記録 |

（有料）の機能は、公開版では**画面だけのデモ表示**です。ご希望の方は[お問い合わせ](https://www.artifactnoise.com/contact.html)ください。

### CiA 402 読み出し

![CiA 402 読み出し](docs/images/cia402.png)

### EEPROM 書き込み

![EEPROM 書き込み](docs/images/write.png)

### 合否チェック（有料）

![合否チェック](docs/images/check_ok.png)

※ メイン画面と合否チェックは当社スターターキットの実機、ほかはサンプルデータの画面です。合否チェックは有料版の画面です。

## 必要なもの

- Windows 10 / 11（64bit）
- 有線LANポート（スレーブと直接つなぎます）
- Npcap（通信用の無料ソフト。初回だけ[インストール](#npcapのインストール初回だけ)します）

## Npcapのインストール（初回だけ）

EtherCAT チェッカーは、通信にNpcapを使います。**ZIPには入っていないため、先にインストールしてください。** 入っていない場合は、起動時にお知らせが出ます。

1. [Npcapの公式サイト](https://npcap.com/#download)を開き、「**Npcap x.xx installer**」をダウンロードします（x.xxはバージョン番号）。
2. ダウンロードしたファイルを開きます。確認画面が出たら、発行元が「Nmap Software LLC」であることを確かめて「**はい**」を押します。
3. 使用許諾を読み、同意する場合は「**I Agree**」を押します。
4. 「**Install Npcap in WinPcap API-compatible Mode**」にチェックが入っていることを確認し、「**Install**」を押します。

   ![Npcapのオプション画面](docs/images/npcap_4_options.png)

5. 「Completed」と出たら「**Next**」、次の画面で「**Finish**」を押します。パソコンの再起動は不要です。

📖 **[すべての画面写真付きの説明はこちら](docs/EtherCATチェッカー_使い方.md#npcapのインストール)**

※ 無料版のNpcapは、原則5台までなどの利用条件があります。詳しくは公式サイトの使用許諾を確認してください。

## 使い始める

先に[Npcapをインストール](#npcapのインストール初回だけ)しておいてください。

1. [リリースのページ](https://github.com/ArtifactNoise/EtherCAT_Checker/releases)から、`EtherCatChecker-v….zip` をダウンロードします。
2. ZIPを右クリックし、「すべて展開」を選びます。
3. スレーブの電源を入れ、PCとLANケーブルでつなぎます。
4. `EtherCatChecker.exe` をダブルクリックします。

デジタル署名がないため、「WindowsによってPCが保護されました」と出ることがあります。このページからダウンロードしたことと、SHA-256が一致することを確かめてから、「詳細情報」→「実行」を選んでください。

SHA-256は、PowerShellで次のように確かめられます。リリースのページにある `.sha256` ファイルの値と比べてください。

```powershell
Get-FileHash .\EtherCatChecker-v1.0.0.zip
```

## ご注意

- **稼働中の装置では使わないでください。** スキャンすると、スレーブはPREOP（準備状態）に戻ります。
- TwinCATなど、他のEtherCATマスタは止めてください。
- EEPROMの書き込み中は、電源とケーブルを抜かないでください。誤った内容を書き込むと、スレーブが動作しなくなることがあります。

## ライセンス

無償で利用できます（業務での利用も含みます）。社外への再配布や販売には条件があります。無保証・免責を含む全文は [LICENSE.txt](LICENSE.txt) をご覧ください。

使用しているソフトウェアのライセンスは [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt) にあります。通信ライブラリ（SOEM / PySOEM）のソースコードは、リリースのZIPに同梱しています。

このリポジトリでは、アプリのソースコードは公開していません。

[変更履歴](CHANGELOG.txt) ｜ [セキュリティ上の問題の連絡先](SECURITY.txt)

---

ArtifactNoise合同会社　https://www.artifactnoise.com

EtherCAT® は、ドイツ Beckhoff Automation GmbH がライセンスを供与する登録商標であり、特許技術です。
