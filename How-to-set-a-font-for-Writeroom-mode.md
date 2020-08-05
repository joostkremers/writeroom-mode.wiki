# Setting a special font just for writeroom buffers

    (defun writeroom-set-june (arg)
       (setq buffer-face-mode-face '(:family "Junicode" :height 140))
       (buffer-face-mode arg))
    (add-to-list 'writeroom-global-effects 'writeroom-set-june)

Obv change "june" to whatever you want and the face too. Good luck♥