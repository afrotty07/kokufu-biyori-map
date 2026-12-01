# こくふ日和 — 鳥取市国府町 おでかけマップ

GitHub Pages で公開する、HTML / CSS / JavaScript と Leaflet.js の観光マップです。`index.html` はサーバーなしで開けます。Leaflet と OpenStreetMap の地図を表示するにはインターネット接続が必要です。

## 施設情報・出典

各スポットの詳細カードにも、紹介情報と地図位置の根拠を分けてリンクしています。紹介文は出典の内容を短く言い換えています。座標は公開位置情報を地図用に採用しています。

| スポット | 施設・観光情報 | 地図位置・座標 |
| --- | --- | --- |
| 因幡万葉歴史館 | [公式アクセス案内](https://www.tbz.or.jp/inaba-manyou/guide/access/) | [国土交通省・殿ダム周辺の案内](https://www.cgr.mlit.go.jp/tottori/tono/html/kankou.html) |
| 因幡国庁跡 | [因幡万葉歴史館・史跡解説](https://www.tbz.or.jp/inaba-manyou/area/431/) | [国土交通省・殿ダム周辺の案内](https://www.cgr.mlit.go.jp/tottori/tono/html/kankou.html) |
| 宇倍神社 | [宇倍神社公式・参拝案内](https://www.ubejinja.or.jp/new-sampai/) | [国土交通省・殿ダム周辺の案内](https://www.cgr.mlit.go.jp/tottori/tono/html/kankou.html) |
| 梶山古墳 | [鳥取市公式・梶山古墳](https://www.city.tottori.lg.jp/page/6705.html) | [CODH・日本歴史地名大系の位置データ](https://geoshape.ex.nii.ac.jp/nrct-poi/resource/32/320000028000.html) |
| 殿ダム交流館 | [国土交通省・殿ダム周辺の案内](https://www.cgr.mlit.go.jp/tottori/tono/html/kankou.html)、[殿ダム公式案内](https://www.cgr.mlit.go.jp/tottori/tono/) | [国土交通省・殿ダム周辺の案内](https://www.cgr.mlit.go.jp/tottori/tono/html/kankou.html) |
| 雨滝 | [鳥取市観光サイト公式・雨滝](https://www.torican.jp/spot/detail_1015.html) | [OpenStreetMap の雨滝位置](https://www.openstreetmap.org/?mlat=35.478233&mlon=134.404581#map=16/35.478233/134.404581) |

## 掲載写真のクレジットとライセンス

写真はWikimedia Commonsのファイルを縮小してローカル掲載しています。各詳細カードの写真下部に撮影者、ライセンス、元ファイルへのリンクを表示しています。CC BY写真は出典とライセンスをリンクし、縮小掲載であることを記しています。CC0・パブリックドメイン写真も撮影者と出典を任意で表示しています。

| スポット | 写真・撮影者 | ライセンス・元ファイル |
| --- | --- | --- |
| 因幡万葉歴史館 | KASEI — `images/manyo.jpg` | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) · [Wikimedia Commons の元ファイル](https://commons.wikimedia.org/wiki/File:Inaba-manyo-rekishikan.jpg) |
| 因幡国庁跡 | Saigen Jiro — `images/kokufu.jpg` | [CC0](https://creativecommons.org/publicdomain/zero/1.0/deed.en) · [Wikimedia Commons の元ファイル](https://commons.wikimedia.org/wiki/File:Inaba_Kokucho_Site,_seiden_and_koden-1.jpg) |
| 宇倍神社 | nnh — `images/ube.jpg` | パブリックドメイン · [Wikimedia Commons の元ファイル](https://commons.wikimedia.org/wiki/File:Ube_Shrine_shaden.jpeg) |
| 梶山古墳 | Saigen Jiro — `images/kajiyama.jpg` | [CC0](https://creativecommons.org/publicdomain/zero/1.0/deed.en) · [Wikimedia Commons の元ファイル](https://commons.wikimedia.org/wiki/File:Kajiyama_Kofun,_entrance.jpg) |
| 殿ダム | tomoha — `images/tono.jpg` | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) · [Wikimedia Commons の元ファイル](https://commons.wikimedia.org/wiki/File:%E5%8F%A4%E3%81%84%E3%83%80%E3%83%A0_-_panoramio.jpg) |
| 雨滝 | かるちる — `images/amedaki.jpg` | [CC0](https://creativecommons.org/publicdomain/zero/1.0/deed.en) · [Wikimedia Commons の元ファイル](https://commons.wikimedia.org/wiki/File:Amedaki_Falls_No.2.jpg) |

## 地図ライブラリ・地図データ

- 地図ライブラリ: [Leaflet](https://leafletjs.com/)
- 地図データ: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)

## 写真の差し替え

`index.html` の `spots` 配列にある `imagePath` を変更し、画像ファイルをその相対パスへ置いてください。写真がまだない場合は、ページ内で生成するプレースホルダーが表示されます。

## コース案内について

移動時間と巡回線はモデルコース用の目安です。実際の道路経路、交通状況、所要時間を保証しません。雨滝など自然地の立入状況は訪問前に公式案内で確認してください。
