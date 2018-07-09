# Web应用架构设计
本物品交易平台采用了三层架构。将Web应用中的组件划分为：展示层、业务逻辑层、数据层。三层架构的主要有点是高内聚，低耦合，实现起来比较容易。

## 展示层
展示层提供了与用户交互的所有界面，用于接受数据和处理后用户所需的数据，也就是商品信息。

![](https://github.com/Our-web-project/web-project-system/blob/master/建模内容/公告.png)
![](https://github.com/Our-web-project/web-project-system/blob/master/建模内容/查看商品详情.png)
![](https://github.com/Our-web-project/web-project-system/blob/master/建模内容/普通用户视图.png)
![](https://github.com/Our-web-project/web-project-system/blob/master/建模内容/管理员视图.png)

## 业务逻辑层
处理与业务相关任务的部分，主要包括验证，计算，业务规则等等。

![](https://github.com/Our-web-project/web-project-system/blob/master/建模内容/功能建模.PNG)

## 数据层
具体为展示层和业务逻辑层提供数据服务，实现对商品数据的增、删、改、查。将存储在数据库中的商品信息提交给业务层，同时将业务层处理的数据保存到数据库。