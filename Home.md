<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [访问地址](#%E8%AE%BF%E9%97%AE%E5%9C%B0%E5%9D%80)
- [用户--根据token获取用户信息](#%E7%94%A8%E6%88%B7--%E6%A0%B9%E6%8D%AEtoken%E8%8E%B7%E5%8F%96%E7%94%A8%E6%88%B7%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B)
  - [返回](#%E8%BF%94%E5%9B%9E)
- [用户--后台用户登录](#%E7%94%A8%E6%88%B7--%E5%90%8E%E5%8F%B0%E7%94%A8%E6%88%B7%E7%99%BB%E5%BD%95)
  - [参数](#%E5%8F%82%E6%95%B0-1)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-1)
  - [返回](#%E8%BF%94%E5%9B%9E-1)
- [用户--pc普通用户登录](#%E7%94%A8%E6%88%B7--pc%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E7%99%BB%E5%BD%95)
  - [参数](#%E5%8F%82%E6%95%B0-2)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-2)
  - [返回](#%E8%BF%94%E5%9B%9E-2)
- [用户--创建后台用户](#%E7%94%A8%E6%88%B7--%E5%88%9B%E5%BB%BA%E5%90%8E%E5%8F%B0%E7%94%A8%E6%88%B7)
  - [参数](#%E5%8F%82%E6%95%B0-3)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-3)
  - [返回](#%E8%BF%94%E5%9B%9E-3)
- [用户--创建前台用户](#%E7%94%A8%E6%88%B7--%E5%88%9B%E5%BB%BA%E5%89%8D%E5%8F%B0%E7%94%A8%E6%88%B7)
  - [参数](#%E5%8F%82%E6%95%B0-4)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-4)
  - [返回](#%E8%BF%94%E5%9B%9E-4)
- [用户--人员管理-人员列表](#%E7%94%A8%E6%88%B7--%E4%BA%BA%E5%91%98%E7%AE%A1%E7%90%86-%E4%BA%BA%E5%91%98%E5%88%97%E8%A1%A8)
  - [参数](#%E5%8F%82%E6%95%B0-5)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-5)
  - [返回](#%E8%BF%94%E5%9B%9E-5)
- [用户--可添加部门的人员列表](#%E7%94%A8%E6%88%B7--%E5%8F%AF%E6%B7%BB%E5%8A%A0%E9%83%A8%E9%97%A8%E7%9A%84%E4%BA%BA%E5%91%98%E5%88%97%E8%A1%A8)
  - [参数](#%E5%8F%82%E6%95%B0-6)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-6)
  - [返回](#%E8%BF%94%E5%9B%9E-6)
- [用户--从部门删除用户](#%E7%94%A8%E6%88%B7--%E4%BB%8E%E9%83%A8%E9%97%A8%E5%88%A0%E9%99%A4%E7%94%A8%E6%88%B7)
  - [参数](#%E5%8F%82%E6%95%B0-7)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-7)
  - [返回](#%E8%BF%94%E5%9B%9E-7)
- [用户--修改用户信息](#%E7%94%A8%E6%88%B7--%E4%BF%AE%E6%94%B9%E7%94%A8%E6%88%B7%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-8)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-8)
  - [返回](#%E8%BF%94%E5%9B%9E-8)
- [用户--可设置为房间管理员的人员列表](#%E7%94%A8%E6%88%B7--%E5%8F%AF%E8%AE%BE%E7%BD%AE%E4%B8%BA%E6%88%BF%E9%97%B4%E7%AE%A1%E7%90%86%E5%91%98%E7%9A%84%E4%BA%BA%E5%91%98%E5%88%97%E8%A1%A8)
  - [参数](#%E5%8F%82%E6%95%B0-9)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-9)
  - [返回](#%E8%BF%94%E5%9B%9E-9)
- [用户--更新用户坐标](#%E7%94%A8%E6%88%B7--%E6%9B%B4%E6%96%B0%E7%94%A8%E6%88%B7%E5%9D%90%E6%A0%87)
  - [参数](#%E5%8F%82%E6%95%B0-10)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-10)
  - [返回](#%E8%BF%94%E5%9B%9E-10)
- [用户--获取坐标范围内用户](#%E7%94%A8%E6%88%B7--%E8%8E%B7%E5%8F%96%E5%9D%90%E6%A0%87%E8%8C%83%E5%9B%B4%E5%86%85%E7%94%A8%E6%88%B7)
  - [参数](#%E5%8F%82%E6%95%B0-11)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-11)
  - [返回](#%E8%BF%94%E5%9B%9E-11)
- [部门--获取企业信息](#%E9%83%A8%E9%97%A8--%E8%8E%B7%E5%8F%96%E4%BC%81%E4%B8%9A%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-12)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-12)
  - [返回](#%E8%BF%94%E5%9B%9E-12)
- [部门--部门列表](#%E9%83%A8%E9%97%A8--%E9%83%A8%E9%97%A8%E5%88%97%E8%A1%A8)
  - [参数](#%E5%8F%82%E6%95%B0-13)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-13)
  - [返回](#%E8%BF%94%E5%9B%9E-13)
- [部门--创建部门](#%E9%83%A8%E9%97%A8--%E5%88%9B%E5%BB%BA%E9%83%A8%E9%97%A8)
  - [参数](#%E5%8F%82%E6%95%B0-14)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-14)
  - [返回](#%E8%BF%94%E5%9B%9E-14)
- [部门--删除部门](#%E9%83%A8%E9%97%A8--%E5%88%A0%E9%99%A4%E9%83%A8%E9%97%A8)
  - [参数](#%E5%8F%82%E6%95%B0-15)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-15)
  - [返回](#%E8%BF%94%E5%9B%9E-15)
- [部门--修改部门信息](#%E9%83%A8%E9%97%A8--%E4%BF%AE%E6%94%B9%E9%83%A8%E9%97%A8%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-16)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-16)
  - [返回](#%E8%BF%94%E5%9B%9E-16)
- [用户--渠道-创建渠道](#%E7%94%A8%E6%88%B7--%E6%B8%A0%E9%81%93-%E5%88%9B%E5%BB%BA%E6%B8%A0%E9%81%93)
  - [参数](#%E5%8F%82%E6%95%B0-17)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-17)
  - [返回](#%E8%BF%94%E5%9B%9E-17)
- [用户--渠道-渠道列表](#%E7%94%A8%E6%88%B7--%E6%B8%A0%E9%81%93-%E6%B8%A0%E9%81%93%E5%88%97%E8%A1%A8)
  - [参数](#%E5%8F%82%E6%95%B0-18)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-18)
  - [返回](#%E8%BF%94%E5%9B%9E-18)
- [用户--渠道-修改渠道信息](#%E7%94%A8%E6%88%B7--%E6%B8%A0%E9%81%93-%E4%BF%AE%E6%94%B9%E6%B8%A0%E9%81%93%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-19)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-19)
  - [返回](#%E8%BF%94%E5%9B%9E-19)
- [用户--渠道-获取渠道信息](#%E7%94%A8%E6%88%B7--%E6%B8%A0%E9%81%93-%E8%8E%B7%E5%8F%96%E6%B8%A0%E9%81%93%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-20)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-20)
  - [返回](#%E8%BF%94%E5%9B%9E-20)
- [用户--小程序登录](#%E7%94%A8%E6%88%B7--%E5%B0%8F%E7%A8%8B%E5%BA%8F%E7%99%BB%E5%BD%95)
  - [参数](#%E5%8F%82%E6%95%B0-21)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-21)
  - [返回](#%E8%BF%94%E5%9B%9E-21)
- [房间--房间列表](#%E6%88%BF%E9%97%B4--%E6%88%BF%E9%97%B4%E5%88%97%E8%A1%A8)
  - [参数](#%E5%8F%82%E6%95%B0-22)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-22)
  - [返回](#%E8%BF%94%E5%9B%9E-22)
- [房间--创建房间](#%E6%88%BF%E9%97%B4--%E5%88%9B%E5%BB%BA%E6%88%BF%E9%97%B4)
  - [参数](#%E5%8F%82%E6%95%B0-23)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-23)
  - [返回](#%E8%BF%94%E5%9B%9E-23)
- [房间--获取房间token](#%E6%88%BF%E9%97%B4--%E8%8E%B7%E5%8F%96%E6%88%BF%E9%97%B4token)
  - [参数](#%E5%8F%82%E6%95%B0-24)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-24)
  - [返回](#%E8%BF%94%E5%9B%9E-24)
- [房间--修改房间信息](#%E6%88%BF%E9%97%B4--%E4%BF%AE%E6%94%B9%E6%88%BF%E9%97%B4%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-25)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-25)
  - [返回](#%E8%BF%94%E5%9B%9E-25)
- [房间--删除房间](#%E6%88%BF%E9%97%B4--%E5%88%A0%E9%99%A4%E6%88%BF%E9%97%B4)
  - [参数](#%E5%8F%82%E6%95%B0-26)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-26)
  - [返回](#%E8%BF%94%E5%9B%9E-26)
- [房间--获取房间观看拉流地址](#%E6%88%BF%E9%97%B4--%E8%8E%B7%E5%8F%96%E6%88%BF%E9%97%B4%E8%A7%82%E7%9C%8B%E6%8B%89%E6%B5%81%E5%9C%B0%E5%9D%80)
  - [参数](#%E5%8F%82%E6%95%B0-27)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-27)
  - [返回](#%E8%BF%94%E5%9B%9E-27)
- [报警--创建报警类型](#%E6%8A%A5%E8%AD%A6--%E5%88%9B%E5%BB%BA%E6%8A%A5%E8%AD%A6%E7%B1%BB%E5%9E%8B)
  - [参数](#%E5%8F%82%E6%95%B0-28)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-28)
  - [返回](#%E8%BF%94%E5%9B%9E-28)
- [报警--报警类型列表](#%E6%8A%A5%E8%AD%A6--%E6%8A%A5%E8%AD%A6%E7%B1%BB%E5%9E%8B%E5%88%97%E8%A1%A8)
  - [参数](#%E5%8F%82%E6%95%B0-29)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-29)
  - [返回](#%E8%BF%94%E5%9B%9E-29)
- [报警--删除报警类型](#%E6%8A%A5%E8%AD%A6--%E5%88%A0%E9%99%A4%E6%8A%A5%E8%AD%A6%E7%B1%BB%E5%9E%8B)
  - [参数](#%E5%8F%82%E6%95%B0-30)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-30)
  - [返回](#%E8%BF%94%E5%9B%9E-30)
- [报警--更新报警类型](#%E6%8A%A5%E8%AD%A6--%E6%9B%B4%E6%96%B0%E6%8A%A5%E8%AD%A6%E7%B1%BB%E5%9E%8B)
  - [参数](#%E5%8F%82%E6%95%B0-31)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-31)
  - [返回](#%E8%BF%94%E5%9B%9E-31)
- [报警--报警统计记录](#%E6%8A%A5%E8%AD%A6--%E6%8A%A5%E8%AD%A6%E7%BB%9F%E8%AE%A1%E8%AE%B0%E5%BD%95)
  - [参数](#%E5%8F%82%E6%95%B0-32)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-32)
  - [返回](#%E8%BF%94%E5%9B%9E-32)
- [报警--新报警记录](#%E6%8A%A5%E8%AD%A6--%E6%96%B0%E6%8A%A5%E8%AD%A6%E8%AE%B0%E5%BD%95)
  - [参数](#%E5%8F%82%E6%95%B0-33)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-33)
  - [返回](#%E8%BF%94%E5%9B%9E-33)
- [报警--新参与记录](#%E6%8A%A5%E8%AD%A6--%E6%96%B0%E5%8F%82%E4%B8%8E%E8%AE%B0%E5%BD%95)
  - [参数](#%E5%8F%82%E6%95%B0-34)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-34)
  - [返回](#%E8%BF%94%E5%9B%9E-34)
- [报警--参与者记录](#%E6%8A%A5%E8%AD%A6--%E5%8F%82%E4%B8%8E%E8%80%85%E8%AE%B0%E5%BD%95)
  - [参数](#%E5%8F%82%E6%95%B0-35)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-35)
  - [返回](#%E8%BF%94%E5%9B%9E-35)
- [用户--APP登录](#%E7%94%A8%E6%88%B7--app%E7%99%BB%E5%BD%95)
  - [参数](#%E5%8F%82%E6%95%B0-36)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-36)
  - [返回](#%E8%BF%94%E5%9B%9E-36)
- [用户--对应的leancloud推送的id](#%E7%94%A8%E6%88%B7--%E5%AF%B9%E5%BA%94%E7%9A%84leancloud%E6%8E%A8%E9%80%81%E7%9A%84id)
  - [参数](#%E5%8F%82%E6%95%B0-37)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-37)
  - [返回](#%E8%BF%94%E5%9B%9E-37)
- [用户--IOS对应的leancloud推送的deviceToken](#%E7%94%A8%E6%88%B7--ios%E5%AF%B9%E5%BA%94%E7%9A%84leancloud%E6%8E%A8%E9%80%81%E7%9A%84devicetoken)
  - [参数](#%E5%8F%82%E6%95%B0-38)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-38)
  - [返回](#%E8%BF%94%E5%9B%9E-38)
- [用户--推送消息到APP](#%E7%94%A8%E6%88%B7--%E6%8E%A8%E9%80%81%E6%B6%88%E6%81%AF%E5%88%B0app)
  - [参数](#%E5%8F%82%E6%95%B0-39)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-39)
  - [返回](#%E8%BF%94%E5%9B%9E-39)
- [用户--地图找人推送消息到APP](#%E7%94%A8%E6%88%B7--%E5%9C%B0%E5%9B%BE%E6%89%BE%E4%BA%BA%E6%8E%A8%E9%80%81%E6%B6%88%E6%81%AF%E5%88%B0app)
  - [参数](#%E5%8F%82%E6%95%B0-40)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-40)
  - [返回](#%E8%BF%94%E5%9B%9E-40)
- [报警--无人接警时自动转发紧急联系人](#%E6%8A%A5%E8%AD%A6--%E6%97%A0%E4%BA%BA%E6%8E%A5%E8%AD%A6%E6%97%B6%E8%87%AA%E5%8A%A8%E8%BD%AC%E5%8F%91%E7%B4%A7%E6%80%A5%E8%81%94%E7%B3%BB%E4%BA%BA)
  - [参数](#%E5%8F%82%E6%95%B0-41)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-41)
  - [返回](#%E8%BF%94%E5%9B%9E-41)
- [报警--结束直播，生成录播](#%E6%8A%A5%E8%AD%A6--%E7%BB%93%E6%9D%9F%E7%9B%B4%E6%92%AD%E7%94%9F%E6%88%90%E5%BD%95%E6%92%AD)
  - [参数](#%E5%8F%82%E6%95%B0-42)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-42)
  - [返回](#%E8%BF%94%E5%9B%9E-42)
- [报警--获取正在处理的报警事件](#%E6%8A%A5%E8%AD%A6--%E8%8E%B7%E5%8F%96%E6%AD%A3%E5%9C%A8%E5%A4%84%E7%90%86%E7%9A%84%E6%8A%A5%E8%AD%A6%E4%BA%8B%E4%BB%B6)
  - [参数](#%E5%8F%82%E6%95%B0-43)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-43)
  - [返回](#%E8%BF%94%E5%9B%9E-43)
- [报警--开启或者关闭当前报警的直播](#%E6%8A%A5%E8%AD%A6--%E5%BC%80%E5%90%AF%E6%88%96%E8%80%85%E5%85%B3%E9%97%AD%E5%BD%93%E5%89%8D%E6%8A%A5%E8%AD%A6%E7%9A%84%E7%9B%B4%E6%92%AD)
  - [参数](#%E5%8F%82%E6%95%B0-44)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-44)
  - [返回](#%E8%BF%94%E5%9B%9E-44)
- [报警--直播获取房间信息](#%E6%8A%A5%E8%AD%A6--%E7%9B%B4%E6%92%AD%E8%8E%B7%E5%8F%96%E6%88%BF%E9%97%B4%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-45)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-45)
  - [返回](#%E8%BF%94%E5%9B%9E-45)
- [报警--设置聊天审核开启关闭](#%E6%8A%A5%E8%AD%A6--%E8%AE%BE%E7%BD%AE%E8%81%8A%E5%A4%A9%E5%AE%A1%E6%A0%B8%E5%BC%80%E5%90%AF%E5%85%B3%E9%97%AD)
  - [参数](#%E5%8F%82%E6%95%B0-46)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-46)
  - [返回](#%E8%BF%94%E5%9B%9E-46)
- [报警--发送新的聊天](#%E6%8A%A5%E8%AD%A6--%E5%8F%91%E9%80%81%E6%96%B0%E7%9A%84%E8%81%8A%E5%A4%A9)
  - [参数](#%E5%8F%82%E6%95%B0-47)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-47)
  - [返回](#%E8%BF%94%E5%9B%9E-47)
- [报警--获取聊天list](#%E6%8A%A5%E8%AD%A6--%E8%8E%B7%E5%8F%96%E8%81%8A%E5%A4%A9list)
  - [参数](#%E5%8F%82%E6%95%B0-48)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-48)
  - [返回](#%E8%BF%94%E5%9B%9E-48)
- [企业--有因管理员获取所有企业列表](#%E4%BC%81%E4%B8%9A--%E6%9C%89%E5%9B%A0%E7%AE%A1%E7%90%86%E5%91%98%E8%8E%B7%E5%8F%96%E6%89%80%E6%9C%89%E4%BC%81%E4%B8%9A%E5%88%97%E8%A1%A8)
  - [参数](#%E5%8F%82%E6%95%B0-49)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-49)
  - [返回](#%E8%BF%94%E5%9B%9E-49)
- [企业--删除企业](#%E4%BC%81%E4%B8%9A--%E5%88%A0%E9%99%A4%E4%BC%81%E4%B8%9A)
  - [参数](#%E5%8F%82%E6%95%B0-50)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-50)
  - [返回](#%E8%BF%94%E5%9B%9E-50)
- [企业--修改企业信息](#%E4%BC%81%E4%B8%9A--%E4%BF%AE%E6%94%B9%E4%BC%81%E4%B8%9A%E4%BF%A1%E6%81%AF)
  - [参数](#%E5%8F%82%E6%95%B0-51)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-51)
  - [返回](#%E8%BF%94%E5%9B%9E-51)
- [直播--获取当前报警的直播设置状态](#%E7%9B%B4%E6%92%AD--%E8%8E%B7%E5%8F%96%E5%BD%93%E5%89%8D%E6%8A%A5%E8%AD%A6%E7%9A%84%E7%9B%B4%E6%92%AD%E8%AE%BE%E7%BD%AE%E7%8A%B6%E6%80%81)
  - [参数](#%E5%8F%82%E6%95%B0-52)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-52)
  - [返回](#%E8%BF%94%E5%9B%9E-52)
  - [返回](#%E8%BF%94%E5%9B%9E-53)
- [直播--观看直播页面所需参数](#%E7%9B%B4%E6%92%AD--%E8%A7%82%E7%9C%8B%E7%9B%B4%E6%92%AD%E9%A1%B5%E9%9D%A2%E6%89%80%E9%9C%80%E5%8F%82%E6%95%B0)
  - [参数](#%E5%8F%82%E6%95%B0-53)
    - [请求示例](#%E8%AF%B7%E6%B1%82%E7%A4%BA%E4%BE%8B-53)
  - [返回](#%E8%BF%94%E5%9B%9E-54)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## 访问地址

线上访问地址: 

测试访问地址: https://apitest2.youinsh.cn


## 用户--根据token获取用户信息
```
GET /api/v1/user/userinfo/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/user/userinfo/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "result": {
        "user_id": "2",//user的id
        "userinfo_id": 2,//userinfo的id
        "enterprise": "2",//企业id
        "user_info_id": "aafddb36180511eabc5100163e0035bf",//用户唯一标识符
        "name": "张军测试1",//名字
        "nickname": null,//昵称
        "position": "",//职位
        "tel": "1392019392",//电话
        "image": "static/system/images/user/user-default.png",//头像。最好更新为https全部地址
        "longitude": "0.000000",//经度
        "latitude": "0.000000"//纬度
    },
    "msg": "success"
}
```


## 用户--后台用户登录
```
POST  /api/v1/user/system/login/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|username|`str`|是|用户名|
|password|`str`|是|密码|


#### 请求示例
```json
POST  /api/v1/user/system/login/

Content-Type: application/json
{
    "username":"xxx",
    "password":"xxx"
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "jwt_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NzI1Mjk0ODIsImVtYWlsIjoiIiwidXNlcm5hbWUiOiJhZGFtIiwidXNlcl9pZCI6Mn0.OaPS5gC5ka_aqUqPNbLLyZXPHCo75onRPff3bZx1ctg",
        "exprise_time": 1572529482
    }
}
```


## 用户--pc普通用户登录
```
POST  /api/v1/user/login/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|username|`str`|是|用户名|
|password|`str`|是|密码|


#### 请求示例
```json
POST  /api/v1/user/login/

Content-Type: application/json
{
    "username":"xxx",
    "password":"xxx"
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "jwt_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NzI1Mjk0ODIsImVtYWlsIjoiIiwidXNlcm5hbWUiOiJhZGFtIiwidXNlcl9pZCI6Mn0.OaPS5gC5ka_aqUqPNbLLyZXPHCo75onRPff3bZx1ctg",
        "exprise_time": 1572529482
    }
}
```


## 用户--创建后台用户
```
POST  /api/v1/user/system/create_user/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|username|`str`|是|用户名|
|password|`str`|是|密码|
|name|`str`|是|姓名|
|phone|`str`|是|手机号码|
|org_name|`str`|是|后台企业名|
|image|`str`|否|企业logo|



#### 请求示例
```json
POST  /api/v1/user/system/create_user/

Content-Type: application/json
{
    "username": "adam1",
    "password": "123456",
    "name": "张军测试1",
    "phone": "1392019392",
    "org_name": "张企业",
    "image": "https://yingjizhihui/static/logo.jpg"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 用户--创建前台用户
```
POST  /api/v1/user/create_ordinary_user/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|username|`str`|是|用户名|
|password|`str`|是|密码|
|name|`str`|是|姓名|
|phone|`str`|是|手机号码|
|department|`int`|是|所属的部门id|
|position|`str`|是|职位|

#### 请求示例
```json
POST  /api/v1/user/create_ordinary_user/

Content-Type: application/json
{
    "department": 1,
    "name": "小张",
    "position": "保安",
    "phone": "1231213",
    "username": "xiaozhang",
    "password": "123456"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 用户--人员管理-人员列表
```
GET /api/v1/user/personnel_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/user/personnel_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "next": null,
    "msg": "success",
    "count": 2,
    "result": [
        {
            "user": "4",    //用户id
            "department_id": "1",//部门id
            "department_name": "技术部",//部门名称
            "user_info": {
                "userinfo_id": 4,//userinfo的id
                "name": "小强",//姓名
                "nickname": null,//昵称
                "position": "业务员",//职位
                "tel": "13123213",//手机
                "is_emergency_user": 0 //是否为紧急联系人
            }
        },
        {
            "user": "5",
            "department_id": "1",
            "department_name": "技术部",
            "user_info": {
                "userinfo_id": 5,
                "name": "小网",
                "nickname": null,
                "position": "违法",
                "tel": "1312321213",
                "is_emergency_user": 1
            }
        }
    ],
    "code": 200,
    "previous": null
}
```

## 用户--可添加部门的人员列表
```
GET /api/v1/user/list_user/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/user/list_user/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": [
        {
            "user_id": "6",//用户id
            "userinfo_id": 6,//用户信息表的id
            "name": "小张",//姓名
            "nickname": null,//昵称
            "position": "保安",//职位
            "tel": "1231213"//手机
        }
    ],
    "code": 200,
    "next": null,
    "count": 1,
    "msg": "success",
    "previous": null
}
```




## 用户--从部门删除用户
```
POST  /api/v1/user/del_personnel/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|user_id|`int`|是|用户id|

#### 请求示例
```json
POST  /api/v1/user/del_personnel/

Content-Type: application/json
{
    "user_id": 1,
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 用户--修改用户信息
```
POST  /api/v1/user/up_personnel/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|user_id|`int`|是|用户id|
|name|`str`|否|用户姓名|
|nickname|`str`|否|昵称|
|position|`str`|否|职位|
|tel|`str`|否|手机号码|

#### 请求示例
```json
POST  /api/v1/user/up_personnel/
参数不修改的不用带入接口，修改哪个带入哪个
Content-Type: application/json
{
    "user_id": 1,
    "name":"喝咖啡后"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 用户--可设置为房间管理员的人员列表
```
GET /api/v1/user/system/short_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/user/system/short_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": [
        {
            "user_id": "5",//用户id
            "userinfo_id": 5,//用户资料表id
            "name": "小王",//姓名
            "nickname": null,//昵称
            "position": "网管",//职位
            "tel": "13838383838"//手机
        },
        {
            "user_id": "6",
            "userinfo_id": 6,
            "name": "小张",
            "nickname": null,
            "position": "保安",
            "tel": "1231213"
        }
    ]
}
```



## 用户--更新用户坐标
```
POST  /api/v1/user/up_location/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|longitude|`float`|是|用户经度|
|latitude|`float`|是|纬度|

#### 请求示例
```json
POST  /api/v1/user/up_location/

Content-Type: application/json
{
    "longitude": 1121212,
    "latitude":12122
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```



## 用户--获取坐标范围内用户
```
POST  /api/v1/user/range/user_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|longitude|`float`|是|经度|
|latitude|`float`|是|纬度|
|distance|`int`|是|距离单位为km|

#### 请求示例
```json
POST  /api/v1/user/up_location/

Content-Type: application/json
{
    "longitude": 1121212,
    "latitude":12122,
    "distance":3
}
```
### 返回
```json
{
    "msg": "success",
    "result": [
        {
            "user_id": "2",
            "userinfo_id": 2,
            "enterprise": "2",
            "name": "张军测试1",
            "nickname": null,
            "position": "",
            "tel": "1392019392",
            "image": "static/system/images/user/user-default.png",
            "longitude": "121.386265",
            "latitude": "31.185916"
        },
        {
            "user_id": "3",
            "userinfo_id": 3,
            "enterprise": "2",
            "name": "张军测试1",
            "nickname": null,
            "position": "",
            "tel": "1392019392",
            "image": "static/system/images/user/user-default.png",
            "longitude": "121.386535",
            "latitude": "31.186596"
        },
        {
            "user_id": "4",
            "userinfo_id": 4,
            "enterprise": "2",
            "name": "小强",
            "nickname": null,
            "position": "业务员",
            "tel": "13123213",
            "image": "static/system/images/user/user-default.png",
            "longitude": "121.386759",
            "latitude": "31.185152"
        }
    ],
    "code": 200
}
```



## 部门--获取企业信息
```
GET /api/v1/enterprise/enterprise_info/{{enterprise_id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/enterprise/enterprise_info/6/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "result": {
            "id": 6,//企业id
            "org_name": "测试企业",//企业名称
            "leancloud_room_id": "5df8c5e521b47e00652fc71d", //当前企业下leanclound房间id
            "backend_logo": null,//企业logo地址
            "identity": "local"//企业的渠道标识


        },
    "msg": "success"
}
```



## 部门--部门列表
```
GET /api/v1/enterprise/list_department/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/enterprise/list_department/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "code": 200,
    "previous": null,
    "result": [
        {
            "id": 1,//部门id
            "name": "技术部",//部门名称
            "description": "技术部门的介绍",//部门介绍
            "enterprise": "2",//所属企业
            "active": 1,//是否允许显示
            "create_time": "2019-10-25T09:18:40.207669"
        },
        {
            "id": 2,
            "name": "行政部",
            "description": "行政部门的介绍",
            "enterprise": "2",
            "active": 1,
            "create_time": "2019-10-25T09:19:15.975261"
        },
        {
            "id": 3,
            "name": "设计部",
            "description": "设计部门的介绍",
            "enterprise": "2",
            "active": 1,
            "create_time": "2019-10-25T09:26:14.719459"
        }
    ],
    "count": 3,
    "msg": "success",
    "next": null
}
```


## 部门--创建部门
```
POST  /api/v1/enterprise/create_department/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|name|`str`|是|部门名称|
|description|`str`|是|部门简介|

#### 请求示例
```json
POST  /api/v1/enterprise/create_department/

Content-Type: application/json
{
    "name": "xx",
    "description": "ss"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 部门--删除部门
```
POST  /api/v1/enterprise/del_department/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|department_id|`int`|是|部门id|

#### 请求示例
```json
POST  /api/v1/enterprise/del_department/

Content-Type: application/json
{
    "department_id": 1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 部门--修改部门信息
```
POST  /api/v1/enterprise/up_department/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|department_id|`int`|是|部门id|
|name|`str`|否|部门名称|
|description|`str`|否|部门简介|


#### 请求示例
```json
POST  /api/v1/enterprise/up_department/
修改哪个参数带入哪个参数，不修改不带入
Content-Type: application/json
{
    "department_id": 1,
    "name":"xx"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 用户--渠道-创建渠道
```
POST  /api/v1/user/system/create_channel/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|channel_name|`str`|是|渠道名称|
|identity|`str`|是|渠道标识|
|api_url|`str`|是|接口调用域名|
|enterprise_id|`str`|是|企业id|
|active|`str`|是|是否允许默认1|


#### 请求示例
```json
POST  /api/v1/user/system/create_channel/
Content-Type: application/json
{
	"channel_name":"扎根测试",
	"identity":"local",
	"api_url":"https://apitest2.youinsh.cn",
	"enterprise_id":"3",
	"active":1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 用户--渠道-渠道列表
```
GET /api/v1/user/system/channel_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/user/system/channel_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "msg": "success",
    "code": 200,
    "next": null,
    "previous": null,
    "result": [
        {
            "id": 1,//id
            "channel_name": "张军测试",//渠道名称
            "identity": "local",//渠道标识
            "api_url": "https://apitest2.youinsh.cn",//请求域名
            "enterprise_id": "2",//企业id
            "active": 1,//是否允许
            "create_time": "2019-12-16T12:12:02"
        },
        {
            "id": 2,
            "channel_name": "test",
            "identity": "local11",
            "api_url": "https://apitest2.youinsh.cn",
            "enterprise_id": "3",
            "active": 1,
            "create_time": "2019-12-17T10:09:04.801484"
        }
    ],
    "count": 2
}
```

## 用户--渠道-修改渠道信息
```
POST  /api/v1/user/system/update_channel/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|channel_name|`str`|否|渠道名称|
|identity|`str`|否|渠道标识|
|api_url|`str`|否|接口调用域名|
|enterprise_id|`str`|否|企业id|
|active|`str`|否|是否允许默认1|


#### 请求示例
```json
POST  /api/v1/user/system/update_channel/{{id}}/
修改哪个参数带入哪个参数，不修改不带入
Content-Type: application/json
{
	"channel_name":"test",
	"identity":"local",
	"api_url":"https://apitest2.youinsh.cn",
	"enterprise_id":"3",
	"active":1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 用户--渠道-获取渠道信息
```
POST  /api/v1/user/system/channel_info/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|identity|`str`|是|渠道标识|
|enterprise_id|`str`|是|企业id|


#### 请求示例
```json
POST  /api/v1/user/system/channel_info/
Content-Type: application/json
{
	"identity":"local",
	"enterprise_id":"3"
}
```
### 返回
```json
{
    "code": 200,
    "msg": "success",
    "result": {
        "id": 8,
        "channel_name": "卫华企业",//企业名称
        "identity": "youin_test",//企业渠道标识
        "api_url": "https://apitest2.youinsh.cn",//请求的域名
        "enterprise_id": "14",//企业id
        "active": 1,//是否允许
        "create_time": "2019-12-30T17:10:21.263234"
    }
}
```



## 用户--小程序登录
```
POST  /api/v1/user/wechat_sns_login/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|jscode|`str`|是|小程序生成的jscode|
|enterprise_id|`str`|是|企业id|
|channel|`str`|是|渠道标识|
|name|`str`|是|用户名|
|image|`str`|是|头像|


#### 请求示例
```json
POST  /api/v1/user/wechat_sns_login/
Content-Type: application/json

用户登录小程序，只有二维码或者从对应的连接点击进入，唤起小程序中需要包含参数channel和enterprise_id，如此才可以登录小程序，否则不允许登录

{
	"jscode":"test",
	"enterprise_id":"2",
	"channel":"local",
	"name":"test",
	"image":"wewew"
}
```
### 返回
```json
{
    "result": {"token": "ewwewe", "exprise_time": ""},
    "msg": "success",
    "code": 200
}
```



## 房间--房间列表
```
GET /api/v1/course/room_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/course/room_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": [
        {
            "id": 1,//房间id
            "video_id": "286820eef92611e9be52881fa100a65e",//房间唯一标识
            "title": "第一个房间",//房间名称
            "description": "房间介绍",//房间介绍
            "user": "5",//房间管理员id
            "username": "小王"//管理员姓名
        },
        {
            "id": 2,
            "video_id": "394e0e3ef92611e9a02a881fa100a65e",
            "title": "第2个房间",
            "description": "房间2介绍",
            "user": "4",
            "username": "小强"
        }
    ],
    "code": 200,
    "count": 2,
    "previous": null,
    "next": null,
    "msg": "success"
}
```



## 房间--创建房间
```
POST  /api/v1/course/create_room/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|title|`str`|是|房间名称|
|description|`str`|是|房间介绍|
|image|`str`|否|房间图片|
|user|`int`|否|房间管理员用户的id|


#### 请求示例
```json
POST  /api/v1/course/create_room/

Content-Type: application/json
{
    "title": "第2个房间",
    "description": "房间2介绍",
    "image": "xxx.jpg",
    "user": 1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 房间--获取房间token
```
GET /api/v1/course/fetch_room_token/{{alarm_info_id}}(报警记录的id)/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/course/fetch_room_token/{{alarm_info_id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": {
        "room_token": "QPGXe0XBk9CMOcwmeYL_wr0YmpOtsch0JUTZ4j_q:tjjBsUay7GunlHeGZrfzp77E4sk=:eyJwZXJtaXNzaW9uIjogInVzZXIiLCAiZXhwaXJlQXQiOiAxNTcyMjMyNjM1LCAidXNlcklkIjogIlx1NWYyMFx1NTE5Ylx1NmQ0Ylx1OGJkNTEiLCAicm9vbU5hbWUiOiAxLCAiYXBwSWQiOiAiZHAwNzR5ZDI1In0=",
        "leancloud_id": "5db64ed7c8959c006563a5f7",
        "receive_user": "56" //接警人id
    },
    "msg": "success",
    "code": 200
}
```

## 房间--修改房间信息
```
POST  /api/v1/course/up_room/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course_id|`str`|是|房间id|
|description|`str`|是|房间介绍|
|title|`str`|否|房间名称|
|user|`int`|否|管理员id|


#### 请求示例
```json
POST  /api/v1/course/up_room/

Content-Type: application/json
{
    "course_id": 1,
    "title": "第一",
    "description": "第一介绍",
    "user": 2
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 房间--删除房间
```
POST  /api/v1/course/del_room/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course_id|`str`|是|房间id|



#### 请求示例
```json
POST  /api/v1/course/del_room/

Content-Type: application/json
{
    "course_id": 1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 房间--获取房间观看拉流地址
```
GET /api/v1/course/get_stream_url/{{alarm_info_id}}(报警记录的id)/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/course/get_stream_url/{{alarm_info_id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "result": {
        "app_name": "youin-test",
        "url_flv": "https://pili-live-hdl.live.qiniutest.youinsh.cn/youin-staging/1.flv",
        "stream_name": 1,
        "url_rtmp": "rtmp://pili-live-rtmp.live.qiniutest.youinsh.cn/youin-staging/1/",
        "url_hls": "https://pili-live-hls.live.qiniutest.youinsh.cn/youin-staging/1.m3u8",
        "pulish_url": "rtmp://pili-publish.live.qiniutest.youinsh.cn/youin-staging/1/"
    },
    "code": 200,
    "msg": "success"
}
```



## 报警--创建报警类型
```
POST  /api/v1/course/create_alarm_type/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|name|`str`|是|类型名称|


#### 请求示例
```json
POST  /api/v1/course/create_alarm_type/

Content-Type: application/json
{
    "name": "火灾"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 报警--报警类型列表
```
GET /api/v1/course/alarm_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/course/alarm_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "count": 4,
    "code": 200,
    "result": [
        {
            "id": 1,
            "name": "火警",
            "enterprise": "2"
        },
        {
            "id": 2,
            "name": "打架",
            "enterprise": "2"
        },
        {
            "id": 3,
            "name": "盗窃",
            "enterprise": "2"
        },
        {
            "id": 4,
            "name": "纠纷",
            "enterprise": "2"
        }
    ],
    "msg": "success",
    "next": null,
    "previous": null
}
```


## 报警--删除报警类型
```
POST  /api/v1/course/del_alarm_type/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|alarm_id|`int`|是|报警类型id|


#### 请求示例
```json
POST  /api/v1/course/del_alarm_type/

Content-Type: application/json
{
    "alarm_id": 1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 报警--更新报警类型
```
POST  /api/v1/course/up_alarm_type/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|alarm_id|`int`|是|类型id|
|name|`str`|是|类型名称|


#### 请求示例
```json
POST  /api/v1/course/up_alarm_type/

Content-Type: application/json
{
    "name": "火灾",
    "alarm_id":1
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 报警--报警统计记录
```
GET /api/v1/course/alarm_statistics/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例

```json
GET /api/v1/course/alarm_statistics/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 返回
```json
{
    "count": 1,
    "code": 200,
    "previous": null,
    "msg": "success",
    "result": [
        {
            "id": 1,//统计id
            "user_id": "2",//报警人id
            "username": "张军测试1",//报警人姓名
            "course_name": "第一",//报警房间名称
            "course_id": "1",//报警房间id
            "alarm_type": "打架",//报警类型
            "alarm_area": "吴中路合川路路口",//报警地点
            "participants_num": 3,//参与者人数
            "create_time": "2019-10-28T13:41:49.082621",//报警时间
            "m3u8_url": "https://pili-vod.live.emergency.youinsh.cn/record/157650912630961212046_23/2019-12-16_23:19:09.m3u8"//录播地址
        }
    ],
    "next": null
}
```

## 报警--新报警记录
```
POST  /api/v1/course/new_alarm/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|user_id|`int`|是|报警用户id|
|alarm_type|`int`|是|报警类型id|
|alarm_area|`int`|是|报警地区|
|longitude|`float`|否|经度|
|latitude|`float`|否|纬度|
|timestamp|`int`|否|报警时间戳(单位:毫秒)|
|leave_message|`boole`|否|是否为留言报警|

#### 请求示例
```json
POST  /api/v1/course/new_alarm/

Content-Type: application/json
{
    "course": 1,
    "alarm_type": 2,
    "alarm_area": "吴中路合川路路口"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```

## 报警--新参与记录
```
POST  /api/v1/course/new_participant/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|course|`int`|是|房间id|
|start_time|`str`|是|开始时间|
|end_time|`str`|是|结束时间|
|duration|`int`|是|耗时/秒|

#### 请求示例
```json
POST  /api/v1/course/new_participant/

Content-Type: application/json
{
    "course": 1,
    "start_time": "2019-10-28 15:09:05",
    "end_time": "2019-10-28 15:16:10",
    "duration": 5
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```



## 报警--参与者记录
```
POST  /api/v1/course/participant_statistics/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|alarm_info|`int`|是|报警记录的id|

#### 请求示例
```json
POST  /api/v1/course/participant_statistics/

Content-Type: application/json
{
    "alarm_info": 1
}
```
### 返回
```json
{
    "result": [
        {
            "user_id": "4",
            "username": "小强",
            "total_view_time": "20.00",
            "end_time": "2019-10-28T15:10:10",
            "start_time": "2019-10-28T15:06:55"
        },
        {
            "user_id": "5",
            "username": "小王",
            "total_view_time": "20.00",
            "end_time": "2019-10-28T15:13:10",
            "start_time": "2019-10-28T15:09:05"
        },
        {
            "user_id": "6",
            "username": "小张",
            "total_view_time": "10.00",
            "end_time": "2019-10-28T15:16:10",
            "start_time": "2019-10-28T15:09:05"
        }
    ],
    "code": 200,
    "msg": "success"
}
```




## 用户--APP登录
```
POST  /api/v1/user/mobile_login/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|username|`str`|是|用户名|
|password|`str`|是|密码|


#### 请求示例
```json
POST  /api/v1/user/mobile_login/

Content-Type: application/json
{
    "username":"xxx",
    "password":"xxx"
}
```




### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "jwt_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NzI1Mjk0ODIsImVtYWlsIjoiIiwidXNlcm5hbWUiOiJhZGFtIiwidXNlcl9pZCI6Mn0.OaPS5gC5ka_aqUqPNbLLyZXPHCo75onRPff3bZx1ctg",
        "exprise_time": 1572529482
    }
}
```




## 用户--对应的leancloud推送的id
```
POST  /api/v1/user/update_leancloud_id/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|installationid|`str`|是|leancloud的推送id|


#### 请求示例
```json
POST  /api/v1/user/update_leancloud_id/

Content-Type: application/json
{
    "installationid":"xxxxxxxxx",
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 用户--IOS对应的leancloud推送的deviceToken
```
POST  /api/v1/user/update_ios_devicetoken/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|deviceToken|`str`|是|设备唯一标示deviceToken|


#### 请求示例
```json
POST  /api/v1/user/update_ios_devicetoken/

Content-Type: application/json
{
    "deviceToken":"xxxxxxxxx",
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```



## 用户--推送消息到APP
```
POST  /api/v1/user/push_message/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|alarm_info_id|`str`|是|报警记录的id|
|user_list|`list`|是|要推送的用户列表|
|room_id|`str`|是|房间id|


#### 请求示例
```json
POST  /api/v1/user/push_message/

Content-Type: application/json
{
    "alarm_info_id":"xxxxxxxxx",
    "user_list":[
                    {"user_id":"2", //user的id
                    "phone":"13526286822"//用户tel
                    },
                     {"user_id":"3", 
                     "phone":"18121287785"
                     }
                    ],
    "room_id":"xxxxxxxxx",
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "success_phone": ["46", "47"],
        "lost_phone": []
    }
}
```

## 用户--地图找人推送消息到APP
```
POST  /api/v1/user/map_push_message/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|alarm_info_id|`str`|是|报警记录的id|
|user_list|`list`|是|要推送的用户id列表|
|room_id|`str`|是|房间id|


#### 请求示例
```json
POST  /api/v1/user/ios_push_message/

Content-Type: application/json
{
    "alarm_info_id":"xxxxxxxxx",
    "user_list":['2', '3', '6'],
    "room_id":"xxxxxxxxx",
}
```
### 返回
```json
{
    "msg": "success",
    "code": 200
}
```




## 报警--无人接警时自动转发紧急联系人
```
POST  /api/v1/course/auto_receiving_alarm/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|user_id|`int`|是|报警人id|
|enterprise_id|`int`|是|企业id|
|alarm_type|`int`|是|报警类型id|
|alarm_area|`str`|是|报警地区|
|longitude|`float`|否|经度|
|latitude|`float`|否|纬度|
|timestamp|`int`|否|报警时间戳(单位:毫秒)|

#### 请求示例
```json
POST  /api/v1/course/auto_receiving_alarm/

Content-Type: application/json
{
    "user_id": 49,
    "enterprise_id": 8,
    "alarm_type": 2,
    "alarm_area": "吴中路合川路路口"
}
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```



## 报警--结束直播，生成录播
```
POST  /api/v1/course/make_record/{{alarm_info_id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
#### 请求示例
```json
POST  /api/v1/course/make_record/3/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
### 返回
```json
{
    "result": {},
    "msg": "已生成录播",
    "code": 200
}
```


## 报警--获取正在处理的报警事件
```
GET  /api/v1/course/alarm/processing/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|enterprise_id|`int`|是|企业id|

#### 请求示例
```json
GET  /api/v1/course/alarm/processing/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

```
### 返回
```json
{
    "result": [
        {
            "id": 4, //报警记录id
            "alarm_user": "weihua003",  //报警人
            "create_time": "2019-12-02T14:17:05", //报警时间
            "alarm_type": "打架", //报警类型
            "alarm_area": "上海市闵行区沪闵路6258号", //报警地点
            "alarm_user_id": "75", //报警人id
            "receive_user": "weihua002", //接警人
            "receive_user_id": "77", //接警人id
            "longitude": 121.375100, //经度
            "latitude": 31.182175, //纬度
            "timestamp": 1578130367207  //时间戳
        },
        {
            "id": 5,
            "alarm_user": "weihua002",
            "create_time": "2019-12-02T14:17:29",
            "alarm_type": "盗窃",
            "alarm_area": "上海市闵行区沪闵路6258号",
            "alarm_user_id": "75", 
            "receive_user": "weihua002", 
            "receive_user_id": "77", 
            "longitude": 121.375100,
            "latitude": 31.182175,
            "timestamp": 1578130367207 
        }
    ],
    "msg": "success",
    "code": 200
}
```

## 报警--开启或者关闭当前报警的直播
```
POST  /api/v1/course/living/turn_off/{{alarm_info_id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|living_type|`str`|是|on表示开启，off表示关闭|
|living_title|`str`|当living_type为on时必填|直播标题|
#### 请求示例
```json
POST  /api/v1/course/living/turn_off/1086/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```



## 报警--直播获取房间信息
```
GET  /api/v1/course/living/video_info/{{alarm_info_id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
#### 请求示例
```json
GET  /api/v1/course/living/video_info/1086/

Content-Type: application/json

```
### 返回
```json
{
    "msg": "success",
    "result": {
        "id": 1086,
        "alarm_area": "上海市闵行区红松路101-1",
        "living_on": true,
        "living_title": "开始直播咯",
        "course": {
            "id": 44,
            "video_id": "595e017e1a6d11eabc5100163e0035bf",
            "title": "a",
            "description": "af",
            "video_image": ""
        },
        "channel_info": {
            "id": 1082,
            "chat_room_id": "5e19988b21b47e00735c8d2a",
            "url_rtmp": "rtmp://pili-live-rtmp.live.emergency.youinsh.cn/emergency/1578735755/",
            "url_flv": "https://pili-live-hdl.live.emergency.youinsh.cn/emergency/1578735755.flv",
            "url_hls": "https://pili-live-hls.live.emergency.youinsh.cn/emergency/1578735755.m3u8"
        },
        "user_info": {
            "user_id": "visitorBRMNKS",
            "name": "游客BRMNKS",
            "image": "https://pili-vod.live.emergzency.youinsh.cn/static/system/images/user/user-default.png"
        }
    },
    "code": 200
}
```



## 报警--设置聊天审核开启关闭
```
POST  /api/v1/course/chat/set_chat_room_audit/{{alarm_info_id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|chat_room_audit|`str`|是|open打开,close关闭,one_munite一分钟, two_minute两分钟,three_minute三分钟, none_auto不自动发送|
#### 请求示例
```json
POST  /api/v1/course/chat/set_chat_room_audit/1086/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
### 返回
```json
{
    "result": {},
    "msg": "success",
    "code": 200
}
```


## 报警--发送新的聊天
```
POST  /api/v1/course/chat/new_chat/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|user_id|`str`|是|用户id|
|name|`str`|是|用户名|
|name|`str`|是|用户名|
|image|`str`|是|用户头像|
|msg_type|`str`|是|消息类型:image图片信息,text文本信息|
|content|`str`|是|消息内容,当msg_type为image时，该参数为图片地址|
#### 请求示例
```json
POST  /api/v1/course/chat/new_chat/

Content-Type: application/json

```
### 返回
```json
{
    "result": {
            "id": 6,
            "user_id": "visitor_1",
            "name": "游客_efew",
            "image": null,
            "user_type": "visitor",
            "status": "adopt",
            "msg_type": "text",
            "img_url": "",
            "mime_type": null,
            "live_channel": "1139",
            "content": "555555",
            "create_time": "2020-01-14T11:42:49.605299"
            },
    "code": 200
}
```


## 报警--获取聊天list
```
GET  /api/v1/course/chat/chat_list/{{alarm_info_id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|status|`str`|否|消息状态:adopt通过,unadopt未通过, wait等待,默认返回所有|
#### 请求示例
```json
GET  /api/v1/course/chat/chat_list/1086/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
### 返回
```json
{
    "result": [
        {
            "id": 6,
            "user_id": "visitor_1",
            "name": "游客_efew",
            "image": null,
            "user_type": "visitor",
            "status": "adopt",
            "msg_type": "text",
            "img_url": "",
            "mime_type": null,
            "live_channel": "1139",
            "content": "555555",
            "create_time": "2020-01-14T11:42:49.605299"
        },
        {
            "id": 5,
            "user_id": "visitor_1",
            "name": "游客_efew",
            "image": null,
            "user_type": "visitor",
            "status": "wait",
            "msg_type": "text",
            "img_url": "",
            "mime_type": null,
            "live_channel": "1139",
            "content": "44444",
            "create_time": "2020-01-14T11:27:01.562123"
        },
        {
            "id": 4,
            "user_id": "visitor_1",
            "name": "游客_efew",
            "image": null,
            "user_type": "visitor",
            "status": "wait",
            "msg_type": "text",
            "img_url": "",
            "mime_type": null,
            "live_channel": "1139",
            "content": "333333",
            "create_time": "2020-01-14T11:21:33.928318"
        },
        {
            "id": 3,
            "user_id": "visitor_1",
            "name": "游客_efew",
            "image": null,
            "user_type": "visitor",
            "status": "wait",
            "msg_type": "text",
            "img_url": "",
            "mime_type": null,
            "live_channel": "1139",
            "content": "222222",
            "create_time": "2020-01-14T11:15:56.563776"
        },
        {
            "id": 2,
            "user_id": "visitor_1",
            "name": "游客_efew",
            "image": null,
            "user_type": "visitor",
            "status": "wait",
            "msg_type": "text",
            "img_url": "",
            "mime_type": null,
            "live_channel": "1139",
            "content": "说点什么11111",
            "create_time": "2020-01-14T11:01:42.881951"
        }
    ],
    "code": 200,
    "msg": "success"
}
```


## 企业--有因管理员获取所有企业列表
```
GET  /api/v1/enterprise/enterprise_list/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
#### 请求示例
```json
GET  /api/v1/enterprise/enterprise_list/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
### 返回
```json
{
    "result": [
        {
            "id": 14, //企业id
            "org_name": "卫华企业", //企业名称
            "contacts": "", //联系人
            "phone": "1392019392", //联系电话
            "backend_logo": "", //企业logo
            "org_intro": "", //企业简介
            "create_time": "2020-01-19T10:48:26.728884", //创建时间
            "username": "zhang66", //登陆账号
            "userinfo_name": "卫华" //用户名称
        },
        {
            "id": 13,
            "org_name": "卫华企业",
            "contacts": "",
            "phone": "1392019392",
            "backend_logo": "/Users/a1/Desktop/WechatIMG39.png",
            "org_intro": "",
            "create_time": "2020-01-19T10:28:53.770660",
            "username": "zhang666",
            "userinfo_name": "卫华"
        },
        {
            "id": 12,
            "org_name": "weihua003",
            "contacts": "",
            "phone": "13526286822",
            "backend_logo": null,
            "org_intro": "",
            "create_time": "2019-12-25T09:13:49.719186",
            "username": "weihua003",
            "userinfo_name": "weihua003"
        },
        {
            "id": 11,
            "org_name": "weihua002",
            "contacts": "",
            "phone": "18121287785",
            "backend_logo": null,
            "org_intro": "",
            "create_time": "2019-12-25T09:13:26.698062",
            "username": "weihua002",
            "userinfo_name": "weihua002"
        },
        {
            "id": 9,
            "org_name": "赵强企业",
            "contacts": "",
            "phone": "15221614819",
            "backend_logo": null,
            "org_intro": "",
            "create_time": "2019-12-05T14:10:55.931486",
            "username": "zhaoqiang",
            "userinfo_name": "赵强企业"
        },
        {
            "id": 8,
            "org_name": "卫华企业",
            "contacts": "",
            "phone": "1392019392",
            "backend_logo": null,
            "org_intro": "",
            "create_time": "2019-12-05T14:10:32.260344",
            "username": "zhangweihua",
            "userinfo_name": "卫华企业"
        },
        {
            "id": 7,
            "org_name": "智强企业",
            "contacts": "",
            "phone": "1392019392",
            "backend_logo": null,
            "org_intro": "",
            "create_time": "2019-12-05T14:09:56.767314",
            "username": "zhangzhiqiang",
            "userinfo_name": "智强企业"
        },
        {
            "id": 6,
            "org_name": "应急指挥企业",
            "contacts": "",
            "phone": "1233223",
            "backend_logo": null,
            "org_intro": "",
            "create_time": "2019-11-15T17:31:14.705074",
            "username": "youin",
            "userinfo_name": "应急指挥测试"
        },
        {
            "id": 5,
            "org_name": "亚浩企业",
            "contacts": "",
            "phone": "1233223",
            "backend_logo": null,
            "org_intro": "",
            "create_time": "2019-11-15T17:28:08.263005",
            "username": "yahaoqiye",
            "userinfo_name": "亚浩测试"
        },
        {
            "id": 4,
            "org_name": "宗凯企业",
            "contacts": "",
            "phone": "13920193922",
            "backend_logo": null,
            "org_intro": "",
            "create_time": "2019-10-30T13:50:19.593989",
            "username": "zongkaiqiye",
            "userinfo_name": "宗凯测试"
        }
    ],
    "code": 200,
    "msg": "success",
    "count": 12,
    "next": "http://127.0.0.1:8000/api/v1/enterprise/enterprise_list/?page=2",
    "previous": null
}
```


## 企业--删除企业
```
POST  /api/v1/enterprise/enterprise_delete/{{enterprise_id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|

#### 请求示例
```json
POST  /api/v1/enterprise/enterprise_delete/10/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

```
### 返回
```json
{
    "result": {},
    "msg": "删除成功",
    "code": 200
}
```


## 企业--修改企业信息
```
POST  /api/v1/enterprise/enterprise_update/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|username|`str`|否|登陆账号|
|password|`str`|否|登陆密码|
|name|`str`|否|用户姓名|
|phone|`str`|否|手机号码|
|org_name|`str`|否|企业名称|
|contacts|`str`|否|联系人|
|org_intro|`str`|否|企业简介|
|backend_logo|`file`|否|企业logo|

#### 请求示例
```json
POST  /api/v1/enterprise/enterprise_update/
参数不修改的不用带入接口，修改哪个带入哪个
Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
### 返回
```json
{
    "result": {
        "id": 6,
        "org_name": "应急指挥企业",
        "contacts": "",
        "phone": "1233223",
        "backend_logo": null,
        "org_intro": "",
        "create_time": "2019-11-15T17:31:14.705074",
        "username": "youin",
        "userinfo_name": "应急指挥测试"
    },
    "msg": "success",
    "code": 200
}
```



## 直播--获取当前报警的直播设置状态
```
GET  /api/v1/course/living/turn_off/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|AlarmInfo表，的alarm id|

#### 请求示例
```json
GET  /api/v1/course/living/turn_off/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {
        "living_title": "开始直播咯",//直播标题
        "living_on": true,//是否开启直播
        "chat_room_audit": "close",//是否开启聊天审核
        "chat_status": true//是否开启聊天功能
    }
}


## 直播--开启或者关闭直播功能，开启关闭聊天功能
```
POST  /api/v1/course/living/turn_off/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|AlarmInfo表，的alarm id|
|living_type|`str`|是|开启直播on 关闭直播off|
|living_title|`str`|是|直播标题|
|chat_room_audit|`str`|是|聊天审核功能，参数见下面说明默认为close|
|chat_status|`int`|否|是否开启聊天功能，1开始默认，0关闭|

#### 请求示例
chat_room_audit：参数设置
关闭 = "close"
打开 = "open"
一分钟 = "one_minute"
二分钟 = "two_minute"
三分钟 = "three_minute"
不自动发送 = "none_auto"


```json
POST  /api/v1/course/living/turn_off/{{id}}/
Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
### 返回
```json
{
    "msg": "success",
    "code": 200,
    "result": {}
}
```

## 直播--观看直播页面所需参数
```
GET  /api/v1/course/living/video_info/{{id}}/
```
### 参数

|名称|类型|是否必须|描述|
|----|----|----|----|
|id|`int`|是|AlarmInfo表，的alarm id|

#### 请求示例
```json
GET  /api/v1/course/living/video_info/{{id}}/

Content-Type: application/json

Authorization: jwt xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
### 返回
```json
{
    "msg": "success",
    "result": {
        "id": 1086,//alarm_id
        "alarm_area": "上海市闵行区红松路101-1",//报警地区
        "living_on": true,//是否直播中
        "living_title": "开始直播咯",//直播标题
        "course": {
            "id": 44,//course_id
            "video_id": "595e017e1a6d11eabc5100163e0035bf",
            "title": "a",//房间标题
            "description": "af",//房间介绍
            "video_image": ""//房间图片
        },
        "channel_info": {
            "id": 1082,//流id
            "chat_room_id": "5e19988b21b47e00735c8d2a",//聊天房间id
            "url_rtmp": "rtmp://pili-live-rtmp.live.emergency.youinsh.cn/emergency/1578735755/",//rtmp流地址
            "url_flv": "https://pili-live-hdl.live.emergency.youinsh.cn/emergency/1578735755.flv",
            "url_hls": "https://pili-live-hls.live.emergency.youinsh.cn/emergency/1578735755.m3u8"
        },
        "user_info": {
            "name": "游客BRMNKS",//登录用户名字
            "image": "https://pili-vod.live.emergzency.youinsh.cn/static/system/images/user/user-default.png"//用户头像
        }
    },
    "code": 200
}