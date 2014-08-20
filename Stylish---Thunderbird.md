```
@namespace url(http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul);

/* フォルダペイン：フォント・文字色・背景色を変える */
#folderTree treechildren {
  color: #eee !important; /* 文字色 */
  background-color: #111 !important; /* 背景色 */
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

#threadTree > treechildren::-moz-tree-cell-text(unread) {
color: #afa !important;
font-weight: bold !important;
}

/* メッセージヘッダビュー：フォントや色を変える */
/* 「差出人」「件名」「宛先」 */
#msgHeaderView .headerName {
  color: #aaa !important; /* 文字色 */
  background-color: #111;
}

/* 「差出人」「件名」「宛先」の内容 */
#msgHeaderView *{
  color: #eee !important; /* 文字色 */
  background-color: #333 !important; /* 背景色 */
}

#messagepane{
 background-color:red;
}


/* フォルダペインの未読メッセージの表示色を緑色に変える */
/* single folder with unread messages */
#folderTree > treechildren::-moz-tree-cell-text(hasUnreadMessages-true) {
  color: #0f0 !important;
}
 
/* closed folder containing subfolder with unread messages */
#folderTree > treechildren::-moz-tree-cell-text(closed, subfoldersHaveUnreadMessages-true) {
  color: #0f0 !important;
}
 
/* open folder containing subfolder with unread messages */
#folderTree > treechildren::-moz-tree-cell-text(subfoldersHaveUnreadMessages-true) {
  color: #0f0 !important;
}


```