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