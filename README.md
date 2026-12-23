# fujimitsu.github.io

GitHub Pages のユーザーサイト。`https://fujimitsu.github.io/` の直下に AdMob 用の `app-ads.txt` を置くためのリポジトリ。

- `app-ads.txt`: AdMob はストアに登録した開発者サイト (マーケティング URL) のドメイン直下を見に行く
- `robots.txt`: 検索エンジン用。アプリのサイト (`furugi-site`) と店のサイト (`tobata-furugi`) は独自ドメイン (`app.tobata-furugi.com` / `tobata-furugi.com`) に移り、それぞれのドメイン直下の `robots.txt` で `sitemap.xml` を知らせているので、ここには書かない
- `google0406af394a3e628e.html`: Google Search Console の所有権確認用。確認後も消さない (消すと確認が外れる)
- `index.html`: 古着相場チェッカーの紹介ページ (`/furugi-site/`) と戸畑無人古着店 (`/tobata-furugi/`) への案内ページ。転送だけのページだとサイト名の情報元にならないおそれがあるため、転送しない
  - Google の検索結果に出るサイト名 (WebSite の構造化データ・`og:site_name`) と favicon は、ドメイン単位でこのページの分が使われる (サブディレクトリの `/furugi-site/` 側の設定は使われない)
- `favicon.png`: 検索結果とブラウザのタブに出るアイコン (アプリアイコンを 192px に縮小。Google は正方形で 48px より大きいものを推奨)
- アプリの紹介ページ・QR 振り分けページ本体は `furugi-site` リポジトリ
