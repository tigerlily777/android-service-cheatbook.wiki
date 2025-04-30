#Best study notes for Android bound service!
***

## 🔷 What is Bound Service？

Bound Service 是一种让组件（如 Activity）和 Service 建立连接、进行双向通信的服务类型。

可以理解成：

🧠 “我（Activity）不只是告诉你（Service）去做事，我还想能控制你、拿你的数据。”

🌟 一旦绑定成功，Activity 就可以调用 Service 里的公开方法！


# How to implement Bound Service? (3 steps!)

✅ Step 1: 创建 Service 并返回 Binder 对象

