#  アカウントとパスワード保存

* LKKeychain ( http://cocoadays.blogspot.jp/2011/05/ios-keychain-services-lkkeychain.html ) を使うと楽
* LKKeychain は ARC未対応なので、[Compile Sources]で Compiler Flags に '''-fno-objc-arc''' をセットすること
* その場合、Link Binary with Libraries で Security.framework を追加すること

# ISO8601日付フォーマットをNSDateに変換

    NSDateFormatter* formatter = [[NSDateFormatter alloc] init];
    [formatter setDateFormat:@"yyyy-MM-dd'T'HH:mm:ssZ"];
    NSDate* date = [formatter dateFromString:string];

とか

    NSDateFormatter *dateFormatter = [[NSDateFormatter alloc] init];
    [dateFormatter setDateFormat:@"yyyy-MM-ddEHH:mm:ssZ"];

とかいろいろネットに資料があるけど、iOS 5 ではうまく行かず。
(検証してから書いてる??)

うまく行ったのはこのコード。

    NSDateFormatter * formatter = [[NSDateFormatter alloc] init];
    [formatter setDateFormat:@"yyyy'-'MM'-'dd'T'HH':'mm':'ss'Z'"];
    NSDate *date = [formatter dateFromString:dateString];

    link：https://developer.apple.com/library/ios/#qa/qa1480/_index.html
http://stackoverflow.com/questions/2201216/is-there-a-simple-way-of-converting-an-iso8601-timestamp-to-a-formatted-nsdate
