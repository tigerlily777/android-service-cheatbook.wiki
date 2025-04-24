## 🧱 Step 1.1：Handler 是什么？为什么需要它？
### ✅ 1️⃣ 场景引入（真实又经典）

你写了一个按钮，点击后开始加载一张大图：
```kotlin
button.setOnClickListener {
    val bitmap = downloadImageFromNetwork() // ❗ 假设这个很慢
    imageView.setImageBitmap(bitmap)
}
```

👉 App 卡住、甚至崩溃。
因为你在主线程（UI线程）里执行了一个耗时操作（下载图片）。

🤔 那该怎么办？

我们学过可以这样写：
```kotlin
Thread {
    val bitmap = downloadImageFromNetwork()
    imageView.setImageBitmap(bitmap) // ❗⚠️ 崩溃！
}.start()
```
为什么还是不行？

💥 因为：子线程不能直接更新 UI！！！

Android 有规定：

所有 UI 操作（修改 TextView、ImageView、Toast、Dialog…）
必须在 主线程（Main Thread） 中进行！
