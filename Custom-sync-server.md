
# Custom Sync Server

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

In spice-link sync panel, other than use github or gitee secret gist, could use a custom service to sync spice-link data:

- API url: your-custom-web-service-url
- jwt secret: your jwt secret to verify request and extract user id
- user id: custom user id

![Screen Shot 2023-07-14 at 09 07 09](https://github.com/spice-link/spice-link/assets/1641949/af1dcabf-f0e8-44c6-a060-b3b6a8b98ae6)


- method: PUT, should store request body json data, get user id from jwtData.id
- method: GET, should return stored spice-link sync data as json, get user id from jwtData.id
- method: POST, should return "ok", only when successfully get user id from jwtData.id

Check example sync service code:

- [spice-link-sync-server-cloudflare](https://github.com/spice-link/spice-link-sync-server-cloudflare)(recommanded): sync with free cloudflare worker and free cloudfalre D1 database
- [spice-link-sync-server-vercel](https://github.com/spice-link/spice-link-sync-server-vercel)
- [spice-link-sync-server-python](https://github.com/spice-link/spice-link-sync-server-python)
- [spice-link-sync-server-rust](https://github.com/spice-link/spice-link-sync-server-rust)

## 中文

在 spice-link 同步面板中，除了使用 GitHub 或 Gitee 秘密 gist，还可以使用自定义服务来同步 spice-link 数据：

- API url: your-custom-web-service-url
- jwt secret: your jwt secret to verify request and extract user id
- user id: custom user id

![Screen Shot 2023-07-14 at 09 07 09](https://github.com/spice-link/spice-link/assets/1641949/af1dcabf-f0e8-44c6-a060-b3b6a8b98ae6)


- method: PUT, should store request body json data, get user id from jwtData.id
- method: GET, should return stored spice-link sync data as json, get user id from jwtData.id
- method: POST, should return "ok", only when successfully get user id from jwtData.id

查看示例同步服务代码：

- [spice-link-sync-server-cloudflare](https://github.com/spice-link/spice-link-sync-server-cloudflare)(推荐): 使用免费的 cloudflare worker 和免费的 cloudflare D1 数据库同步
- [spice-link-sync-server-vercel](https://github.com/spice-link/spice-link-sync-server-vercel)
- [spice-link-sync-server-python](https://github.com/spice-link/spice-link-sync-server-python)
- [spice-link-sync-server-rust](https://github.com/spice-link/spice-link-sync-server-rust)
- [spice-link-sync-server-node](https://github.com/spice-link/spice-link-sync-server-node)
- [spice-link-sync-server-cpp](https://github.com/spice-link/spice-link-sync-server-cpp)
- [spice-link-sync-server-java](https://github.com/spice-link/spice-link-sync-server-java)
- [spice-link-sync-server-kotlin](https://github.com/spice-link/spice-link-sync-server-kotlin)
- [spice-link-sync-server-deno](https://github.com/spice-link/spice-link-sync-server-deno)
- [spice-link-sync-server-go](https://github.com/spice-link/spice-link-sync-server-go)
