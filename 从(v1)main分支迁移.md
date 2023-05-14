<!--toc:start-->

-   [配置改变](#配置改变)
-   [功能增加](#功能增加)
<!--toc:end-->

## 配置改变

| 旧配置            | 新配置                | 说明                                        |
| ----------------- | --------------------- | ------------------------------------------- |
| db_path           | dir                   | 数据库文件和在线查询配置文件均在 dir 目录下 |
| view              | strategy.frontend     | 暂时由于只有一个 frontend 可供配置          |
| hover             | frontend.hover        |                                             |
| hover.keymap      | frontend.hover.keymap | 不再提供默认的快捷键设置                    |
| hover.keymap.play | 废弃                  | 请使用 TransPlay 命令代替                   |
| float             | 暂时移除              | 暂时没有很好的想法和经历                    |
| order             | frontend.hover.order  | 更多的支持, 详细见 default conf             |

从 v1 的默认配置迁移, 考虑复制以下配置到你的插件管理器中:

```lua
opts = {
    dir = os.getenv 'HOME' .. '/.vim/dict'
    frontend = {
        hover = {
            keymaps = {
                pageup       = '<C-u>',
                pagedown     = '<C-d>',
                pin          = '<leader>[',
                close        = '<leader>]',
                toggle_entry = '<leader>;',
            }
        }
    }
}
```

## 功能增加

-   支持

    -   **在线查询**
        -   百度
        -   有道
    -   查询失败信息设置
    -   **默认下载路径改为插件的目录**
    -   缓存已经查询了的单词
    -   **连续两下注意可以自动进入窗口**

-   动画的完善

    -   图标
    -   在线查询的动画风格

-   修复
    -   取消动画程序异常
    -   pin 多个窗口无法关闭
