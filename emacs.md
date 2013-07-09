# .emacs のメモ書き

※ .emacsファイルの再読み込みは 
> M-x load-file RET ~/.emacs

http://d.hatena.ne.jp/gan2/20070704/1183522644

## ZenCoding で、\<TAB\>を押した時にzenが起動するのを変更

\<TAB\>を押した時はインデントしてほしいので、以下のように .init.el を変更
```
;; zencoding-mode
(require 'zencoding-mode)
(add-hook 'sgml-mode-hook 'zencoding-mode)
(define-key zencoding-mode-keymap (kbd "C-i") 'zencoding-expand-yas)
(define-key zencoding-mode-keymap( kbd "\t" ) 'yas-expand-from-trigger-key)
```
※ ZenCodingを無効にして M-x describe-key \<TAB\> でキーバインドを調べたら yas-expand-from-trigger-key が返ってきたので、それを利用した。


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


```
;;; highlight the current line
(require 'hl-line)
(global-hl-line-mode)
(setq hl-line-face 'bold )

;; 選択範囲をハイライト
(setq-default transient-mark-mode t)
```

```
;; anything
;; まず、install-elisp のコマンドを使える様にします。
(require 'install-elisp)
;; 次に、Elisp ファイルをインストールする場所を指定します。
(setq install-elisp-repository-directory "~/.elisp/")

;; (2) And put the following in your ~/.emacs startup file:
(require 'auto-install)
;; (3) Add this to your ~/.emacs to optionally specify a download directory:
(setq auto-install-directory "~/.emacs.d/elisp/")
;; (4) Optionally, if your computer is always connected Internet when Emacs start up,
;;     I recommend you add below to your ~/.emacs, to update package name when start up:
(auto-install-update-emacswiki-package-name t)
;;     And above setup is not necessary, because AutoInstall will automatically update
;;     package name when you just first call uto-install-from-emacswiki',
;;     above setup just avoid *delay* when you first call uto-install-from-emacswiki'.
;;
;; (5) I recommend you add below to your ~/.emacs for install-elisp users:
(auto-install-compatibility-setup)

;;; anything-startup.el --- anything.el startup file

;;; $Id: anything-startup.el,v 1.10 2010-02-04 19:57:31 rubikitch Exp $

;;;; Installation

;;; anything.el is just a framework and predefined configuration is in
;;; anything-config.el. You need install both to use anything
;;; practically.
;;;
;;; Note: anything-config.el loads anything.el.
(require 'anything-config)

;;; anything-match-plugin.el extends pattern matching. Some Anything
;;; Applications requires it. It is a must-have plugin now.
;;;
(require 'anything-match-plugin)

;;; If you use Japanese, you should install Migemo and anything-migemo.el.
;;;
;;; Migemo  http://0xcc.net/migemo/
(and (equal current-language-environment "Japanese")
     (require 'anything-migemo nil t))

;;; anything-complete.el replaces various completion with anything
;;; (like Icicles). Use Anything power for normal completion.
(when (require 'anything-complete nil t)
  ;; Automatically collect symbols by 150 secs
  (anything-lisp-complete-symbol-set-timer 150)
  (define-key emacs-lisp-mode-map "\C-\M-i" 'anything-lisp-complete-symbol-partial-match)
  (define-key lisp-interaction-mode-map "\C-\M-i" 'anything-lisp-complete-symbol-partial-match)
  ;; Comment if you do not want to replace completion commands with `anything'.
  (anything-read-string-mode 1)
  )

;;; anything-show-completion.el shows current selection prettily.
(require 'anything-show-completion)

;;; anything-auto-install.el integrates auto-install.el with anything.
(require 'anything-auto-install nil t)

;;; descbinds-anything.el replaces describe-bindings with anything interface.
(when (require 'descbinds-anything nil t)
  ;; Comment if you do not want to replace `describe-bindings' with `anything'.
  (descbinds-anything-install)
  )

;;; `anything-grep' replaces standard `grep' command.
(require 'anything-grep nil t)

(provide 'anything-startup)

;; How to save (DO NOT REMOVE!!)
;; (progn (magit-push) (emacswiki-post "anything-startup.el"))
;;; anything-startup.el ends here

;; anything-imenu
(require 'anything-startup)
(define-key global-map (kbd "s-a") 'anything-imenu)


(require 'anything)
(require 'anything-rcodetools)
;; Command to get all RI entries.
;;(setq rct-get-all-methods-command "PAGER=cat fri -l")
;; See docs
;;(define-key anything-map "\C-e" 'anything-execute-persistent-action)

```

http://www.goodpic.com/mt/archives2/2012/01/emacs_js2-mode_jade-mode.html
https://sites.google.com/site/genyamaguchi0/emacs
http://d.hatena.ne.jp/m-hiyama/20080627/1214549228