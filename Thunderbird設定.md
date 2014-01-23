Stylish用
```
@namespace url(http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul);

#folderTree treechildren {
  color: #eee !important;
  background-color: #111 !important;
}

#threadTree > treechildren{
   color: #aaa;
}

#threadTree > treechildren::-moz-tree-row(odd) {
    background-color: #333 !important;
}

#threadTree > treechildren::-moz-tree-row(even) {
    background-color: #000 !important;
}

#threadTree treechildren::-moz-tree-row(selected) {
	background-color: #48c !important;
}

#msgHeaderView .headerName {
  color: #aaa !important;
  background-color: #111;
}

#msgHeaderView *{
  color: #eee !important;
  background-color: #333 !important;
}
```

引用部分のカラーは Library/Thunderbird/Profiles/profile/chrome/userContent.css を以下の内容で作成する
```
@charset "utf-8";
@namespace url(http://www.w3.org/1999/xhtml);

blockquote[type=cite] {
   color: #aaa !important;
   border-color: #aaa !important;
}

blockquote[type=cite] > blockquote {
   color: #999 !important;
   border-color: #999 !important;
}

blockquote[type=cite] > blockquote > blockquote {
   color: #777 !important;
   border-color: #777 !important;
}

```