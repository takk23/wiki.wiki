### nodeのバージョンアップ(mac)
```
バージョンの確認
$ node -v
v8.0.0
// 古い
$ brew update
//時間がかかる
$ brew -v
Homebrew 2.5.11
Homebrew/homebrew-core (git revision 1550b35; last commit 2020-11-21)

$ brew install nodebrew

$ brew upgrade nodebrew

$ nodebrew ls-remote

$ nodebrew install-binary v14.15.1
Fetching: https://nodejs.org/dist/v14.15.1/node-v14.15.1-darwin-x64.tar.gz
Warning: Failed to create the file 
Warning: /Users/takashi/.nodebrew/src/v14.15.1/node-v14.15.1-darwin-x64.tar.gz:
Warning:  No such file or directory
                                                                                                                           0.0%
curl: (23) Failed writing body (0 != 978)
download failed: https://nodejs.org/dist/v14.15.1/node-v14.15.1-darwin-x64.tar.gz

// 推奨版をインストールがエラーとなる。ディレクトリがないから。
// https://nodejs.org/ja/
$ mkdir -p ~/.nodebrew/src

$ nodebrew install-binary v14.15.1
Fetching: https://nodejs.org/dist/v14.15.1/node-v14.15.1-darwin-x64.tar.gz
######################################################################################################################## 100.0%
Installed successfully
$ nodebrew use v14.15.1
$ node -v
v8.0.0
//バージョンが変わってない

// .bash_profile, .zshrc 等に下記を追記して
export PATH=$HOME/.nodebrew/current/bin:$PATH

// sourceする
$ source ~/.bash_profile または ~/.zshrc

```