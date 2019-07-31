创建SSH
$cd ～/.ssh     //检查是否已经存在ssh
$ ssh-keygen -t rsa -C xxx@xx.com    XXX为自己的账户


代码的首次提交:
1:cd 项目地址
2:git init
3:git add .
4:git commit -m "这里边填写更新的信息描述"
5:git remote add origin https://github.com/XXXXXX

如果提示：fatal: remote origin already exists. 说明已经有仓库，可以删除之前的仓库
git remote rm origin
然后再次执行：git remote add origin https://github.com/XXXXXX

提交：git push -f origin master
如果有更新：git pull

后续提交：
git add . 
git commit -m "更新描述信息"
git push origin master//如果报错说本地文件夹不是最新，需要从服务器更新后再执行这一句，更新命令：git pull origin master
这里你看到没有-f，如果没有主分支，则需要加-f，也就是第一次推送到服务器需要，后面更新则不需要再加-f

