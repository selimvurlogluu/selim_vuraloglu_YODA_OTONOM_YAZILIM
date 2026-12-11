# selim_vuraloglu_YODA_OTONOM_YAZILIM

# 1.Aşama Terminal Çıktısı

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git init
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint: 
hint: 	git config --global init.defaultBranch <name>
hint: 
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint: 
hint: 	git branch -m <name>
Initialized empty Git repository in /home/selim-vuraloglu/selim_vuraloglu_YODA_OTONOM_YAZILIM/.git/

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ echo "maksimum_hiz = 15" > makshiz.py
git status
git add makshiz.py
git commit -m "makshiz.py dosyasi eklnedi"
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	makshiz.py

nothing added to commit but untracked files present (use "git add" to track)
[master (root-commit) 73c5309] makshiz.py dosyasi eklnedi
 1 file changed, 1 insertion(+)
 create mode 100644 makshiz.py
 
selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git branch -M main

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git checkout -b branch1
Switched to a new branch 'branch1'

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git checkout main
git merge branch1
Switched to branch 'main'
Already up to date.

selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git log --oneline --graph --all
* 73c5309 (HEAD -> main, branch1) makshiz.py dosyasi eklnedi
selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git remote -v
origin	https://github.com/selimvurlogluu/selim_vuraloglu_YODA_OTONOM_YAZILIM.git (fetch)
origin	https://github.com/selimvurlogluu/selim_vuraloglu_YODA_OTONOM_YAZILIM.git (push)
selim-vuraloglu@selim-vuraloglu-OMEN-Gaming-Laptop-17-db1xxx:~/selim_vuraloglu_YODA_OTONOM_YAZILIM$ git push -u origin main
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 255 bytes | 255.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/selimvurlogluu/selim_vuraloglu_YODA_OTONOM_YAZILIM.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
