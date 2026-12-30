TOTONOI 香港・台湾向けLP 冬版（2026-27）
=======================================
■ 広告のリンク先（メニューバーの「香港／台灣」で相互に切り替え可能）
 香港          …/                    見出し「一日，四個富士山。」
 香港・グルメ  …/?v=food             見出し「望住雪山，食甲州牛。」
 台湾          …/tw.html             見出し「一天，四座富士山。」
 台湾・グルメ  …/tw.html?v=food      見出し「望著雪山，吃甲州牛。」

■ 料金（2名1棟・1名料金、2026/12/29時点。変更時は index.html と tw.html の両方）
                     素泊まり    一泊二食
 Standard Dome       16,700円〜  27,700円〜
 Connect Dome        17,800円〜  28,800円〜
 Dog Run Dome        18,900円〜  29,900円〜
 Dog Run Cottage     20,000円〜  31,000円〜

■ クーポン 27toto（全プラン 5% OFF）※予約システム側にも登録が必要
■ 口コミ：名前を出さない条件で掲載許可済み（TOTONOI様確認）。投稿者名は載せないこと。

■ 計測（assets/track.js → GA4 G-Y8CE68WYFG）
 全イベント共通の項目：market（hk/tw）, lp_page, variant（fuji/food）, device, campaign_name, sec_from_start

 予約   click_booking（cta_position / room_type / meal_plan / section / scroll_percent）
        click_calendar, view_cta（ボタンが見られた回数）, view_price, copy_coupon
 閲覧   lp_view, view_section（12区画）, scroll_depth（10/25/50/75/90%）, engaged_time（10〜300秒）
        page_summary（離脱時：最大スクロール・閲覧秒数・最後に見た区画・予約クリック数。予約クリック数は空室カレンダーを含む）
 関心   swipe_menu, open_faq（質問文）, play_video, click_reviews, click_detail, click_instagram
        click_menu, open_menu, switch_market
 品質   web_vitals（表示速度）, js_error

 GA4 側の設定（1回だけ）
 1) 管理 > カスタム定義 で次を「イベント」スコープのディメンションに登録
    market, variant, cta_position, room_type, meal_plan, section, question, last_section, lp_page
 2) 管理 > キーイベント に click_booking を登録
 3) 管理 > データストリーム > タグ設定 > ドメインの設定 に
    uematsutotonoi.github.io と reserve.489ban.net を登録
 確認方法：URLに ?debug=1 を付けて開くと、GA4 の DebugView に表示される（広告ブロッカーは切る）

 追加ツール：assets/track.js の先頭にIDを入れると有効
    CLARITY_ID（Microsoft Clarity：ヒートマップ・操作録画、無料）
    META_PIXEL_ID（Facebook / Instagram 広告）

■ 素材
 ドローン写真：2026/11/11 撮影4枚。富士山の位置を合わせ、空の上部を延長加工。
 アイコン：ICOMO（https://icomo-ten.vercel.app/ 商用可・表記不要・素材としての再配布不可）

■ 書体（fonts/ フォルダ。すべて SIL Open Font License・商用可）
 見出し Cactus Classical Serif ／ 本文 Chiron GoRound TC ／ 数字 Jost
 表示を速くするため、LPで使っている文字だけを収めています。文章に新しい漢字を足すと、
 その字だけ端末標準の書体になるので、文章を変えたら書体ファイルも作り直してください。
