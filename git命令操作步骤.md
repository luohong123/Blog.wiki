克隆代码地址： git clone ssh://git@192.168.122.175:/srv/ytgit/equipment.git equipment
$ git clone <版本库的网址>
git 密码：git

git跳过验证 git config --global http.sslVerify false

1.定位到equipment目录  cd equipment
2.将工作文件修改提交到本地暂存区 git add 
3. 将所有修改过的工作文件提交暂存区	git add . 空格
4.保存到本地并备注     git commit -m "修改创建时间"  
5.创建邮箱和名字       git config --global user.email "luohong@neusoft.com"
		       git config --global user.name "luohong"
6.重新保存             git commit -m '修改创建时间'

7.从分支更新代码       git pull origin dev  先更新再提交 dev表示分支
 
8.提交到分支           git push origin dev   
9.在webstorm 编辑器修改语言为ES6 设置-语言-javascrip-设置为ES6
10.npm install 把node_module下载下来
11.npm start 启动项目 192.168.0.120:8081 (本机端口)



				
npm install sass-loader node-sass --save-dev
