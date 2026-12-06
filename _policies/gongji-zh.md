---
layout: policy
title: 工迹隐私说明
document_title: 隐私说明
app: gongji
app_name: 工迹
lang: zh
permalink: /zh/app/gongji/privacy/
translation_group: gongji-privacy
sections: gongji_policy_sections
updated: "2026-12-06"
policy_version: "1.2"
description: 工迹如何处理现场照片、拍摄定位、订阅和诊断数据。
---
<div class="summary-box" markdown="1">
工迹无需登录。照片、项目和 PDF 报告保存在本机。使用分析与崩溃诊断可自愿开启。
</div>

## 本机资料 {#local}

此说明适用于 Vanto 团队的 iPhone 应用工迹（`com.macrzhou.gongji`）。照片、带水印的成片、位置记录、项目资料、备注和报告在本机处理与保存。工迹没有广告或自动云同步，资料目录不参与系统自动备份。

## 拍摄与权限 {#permissions}

可以直接进入工迹。仅拍摄时需要相机权限，地点水印和附近现场搜索需要定位权限。启用地点水印后，在前台取景时获取实时位置；地址解析和附近地点搜索由 Apple 的定位与地图服务处理，可能发送查询位置和搜索词。导入时只读取你在系统选择器中选中的照片。保存成片到相册时申请添加照片权限。主动使用听写时才启用麦克风，语音在设备上转成文字，工迹不保存录音。权限可在 iPhone 的设置中调整。

## 统计和订阅 {#services}

使用分析与崩溃诊断默认关闭。你可以在「设置 → 隐私」开启或撤回。开启后，Firebase Analytics 和 Crashlytics 可能处理分析、诊断和订阅购买事件。关闭后停止后续采集。你可以通过下方邮箱询问保留期限或请求删除已发送的数据。Google 可能处理应用实例标识、设备与系统信息、使用事件和崩溃诊断，并根据 IP 地址估计粗略地区。工迹不设置实名用户标识或采集广告标识符，也不向 Firebase 发送照片、实际拍摄位置、项目资料或填写内容。[Firebase 隐私说明](https://firebase.google.com/support/privacy)

Apple StoreKit 处理购买、续订和恢复。工迹读取交易及订阅权益状态。免费导出额度记录在本机钥匙串中。[Apple 隐私政策](https://www.apple.com/legal/privacy/)

## 分享与删除 {#control}

分享成片会去除原始 EXIF 和 GPS 元数据，照片上的可见水印、地点和标注仍会保留。报告和备份可能包含项目资料，请核对内容和接收人。删除的照片和项目可在「最近删除」恢复，最长保留 30 天。已分享的文件、手动备份和相册副本需分别管理。

## 联系我们 {#contact}

隐私问题或请求可发至 [{{ site.contact_email }}](mailto:{{ site.contact_email }}?subject=Gongji%20privacy)。请勿随邮件附上私密照片、项目资料或备份。[使用帮助]({{ '/zh/app/gongji/' | relative_url }})
