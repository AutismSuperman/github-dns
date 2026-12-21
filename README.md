# github-dns
**使用 github action 定时解析 github 最新的 dns 解析**。

没有kx上网是真的麻烦。

**如何使用**：

把 `host` 信息对应加入到 `hosts` 文件中即可

- Linux/Mac 系统：`/etc/hosts`  
- Windows 系统：`C:\Windows\System32\drivers\etc\hosts`  
- Android（安卓）系统：`/system/etc/hosts`

**推荐工具** [SwitchHosts](https://github.com/oldj/SwitchHosts)

使用 SwitchHosts 中的 **远程功能**

网址为  `https://fastly.jsdelivr.net/gh/AutismSuperman/github-dns/hosts`

![switchhosts-remote](https://raw.githubusercontent.com/AutismSuperman/github-dns/master/image/switchhosts-remote.png)


# update 2026-12-21 03:55:33
```
140.82.114.3                  github.com
185.199.111.105               github.blog
185.199.108.105               github.blog
185.199.109.105               github.blog
185.199.110.105               github.blog
140.82.112.30                 githubapp.com
140.82.114.29                 githubapp.com
140.82.113.29                 githubapp.com
140.82.113.30                 githubapp.com
140.82.114.30                 githubapp.com
140.82.112.29                 githubapp.com
140.82.114.5                  api.github.com
185.199.110.133               raw.github.com
185.199.111.133               raw.github.com
185.199.108.133               raw.github.com
185.199.109.133               raw.github.com
140.82.113.4                  gist.github.com
20.172.24.160                 octocaptcha.com
185.199.109.133               help.github.com
185.199.108.133               help.github.com
185.199.111.133               help.github.com
185.199.110.133               help.github.com
140.82.113.26                 live.github.com
140.82.113.17                 github.community
185.199.110.153               githubstatus.com
185.199.109.153               githubstatus.com
185.199.108.153               githubstatus.com
185.199.111.153               githubstatus.com
185.199.109.153               pages.github.com
185.199.110.153               pages.github.com
185.199.108.153               pages.github.com
185.199.111.153               pages.github.com
140.82.113.18                 status.github.com
140.82.113.14                 uploads.github.com
140.82.112.10                 nodeload.github.com
185.199.108.153               training.github.com
185.199.110.153               training.github.com
185.199.109.153               training.github.com
185.199.111.153               training.github.com
140.82.113.9                  codeload.github.com
185.199.110.215               github.githubassets.com
185.199.108.215               github.githubassets.com
185.199.109.215               github.githubassets.com
185.199.111.215               github.githubassets.com
185.199.109.133               raw.githubusercontent.com
185.199.111.133               raw.githubusercontent.com
185.199.108.133               raw.githubusercontent.com
185.199.110.133               raw.githubusercontent.com
185.199.109.133               gist.githubusercontent.com
185.199.110.133               gist.githubusercontent.com
185.199.111.133               gist.githubusercontent.com
185.199.108.133               gist.githubusercontent.com
185.199.108.133               camo.githubusercontent.com
185.199.109.133               camo.githubusercontent.com
185.199.111.133               camo.githubusercontent.com
185.199.110.133               camo.githubusercontent.com
185.199.110.133               cloud.githubusercontent.com
185.199.109.133               cloud.githubusercontent.com
185.199.108.133               cloud.githubusercontent.com
185.199.111.133               cloud.githubusercontent.com
185.199.111.133               media.githubusercontent.com
185.199.108.133               media.githubusercontent.com
185.199.109.133               media.githubusercontent.com
185.199.110.133               media.githubusercontent.com
16.15.207.248                 github-com.s3.amazonaws.com
16.15.212.193                 github-com.s3.amazonaws.com
16.15.163.66                  github-com.s3.amazonaws.com
16.15.162.12                  github-com.s3.amazonaws.com
52.217.228.210                github-com.s3.amazonaws.com
16.15.212.192                 github-com.s3.amazonaws.com
16.182.65.10                  github-com.s3.amazonaws.com
54.231.171.194                github-com.s3.amazonaws.com
151.101.193.194               github.global.ssl.fastly.net
151.101.1.194                 github.global.ssl.fastly.net
151.101.65.194                github.global.ssl.fastly.net
151.101.129.194               github.global.ssl.fastly.net
185.199.111.133               desktop.githubusercontent.com
185.199.109.133               desktop.githubusercontent.com
185.199.108.133               desktop.githubusercontent.com
185.199.110.133               desktop.githubusercontent.com
16.15.212.192                 github-cloud.s3.amazonaws.com
16.182.65.10                  github-cloud.s3.amazonaws.com
54.231.171.194                github-cloud.s3.amazonaws.com
16.15.207.248                 github-cloud.s3.amazonaws.com
16.15.163.66                  github-cloud.s3.amazonaws.com
52.217.228.210                github-cloud.s3.amazonaws.com
16.15.212.193                 github-cloud.s3.amazonaws.com
16.15.162.12                  github-cloud.s3.amazonaws.com
185.199.111.133               avatars.githubusercontent.com
185.199.109.133               avatars.githubusercontent.com
185.199.110.133               avatars.githubusercontent.com
185.199.108.133               avatars.githubusercontent.com
185.199.110.133               favicons.githubusercontent.com
185.199.109.133               favicons.githubusercontent.com
185.199.108.133               favicons.githubusercontent.com
185.199.111.133               favicons.githubusercontent.com
185.199.110.133               avatars0.githubusercontent.com
185.199.109.133               avatars0.githubusercontent.com
185.199.108.133               avatars0.githubusercontent.com
185.199.111.133               avatars0.githubusercontent.com
185.199.109.133               avatars1.githubusercontent.com
185.199.110.133               avatars1.githubusercontent.com
185.199.111.133               avatars1.githubusercontent.com
185.199.108.133               avatars1.githubusercontent.com
185.199.108.133               avatars2.githubusercontent.com
185.199.109.133               avatars2.githubusercontent.com
185.199.111.133               avatars2.githubusercontent.com
185.199.110.133               avatars2.githubusercontent.com
185.199.110.133               avatars3.githubusercontent.com
185.199.111.133               avatars3.githubusercontent.com
185.199.109.133               avatars3.githubusercontent.com
185.199.108.133               avatars3.githubusercontent.com
185.199.111.133               avatars4.githubusercontent.com
185.199.108.133               avatars4.githubusercontent.com
185.199.109.133               avatars4.githubusercontent.com
185.199.110.133               avatars4.githubusercontent.com
185.199.111.133               avatars5.githubusercontent.com
185.199.109.133               avatars5.githubusercontent.com
185.199.108.133               avatars5.githubusercontent.com
185.199.110.133               avatars5.githubusercontent.com
185.199.110.133               avatars6.githubusercontent.com
185.199.108.133               avatars6.githubusercontent.com
185.199.109.133               avatars6.githubusercontent.com
185.199.111.133               avatars6.githubusercontent.com
185.199.110.133               avatars7.githubusercontent.com
185.199.111.133               avatars7.githubusercontent.com
185.199.109.133               avatars7.githubusercontent.com
185.199.108.133               avatars7.githubusercontent.com
185.199.110.133               avatars8.githubusercontent.com
185.199.108.133               avatars8.githubusercontent.com
185.199.111.133               avatars8.githubusercontent.com
185.199.109.133               avatars8.githubusercontent.com
185.199.111.153               customer-stories-feed.github.com
185.199.110.153               customer-stories-feed.github.com
185.199.109.153               customer-stories-feed.github.com
185.199.108.153               customer-stories-feed.github.com
185.199.110.133               user-images.githubusercontent.com
185.199.109.133               user-images.githubusercontent.com
185.199.111.133               user-images.githubusercontent.com
185.199.108.133               user-images.githubusercontent.com
185.199.109.133               repository-images.githubusercontent.com
185.199.108.133               repository-images.githubusercontent.com
185.199.110.133               repository-images.githubusercontent.com
185.199.111.133               repository-images.githubusercontent.com
185.199.108.133               marketplace-screenshots.githubusercontent.com
185.199.110.133               marketplace-screenshots.githubusercontent.com
185.199.111.133               marketplace-screenshots.githubusercontent.com
185.199.109.133               marketplace-screenshots.githubusercontent.com
52.217.202.58                 github-production-user-asset-6210df.s3.amazonaws.com
16.182.18.58                  github-production-user-asset-6210df.s3.amazonaws.com
16.15.172.227                 github-production-user-asset-6210df.s3.amazonaws.com
16.182.100.202                github-production-user-asset-6210df.s3.amazonaws.com
16.15.191.131                 github-production-user-asset-6210df.s3.amazonaws.com
52.217.171.226                github-production-user-asset-6210df.s3.amazonaws.com
16.15.253.152                 github-production-user-asset-6210df.s3.amazonaws.com
16.15.223.165                 github-production-user-asset-6210df.s3.amazonaws.com
16.182.96.210                 github-production-release-asset-2e65be.s3.amazonaws.com
54.231.201.146                github-production-release-asset-2e65be.s3.amazonaws.com
16.182.42.42                  github-production-release-asset-2e65be.s3.amazonaws.com
16.15.244.48                  github-production-release-asset-2e65be.s3.amazonaws.com
16.15.236.105                 github-production-release-asset-2e65be.s3.amazonaws.com
52.216.50.186                 github-production-release-asset-2e65be.s3.amazonaws.com
16.182.32.170                 github-production-release-asset-2e65be.s3.amazonaws.com
16.15.244.126                 github-production-release-asset-2e65be.s3.amazonaws.com
16.182.100.202                github-production-repository-file-5c1aeb.s3.amazonaws.com
52.217.171.226                github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.172.227                 github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.191.131                 github-production-repository-file-5c1aeb.s3.amazonaws.com
16.182.18.58                  github-production-repository-file-5c1aeb.s3.amazonaws.com
52.217.202.58                 github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.223.165                 github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.253.152                 github-production-repository-file-5c1aeb.s3.amazonaws.com
```