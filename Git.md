## Git
### glossary
- working tree
- stage
- local repository
- remoto repository

### command
1. git add   
working tree -> stage  
git add [ファイル名]  
git add --all  
git add -A  

1. git reset  
addを取り消す。  
working treeのファイル状態は変更されない。  
git reset HEAD [ファイル名]  
最新のコミット状態に戻す。  

1. git rm [ファイル名]  
ファイルを削除してstageに登録する。  
この後commitが必要。  

1. git commit  
stage -> local repository

1. git checkout -- [ファイル名]  
--を指定するとcommitを取り消し、working treeのファイルを最新のコミット状態に戻す。

1. git diff    
working tree <-> stage  
git diff --cached  
stage <-> local repository  

1. git status  

1. git log  
git log --since="1 days ago" --until="2019/01/01"  
git log -n 10  
