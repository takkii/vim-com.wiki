### vim-com (Neovim/Vim - command_list)

### ショートコマンド設定 (2023/3/1)

```markdown
command EnD !engine -d
command EnG !engine -g
command EnC !engine -c
command Jett !zinbeijett
command JettDoc !zinbeijett -h
command JettTimer !engine -d
command JettV !zinbeijett -v
command OfTwt !tubuyaki
command OfTwt2 !boyaki
command ZinbeiTimer !zinbei -d
command Zin !zinbei
command ZinLic !zinbei -l
command ZinDoc !zinbei -h
command ZinSta !zinbei -s
command ZinV !zinbei -v
command Fv !fl
command CH :CheckHealth
command Dcl :call dein#clear_state()
command Dup :call dein#update()
command Dcu :call dein#check_update(v:true)
command Din :call dein#install()
command UP :UpdateRemotePlugins
command PC :python3 print(sys.version)
command PV :echo has('python3')
command RC :ruby puts RUBY_DESCRIPTION
command RV :echo has('ruby')
command DefxF :Defx -columns=icons:filename:type
command ViHi :call Himekuri()
command Debug :lua require 'dap'.continue()
command Step :lua require 'dap'.continue()
command BreakPoint :lua require 'dap'.toggle_breakpoint()
command RPOpen :lua require('dap').repl.open()
command UIOpen :lua require("dapui").open()
command UIClose :lua require("dapui").close()
command UIToggle :lua require("dapui").toggle()
```

#### ※ Dcuを使うために

_.vimrc / init.vim_

```markdown
let g:dein#install_github_api_token = 'your github token'
```

#### dein.toml

```VimL
[[plugins]]
repo = 'takkii/vim-com'
```

#### Neovim / init.vim

```VimL
" else Config: start ---------------------

source ~/.config/nvim/repos/github.com/takkii/vim-com/plugins/refac.vim

or

source ~/.config/nvim/.cache/dein/repos/github.com/takkii/vim-com/plugins/refac.vim

" else Config: end -----------------------
```

#### Vim / .vimrc

```VimL
" else Config: start ---------------------

source ~/.vim/repos/github.com/takkii/vim-com/plugins/refac.vim

or

source ~/.cache/dein/repos/github.com/takkii/vim-com/plugins/refac.vim

" else Config: end -----------------------
```
