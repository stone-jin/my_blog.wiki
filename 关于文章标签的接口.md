# 关于文章标签
## 1.添加文章标签

 接口名 | 调用方式 
-------| ------ 
/xhr/ArticleLabel/addArticleLabel | post

参数类型： application/json

输入：

参数名 | 参数类型 | 可选 | 说明 
----|----|----|----
LabelName | string | 否  | 文章标签的名称
author | string | 否 | 添加文章标签的作者

输出：

参数名 | 参数类型 | 可选 | 说明 
---|---|---|---
code | int | 否 | 200表示添加文章标签成功
message | string | 是 | 错误原因


## 2.删除单条文章标签

接口名 | 调用方式
-------|---------
/xhr/ArticleLabel/deleteOneArticleLabel | POST

输入类型：application/json

输入：

参数名 | 参数类型 | 可选 | 说明
------|---------|-------|-----
labelId | int | 否 | 文章标签的id

输出：

参数名 | 参数类型 | 可选 | 说明
-------|---------|-------|-------
code | int | 否 | 200表示删除成功
message | string | 是 | 错误原因

## 3.删除多条文章标签

接口名 | 调用方式
-------|---------
/xhr/ArticleLabel/deleteArticleLabel | POST

输入类型：application/json

输入：

参数名 | 参数类型 | 可选 | 说明
------|---------|-------|-----
labelIds | List\<labelId\> 即List\<int\>| 否 | 文章标签的id的数组

输出：

参数名 | 参数类型 | 可选 | 说明
-------|---------|-------|-------
code | int | 否 | 200表示删除成功
message | string | 是 | 错误原因

## 4.查询文章标签

接口名 | 调用方式
-------|---------
/xhr/ArticleLabel/queryArticleLabels | POST

输入类型：application/json

输入：无

输出：

参数名 | 参数类型 | 可选 | 说明
-------|---------|-------|-------
code | int | 否 | 200表示删除成功
message | string | 是 | 错误原因
data | List\<ArticleLabelInfo\> | 是 | 查询到的文章标签列表

## 5.更新文章标签

接口名 | 调用方式
-------|---------
/xhr/ArticleLabel/updateArticleLabel | POST

输入类型：application/json

输入：

参数名 | 参数类型 | 可选 | 说明
-------|---------|-------|-------
labelId | int | 否 | 文章标签的Id
LabelName | string | 是  | 文章标签的名称
author | string | 是 | 添加文章标签的作者

输出：

参数名 | 参数类型 | 可选 | 说明
-------|---------|-------|-------
code | int | 否 | 200表示更新文章标签成功
message | string | 是 | 错误原因