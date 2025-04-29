Here are some questions to test if you understand handler/HandlerThread, Looper, MessageQueue, etc.

✅ Q1. 判断题

主线程默认就有 Looper 和 MessageQueue，不需要我们手动调用 Looper.prepare()。

⸻

✅ Q2. 判断题

每一个线程在创建之后都自动有 Looper。

⸻

✅ Q3. 简答题

你如何创建一个能定时执行任务的子线程（HandlerThread）并安排任务？写出关键代码步骤。

⸻

✅ Q4. 简答题

Handler.post 和 Handler.postDelayed 的区别？

⸻

✅ Q5. 判断题

如果我用 Handler.postDelayed() 安排任务，一旦 Activity 销毁，任务就会自动被取消。

⸻

✅ Q6. 简答题

你如何避免内存泄漏（leak）或者任务残留？

⸻

✅ Q7. 应用题

我有一个 Handler 和一个 Runnable，如何取消这个 Runnable 的执行？

⸻

✅ Q8. 简答题

为什么要使用 HandlerThread，而不是每次都 new Thread 去跑任务？

⸻

✅ Q9. 判断题

Handler 只能发送 Runnable，不能发送 Message。

⸻

✅ Q10. 简答题

请用一句话解释什么是 Looper，它的作用是什么？

Answer:

✅ Q1 正确！主线程默认就有 Looper 和 MessageQueue。
✅ Q2. wrong! 👉 除了主线程，其他线程默认没有 Looper，需要手动 Looper.prepare()（或者用 HandlerThread 帮你自动搞定）
✅ Q3
`val handlerThread = HandlerThread("MyThread")
handlerThread.start()
val backgroundHandler = Handler(handlerThread.looper)
backgroundHandler.post(object: Runnable {...})`
✅ Q4
post = now
postDelayed = later
✅ Q5 不会自动取消，你得自己手动取消！
✔️ 所以 Activity 销毁时，一定要记得 handler.removeCallbacks()！
✅ Q6 	
• removeCallbacks(runnable)
• 如果用 HandlerThread，还要记得 handlerThread.quitSafely()
✅ Q7 `handler.removeCallbacks(runnable)`
✅ Q8	•	HandlerThread 线程复用+有任务队列
	•	new Thread 每次都要新建/销毁，开销大，不适合重复任务
✅ Q9 Yes. Handler 不止可以 post Runnable，还可以 send Message！
```kotlin
handler.sendMessage(Message)
handler.obtainMessage()
handler.dispatchMessage()
```
🌱 handleMessage() 只有你继承 Handler 并 override 时才用得上。
✅ Q10
Looper 是一个轮询调度器，不断从 MessageQueue 拿任务执行。
没有任务就阻塞等，有任务就取出来执行。
or 
「Looper 会在绑定的线程中不断轮询任务队列，如果有任务就执行。」

