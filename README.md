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


# update 2026-12-07 06:09:17
```
140.82.114.4                  github.com
185.199.110.105               github.blog
185.199.109.105               github.blog
185.199.108.105               github.blog
185.199.111.105               github.blog
140.82.114.29                 githubapp.com
140.82.112.30                 githubapp.com
140.82.112.29                 githubapp.com
140.82.113.29                 githubapp.com
140.82.113.30                 githubapp.com
140.82.114.30                 githubapp.com
140.82.114.5                  api.github.com
185.199.110.133               raw.github.com
185.199.111.133               raw.github.com
185.199.108.133               raw.github.com
185.199.109.133               raw.github.com
140.82.113.4                  gist.github.com
140.82.112.3                  octocaptcha.com
185.199.109.133               help.github.com
185.199.111.133               help.github.com
185.199.110.133               help.github.com
185.199.108.133               help.github.com
140.82.113.26                 live.github.com
140.82.114.17                 github.community
185.199.108.153               githubstatus.com
185.199.110.153               githubstatus.com
185.199.111.153               githubstatus.com
185.199.109.153               githubstatus.com
185.199.111.153               pages.github.com
185.199.109.153               pages.github.com
185.199.110.153               pages.github.com
185.199.108.153               pages.github.com
140.82.114.18                 status.github.com
140.82.114.14                 uploads.github.com
140.82.113.9                  nodeload.github.com
185.199.108.153               training.github.com
185.199.109.153               training.github.com
185.199.110.153               training.github.com
185.199.111.153               training.github.com
140.82.113.9                  codeload.github.com
185.199.110.215               github.githubassets.com
185.199.108.215               github.githubassets.com
185.199.109.215               github.githubassets.com
185.199.111.215               github.githubassets.com
185.199.108.133               raw.githubusercontent.com
185.199.109.133               raw.githubusercontent.com
185.199.111.133               raw.githubusercontent.com
185.199.110.133               raw.githubusercontent.com
185.199.110.133               gist.githubusercontent.com
185.199.108.133               gist.githubusercontent.com
185.199.111.133               gist.githubusercontent.com
185.199.109.133               gist.githubusercontent.com
185.199.108.133               camo.githubusercontent.com
185.199.109.133               camo.githubusercontent.com
185.199.110.133               camo.githubusercontent.com
185.199.111.133               camo.githubusercontent.com
185.199.110.133               cloud.githubusercontent.com
185.199.109.133               cloud.githubusercontent.com
185.199.108.133               cloud.githubusercontent.com
185.199.111.133               cloud.githubusercontent.com
185.199.110.133               media.githubusercontent.com
185.199.111.133               media.githubusercontent.com
185.199.108.133               media.githubusercontent.com
185.199.109.133               media.githubusercontent.com
16.182.68.226                 github-com.s3.amazonaws.com
52.216.211.186                github-com.s3.amazonaws.com
52.217.167.42                 github-com.s3.amazonaws.com
16.15.215.187                 github-com.s3.amazonaws.com
54.231.170.114                github-com.s3.amazonaws.com
16.15.229.142                 github-com.s3.amazonaws.com
52.217.196.170                github-com.s3.amazonaws.com
16.15.229.197                 github-com.s3.amazonaws.com
151.101.129.194               github.global.ssl.fastly.net
151.101.193.194               github.global.ssl.fastly.net
151.101.65.194                github.global.ssl.fastly.net
151.101.1.194                 github.global.ssl.fastly.net
185.199.108.133               desktop.githubusercontent.com
185.199.110.133               desktop.githubusercontent.com
185.199.111.133               desktop.githubusercontent.com
185.199.109.133               desktop.githubusercontent.com
52.217.117.82                 github-cloud.s3.amazonaws.com
16.15.237.249                 github-cloud.s3.amazonaws.com
16.15.213.10                  github-cloud.s3.amazonaws.com
16.182.98.2                   github-cloud.s3.amazonaws.com
54.231.135.98                 github-cloud.s3.amazonaws.com
16.15.236.117                 github-cloud.s3.amazonaws.com
16.15.236.92                  github-cloud.s3.amazonaws.com
52.217.78.48                  github-cloud.s3.amazonaws.com
185.199.109.133               avatars.githubusercontent.com
185.199.111.133               avatars.githubusercontent.com
185.199.108.133               avatars.githubusercontent.com
185.199.110.133               avatars.githubusercontent.com
185.199.111.133               favicons.githubusercontent.com
185.199.110.133               favicons.githubusercontent.com
185.199.108.133               favicons.githubusercontent.com
185.199.109.133               favicons.githubusercontent.com
185.199.108.133               avatars0.githubusercontent.com
185.199.110.133               avatars0.githubusercontent.com
185.199.109.133               avatars0.githubusercontent.com
185.199.111.133               avatars0.githubusercontent.com
185.199.108.133               avatars1.githubusercontent.com
185.199.110.133               avatars1.githubusercontent.com
185.199.111.133               avatars1.githubusercontent.com
185.199.109.133               avatars1.githubusercontent.com
185.199.109.133               avatars2.githubusercontent.com
185.199.111.133               avatars2.githubusercontent.com
185.199.110.133               avatars2.githubusercontent.com
185.199.108.133               avatars2.githubusercontent.com
185.199.111.133               avatars3.githubusercontent.com
185.199.108.133               avatars3.githubusercontent.com
185.199.109.133               avatars3.githubusercontent.com
185.199.110.133               avatars3.githubusercontent.com
185.199.111.133               avatars4.githubusercontent.com
185.199.110.133               avatars4.githubusercontent.com
185.199.109.133               avatars4.githubusercontent.com
185.199.108.133               avatars4.githubusercontent.com
185.199.111.133               avatars5.githubusercontent.com
185.199.108.133               avatars5.githubusercontent.com
185.199.109.133               avatars5.githubusercontent.com
185.199.110.133               avatars5.githubusercontent.com
185.199.108.133               avatars6.githubusercontent.com
185.199.109.133               avatars6.githubusercontent.com
185.199.110.133               avatars6.githubusercontent.com
185.199.111.133               avatars6.githubusercontent.com
185.199.109.133               avatars7.githubusercontent.com
185.199.111.133               avatars7.githubusercontent.com
185.199.108.133               avatars7.githubusercontent.com
185.199.110.133               avatars7.githubusercontent.com
185.199.108.133               avatars8.githubusercontent.com
185.199.110.133               avatars8.githubusercontent.com
185.199.111.133               avatars8.githubusercontent.com
185.199.109.133               avatars8.githubusercontent.com
185.199.108.153               customer-stories-feed.github.com
185.199.109.153               customer-stories-feed.github.com
185.199.110.153               customer-stories-feed.github.com
185.199.111.153               customer-stories-feed.github.com
185.199.109.133               user-images.githubusercontent.com
185.199.110.133               user-images.githubusercontent.com
185.199.108.133               user-images.githubusercontent.com
185.199.111.133               user-images.githubusercontent.com
185.199.108.133               repository-images.githubusercontent.com
185.199.110.133               repository-images.githubusercontent.com
185.199.109.133               repository-images.githubusercontent.com
185.199.111.133               repository-images.githubusercontent.com
185.199.110.133               marketplace-screenshots.githubusercontent.com
185.199.109.133               marketplace-screenshots.githubusercontent.com
185.199.111.133               marketplace-screenshots.githubusercontent.com
185.199.108.133               marketplace-screenshots.githubusercontent.com
16.15.171.209                 github-production-user-asset-6210df.s3.amazonaws.com
52.216.40.18                  github-production-user-asset-6210df.s3.amazonaws.com
16.15.162.104                 github-production-user-asset-6210df.s3.amazonaws.com
16.15.191.71                  github-production-user-asset-6210df.s3.amazonaws.com
54.231.199.210                github-production-user-asset-6210df.s3.amazonaws.com
16.15.214.38                  github-production-user-asset-6210df.s3.amazonaws.com
16.15.159.29                  github-production-user-asset-6210df.s3.amazonaws.com
16.15.230.124                 github-production-user-asset-6210df.s3.amazonaws.com
52.216.209.130                github-production-release-asset-2e65be.s3.amazonaws.com
52.217.163.2                  github-production-release-asset-2e65be.s3.amazonaws.com
52.217.165.138                github-production-release-asset-2e65be.s3.amazonaws.com
52.217.143.50                 github-production-release-asset-2e65be.s3.amazonaws.com
16.15.254.45                  github-production-release-asset-2e65be.s3.amazonaws.com
16.15.229.249                 github-production-release-asset-2e65be.s3.amazonaws.com
16.15.237.76                  github-production-release-asset-2e65be.s3.amazonaws.com
16.15.253.17                  github-production-release-asset-2e65be.s3.amazonaws.com
16.182.67.162                 github-production-repository-file-5c1aeb.s3.amazonaws.com
16.182.64.138                 github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.246.138                 github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.207.169                 github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.237.228                 github-production-repository-file-5c1aeb.s3.amazonaws.com
52.217.197.26                 github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.212.31                  github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.236.172                 github-production-repository-file-5c1aeb.s3.amazonaws.com
```