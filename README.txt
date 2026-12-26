EtherCAT チェッカー  1.0.0
ArtifactNoise合同会社

EtherCATスレーブの情報を読み出し、EEPROMを書き換えるためのWindows用ツールです。
詳しい使い方は、同梱の「EtherCATチェッカー_使い方.pdf」をご覧ください。


■ できること
・スキャン          つながっているスレーブを一覧表示
・読み出し          EEPROMの内容と、CiA 402（モータドライブの標準データ）を表示・保存
・書き込み          バイナリファイルをEEPROMに書き込み

次の有料機能は、この版では画面だけのデモ表示です。操作はできません。
・FoE ファイル転送（有料）   ファームウェアなどのファイルをスレーブへ転送（準備中）
・合否チェック（有料）       試験スクリプトの手順どおりに試験し、合否を表示・記録
ご希望の方は、お問い合わせください。


■ 必要なもの
・Windows 10 / 11（64bit）
・有線LANポート（スレーブと直接つなぎます）
・Npcap（https://npcap.com）
    入っていない場合は、起動時にお知らせします。
    インストール時は「WinPcap API-compatible Mode」にチェックを入れてください。


■ 使い始める
1. ZIPファイルの場合は、右クリックして「すべて展開」を選びます。
2. スレーブの電源を入れ、パソコンとLANケーブルでつなぎます。
3. EtherCatChecker.exe をダブルクリックします。

デジタル署名がないため、「WindowsによってPCが保護されました」と出ることがあります。
入手元が確かなことと、下のSHA-256が一致することを確かめてから、
「詳細情報」→「実行」を選んでください。


■ ご注意
・稼働中の装置では使わないでください。スキャンすると、スレーブはPREOP（準備状態）に戻ります。
・TwinCATなど、他のEtherCATマスタは止めてください。
・EEPROMの書き込み中は、電源とケーブルを抜かないでください。


■ このソフトがパソコンに残すもの
・eeprom_backup フォルダ   EEPROMを書き込む前のバックアップ（exeと同じ場所）
・ご自分で保存したファイル

設定をレジストリに保存したり、自動起動やサービスを登録したりはしません。
外部からの接続は受け付けず、インターネットへの送信も行いません。
（画面のロゴやリンクを押したときは、ブラウザでWebサイトを開きます）
動作中は、部品を一時フォルダ（%TEMP%\_MEI...）に展開し、終了時に消します。
強制終了すると残ることがありますが、終了後に消してもかまいません。

アンインストールは、フォルダごと削除するだけです。必要な記録は先に保存してください。
Npcapは「設定」→「アプリ」から削除できます。


■ ファイルが本物か確かめる（SHA-256）
PowerShellで次を実行し、表示された値が EtherCatChecker.exe.sha256 の中身や、
配布元が公開している値と同じか確かめます（大文字と小文字の違いは問いません）。

    Get-FileHash .\EtherCatChecker.exe


■ 同梱ファイル
EtherCatChecker.exe           本体
EtherCatChecker.exe.sha256    本体のSHA-256
EtherCATチェッカー_使い方.pdf    使い方
LICENSE.txt                   利用条件と免責
THIRD-PARTY-LICENSES.txt      使用しているソフトウェアのライセンス
third_party_source            通信ライブラリ（SOEM / PySOEM）のソースコード
CHANGELOG.txt                 変更履歴
SECURITY.txt                  セキュリティ上の問題の連絡先

社内で共有するときは、これらのファイルをそろえたままにしてください。
それ以外への再配布は、LICENSE.txt をご覧ください。


■ お問い合わせ
ArtifactNoise合同会社  https://www.artifactnoise.com/contact.html

EtherCAT(R) は、ドイツ Beckhoff Automation GmbH がライセンスを供与する登録商標であり、特許技術です。
Windowsは、Microsoft Corporationの登録商標です。その他の名称は、各社の商標または登録商標です。
