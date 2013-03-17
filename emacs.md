# .emacs のメモ書き

※ .emacsファイルの再読み込みは 
> M-x load-file RET ~/.emacs

http://d.hatena.ne.jp/gan2/20070704/1183522644

## el -> elc のコンパイル

> M-x byte-compile RET ~/.emacs.d/site-lisp/hoge.el

http://www.bookshelf.jp/soft/meadow_18.html

## 追加するelisp

* js2-mode http://d.hatena.ne.jp/m-hiyama/20080627/1214549228

## 自分用 .emacs

```
(global-set-key "\C-h" 'delete-backward-char)
(global-set-key "\C-t" 'other-window)

;; Color select region
(transient-mark-mode 1)

(when (load "js2" t)
(setq js2-cleanup-whitespace nil
js2-mirror-mode nil
js2-bounce-indent-flag nil)

(defun indent-and-back-to-indentation ()
(interactive)
(indent-for-tab-command)
(let ((point-of-indentation
(save-excursion
(back-to-indentation)
(point))))
(skip-chars-forward "\s " point-of-indentation)))
(define-key js2-mode-map "\C-i" 'indent-and-back-to-indentation)

(define-key js2-mode-map "\C-m" nil)

(add-to-list 'auto-mode-alist '("\\.js$" . js2-mode)))
```
http://www.goodpic.com/mt/archives2/2012/01/emacs_js2-mode_jade-mode.html
https://sites.google.com/site/genyamaguchi0/emacs
http://d.hatena.ne.jp/m-hiyama/20080627/1214549228