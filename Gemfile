source "https://rubygems.org"

# GitHub Pages と同じ環境で手元確認するためのもの
gem "github-pages", group: :jekyll_plugins
gem "webrick"

platforms :windows, :jruby do
  # Windows では Ruby 同梱の openssl を使う（ビルド不要にするため）
  gem "openssl", "<= 3.2.4"
  gem "tzinfo-data"
  gem "wdm", ">= 0.1.0"
end
