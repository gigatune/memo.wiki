.emacs のメモ書き

※ .emacsファイルの再読み込みは 
> M-x load-file RET ~/.emacs

```
(global-set-key "\C-h" 'delete-backward-char)
(global-set-key "\C-t" 'other-window)

;; Color select region
(transient-mark-mode 1)

;; For JavaScript
(setq font-lock-function-name-face 'my-function-face)
(setq font-lock-function-name-face 'default)
```
