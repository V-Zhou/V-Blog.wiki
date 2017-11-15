# CocoaPods 安装 2017

> 基于  
> Kevinxyg 在简书发表的文章 [CocoaPods安装方法-2017](http://www.jianshu.com/p/f43b5964f582)  
> 大雄不会飞 在简书发表的文章 [2017最新CocoaPods安装](http://www.jianshu.com/p/2c17b3d5c94c)  

电脑重装了 所以又重新安装了一遍CocoaPods 
主要分为三步
* 升级Ruby
* 更换源
* 安装CocoaPods

1. 升级Ruby 是因为 大雄不会飞 在文章中写的:
> CocoaPods目前安装需要Ruby的版本大于2.2.2,不然会报错：Error installing pods: activesupport requires Rubyversion >= 2.2.2。目前Mac系统默认自带是2.0，所以需要升级。  
2. 更换源 是因为有的同学没有梯子下载安装一些东西时候会非常慢
3. 安装CocoaPod 现在有了更加快速的方法 (在 大雄不会飞 的文章中发现)
  用这种方法安装很快 5分钟左右

~以下为详细安装过程~
- - - -
## 1. 升级Ruby
1. 查看当前ruby版本`ruby -v`
2. 安装rvm用来安装管理 ruby 版本 *第一步需要下载等待*
```
curl -L get.rvm.io | bash -s stable 

source ~/.bashrc

source ~/.bash_profile
```
3. 安装ruby版本 `rvm install 2.4.0`  *需要等待较长时间*
  如果需要看还能安装什么版本 `rvm list known`
4. 设置刚才安装的版本为默认版本 `rvm install 2.4.0` 
- - - -


## 2. 更换源
2017最新的rubygems镜像服务由ruby-china提供  第一步需要等待
```Shell
sudo gem update --system

gem sources --remove https://rubygems.org/

gem sources -a https://gems.ruby-china.org/
```
- - - -


## 3. 安装CocoaPods
网上教程大多是 
```
sudo gem install -n /usr/local/bin cocoapods

pod setup
```
整个过程非常慢 而且不知道进度多少了
[大雄不会飞](http://www.jianshu.com/p/2c17b3d5c94c)  发现下面这种方式可以看到进度且速度比较快
```
git clone https://git.coding.net/CocoaPods/Specs.git ~/.cocoapods/repos/master
```
完成后: 
![](https://ws4.sinaimg.cn/large/006tNc79gy1fhw5wrg6a8j315008igp0.jpg)



* 记住最后要执行
```
sudo gem install -n /usr/local/bin cocoapods
pod repo update
```

## 验证安装成功 
验证pod是否安装成功 我们来看一下pod版本   
现在是2017年7月 我这里最终安装好的为1.2.1
```
pod --version
```
如果看到了 pod 版本 恭喜✨

## 最后 
现在, 你可以流畅得使用 pod 来管理你的项目第三方了.  🌈
- - - -

> 至于 pod 的使用,  以及 pod 中 swift & objc 的混合使用, 以后整理好会发布在我的博客. 我的博客地址为  [V Blog  ( v-ios.com )](http://v-ios.com) 刚学会用django建站, 博客还比较简陋🤒