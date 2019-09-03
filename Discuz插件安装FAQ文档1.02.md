# 推荐接入配置
- 1. 推荐X3.4 Discuz版本
- 2. 推荐Linux服务器
- 3. 推荐webserver 为 nginx
- 4. 请确保网站的请求协议为https(百度小程序仅支持https请求)
- 5. 插件目前仅兼容utf-8和gbk编码

# 常见问题以及解决方案
## 问题一: 对接Discuz插件时,未发现配置
【问题现象】
   Discuz数据对接Tab最底部倒数第二行文件配置展示红字：『未发现配置文件』；
【解决方案】
1 确保论坛域名和AppSecret配置正确(注意域名后需添加"/", 如: http://www.smdiscuz.club/ );
2 查看业务日志, 日志目录如下: Path-to-DiscuzX/upload/data/log/201907_swan.log, 是否有设置域名和AppSecret的日志; 
例如:
> <?PHP exit;?> 2019-06-27 12:07:40 220.181.38.113 0 /plugin.php?action=selt&id=baidusm_smartprogram&mod=config&sign=ac789096e51e5b50a2583420455e86f81 set SECRETKEY = uFCm8VI********fnKAwQSkLTuy
> <?PHP exit;?> 2019-06-27 12:07:40 220.181.38.113 0 /plugin.php?action=selt&id=baidusm_smartprogram&mod=config&sign=ac789096e51e5b50a2583420455e86f81 set DOMAIN = https://www.******.cn
3 查看webserver的访问日志和错误日志, 排除通过插件的请求被拦截的情况;
4 排查数据库中是否有新建数据表: pre_swan_app_config 和 pre_login_token;
5 如果未出现插件请求被拦截的情况, 请把相关日志(访问日志,服务器错误日志以及业务日志)报给百度插件开发者;
6 清理论坛缓存；

## 问题二: 管理中心未发现"百度小程序" 选项
【问题现象】
插件拷贝到Path-to-DiscuzX/upload/source/plugin,    但在管理中心-应用Tab下面并未发现"百度小程序" ?
【解决方案】
进入到Path-to-DiscuzX/upload/source/plugin下,赋予插件目录权限,执行命令:
chmod -R 777 baidusm_smartprogram
备注: 
确保当前操作账户具备修改目录权限

## 问题三: 产品实验室对接成功, 但百度小程序无数据返回
【问题现象】
帖子页或者板块页数据为空。
【解决方案】
查看数据的编码格式，discuz论坛编码格式与插件的编码格式是否一致，否则请开发者自行设置，对齐三端的编码格式。

## 问题四：数据库安装失败
【问题现象】
新建数据库失败。
【解决方案】
1. 请保证当前连接数据库的账号具备建表权限，推荐root账户建表；
2. 手动执行建表，建表语句命令：
GBK编码建表SQL语句：
> CREATE TABLE IF NOT EXISTS `pre_swan_app_config` (
>   `id` mediumint(8) unsigned NOT NULL AUTO_INCREMENT,
>   `ad_config` text NOT NULL,
>   `is_effect` tinyint(1) NOT NULL DEFAULT '1',
>   `update_time` int(10) unsigned NOT NULL DEFAULT '0',
>   `create_time` int(10) unsigned NOT NULL DEFAULT '0',
>   PRIMARY KEY (`id`)
> ) ENGINE=MyISAM AUTO_INCREMENT=2 DEFAULT CHARSET=gbk;

> CREATE TABLE IF NOT EXISTS `pre_login_token` (
>   `id` mediumint(8) unsigned NOT NULL AUTO_INCREMENT,
>   `uid` mediumint(8) unsigned NOT NULL,
>   `username` char(15)  NOT NULL,
>   `token` varchar(150)  NOT NULL,
>   `is_effect` tinyint(1) NOT NULL DEFAULT '1',
>   `expire_time` int(10) unsigned NOT NULL,
>   `update_time` int(10) unsigned NOT NULL DEFAULT '0',
>   `create_time` int(10) unsigned NOT NULL DEFAULT '0',
>   PRIMARY KEY (`id`)
> ) ENGINE=MyISAM AUTO_INCREMENT=2 DEFAULT CHARSET=gbk;

UTF8编码建表SQL语句：
> CREATE TABLE IF NOT EXISTS `pre_swan_app_config` (
>   `id` mediumint(8) unsigned NOT NULL AUTO_INCREMENT,
>   `ad_config` text NOT NULL,
>   `is_effect` tinyint(1) NOT NULL DEFAULT '1',
>   `update_time` int(10) unsigned NOT NULL DEFAULT '0',
>   `create_time` int(10) unsigned NOT NULL DEFAULT '0',
>   PRIMARY KEY (`id`)
> ) ENGINE=MyISAM AUTO_INCREMENT=2 DEFAULT CHARSET=utf8;

> CREATE TABLE IF NOT EXISTS `pre_login_token` (
>   `id` mediumint(8) unsigned NOT NULL AUTO_INCREMENT,
>   `uid` mediumint(8) unsigned NOT NULL,
>   `username` char(15)  NOT NULL,
>   `token` varchar(150)  NOT NULL,
>   `is_effect` tinyint(1) NOT NULL DEFAULT '1',
>   `expire_time` int(10) unsigned NOT NULL,
>   `update_time` int(10) unsigned NOT NULL DEFAULT '0',
>   `create_time` int(10) unsigned NOT NULL DEFAULT '0',
>   PRIMARY KEY (`id`)
> ) ENGINE=MyISAM AUTO_INCREMENT=2 DEFAULT CHARSET=utf8;

## 问题五: 首页帖子流中图片未正常展示
【问题现象】 
     首页帖子流有个别网站图片存放在二级域名地址，导致首页图片访问失败。
【解决方案】
替换一下域名，更改一下图片路径即正常访问。如仍有问题，可联系百度插件开发者提供解决方案。

# 站长平台discuz反馈专区
:http://bbs.zhanzhang.baidu.com/thread-2184174-1-1.html


# 最新更新日期 - 20190801



# 附件一：Discuz接入全景图




