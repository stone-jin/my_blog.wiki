# 关于文章分类
## 1.添加文章分类

 接口名 | 调用方式 
-------| ------ 
/xhr/ArticleClassfication/addArticleClassfication | post

参数类型： application/json

输入：

参数名 | 参数类型 | 可选 | 说明 
----|----|----|----
classficationName | string | 否  | 文章分类的名称
author | string | 否 | 添加文章分类的作者

输出：

参数名 | 参数类型 | 可选 | 说明 
---|---|---|---
code | int | 否 | 200表示添加文章分类成功
message | string | 是 | 错误原因


## 2.删除单条文章分类

接口名 | 调用方式
-------|---------
/xhr/ArticleClassfication/deleteOneArticleClassfication | POST

输入类型：application/json

输入：

参数名 | 参数类型 | 可选 | 说明
------|---------|-------|-----
classficationId | int | 否 | 文章分类的id

输出：

参数名 | 参数类型 | 可选 | 说明
-------|---------|-------|-------
code | int | 否 | 200表示删除成功
message | string | 是 | 错误原因

## 3.删除多条文章分类

接口名 | 调用方式
-------|---------
/xhr/ArticleClassfication/deleteArticleClassfication | POST

输入类型：application/json

输入：

参数名 | 参数类型 | 可选 | 说明
------|---------|-------|-----
classficationIds | List<classficationId> 即List<int>| 否 | 文章分类的id的数组

输出：

参数名 | 参数类型 | 可选 | 说明
-------|---------|-------|-------
code | int | 否 | 200表示删除成功
message | string | 是 | 错误原因