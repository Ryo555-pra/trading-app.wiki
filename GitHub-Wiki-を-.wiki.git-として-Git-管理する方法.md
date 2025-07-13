<html>
<body>
<!--StartFragment--><html><head></head><body><p>以下に、<strong>GitHub Wiki を <code inline="">.wiki.git</code> として Git 管理する方法</strong>をわかりやすく説明します。</p>
<hr>
<h2>✅ GitHub Wiki をローカルで Git 管理する手順（.wiki.git）</h2>
<h3>🔹 前提条件</h3>
<ul>
<li>
<p>あなたのリポジトリ名：<code inline="">trading-app</code></p>
</li>
<li>
<p>GitHubユーザー名：<code inline="">Ryo555-pra</code></p>
</li>
</ul>
<hr>
<h3>✅ ① WikiのGitリポジトリをクローン</h3>
<pre><code class="language-bash">git clone https://github.com/Ryo555-pra/trading-app.wiki.git
cd trading-app.wiki
</code></pre>
<blockquote>
<p>🔍 <code inline="">.wiki.git</code> という<strong>独立したGitリポジトリ</strong>として扱われます（通常のリポジトリとは別物）</p>
</blockquote>
<hr>
<h3>✅ ② Markdownファイルを作成（例）</h3>
<pre><code class="language-bash">touch システム概要.md
touch 環境構築手順.md
touch ローカル開発方法.md
touch データベース設計.md
touch API仕様書.md
touch コーディングルール.md
touch FAQ（よくある質問）.md
</code></pre>
<blockquote>
<p>ファイル名は GitHub Wiki 上で表示されるページ名になります（拡張子は <code inline="">.md</code>）</p>
</blockquote>
<hr>
<h3>✅ ③ 中身をエディタで編集</h3>
<p>例：Visual Studio Code を使う場合</p>
<pre><code class="language-bash">code .
</code></pre>
<p>あとは各 <code inline="">.md</code> ファイルに、先ほど提供したMarkdownコンテンツをコピペして保存してください。</p>
<hr>
<h3>✅ ④ コミットしてプッシュ</h3>
<pre><code class="language-bash">git add .
git commit -m "初期Wikiページを追加"
git push origin main  # ← デフォルトが master の場合もあります
</code></pre>
<blockquote>
<p>🔄 GitHub Wiki 上にすぐ反映されます！</p>
</blockquote>
<hr>
<h2>✅ 補足：Wikiトップページの編集</h2>
<p><code inline="">Home.md</code> という名前でファイルを作れば、Wikiのトップページになります。<br>
例：</p>
<pre><code class="language-markdown"># 📚 Wikiページ一覧

- [[システム概要]]
- [[環境構築手順]]
- [[ローカル開発方法]]
- [[データベース設計]]
- [[API仕様書]]
- [[コーディングルール]]
- [[FAQ（よくある質問）]]
</code></pre>
<hr>
<h2>📁 完成後の構成イメージ（trading-app.wiki ディレクトリ）</h2>
<pre><code>trading-app.wiki/
├── Home.md
├── システム概要.md
├── 環境構築手順.md
├── ローカル開発方法.md
├── データベース設計.md
├── API仕様書.md
├── コーディングルール.md
└── FAQ（よくある質問）.md
</code></pre>
<hr>
<h2>✅ メリット</h2>

項目 | 内容
-- | --
🔄 Gitで履歴管理 | 誰がいつ何を変更したか記録できる
📦 Markdownファイルでローカル管理 | ローカルでバックアップ・編集が可能
🔁 チームレビューも可能 | PRと連携した運用もできる（GitHub Wiki単体では不可）


<hr>
<p>必要であれば <code inline="">.md</code> ファイルをまとめて生成・zip化してお渡しすることも可能です！ご希望あれば教えてください。</p></body></html><!--EndFragment-->
</body>
</html>