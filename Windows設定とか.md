## AutoHotkey

AutoHotkey をインストールして、以下を設定。

```
!Space::Send, {vkF3sc029}		;Alt+Spaceで全角/半角キー

;; Excel編集用に、Ctrl-u でF2キー
#IfWinActive ahk_class XLMAIN
^u::Send, {F2}
#IfWinActive

```