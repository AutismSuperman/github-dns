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


# update 2026-12-14 12:23:41
```
140.82.113.3                  github.com
185.199.111.105               github.blog
185.199.110.105               github.blog
185.199.109.105               github.blog
185.199.108.105               github.blog
140.82.114.29                 githubapp.com
140.82.113.30                 githubapp.com
140.82.112.29                 githubapp.com
140.82.113.29                 githubapp.com
140.82.112.30                 githubapp.com
140.82.114.30                 githubapp.com
140.82.114.6                  api.github.com
185.199.109.133               raw.github.com
185.199.110.133               raw.github.com
185.199.108.133               raw.github.com
185.199.111.133               raw.github.com
140.82.114.3                  gist.github.com
4.236.95.112                  octocaptcha.com
185.199.110.133               help.github.com
185.199.108.133               help.github.com
185.199.111.133               help.github.com
185.199.109.133               help.github.com
140.82.114.25                 live.github.com
140.82.114.17                 github.community
185.199.108.153               githubstatus.com
185.199.110.153               githubstatus.com
185.199.111.153               githubstatus.com
185.199.109.153               githubstatus.com
185.199.109.153               pages.github.com
185.199.110.153               pages.github.com
185.199.108.153               pages.github.com
185.199.111.153               pages.github.com
140.82.114.18                 status.github.com
140.82.112.14                 uploads.github.com
140.82.113.10                 nodeload.github.com
185.199.108.153               training.github.com
185.199.109.153               training.github.com
185.199.111.153               training.github.com
185.199.110.153               training.github.com
140.82.113.10                 codeload.github.com
185.199.111.215               github.githubassets.com
185.199.109.215               github.githubassets.com
185.199.110.215               github.githubassets.com
185.199.108.215               github.githubassets.com
185.199.108.133               raw.githubusercontent.com
185.199.111.133               raw.githubusercontent.com
185.199.110.133               raw.githubusercontent.com
185.199.109.133               raw.githubusercontent.com
185.199.108.133               gist.githubusercontent.com
185.199.109.133               gist.githubusercontent.com
185.199.111.133               gist.githubusercontent.com
185.199.110.133               gist.githubusercontent.com
185.199.109.133               camo.githubusercontent.com
185.199.108.133               camo.githubusercontent.com
185.199.111.133               camo.githubusercontent.com
185.199.110.133               camo.githubusercontent.com
185.199.111.133               cloud.githubusercontent.com
185.199.108.133               cloud.githubusercontent.com
185.199.110.133               cloud.githubusercontent.com
185.199.109.133               cloud.githubusercontent.com
185.199.110.133               media.githubusercontent.com
185.199.109.133               media.githubusercontent.com
185.199.111.133               media.githubusercontent.com
185.199.108.133               media.githubusercontent.com
54.231.228.42                 github-com.s3.amazonaws.com
16.15.164.43                  github-com.s3.amazonaws.com
54.231.140.106                github-com.s3.amazonaws.com
52.217.77.48                  github-com.s3.amazonaws.com
16.15.207.241                 github-com.s3.amazonaws.com
52.217.80.64                  github-com.s3.amazonaws.com
16.182.40.138                 github-com.s3.amazonaws.com
16.15.214.187                 github-com.s3.amazonaws.com
151.101.129.194               github.global.ssl.fastly.net
151.101.193.194               github.global.ssl.fastly.net
151.101.65.194                github.global.ssl.fastly.net
151.101.1.194                 github.global.ssl.fastly.net
185.199.110.133               desktop.githubusercontent.com
185.199.111.133               desktop.githubusercontent.com
185.199.108.133               desktop.githubusercontent.com
185.199.109.133               desktop.githubusercontent.com
16.15.207.51                  github-cloud.s3.amazonaws.com
16.15.253.120                 github-cloud.s3.amazonaws.com
16.15.254.108                 github-cloud.s3.amazonaws.com
16.15.213.82                  github-cloud.s3.amazonaws.com
16.15.253.150                 github-cloud.s3.amazonaws.com
16.15.252.61                  github-cloud.s3.amazonaws.com
52.216.41.106                 github-cloud.s3.amazonaws.com
16.15.237.107                 github-cloud.s3.amazonaws.com
185.199.110.133               avatars.githubusercontent.com
185.199.111.133               avatars.githubusercontent.com
185.199.108.133               avatars.githubusercontent.com
185.199.109.133               avatars.githubusercontent.com
185.199.111.133               favicons.githubusercontent.com
185.199.109.133               favicons.githubusercontent.com
185.199.108.133               favicons.githubusercontent.com
185.199.110.133               favicons.githubusercontent.com
185.199.109.133               avatars0.githubusercontent.com
185.199.111.133               avatars0.githubusercontent.com
185.199.110.133               avatars0.githubusercontent.com
185.199.108.133               avatars0.githubusercontent.com
185.199.109.133               avatars1.githubusercontent.com
185.199.110.133               avatars1.githubusercontent.com
185.199.108.133               avatars1.githubusercontent.com
185.199.111.133               avatars1.githubusercontent.com
185.199.111.133               avatars2.githubusercontent.com
185.199.110.133               avatars2.githubusercontent.com
185.199.109.133               avatars2.githubusercontent.com
185.199.108.133               avatars2.githubusercontent.com
185.199.111.133               avatars3.githubusercontent.com
185.199.110.133               avatars3.githubusercontent.com
185.199.109.133               avatars3.githubusercontent.com
185.199.108.133               avatars3.githubusercontent.com
185.199.108.133               avatars4.githubusercontent.com
185.199.109.133               avatars4.githubusercontent.com
185.199.111.133               avatars4.githubusercontent.com
185.199.110.133               avatars4.githubusercontent.com
185.199.110.133               avatars5.githubusercontent.com
185.199.108.133               avatars5.githubusercontent.com
185.199.109.133               avatars5.githubusercontent.com
185.199.111.133               avatars5.githubusercontent.com
185.199.110.133               avatars6.githubusercontent.com
185.199.109.133               avatars6.githubusercontent.com
185.199.111.133               avatars6.githubusercontent.com
185.199.108.133               avatars6.githubusercontent.com
185.199.111.133               avatars7.githubusercontent.com
185.199.110.133               avatars7.githubusercontent.com
185.199.108.133               avatars7.githubusercontent.com
185.199.109.133               avatars7.githubusercontent.com
185.199.109.133               avatars8.githubusercontent.com
185.199.110.133               avatars8.githubusercontent.com
185.199.108.133               avatars8.githubusercontent.com
185.199.111.133               avatars8.githubusercontent.com
185.199.108.153               customer-stories-feed.github.com
185.199.109.153               customer-stories-feed.github.com
185.199.111.153               customer-stories-feed.github.com
185.199.110.153               customer-stories-feed.github.com
185.199.109.133               user-images.githubusercontent.com
185.199.108.133               user-images.githubusercontent.com
185.199.111.133               user-images.githubusercontent.com
185.199.110.133               user-images.githubusercontent.com
185.199.111.133               repository-images.githubusercontent.com
185.199.109.133               repository-images.githubusercontent.com
185.199.108.133               repository-images.githubusercontent.com
185.199.110.133               repository-images.githubusercontent.com
185.199.109.133               marketplace-screenshots.githubusercontent.com
185.199.110.133               marketplace-screenshots.githubusercontent.com
185.199.108.133               marketplace-screenshots.githubusercontent.com
185.199.111.133               marketplace-screenshots.githubusercontent.com
16.182.67.234                 github-production-user-asset-6210df.s3.amazonaws.com
16.15.171.47                  github-production-user-asset-6210df.s3.amazonaws.com
16.15.252.46                  github-production-user-asset-6210df.s3.amazonaws.com
52.217.206.186                github-production-user-asset-6210df.s3.amazonaws.com
16.15.213.125                 github-production-user-asset-6210df.s3.amazonaws.com
16.15.255.207                 github-production-user-asset-6210df.s3.amazonaws.com
52.217.198.234                github-production-user-asset-6210df.s3.amazonaws.com
52.216.51.194                 github-production-user-asset-6210df.s3.amazonaws.com
52.216.43.90                  github-production-release-asset-2e65be.s3.amazonaws.com
52.216.215.18                 github-production-release-asset-2e65be.s3.amazonaws.com
16.15.237.30                  github-production-release-asset-2e65be.s3.amazonaws.com
16.15.159.245                 github-production-release-asset-2e65be.s3.amazonaws.com
52.216.40.82                  github-production-release-asset-2e65be.s3.amazonaws.com
54.231.130.90                 github-production-release-asset-2e65be.s3.amazonaws.com
54.231.195.162                github-production-release-asset-2e65be.s3.amazonaws.com
16.15.237.169                 github-production-release-asset-2e65be.s3.amazonaws.com
16.15.255.207                 github-production-repository-file-5c1aeb.s3.amazonaws.com
52.216.51.194                 github-production-repository-file-5c1aeb.s3.amazonaws.com
52.217.206.186                github-production-repository-file-5c1aeb.s3.amazonaws.com
52.217.198.234                github-production-repository-file-5c1aeb.s3.amazonaws.com
16.182.67.234                 github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.171.47                  github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.252.46                  github-production-repository-file-5c1aeb.s3.amazonaws.com
16.15.213.125                 github-production-repository-file-5c1aeb.s3.amazonaws.com
```