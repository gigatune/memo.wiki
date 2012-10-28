#  アカウントとパスワード保存

* LKKeychain ( http://cocoadays.blogspot.jp/2011/05/ios-keychain-services-lkkeychain.html ) を使うと楽
* LKKeychain は ARC未対応なので、[Compile Sources]で Compiler Flags に '''-fno-objc-arc''' をセットすること
* その場合、Link Binary with Libraries で Security.framework を追加すること
