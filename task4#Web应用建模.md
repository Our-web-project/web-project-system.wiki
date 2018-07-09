# 1.功能需求建模
## 物品浏览 
游客与用户可以浏览正在出售的物品。
## 登录与注册
用户与管理员提交账号密码，系统对账号密码进行验证，分别登入各自相应身份的网站界面。没有注册的游客可以进行注册成为用户。
## 购买物品      
用户浏览或搜索到自己想要的物品可以将其购买下来。购买物品成功后，管理员会将已被购买的物品标上标签，更新其状态。      
## 上传物品信息  
用户将想要交易的物品信息提交上去，包括物品样式，信息描述与价格。管理员通过对其审核是否予以售卖，是否通过审核会告知用户。
## 物品审核      
管理员对提交的物品信息是否属实，是否符合交易规则进行审核，若通过审核则会予以上架许可。
## 更新物品信息  
物品审核通过后，管理员将物品添加到交易系统里，供游客与用户浏览。物品出售后，管理员需更新物品状态，对其添加已出售的标签。
## 系统用例图
![image](https://github.com/Our-web-project/web-project-system/blob/master/%E5%BB%BA%E6%A8%A1%E5%86%85%E5%AE%B9/%E5%8A%9F%E8%83%BD%E5%BB%BA%E6%A8%A1.PNG)
# 2.内容建模
将从需求工程中决定的信息和功能需求转换为模型
## 静态建模
内容建模的静态模型是由类图表示
![image](https://github.com/Our-web-project/web-project-system/blob/master/%E5%BB%BA%E6%A8%A1%E5%86%85%E5%AE%B9/%E5%86%85%E5%AE%B9%E9%9D%99%E6%80%81%E5%BB%BA%E6%A8%A1.png)
## 动态建模
内容建模的动态模型是将静态内容模型中有关类的状态转换进行建模，用状态图表示
![image](https://github.com/Our-web-project/web-project-system/blob/master/%E5%BB%BA%E6%A8%A1%E5%86%85%E5%AE%B9/%E5%86%85%E5%AE%B9%E5%8A%A8%E6%80%81%E5%BB%BA%E6%A8%A1.png)
# 3.超文本建模
## 动态建模
![](https://github.com/Our-web-project/web-project-system/blob/master/%E5%BB%BA%E6%A8%A1%E5%86%85%E5%AE%B9/%E8%B6%85%E6%96%87%E6%9C%AC%E5%8A%A8%E6%80%81.png)
## 静态建模
![](https://github.com/Our-web-project/web-project-system/blob/master/%E5%BB%BA%E6%A8%A1%E5%86%85%E5%AE%B9/%E8%B6%85%E6%96%87%E6%9C%AC%E9%9D%99%E6%80%81.png)
# 4.适应性建模
## 动态建模
![](https://github.com/Our-web-project/web-project-system/blob/master/%E5%BB%BA%E6%A8%A1%E5%86%85%E5%AE%B9/%E9%80%82%E5%BA%94%E6%80%A7%E5%8A%A8%E6%80%81%E5%BB%BA%E6%A8%A1.png)
## 静态建模
![](https://github.com/Our-web-project/web-project-system/blob/master/%E5%BB%BA%E6%A8%A1%E5%86%85%E5%AE%B9/%E9%80%82%E5%BA%94%E6%80%A7%E9%9D%99%E6%80%81%E5%BB%BA%E6%A8%A1.png)