# Handler 两天速通版
🧱 Day 1：基础概念 + 实战感受

✨ Step 1.1 — Handler 是什么？解决了什么问题？

→ 主线程不能做耗时任务，子线程不能更新 UI，Handler 是桥梁

✨ Step 1.2 — post、postDelayed 怎么用？

→ 真正看懂 handler.post {} 是干嘛的
→ 用 Handler 模拟「延迟 2 秒更新 UI」

✨ Step 1.3 — 写一个简单例子

→ 用 Thread + Handler 实现：
「后台耗时任务完成 → 主线程弹 Toast」

⸻

🧱 Day 2：Looper & HandlerThread + 应用整合（比如 Service）

✨ Step 2.1 — 什么是 Looper？MessageQueue？

→ 图示解释「任务排队执行机制」

✨ Step 2.2 — 什么是 HandlerThread？为什么用它？

→ 创建一个子线程 + Handler 来做任务（比如每2秒打印一次）

✨ Step 2.3 — 回顾 Service 示例，突然通透！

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

### ✅ 2️⃣ 所以我们需要一种机制：
	• 在子线程做任务
	• 任务做完后，切换回主线程更新 UI

👉 这就是 Handler 出场的时刻！

⸻

🎯 Handler 做了什么？

Handler 就是：
✅ 一个“任务投递器”，你可以把工作交给它
✅ 它会把任务安排到指定线程中执行

⸻

📦 举个最常见的例子：

```kotlin
val handler = Handler(Looper.getMainLooper()) // 📌 指定发任务到主线程
Thread {
    val result = downloadImageFromNetwork()

    // 回主线程更新 UI
    handler.post {
        imageView.setImageBitmap(result)
    }
}.start()
```

🌈 这就是 Handler 的基本用途：

跨线程地，把某段代码安全地安排到另一个线程执行（通常是主线程）

✅ 结论一句话：

Handler 是线程间通信的桥梁，最常见用法就是：子线程任务做完后，通过 Handler 把 UI 更新任务交还主线程。

### 🙋 提问：
1. 创建Handler的时候传入的Looper是哪个线程的，handler就会post回哪个线程吗？
答案： Yes.
✅ Handler 的本质是：

一个“任务调度器”，负责把你 post 的任务交给它内部绑定的 Looper 所在线程 去执行。

你可以理解为：
```kotlin
Handler(handlerThread.looper) → post 任务 → 任务会在 handlerThread 线程中执行
Handler(Looper.getMainLooper()) → post 任务 → 任务会在主线程执行
```

✅ 所以你传谁的 Looper，任务就在哪个线程上跑！

🎯 代码验证示例:
```kotlin
val thread = HandlerThread("MyBackgroundThread")
thread.start()

val handler = Handler(thread.looper)

handler.post {
    Log.d("ThreadCheck", "Running on: ${Thread.currentThread().name}")
}
```
output: `Running on: MyBackgroundThread`

Main thread:
```kotlin
val mainHandler = Handler(Looper.getMainLooper())

mainHandler.post {
    Log.d("ThreadCheck", "Running on: ${Thread.currentThread().name}")
}
```

output: `Running on: main`

## 🎯 Handler Step 1.2：掌握 postDelayed、postAtTime、removeCallbacks 等高级用法
🎯 什么是 postDelayed()？

Step1.1的 post {} 是「立刻执行任务」。
而 postDelayed() 则是「延迟几秒后再执行任务」。

语法格式：
```kotlin
handler.postDelayed({
    // 这个代码将在 N 毫秒之后执行
}, delayMillis)
```

🌟 小例子：3 秒后更新 TextView
```kotlin
val handler = Handler(Looper.getMainLooper())

startButton.setOnClickListener {
    statusText.text = "准备中..."

    handler.postDelayed({
        statusText.text = "3 秒后更新成功！🎉"
    }, 3000)
}
```

总结：
| 方法                          | 用途                     |
|-------------------------------|--------------------------|
| `post(Runnable)`              | 马上执行任务              |
| `postDelayed(Runnable, delayMillis)` | 延迟执行任务           |
| `removeCallbacks(runnable)`   | 如果想取消任务，可以用这个方法取消 |

### 🎯 Step 1.2 延伸 · 让 Handler 循环执行任务（定时器）
🧪 示例目标：

每隔 2 秒打印一次「打卡记录」，模拟定时器。
🧱 实现方式：

我们用递归 + postDelayed 实现循环执行！

```kotlin
val handler = Handler(Looper.getMainLooper())

val runnable = object : Runnable {
    override fun run() {
        Log.d("HandlerTimer", "🕐 Tick at: ${System.currentTimeMillis()}")
        handler.postDelayed(this, 2000) // 每 2 秒再执行一次自己
        handler.removeCallbacks(runnable) //取消计时
    }
}
```
开始计时：`handler.post(runnable)` 
停止计时：`handler.removeCallbacks(runnable)`

✅ 小结一句话：

用 Handler 实现定时循环执行 = handler.postDelayed(runnable, 间隔时间) + runnable 自己再调自己

应用场景：
| 场景       | 用法描述                         |
|------------|----------------------------------|
| 倒计时     | 每秒更新 UI，减少数字            |
| 心跳包     | 每 5 秒 ping 一次服务器           |
| 自动轮播   | 每几秒切换一个图片                |
***
