## Run spice-link from command line（从命令行运行spice-link）

- Mac: `/Applications/spice-link.app/Contents/MacOS/spice-link`
- Linux: `path/to/spice-link`
- Windows: `path\to\spice-link.exe`

## Clear spice-link data（清除spice-link数据）

- Mac: `rm -rf ~/Library/Application\ Support/spice-link*`
- Linux: `rm -rf ~/.config/spice-link`
- Windows: delete `C:\Users\your-user-name\AppData\Roaming\spice-link`

## Clear spice-link config data（清除spice-link 配置数据）

- Mac: `rm -rf ~/Library/Application\ Support/spice-link/users/default_user/spice-link_data.db && rm -rf ~/Library/Application\ Support/spice-link/users/default_user/spice-link.data.nedb`
- Linux: `rm -rf ~/.config/spice-link/users/default_user/spice-link_data.db && rm -rf ~/.config/spice-link/users/default_user/spice-link.data.nedb`
- Windows: delete `C:\Users\your-user-name\AppData\Roaming\spice-link\users\default_user\spice-link_data.db` && delete `C:\Users\your-user-name\AppData\Roaming\spice-link\users\default_user\spice-link.data.nedb`

## spice-link data folder（spice-link数据文件夹）

- Mac: `~/Library/Application\ Support/spice-link/users/default_user`
- Linux: `~/.config/spice-link/users/default_user`
- Windows: `C:\Users\your-user-name\AppData\Roaming\spice-link\users\default_user`


## Dev in Ubuntu
By [damosse31](https://github.com/spice-link/spice-link/commits?author=damosse31)

If you encounter some errors when running ```npm run app``` like ```libatk1.0.so.0: cannot open shared object file``` or ```libgtk-3.so.0: cannot open shared object file``` you need to install some required libraries (example for Ubuntu in WSL 2) :

```bash
sudo apt install libatk1.0-0 libatk1.0-dev libatk-bridge2.0-0 libatk-bridge2.0-dev libgtk-3-0 libgtk-3-dev
```
