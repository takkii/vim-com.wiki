### 設定閲覧

```markdown
" VIM-PLUG
command PLI :PlugInstall
command PLU :PlugUpdate

" VERSION_CHECK
command CH :checkhealth
command UP :UpdateRemotePlugins
command PC :python3 print(sys.version)
command PV :echo has('python3')
command RC :ruby puts RUBY_DESCRIPTION
command RV :echo has('ruby')

" Defx-Icon
command DefxF :Defx -columns=icons:filename:type

" Himekuri, denops and VimScript
command DH :Himekuri
command VH :call Himekuri()
```

#### ドキュメント

> :h vim-com

※ 短縮コマンドと元コマンドを閲覧できます。

#### 設定例 (vim)

```VimL
" vim-com
if filereadable(expand('~/.vim/plugged/vim-com/plugins/refac.vim'))
  source ~/.vim/plugged/vim-com/plugins/refac.vim
endif
```

※ vim-plug管理のとき、.vimrc/.gvimrc/init.vimに書きます。
