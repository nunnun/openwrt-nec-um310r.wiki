# 日本語ガイド

NEC uM310R 向けの非公式 OpenWrt です。NEC、AM Telecom とは関係ありません。NEC のソフトウェアは含んでおらず、配布もしていません。

> **自己責任でお使いください。** サードパーティのファームウェアを書き込むと、起動しなくなるおそれがあり、保証の対象外になります。始める前にこのページを最後まで読み、下のバックアップを必ず取ってください。

詳しい内容は英語の各ページにあります：[[Installation]]、[[Features]]、[[LTE and SMS|LTE-and-SMS]]、[[LEDs and Buttons|LEDs-and-Buttons]]、[[Recovery and Back to Stock|Recovery-and-Back-to-Stock]]、[[FAQ]]。

## 使える機能

- 有線 LAN（2 ポート）、Wi-Fi（2.4 GHz）
- LTE（ModemManager、MBIM）。IPv4 と IPv6 の両方。LTE の /64 を LAN に配るので、LAN 側の端末も IPv6 が使えます
- LuCI の「ネットワーク → LTE」（Network → LTE）：電波の状態（バンド、PCI、RSRP/RSRQ など）、IMEI、SMS の一覧・送信・削除
- LTE の自動復旧（再接続、ModemManager の再起動、カードの電源入れ直し）
- ANT / COM / ALM の LED は純正ファームウェアと同じ動き
- 外部ハードウェアウォッチドッグ、RTC（電源を入れ直しても時刻を保持）
- LuCI は英語と日本語
- Tailscale（v0.2.0 より後のリリースの `…-tailscale-squashfs-sysupgrade.bin` のみ。機能を絞った tailscale-tiny で、設定や追加パッケージに使える flash の空きは約 1.5 MB になります。通常のイメージは約 5.5 MB。設定手順は [Features](Features#tailscale-image) を見てください）

## インストール

用意するもの：[Releases](https://github.com/nunnun/openwrt-nec-um310r/releases) の `…-initramfs-factory.bin` と `…-squashfs-sysupgrade.bin`（Tailscale を使うなら代わりに `…-tailscale-squashfs-sysupgrade.bin`。`sha256sums` で確認）、LAN ケーブルでつないだパソコン（DHCP で自動取得）、純正 Web 画面のログイン情報。

1. **純正 Web 画面から factory イメージを入れる**
   メンテナンス → ファームウェア で `…-initramfs-factory.bin` をアップロードします。40 秒ほどで書き込みが終わり、再起動します。これは RAM 上で動く小さな OpenWrt で、LTE は使えません。
2. **接続してフラッシュをバックアップする**
   パソコンを **`LAN2`** につなぎ、http://192.168.1.1 を開きます（ユーザー `root`、パスワードなし）。「システム → バックアップ / ファームウェア更新」（System → Backup / Flash Firmware）の **mtdblock の内容を保存**（Save mtdblock contents）で、一覧の **すべて** の mtdblock をダウンロードします。
   - `firmware` は純正ファームウェアに戻すときに必要です。このプロジェクトは純正ファームウェアを配布していないので、なくすと誰にも代わりを渡せません。
   - `art` にはその個体の Wi-Fi 校正値と MAC アドレスが入っています。
3. **sysupgrade イメージを書き込む**
   同じ画面の **新しいファームウェアイメージを書き込む**（Flash new firmware image）で `…-squashfs-sysupgrade.bin`（または `…-tailscale-squashfs-sysupgrade.bin`）を選び、**「設定を保持」（Keep settings）のチェックを外して** 進めます。書き込み中は ALM が赤く点灯し、数分で再起動します。
4. **初回起動**
   初回だけ、純正ファームウェアが設定した LTE カードのモードを MBIM に切り替えるので、30 秒ほど余計にかかります。その後は自動で LTE につながります。
   - root パスワードを設定します（システム → 管理）
   - APN を確認します（ネットワーク → インターフェース → WWAN → 編集）。初期値は `povo.jp` です
   - Wi-Fi は初期状態でオフです（ネットワーク → 無線）
   - Wi-Fi をオンにする前に、国コードを **JP - Japan** にしてください（ネットワーク → 無線 → 編集 → 詳細設定 → 国コード）。この個体の校正データ（`art`）には国の情報がなく、イメージでも設定していないため、そのままだと米国の規則（チャンネル 1〜11、12・13 は使えない）で動きます。送信出力は初期値のままにし、アンテナは付属品（または NEC 指定品）だけを使ってください。それ以外のアンテナをつなぐことは電波法で認められていません。シェルからなら `uci set wireless.radio0.country='JP'; uci commit wireless; wifi` です。

**更新するとき：** 新しい `…-squashfs-sysupgrade.bin`（または `…-tailscale-squashfs-sysupgrade.bin`）を同じ画面から書き込みます。設定は保持できます。通常版と Tailscale 版の切り替えも同じ方法でできます。

## LED

| LED | 意味 |
|---|---|
| ANT | 電波の強さ。緑点灯（最良）→ 緑点滅 → 橙点灯 → 橙点滅 → 赤点灯 → 赤点滅（圏外） |
| COM | 緑点灯 = LTE 接続中、緑点滅 = 接続処理中、消灯 = 未接続 |
| ALM | 緑 = 稼働中、赤 = failsafe、書き込み中、または温度異常（85 °C 超） |

## リセットボタンと設定スイッチ

- **リセットボタンの長押しは純正と動きが違います。** 純正ファームウェアでは 5 秒以上押すと再起動でしたが、OpenWrt では **5 秒以上押すと設定がすべて消えます**（工場出荷状態に戻る）。再起動したいときは短く押してください。
- SIM カバーの内側にある 4 連の設定スイッチ（DIP）は、OpenWrt では何にも使っていません。**すべて OFF のままにしてください。** 純正ファームウェアでは電源投入時に読まれ、すべて ON だと純正の設定が初期化されます。切り替えるときは必ず電源を切ってから操作してください。

## 注意点

- 動作確認は povo（KDDI 網）の SIM だけです。他の SIM は APN を変えれば動くはずです
- SMS は SIM に保存されます。いっぱいになると新しい SMS を受け取れないので、ときどき削除してください
- 公式リポジトリのカーネルモジュール（`kmod-…`）は基本的に入りません。ユーザー空間のパッケージは入ります
- LTE の対応バンドは 1、8、18、19 です（NEC の仕様）。LTE アンテナは 2 本ともつないでください（`ANT1` がメイン、`ANT2` がサブ）
- 純正ファームウェアへの戻し方は、まだ試していません。ご自身で取った `firmware` のバックアップか、NEC の公式ファームウェアファイル（例：`um310r_v105_k4ah.bin`）が必要です（[[Recovery and Back to Stock|Recovery-and-Back-to-Stock]]）
